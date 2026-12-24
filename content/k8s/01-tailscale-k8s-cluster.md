---
title: 三台不在一个 VPC 的服务器，我用 Tailscale 拼成一个 K8s 集群
description: 三台 4 核 4G 分属三个云账号、不在同一 VPC；用 Tailscale 组内网、ACR 供镜像、Envoy 做唯一公网入口。先讲为什么这样拼，再讲边界在哪。
date: 2026-12-27 14:00:00
tags:
  - Kubernetes
  - Tailscale
  - kubeadm
  - 自建集群
---

# 三台不在一个 VPC 的服务器，我用 Tailscale 拼成一个 K8s 集群

我手上有三台服务器，都是 4 核 4G，分属三个云账号，不在同一个 VPC 里。单看每一台，跑个后端加数据库都够；但我想部署的东西不止一个服务：前端、后端、PostgreSQL、Redis，后面还想加 agent 服务。如果每台机器各跑一套 Docker Compose，服务发现、配置、重启策略全要自己维护，机器之间还要开一堆端口互通。

所以我决定把三台拼成一个 Kubernetes 集群。不是因为业务量需要 K8s，而是因为三台散装机器最缺的正是统一调度：服务放哪台、挂了谁拉起、入口从哪进，这些问题 K8s 一次性回答完。代价也明确：单 control-plane 没有高可用，这一点后面单独说。

## 内网怎么组：Tailscale，而不是公网 IP 直连

三台不在同一 VPC，最直接的办法是节点之间用公网 IP 互连。但 kubeadm 的 API Server、etcd、kubelet 通信如果走公网，等于把集群控制面暴露在互联网上，防火墙规则要一条条放行，漏一条就是风险。

我用 Tailscale 把三台组进同一个虚拟内网。kubeadm 的 advertiseAddress 填节点的 Tailscale 地址，flannel 的出口网卡指定 `tailscale0`，Pod 跨节点流量也走这条加密隧道。公网侧只剩一个入口，后面讲。

这个选择的取舍是：多了一层对 Tailscale 的依赖，隧道断了集群就分区；换来的是控制面零公网暴露，而且我在任何地方只要连上 tailnet，就能像在内网一样连集群里的数据库，不用每次 port-forward 重建连接——数据库用 NodePort 只绑在 Tailscale 地址上，公网扫不到。

## 镜像从哪来：全部走 ACR

集群需要的镜像——pause、flannel、Envoy、local-path-provisioner——默认都从境外仓库拉，国内机器上拉取不稳定，init 卡在拉镜像是最常见的失败方式。

我的做法是提前把需要的镜像推到自己的阿里云 ACR 个人版，集群里所有镜像地址都指向 ACR：containerd 的 sandbox（pause）镜像、kubeadm 的 imageRepository、各组件的 image 字段，统一用一个 `ACR_PREFIX` 参数渲染。认证信息单独放一个权限 600 的文件，由 containerd 配置 imports 加载，不和主配置混在一起。

代价是每次升级组件都要先手动同步镜像到 ACR，多一步；好处是部署过程完全不依赖境外网络，换机器重装也是同一套。

## 公网入口：Envoy Gateway，只暴露 443

入口原来考虑 ingress-nginx，但它已经停止维护，索性直接上 Gateway API + Envoy Gateway。链路是这样：

```
公网 :443 → 入口节点 iptables REDIRECT → Envoy Pod（hostNetwork，固定在该节点）
          → HTTPRoute 匹配 → 业务 Service
```

Envoy 用 hostNetwork 并用 nodeSelector 固定在一台 worker 上。这样 Pod 重建、IP 变化都不影响 443 可达性，不依赖 Pod IP；公网只暴露标准 443 一个端口，业务路由写在各自的 HTTPRoute 里，互不干扰。

PostgreSQL 则反过来固定在另一台 worker 上，配合 local-path 本地盘存储。固定位置的理由很朴素：本地盘 PV 和节点绑定，数据库飘到别的节点数据就没了；入口固定则是为了 iptables 规则和域名解析不用跟着变。

## 能力边界先说清

这套方案能用，但有几条边界我写在前面，免得以后自己误判：

- **单 control-plane，无高可用。** node1 挂了，API Server 和调度就停了，已运行的 Pod 还在，但改不了配置。个人项目可以接受，生产环境不行。
- **4G 内存是天花板。** 每台 4 核 4G，跑几个业务服务加数据库没问题，塞大模型或重型中间件就别想了。
- **local-path 是本地盘。** 数据在节点本地目录，节点丢了数据就丢，没有副本。数据库要自己做备份，不能指望存储层。
- **Tailscale 是单点依赖。** 隧道不通，跨节点通信就断；好处和风险是同一件事。

> 三台散装服务器拼集群，拼的不是性能，是统一调度：Tailscale 给内网，ACR 给镜像，Envoy 给唯一入口。边界也同样明确——单控制面、本地盘、内存天花板，个人项目够用，生产别照抄。

下一篇写具体怎么搭：不跑一键脚本，kubeadm 手动部署的每一步为什么这么配。
