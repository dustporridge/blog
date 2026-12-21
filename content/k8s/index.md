---
title: 三节点 K8s 集群：kubeadm + Tailscale + 阿里云 ACR
description: 用 kubeadm 搭建三节点 K8s 集群的完整方案，全部配置参数化，敏感值统一收敛在 public.env。
date: 2026-12-07 16:30:00
tags:
  - Kubernetes
  - 运维
  - 容器化
---

> 本文记录我用 `kubeadm` 搭建三节点 K8s 集群的完整方案。
> 全部配置参数化，敏感值统一收敛在一个 `public.env` 文件里，仓库中只保留脱敏模板。
> 脚本与配置可直接复制使用。

## 目录

- [1. 架构总览](#1-架构总览)
- [2. 目录结构](#2-目录结构)
- [3. 参数说明](#3-参数说明)
- [4. 一键部署](#4-一键部署)
- [5. 手动部署步骤](#5-手动部署步骤)
- [6. Worker 节点加入](#6-worker-节点加入)
- [7. 配置文件](#7-配置文件)
- [8. 常见问题](#8-常见问题)

---

## 1. 架构总览

三台服务器，都是 4c4g5m，**分属三个云账号**（不在同一个 VPC）。
用 **Tailscale** 组建虚拟内网打通三台机器。

用 **ACR** 准备好需要的镜像，集群所需镜像全部从 ACR 获取，避免出现网络限制。

| 节点 | 角色 | 固定服务 |
|---|---|---|
| node1 | control-plane | kubeadm init 节点 |
| node2 | worker | Envoy 代理（`nodeSelector` 固定在此） |
| node3 | worker | PostgreSQL（`nodeSelector` 固定在此） |

部署目录：`/home/project/k8s`（集群脚本）、`/home/project/attribution-analysis`（后端项目）

### 业务规划

目前需要部署一个后端和对应的前端，以及配套的数据库（PostgreSQL）和 Redis，后续还会新增 agent 服务。

### 公网入口设计

用 **Envoy Gateway** 替代已停止维护的 ingress-nginx：

```
公网 :443  →  node2 (iptables REDIRECT → 10443)
        →  Envoy Pod (hostNetwork, 固定在 node2)
        →  HTTPRoute 匹配
        →  业务 Service
```

这样设计的好处：Envoy Pod 重建 / IP 变化都不影响 443 可达性（无 Pod IP 依赖），公网只暴露标准 443。

### 本地连接集群 PostgreSQL

**原则**

1. 公网只暴露一个前端端口
2. 连接数据库必须是内网 Tailscale 暴露的，在同一 Tailscale 网络内
3. 采用 NodePort 方案（`100.100.100.100:30432`），不用 port-forward —— 因为 port-forward 每次中断都要重建连接

**原理**

有三层网络：`tailscaleIP` → `ClusterIP` → `PodIP`

- `ClusterIP` 是 service 间横向流量的地址
- `PodIP` 是 service 和 pod 之间纵向流量的地址
- 总体基于 kube-proxy 和 iptables 来运行

**kube-proxy** 的转发链路：

1. 将 `tailscaleIP`（基于 node 的 port）的转发给 `ClusterIP` 对应 port
2. 再将 `ClusterIP` 对应的 Port 转发给 `PodIP` 对应的 port（PostgreSQL 监听的）

---

## 2. 目录结构

```
k8s/
├── public/                     # 入口（部署相关）
│   ├── public.env              #   公共参数（按环境修改，不进 git）
│   ├── public.env.example      #   参数模板（脱敏版，进 git）
│   ├── deploy.sh               #   一键部署
│   ├── reset.sh                #   一键重置
│   ├── README.md               #   部署配置总览（参数化模板说明）
│   ├── MANUAL.md               #   手动部署步骤（不走脚本也能照做）
│   ├── WORKER.md               #   Worker 节点加入步骤
│   └── OVERVIEW.md             #   集群现状与规划
├── kubernetes/
│   └── kubeadm-config.yaml     # kubeadm init 配置
├── containerd/
│   ├── config.toml             # containerd 配置（含 pause 镜像、cgroup driver）
│   └── acr-auth.toml           # ACR 私有仓库认证模板
└── manifests/                  # 所有 kubectl apply 的 K8s 资源清单
    ├── flannel-tailscale.yaml   #   Flannel CNI（可选 tailscale0/eth0 接口）
    ├── local-path-provisioner.yaml  # 节点本地盘 StorageClass（local-path）
    ├── envoy-gateway-crds.yaml  #   Gateway API + Envoy Gateway CRD（上游原样）
    ├── envoy-gateway.yaml       #   Envoy Gateway 控制器
    └── gateway.yaml             #   公网入口 Gateway
```

> 💡 博客上的这个目录结构**与真实部署目录 `/home/project/k8s/` 完全一致**，
> 整份下载解压后就能直接用，无需手工调整路径。

---

## 3. 参数说明

所有参数集中在 `public.env`，用 `envsubst` 渲染到各模板。
仓库里只保留 `public.env.example`（脱敏版）。

### 必改项

| 变量 | 含义 | 示例 |
|------|------|------|
| `TAILSCALE_IP` | 节点 Tailscale IP | `100.100.100.100`（或公网 IP） |
| `NODE_NAME` | 节点 hostname | `node1`（`hostname` 命令输出） |
| `ACR_REGISTRY` | ACR 实例域名（不带命名空间） | `crpi-xxxxxxxxxxxx.cn-shenzhen.personal.cr.aliyuncs.com` |
| `ACR_NAMESPACE` | ACR 命名空间 | `your-namespace` |
| `ACR_PREFIX` | 拉取基础组件镜像用的完整前缀 | `${ACR_REGISTRY}/${ACR_NAMESPACE}` |
| `ACR_USERNAME` | ACR 用户名 | `your-acr-username` |
| `ACR_PASSWORD` | ACR 固定密码 | `your-acr-password` |

> ACR 密码是控制台「访问凭证」里的**固定密码**，不是云账号登录密码。
> 密码用单引号包住；密码本身不能包含单引号。

### 视情况改

| 变量 | 默认 | 何时改 |
|------|------|--------|
| `FLANNEL_IFACE` | `tailscale0` | 不用 Tailscale 时改 `eth0` |
| `DASHBOARD_NODEPORT` | `30080` | NodePort 端口（30000-32767 范围） |

### 一般不改

| 变量 | 值 | 说明 |
|------|----|----|
| `K8S_VERSION` | `v1.36.5` | K8s 版本（仅新建集群用） |
| `PAUSE_VERSION` | `3.10.2` | pause 镜像版本 |
| `FLANNEL_VERSION` | `v0.28.9` | flannel 主程序版本 |
| `FLANNEL_CNI_PLUGIN_VERSION` | `v1.9.1-flannel3` | flannel cni plugin 版本 |
| `ENVOY_GATEWAY_VERSION` | `v1.9.2` | Envoy Gateway 控制器版本 |
| `ENVOY_PROXY_VERSION` | `distroless-v1.39.3` | Envoy 代理版本（必须与控制器 minor 配套） |
| `LOCAL_PATH_PROVISIONER_VERSION` | `v0.0.37` | local-path-provisioner 版本 |
| `BUSYBOX_VERSION` | `1.36` | helper-pod 镜像 |
| `POD_SUBNET` | `10.244.0.0/16` | pod 网段（flannel 默认） |
| `SERVICE_SUBNET` | `10.96.0.0/12` | service 网段（K8s 默认） |
| `SSH_USER` | `ubuntu` | scp 到远端时用 |

> ⚠️ 升级集群：`kubeadm upgrade`，每次只能升一个 minor。

---

## 4. 一键部署

### 前置：上传并配置参数

```bash
# 上传目录到主节点
scp -r k8s/ user@<主节点>:/home/project/

# 在主节点上首次配置
cd /home/project/k8s/public
cp public.env.example public.env
vim public.env          # 改 TAILSCALE_IP / NODE_NAME / ACR_* 等
source public.env
```

### 执行

```bash
cd /home/project/k8s/public
source public.env
./deploy.sh
```

`deploy.sh` 的流程：

```
1. 校验 public.env 必填项 + 检查 envsubst 是否安装
2. 渲染所有 ${VAR} 模板到 k8s/.rendered/
3. 写 /etc/containerd/config.toml + /etc/containerd/conf.d/acr-auth.toml（权限 600）
4. kubeadm init
5. 配置 kubectl
6. 单节点集群：去掉 control-plane taint
7. apply flannel → local-path-provisioner → Envoy Gateway（CRD → 控制器 → Gateway）
```

### 重置

```bash
cd /home/project/k8s/public
./reset.sh
```

> ⚠️ 会删除所有集群数据。

---

## 5. 手动部署步骤

适合 debug、定制组件，或想把脚本拆解逐步执行。

### 0. 准备

```bash
cd /home/project/k8s/public
cp public.env.example public.env
vim public.env               # 改 TAILSCALE_IP / NODE_NAME / ACR_PREFIX
source public.env
```

### 1. Tailscale

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
# 浏览器打开提示的链接登录账号
```

记下 `tailscale0` 的 IP（`ip addr show tailscale0`），写进 `public.env` 的 `TAILSCALE_IP`。

### 2. containerd

> 三台节点都要装，版本保持一致。

**下载**（`containerd.io` 在 Docker 软件源里，只装 containerd，不装 docker-ce）：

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

**配置**：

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

**验证**：

```bash
systemctl is-active containerd                                        # active
sudo containerd config dump | grep -E "sandbox =|SystemdCgroup"       # ACR 的 pause / true
sudo containerd config dump | grep -A2 "aliyuncs.com'.auth"           # 能看到 username
```

> `ctr` 不读 CRI 的认证配置，测试私有仓库拉取要用 `crictl`（装完 kubeadm 后才有）：
> `sudo crictl pull ${ACR_PREFIX}/pause:${PAUSE_VERSION}`

### 3. kubeadm / kubelet / kubectl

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

### 4. 预拉镜像（可选，省 init 时间）

```bash
envsubst < ../kubernetes/kubeadm-config.yaml | sudo tee /etc/kubernetes/kubeadm-config.yaml > /dev/null
sudo kubeadm config images pull --config /etc/kubernetes/kubeadm-config.yaml
sudo crictl pull ${ACR_PREFIX}/pause:${PAUSE_VERSION}
```

### 5. kubeadm init

```bash
envsubst < ../kubernetes/kubeadm-config.yaml | sudo tee /etc/kubernetes/kubeadm-config.yaml > /dev/null
sudo kubeadm init --config=/etc/kubernetes/kubeadm-config.yaml --skip-phases=preflight
```

保存屏幕上的 join 命令（或稍后跑 `kubeadm token create --print-join-command`）。

### 6. kubectl 配置

```bash
mkdir -p $HOME/.kube
sudo cp -f /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

### 7. （单节点）去掉 control-plane taint

```bash
kubectl taint nodes ${NODE_NAME} node-role.kubernetes.io/control-plane-
```

### 8. flannel

```bash
envsubst < ../manifests/flannel-tailscale.yaml | kubectl apply -f -
kubectl -n kube-flannel get pods -o wide    # 全部 Running
```

### 9. Envoy Gateway（公网入口）

三个文件按顺序部署：CRD → 控制器 → Gateway。业务的路由（HTTPRoute）写在各业务自己的 yaml 里。

```bash
kubectl apply --server-side -f ../manifests/envoy-gateway-crds.yaml
envsubst '${ACR_PREFIX} ${ENVOY_GATEWAY_VERSION}' < ../manifests/envoy-gateway.yaml | kubectl apply --server-side -f -
kubectl -n envoy-gateway-system wait --for=condition=Available deploy/envoy-gateway --timeout=300s
envsubst '${ACR_PREFIX} ${ENVOY_PROXY_VERSION}' < ../manifests/gateway.yaml | kubectl apply -f -
```

**验证**：

```bash
kubectl get gatewayclass                                   # envoy ACCEPTED=True
kubectl -n envoy-gateway-system get gateway public         # PROGRAMMED=True
kubectl -n envoy-gateway-system get pod,svc -o wide        # envoy 代理在 node2
```

**前置条件**：ACR 上要提前推送：

- `${ACR_PREFIX}/gateway:${ENVOY_GATEWAY_VERSION}`
- `${ACR_PREFIX}/envoy:${ENVOY_PROXY_VERSION}`

### 10. 集群管理界面

Kubernetes Dashboard 已停止维护，改用本地 **Headlamp 桌面版**，通过 kubeconfig 连接，集群内不需要部署任何东西。

### 11. local-path-provisioner（节点本地盘供给）

> 用于为 PVC 提供 `StorageClass: local-path`，把数据存到节点本地目录。
> 默认路径：`/opt/local-path-provisioner`（每节点一份，PV 与节点绑定）。

```bash
cd /home/project/k8s/public
source public.env
envsubst '${ACR_PREFIX} ${LOCAL_PATH_PROVISIONER_VERSION} ${BUSYBOX_VERSION}' < ../manifests/local-path-provisioner.yaml | kubectl apply -f -
```

**验证**：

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
  accessModes: ["ReadOnce"]
  resources:
    requests:
      storage: 1Gi
  storageClassName: local-path
EOF
sleep 5
kubectl get pvc test-pvc                                              # STATUS = Bound
kubectl get pv                                                        # 出现 1Gi 的 PV
```

测试完清理：`kubectl delete pvc test-pvc`

**前置条件**：ACR 上要提前推送：

- `${ACR_PREFIX}/local-path-provisioner:${LOCAL_PATH_PROVISIONER_VERSION}`
- `${ACR_PREFIX}/busybox:${BUSYBOX_VERSION}`

### 12. 出错：reset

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

---

## 6. Worker 节点加入

> 把当前节点作为 **worker** 加入已有 kubeadm 集群。
> 前提：主节点已经跑过 `deploy.sh` 并正常 Ready。
> 需要本仓库的 `containerd/` 模板和 `public.env`（containerd 配置与 ACR 认证）；kubelet 参数由 join 命令自动生成。

### 0. 从主节点获取 join 命令

在**主节点**上跑：

```bash
kubeadm token create --print-join-command
```

输出类似：

```bash
kubeadm join ${TAILSCALE_IP}:6443 --token abcdef.0123456789abcdef --discovery-token-ca-cert-hash sha256:xxxxx...
```

**复制这行**，后面第 5 步用。

### 1. Tailscale

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

> 用**跟主节点同一个 Tailscale 账号**登录，否则 worker 进不来 100.x.x.x 内网。

验证：`ping ${TAILSCALE_IP}`，ping 通再继续。

### 2. containerd

与主节点完全相同，按 [第 5 节第 2 步](#2-containerd) 执行。

worker 也需要 `public.env`（至少 `ACR_*` 和 `PAUSE_VERSION` 要填对），否则：

- 默认配置的 sandbox 是 `registry.k8s.io/pause`，国内拉不到，Pod 卡在 `ContainerCreating`
- 没有 `acr-auth.toml`，私有仓库镜像拉取失败

### 3. kubeadm / kubelet / kubectl

```bash
sudo apt-get install -y apt-transport-https ca-certificates curl
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.36/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.36/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list
sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
```

### 4. 关闭 swap（kubeadm 强制要求）

```bash
sudo swapoff -a
sudo sed -i '/\sswap\s/ s/^/#/' /etc/fstab
free -h | grep Swap   # 第二行 Swap 应该为 0
```

### 5. 加入集群

```bash
sudo kubeadm join ${TAILSCALE_IP}:6443 --token abcdef.0123456789abcdef --discovery-token-ca-cert-hash sha256:xxxxx...
```

> ⚠️ **把上面 IP / token / hash 换成你自己的实际值**

### 6. 回主节点验证

```bash
kubectl get nodes -o wide
```

```
NAME    STATUS   ROLES           AGE   VERSION
node1   Ready    control-plane   1h    v1.36.5
node2   Ready    <none>          1m    v1.36.5    ← 新 worker Ready
```

> worker 节点的 `ROLES` 是 `<none>`，这是正常的。

### 7. 验证 Pod 能正常调度

```bash
# 用节点名强制调度到新 worker
kubectl run test --image=${ACR_PREFIX}/pause:${PAUSE_VERSION} \
  --overrides='{"spec":{"nodeName":"<新worker的hostname>"}}'

kubectl get pod test -o wide   # STATUS 应该是 Running
kubectl delete pod test
```

---

## 7. 配置文件

以下模板全部用 `${VAR}` 占位符，由 `envsubst` 渲染。

### 可直接下载

全部文件都在 `/k8s/` 下，目录结构与真实部署目录一致：

| 文件 | 说明 |
|------|------|
| [public/deploy.sh](/k8s/public/deploy.sh) | 一键部署脚本 |
| [public/reset.sh](/k8s/public/reset.sh) | 一键重置脚本 |
| [public/public.env.example](/k8s/public/public.env.example) | 参数模板（脱敏版） |
| [containerd/config.toml](/k8s/containerd/config.toml) | containerd 完整配置 |
| [containerd/acr-auth.toml](/k8s/containerd/acr-auth.toml) | ACR 认证模板 |
| [kubernetes/kubeadm-config.yaml](/k8s/kubernetes/kubeadm-config.yaml) | kubeadm init 配置 |
| [manifests/flannel-tailscale.yaml](/k8s/manifests/flannel-tailscale.yaml) | Flannel CNI |
| [manifests/local-path-provisioner.yaml](/k8s/manifests/local-path-provisioner.yaml) | 节点本地盘 StorageClass |
| [manifests/envoy-gateway.yaml](/k8s/manifests/envoy-gateway.yaml) | Envoy Gateway 控制器 |
| [manifests/gateway.yaml](/k8s/manifests/gateway.yaml) | 公网入口 Gateway |
| [manifests/envoy-gateway-crds.yaml](/k8s/manifests/envoy-gateway-crds.yaml) | Gateway API + Envoy Gateway CRD（上游原样，3.8 MB） |

### 分册文档

| 文档 | 说明 |
|------|------|
| [README.md](config) | 部署配置总览：目录结构、参数说明、快速开始 |
| [MANUAL.md](MANUAL) | 手动部署步骤（不跑脚本，逐条执行） |
| [WORKER.md](WORKER) | Worker 节点加入步骤 |
| [OVERVIEW.md](OVERVIEW) | 集群现状、拓扑与规划笔记 |

### `containerd/config.toml`

关键部分（完整文件见 [下载](/k8s/containerd/config.toml)）：
```toml
version = 3
root = '/var/lib/containerd'
imports = ['/etc/containerd/conf.d/*.toml']

[plugins.'io.containerd.cri.v1.images']
    snapshotter = 'overlayfs'

    [plugins.'io.containerd.cri.v1.images'.pinned_images]
      sandbox = '${ACR_PREFIX}/pause:${PAUSE_VERSION}'

    [plugins.'io.containerd.cri.v1.images'.registry]
      config_path = '/etc/containerd/certs.d:/etc/docker/certs.d'

[plugins.'io.containerd.cri.v1.runtime'.containerd.runtimes.runc.options]
    SystemdCgroup = true
```

> `SystemdCgroup = true` 必须和 kubelet 的 `cgroupDriver: systemd` 一致，否则 join 会报 cgroup driver mismatch。

### `containerd/acr-auth.toml`

```toml
version = 3

[plugins.'io.containerd.cri.v1.images'.registry.configs.'${ACR_REGISTRY}'.auth]
  username = '${ACR_USERNAME}'
  password = '${ACR_PASSWORD}'
```

> 渲染结果含明文密码，落盘后 `chmod 600`，**不要提交到 git**。

### `kubernetes/kubeadm-config.yaml`

```yaml
apiVersion: kubeadm.k8s.io/v1beta4
kind: InitConfiguration
localAPIEndpoint:
  advertiseAddress: ${TAILSCALE_IP}        # Tailscale IP（所有节点互联靠这个）
  bindPort: 6443
nodeRegistration:
  name: ${NODE_NAME}                         # 主机 hostname，必须与 `hostname` 命令输出一致
  imagePullPolicy: IfNotPresent
  criSocket: unix:///run/containerd/containerd.sock
  kubeletExtraArgs:
    - name: node-ip
      value: "${TAILSCALE_IP}"              # kubelet 报告给 apiserver 的 IP
---
apiVersion: kubeadm.k8s.io/v1beta4
kind: ClusterConfiguration
kubernetesVersion: ${K8S_VERSION}
imageRepository: ${ACR_PREFIX}              # 控制平面组件镜像仓库
networking:
  podSubnet: ${POD_SUBNET}
  serviceSubnet: ${SERVICE_SUBNET}
---
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
cgroupDriver: systemd                        # 必须和 containerd 一致
```

---

## 8. 常见问题

### Q1: join 时报 "kubelet not ready" / "cgroup driver mismatch"

**原因**：worker 节点的 containerd 没开 `SystemdCgroup = true`。
**解决**：回到步骤 2，重新执行 `sed` 和 `systemctl restart containerd`。

### Q2: join 时报 "connection refused" 到主节点

**原因 1**：Tailscale 没通。回到步骤 1 验证 `ping`。
**原因 2**：主节点防火墙没放行 6443 端口（Tailscale 环境下一般不会，因为 Tailscale 是 L3 VPN）。

### Q3: join 成功但 node 一直 NotReady

**原因**：CNI（flannel）没在 worker 上跑起来。
**解决**：等几分钟，flannel DaemonSet 会自动在 worker 上拉起 pod。

```bash
kubectl -n kube-flannel get pods -o wide
```

### Q4: 24 小时后想再加新 worker

主节点重新生成 token（旧的可能过期）：

```bash
kubeadm token create --print-join-command
```

新 worker 再跑一次步骤 1-5 即可。

### Q5: worker 节点想"退役"（从集群移除）

**在 worker 节点上**：

```bash
sudo kubeadm reset -f
sudo systemctl stop kubelet
sudo systemctl stop containerd
```

**在主节点上**：

```bash
kubectl delete node <worker 的 hostname>
```

---

## 附：已知约束 / 注意事项

1. **Tailscale 可选**：不用 Tailscale 时把 `FLANNEL_IFACE=eth0`（甚至可以删掉这个参数）。
2. **imagePullPolicy** 默认 `IfNotPresent`。如果 ACR 镜像会被强制 invalidate，可改回 `Always`。
3. **`kubeadm-config.yaml`** 每次 `kubeadm reset` 都会被删，所以 `deploy.sh` 每次都重新渲染、推送。
4. **敏感信息管理**：真实值只存在于 `public.env`（已 gitignore），仓库内只保留 `public.env.example`。
5. **进阶：多集群**：可以每环境一个 `public.<env>.env`（source 切换），或用 `kubectl kustomize` 替代 `envsubst`（更强大但也更复杂）。目前单文件参数化对单人 / 单集群足够用。
