---
title: 手动部署步骤
description: 不走脚本也能照做的 kubeadm 手动部署流程，每一步都附有具体命令与验证方法。
date: 2026-12-07 16:00:00
tags:
  - Kubernetes
  - 运维
---

> 在 `/home/project/k8s/` 目录下，**不跑 `deploy.sh`**，手动一行行执行。
> 适合：debug、定制组件、自动化脚本要拆解步骤。

## 0. 准备

```bash
cd /home/project/k8s/public
cp public.env.example public.env
vim public.env               # 改 TAILSCALE_IP / NODE_NAME / ACR_PREFIX
source public.env
```

---

## 1. Tailscale

**下载**

```bash
curl -fsSL https://tailscale.com/install.sh | sh
```

**配置**

```bash
sudo tailscale up
# 浏览器打开提示的链接登录账号
```

记下 `tailscale0` 的 IP（`ip addr show tailscale0`），写进 `public.env` 的 `TAILSCALE_IP`。

---

## 2. containerd

> 三台节点都要装，版本保持一致。

**下载**

`containerd.io` 在 Docker 软件源里（只装 containerd，不装 docker-ce）：

```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl gnupg gettext-base
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://mirrors.cloud.tencent.com/docker-ce/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://mirrors.cloud.tencent.com/docker-ce/linux/ubuntu $(. /etc/os-release && echo $VERSION_CODENAME) stable" | sudo tee /etc/apt/sources.list.d/docker.list
sudo apt-get update

# 版本号后缀与系统版本绑定，以 apt-cache madison containerd.io 输出为准
sudo apt-get install -y containerd.io=2.3.6-1~ubuntu.24.04~noble
sudo apt-mark hold containerd.io
```

**配置**

```bash
cd /home/project/k8s/public
source public.env

# 主配置：sandbox 指向 ACR 的 pause，SystemdCgroup = true
sudo mkdir -p /etc/containerd/conf.d
envsubst '${ACR_PREFIX} ${PAUSE_VERSION}' < ../containerd/config.toml \
  | sudo tee /etc/containerd/config.toml > /dev/null

# ACR 认证：单独文件，由 config.toml 的 imports 加载
envsubst '${ACR_REGISTRY} ${ACR_USERNAME} ${ACR_PASSWORD}' < ../containerd/acr-auth.toml \
  | sudo tee /etc/containerd/conf.d/acr-auth.toml > /dev/null
sudo chmod 600 /etc/containerd/conf.d/acr-auth.toml

sudo systemctl restart containerd
sudo systemctl enable containerd
```

**验证**

```bash
systemctl is-active containerd                                        # active
sudo containerd config dump | grep -E "sandbox =|SystemdCgroup"       # ACR 的 pause / true
sudo containerd config dump | grep -A2 "aliyuncs.com'.auth"           # 能看到 username
```

> `ctr` 不读 CRI 的认证配置，测试私有仓库拉取要用 `crictl`（装完 kubeadm 后才有）：
> `sudo crictl pull ${ACR_PREFIX}/pause:${PAUSE_VERSION}`

---

## 3. kubeadm / kubelet / kubectl

**下载**

```bash
sudo apt-get update
sudo apt-get install -y apt-transport-https ca-certificates curl
# 源路径里的 minor 必须与 public.env 的 K8S_VERSION 一致（v1.36.x → v1.36）
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.36/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.36/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list
sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
```

**配置**：无（apt 装完即可）。`kubelet` 启动参数由 `kubeadm init` 自动生成。

---

## 4. 预拉镜像（可选，省 init 时间）

```bash
envsubst < ../kubernetes/kubeadm-config.yaml | sudo tee /etc/kubernetes/kubeadm-config.yaml > /dev/null
sudo kubeadm config images pull --config /etc/kubernetes/kubeadm-config.yaml
sudo crictl pull ${ACR_PREFIX}/pause:${PAUSE_VERSION}
```

---

## 5. kubeadm init

**执行**

```bash
envsubst < ../kubernetes/kubeadm-config.yaml | sudo tee /etc/kubernetes/kubeadm-config.yaml > /dev/null
sudo kubeadm init --config=/etc/kubernetes/kubeadm-config.yaml --skip-phases=preflight
```

