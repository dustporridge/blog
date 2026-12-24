---
title: K8s 自建集群
description: 三台不在同一 VPC 的服务器，用 Tailscale 组内网、kubeadm 拼成一个集群：为什么这样拼、怎么手动搭、怎么加节点。
date: 2026-12-27 14:00:00
tags:
  - Kubernetes
  - Tailscale
  - kubeadm
---

# K8s 自建集群

三台 4 核 4G 的服务器分属三个云账号、不在同一个 VPC。我用 Tailscale 组虚拟内网、阿里云 ACR 供镜像、Envoy Gateway 做唯一公网入口，把它们拼成一个 kubeadm 集群。这个模块记录为什么这样拼、怎么搭、怎么扩。

## 阅读顺序

1. [三台不在一个 VPC 的服务器，我用 Tailscale 拼成一个 K8s 集群](01-tailscale-k8s-cluster.md)——拓扑与三个关键取舍，以及能力边界。
2. [不跑一键脚本：kubeadm 手动部署全记录](02-kubeadm-manual-deploy.md)——每一步为什么这么配，踩坑与 reset。
3. [加一台 worker 要多久：join 流程与参数化](03-add-worker-join.md)——扩容流程与参数三档划分。

配置与脚本在部署仓库中，参数全部占位符化，真实地址与凭据不进仓库、不进博客。
