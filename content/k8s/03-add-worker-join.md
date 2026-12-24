---
title: 加一台 worker 要多久：join 流程与参数化
description: worker 加入只有四步：生成 token、通 Tailscale、装 containerd、join。真正花时间的是参数化——必改、视情况、不改三档为什么这样分。
date: 2026-12-29 14:00:00
tags:
  - Kubernetes
  - 运维
  - 参数化
  - Tailscale
---

# 加一台 worker 要多久：join 流程与参数化

集群搭好之后，加节点应该是无聊的操作：照着清单走一遍，节点 Ready，结束。这篇记录我这套配置加 worker 的实际流程，以及为什么参数文件要分三档。流程本身不长，长的是每一步背后的原因——跳过任何一步，报错都不会直接告诉你跳过了什么。

## 四步加入

**第零步，在主节点生成 join 命令：**

```bash
kubeadm token create --print-join-command
```

输出里带 token 和 CA 证书哈希，token 默认 24 小时过期。隔天再加节点就重新生成，不要存旧命令复用——过期 token 的报错和网络不通长得很像，容易误判。

**第一步，Tailscale 用同一个账号登录**，然后 ping 主节点的 Tailscale 地址，通了再继续。worker 进不了同一个 tailnet，后面 join 必然 connection refused，先在这里验证能省一半排查时间。

**第二步，containerd 与主节点完全一致**：同样的版本、同样的 `SystemdCgroup = true`、同样的 ACR pause 镜像和认证文件。这一步最容易偷懒，也最容易出事：sandbox 还是默认境外 pause，Pod 就卡 ContainerCreating；cgroup 不一致，join 直接报 mismatch。

**第三步，装 kubeadm 三件套并关 swap**，版本 minor 与集群一致。**第四步，粘贴 join 命令**（加 sudo），看到 "This node has joined the cluster" 就成了。

回主节点验证：

```bash
kubectl get nodes -o wide
```

新 worker 的 ROLES 显示 `<none>` 是正常的，worker 默认没有 role 标签。再强制调度一个测试 Pod 到新节点确认能 Running，flannel、kube-proxy 这些 DaemonSet 会自动在新节点上补齐，不用手动装。

## 参数为什么分三档

`public.env` 里的参数分三档，这个划分本身就是运维经验：

| 档位 | 例子 | 为什么 |
|---|---|---|
| 必改 | 节点 Tailscale 地址、hostname、ACR 地址前缀 | 每台机器都不同，填错直接不通 |
| 视情况改 | flannel 出口网卡 | 用 Tailscale 是 `tailscale0`，不用就改 `eth0`，这是唯一的拓扑开关 |
| 一般不改 | K8s/pause/flannel/Envoy 版本、pod 与 service 网段 | 全集群必须一致，改一台就和其余节点不一致；升级时全集群一起改 |

敏感值——真实地址、仓库账号密码——只存在本地的参数文件和一份本地备忘里，都不进 git；仓库里只有占位符模板。这样配置可以公开，机器信息不泄露。镜像拉取策略默认 IfNotPresent，ACR 镜像不强制失效时没必要每次都拉。

如果以后要多套环境，可以每个环境一份参数文件切换，或者上 Kustomize。单人单集群，单文件参数化足够，复杂度留给真需要的那天。

## 两个真实场景

**节点一直 NotReady**：join 成功但状态不动，基本是 flannel 没在新节点跑起来。先等几分钟看 DaemonSet 有没有补上 Pod，再查镜像拉取，不要急着 reset 重来。

**节点退役**：worker 上 `kubeadm reset -f` 并停掉 kubelet、containerd，主节点上 `kubectl delete node <hostname>`。注意 local-path 的数据在节点本地，退役前先确认上面没有要留的 PV 数据，删了就没了。

> 加节点的流程越无聊越好：token 现生成、内网先验证、containerd 与主节点一字不差。参数分三档，本质是把“什么能改、什么不能碰”写进文件结构里，而不是靠记忆。