**保存屏幕上的 join 命令**（其他节点加入用），或稍后跑：
```bash
kubeadm token create --print-join-command
```

---

## 6. kubectl 配置

```bash
mkdir -p $HOME/.kube
sudo cp -f /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

---

## 7. （单节点）去掉 control-plane taint

```bash
kubectl taint nodes ${NODE_NAME} node-role.kubernetes.io/control-plane-
```

---

## 8. flannel

**应用**

```bash
envsubst < ../manifests/flannel-tailscale.yaml | kubectl apply -f -
```

**验证**

```bash
kubectl -n kube-flannel get pods -o wide    # 全部 Running
```

---

## 9. Envoy Gateway（公网入口）

> 三个文件按顺序部署：CRD → 控制器 → Gateway。业务的路由（HTTPRoute）写在各业务自己的 yaml 里。

**应用**

```bash
kubectl apply --server-side -f ../manifests/envoy-gateway-crds.yaml
envsubst '${ACR_PREFIX} ${ENVOY_GATEWAY_VERSION}' < ../manifests/envoy-gateway.yaml | kubectl apply --server-side -f -
kubectl -n envoy-gateway-system wait --for=condition=Available deploy/envoy-gateway --timeout=300s
envsubst '${ACR_PREFIX} ${ENVOY_PROXY_VERSION}' < ../manifests/gateway.yaml | kubectl apply -f -
```

**验证**

```bash
kubectl get gatewayclass                                   # envoy ACCEPTED=True
kubectl -n envoy-gateway-system get gateway public         # PROGRAMMED=True
kubectl -n envoy-gateway-system get pod,svc -o wide        # envoy 代理在 node2，Service 80:31080
```

**前置条件**：ACR 上要提前推送：
- `${ACR_PREFIX}/gateway:${ENVOY_GATEWAY_VERSION}`
- `${ACR_PREFIX}/envoy:${ENVOY_PROXY_VERSION}`

---

## 10. 集群管理界面

Kubernetes Dashboard 已停止维护，改用本地 Headlamp 桌面版，通过 kubeconfig 连接，集群内不需要部署任何东西。

---

## 11. local-path-provisioner（节点本地盘供给）

> 用于为 PVC 提供 `StorageClass: local-path`，把数据存到节点本地目录。
> 默认路径：`/opt/local-path-provisioner`（每节点一份，PV 与节点绑定）。

**应用**

```bash
cd /home/project/k8s/public
source public.env
envsubst '${ACR_PREFIX} ${LOCAL_PATH_PROVISIONER_VERSION} ${BUSYBOX_VERSION}' < ../manifests/local-path-provisioner.yaml | kubectl apply -f -
```

**验证**

```bash
# pod 起来（Deployment 单副本）
kubectl -n local-path-storage get pod -l app=local-path-provisioner    # Running

# StorageClass 存在且为默认
kubectl get sc                                                        # local-path 是 default

# 端到端：建一个 PVC 测试
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: test-pvc
spec:
  accessModes: ["ReadWriteOnce"]
  resources:
    requests:
      storage: 1Gi
  storageClassName: local-path
EOF
sleep 5
kubectl get pvc test-pvc                                              # STATUS = Bound
kubectl get pv                                                        # 出现 1Gi 的 PV
```

测试完清理：
```bash
kubectl delete pvc test-pvc
```

**前置条件**：ACR 上要提前推送这两个镜像：
- `${ACR_PREFIX}/local-path-provisioner:${LOCAL_PATH_PROVISIONER_VERSION}`
- `${ACR_PREFIX}/busybox:${BUSYBOX_VERSION}`

---

## 12. 出错：reset

```bash
cd /home/project/k8s/public
./reset.sh
```

或手动：
```bash
sudo kubeadm reset -f
sudo rm -rf /etc/kubernetes/manifests /etc/kubernetes/pki /var/lib/etcd
sudo rm -rf /var/lib/cni/ /var/run/flannel /run/flannel
sudo iptables -F && sudo iptables -t nat -F && sudo iptables -t mangle -F && sudo iptables -X
```