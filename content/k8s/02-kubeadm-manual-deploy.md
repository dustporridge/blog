---
title: 不跑一键脚本：kubeadm 手动部署全记录
description: 仓库里有一键部署脚本，但手动走一遍才知道每步为什么：SystemdCgroup 必须一致、advertiseAddress 填 Tailscale 地址、pause 镜像指向 ACR。附踩坑与 reset 方法。
date: 2026-12-28 14:00:00
tags:
  - Kubernetes
  - kubeadm
  - containerd
  - 部署记录
---

# 不跑一键脚本：kubeadm 手动部署全记录

我的部署仓库里有 `deploy.sh`，一键就能装。但这篇写手动版，原因很实际：脚本出问题时，你得知道它每一步在干什么，否则只能对着报错猜。手动走一遍的成本是一下午，换来的是以后任何节点出问题都能定位到具体哪一层。

所有参数收敛在一个 `public.env` 里，模板文件只保留占位符。下面命令里的 `${...}` 都来自这个文件，换环境只改参数不改命令。

## 第一步：Tailscale 先通

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

记下 `tailscale0` 的地址写进参数文件。后面 kubeadm 的 advertiseAddress、flannel 的出口网卡都用它。先通内网再装集群，是因为节点间所有通信都走这条隧道，隧道不通后面全是假报错。

## 第二步：containerd，两个配置最关键

只装 containerd 不装 docker-ce，版本锁定并 hold 住，避免 apt upgrade 时被顺手升级出不兼容：

```bash
sudo apt-get install -y containerd.io=<与系统版本匹配的版本号>
sudo apt-mark hold containerd.io
```

配置里真正重要的是两处：

- **`SystemdCgroup = true`**。kubelet 默认用 systemd cgroup driver，containerd 必须一致，不一致 join 时直接报 cgroup driver mismatch。这是我踩过的坑，报错信息不直说原因，排查时先查这里。
- **sandbox 镜像指向 ACR 的 pause**。默认的 pause 镜像在境外仓库，拉不到 Pod 就卡在 ContainerCreating。换成自己 ACR 里的 pause，部署不再依赖境外网络。

ACR 认证单独一个文件、权限 600，由主配置 imports 加载。还有一个细节：`ctr` 不读 CRI 的认证配置，测试私有仓库拉取要用 `crictl pull`，用 ctr 测会误判成认证失败。

## 第三步：kubeadm 三件套，版本对齐

```bash
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
```

apt 源路径里的 minor 版本必须和参数文件里的 K8S_VERSION 一致，源选错装出来的版本就对不上。kubelet 启动参数不用手写，`kubeadm init` 会自动生成。

另外 swap 必须关，这是 kubeadm 的强制要求：内存参数在有 swap 时会失真，调度判断就不可信。

## 第四步：init，配置走文件不走命令行参数

```bash
envsubst < ../kubernetes/kubeadm-config.yaml | sudo tee /etc/kubernetes/kubeadm-config.yaml > /dev/null
sudo kubeadm init --config=/etc/kubernetes/kubeadm-config.yaml --skip-phases=preflight
```

用配置文件而不是一长串命令行参数，是因为 advertiseAddress、imageRepository、pod 网段这些都要参数化渲染，文件形式可复现、可版本管理。init 前可以先 `kubeadm config images pull` 预拉镜像，init 过程会快很多，失败也更容易定位是网络还是配置问题。

init 完成后把 admin.conf 拷到 `~/.kube/config`。单节点还要去掉 control-plane taint，否则 Pod 调度不上去；多节点则保留，让业务只跑在 worker 上。

## 第五步：flannel、Envoy、local-path，顺序不能乱

```bash
# CNI：flannel 出口网卡指定 tailscale0
envsubst < ../manifests/flannel-tailscale.yaml | kubectl apply -f -

# 入口：CRD → 控制器 → Gateway，server-side apply
kubectl apply --server-side -f ../manifests/envoy-gateway-crds.yaml
envsubst '${ACR_PREFIX} ${ENVOY_GATEWAY_VERSION}' < ../manifests/envoy-gateway.yaml | kubectl apply --server-side -f -
kubectl -n envoy-gateway-system wait --for=condition=Available deploy/envoy-gateway --timeout=300s
envsubst '${ACR_PREFIX} ${ENVOY_PROXY_VERSION}' < ../manifests/gateway.yaml | kubectl apply -f -

# 存储：local-path 本地盘供给
envsubst '${ACR_PREFIX} ${LOCAL_PATH_PROVISIONER_VERSION} ${BUSYBOX_VERSION}' < ../manifests/local-path-provisioner.yaml | kubectl apply -f -
```

顺序的逻辑：没有 CNI 节点就是 NotReady，先 flannel；Envoy 的 CRD 必须先于控制器和 Gateway 资源，且要用 server-side apply（CRD 文件太大，client-side 会超注解大小限制）；local-path 最后，装完建一个测试 PVC 验证能 Bound 再删掉，端到端确认存储可用。

集群管理界面我没在集群里装 Dashboard（已停止维护），用本地 Headlamp 桌面版连 kubeconfig，集群内零部署。

## 出错了怎么重来

手动部署最大的好处是知道怎么干净地推倒：

```bash
sudo kubeadm reset -f
sudo rm -rf /etc/kubernetes/manifests /etc/kubernetes/pki /var/lib/etcd
sudo rm -rf /var/lib/cni/ /var/run/flannel /run/flannel
sudo iptables -F && sudo iptables -t nat -F && sudo iptables -t mangle -F && sudo iptables -X
```

注意 `kubeadm-config.yaml` 每次 reset 都会被删，所以部署流程每次都重新渲染推送，这也是脚本里这么写的原因。

> 手动部署不是为了显得硬核，是为了出问题时知道查哪一层：内网通不通、cgroup 一不一致、镜像拉不拉得到、CRD 顺序对不对。脚本负责快，手动负责懂。

下一篇写扩容：加一台 worker 要多久，以及参数化怎么让这套配置复用到下一台机器。
