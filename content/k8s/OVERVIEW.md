---
title: 集群现状与规划
description: 三节点集群的角色分工、业务部署规划与后续演进方向。
date: 2026-12-07 16:00:00
tags:
  - Kubernetes
  - 运维
---

> 本文件是集群的**架构总览与规划笔记**。
> 敏感值（真实 IP、ACR 账号、域名）统一收敛到 `public.env` 与 `SECRETS.local.md`（均不进 git）。

## 硬件与拓扑

三台服务器，都是 4c4g5m，**分属三个云账号**（不在同一个 VPC）。
用 **Tailscale** 组建虚拟内网打通三台机器。

用 **ACR** 准备好需要的镜像，集群所需镜像全部从 ACR 获取，避免出现网络限制。

| 节点 | 公网 IP | 角色 | 固定服务 |
|---|---|---|---|
| node1 | `124.223.x.x` | control-plane | kubeadm init 节点 |
| node2 | `124.221.x.x` | worker | Envoy 代理（`nodeSelector` 固定在此） |
| node3 | `124.221.x.x` | worker | PostgreSQL（`nodeSelector` 固定在此） |

服务器项目目录：`/home/project/k8s`（集群脚本）、`/home/project/attribution-analysis`（后端项目）

## 业务规划

目前需要部署一个后端和对应的前端，以及配套的数据库（PostgreSQL）和 Redis，后续还会新增 agent 服务。

## 部署步骤（概要）

1. **改 hostname**

   ```bash
   sudo hostnamectl set-hostname node1
   ```

2. **组建 Tailscale 内网**

   ```bash
   curl -fsSL https://tailscale.com/install.sh | sh
   sudo systemctl enable --now tailscaled
   sudo tailscale up --accept-dns=false --hostname=$(hostname)
   ```

3. **准备环境**

   - 关闭 swap，避免内存参数失真
   - 加载内核 overlay 和 br_netfilter（容器镜像层和 iptables 网桥）
   - 设置 sysctl

4. **安装 containerd**

   - 安装 docker 源
   - 下载 containerd
   - 配置 `config.toml`
   - 给 project 目录配置 ubuntu 用户，避免 git 权限问题：`sudo chown -R ubuntu:ubuntu /home/project`

5. **node1 上配置 kubeadm / kubectl / kubelet**

   还需要配置 flannel（包括 CNI）

6. **配置入口与集群管理界面**

   - ingress-nginx 已停止维护，后续考虑升级到新的 Envoy Gateway，后续有域名还想修改
   - dashboard 改为 Headlamp

7. **配置 local-path 和 PostgreSQL**

   - 先创建 local-path，再创建 PostgreSQL，各自有 yaml
   - PostgreSQL 用 `nodeSelector` 指定在 node3
   - local-path 有 StorageClass、Provisioner 和相关配置，Helper Pod（busybox 提供）

## 集群里现有的几种控制器

| 控制器 | 特点 | 集群里的例子 |
|---|---|---|
| Deployment | 无状态；副本完全一样，可以多副本，可以随意替换 | ingress-nginx-controller、coredns、dashboard、local-path-provisioner，以后的 Redis、后端和前端 |
| StatefulSet | 有状态；名字固定，每个副本有自己的 PVC | postgres |
| DaemonSet | 每个节点运行且只运行一个副本，新节点加入时自动补上 | kube-flannel、kube-proxy |
| Job | 执行一次就结束，状态显示 Completed | ingress-nginx-admission-create 和 admission-patch |
| 静态 Pod | 不由控制器管理，由 kubelet 直接读取 `/etc/kubernetes/manifests/` 下的文件来运行 | etcd、kube-apiserver、kube-scheduler、kube-controller-manager |

## 本地连接集群 PostgreSQL

### 原则

1. 公网只暴露一个前端端口
2. 连接数据库，必须是内网 Tailscale 暴露的，在同一 Tailscale 网络内
3. NodePort 连接 `100.100.100.100:30432`
4. 不用 port-forward，因为需要每次中断建立连接，采用 NodePort 方案

### 原理

有三层网络：`tailscaleIP` → `ClusterIP` → `PodIP`

- `ClusterIP` 是 service 间横向流量的地址
- `PodIP` 是 service 和 pod 之间纵向流量的地址
- 总体基于 kube-proxy 和 iptables 来运行

**kube-proxy** 的转发链路：

1. 将 `tailscaleIP`（基于 node 的 port）的转发给 `ClusterIP` 对应 port
2. 再将 `ClusterIP` 对应的 Port 转发给 `PodIP` 对应的 port（PostgreSQL 监听的）
