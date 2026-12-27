---
title: Codial 开发记录
description: 我为什么先做静态分析再嵌 Agent：L0–L5 分层、ACP 托管、Spec 追踪、会话恢复、UI 组件预览、数据备份与桌面端验收。
date: 2026-12-27 16:30:00
tags:
  - Codial
  - 开发工具
---

# Codial 开发记录

Codial 是我做的一个本机多工程代码理解工具：先用静态分析把工程看懂，再让大厂 Agent 在看懂的基础上改代码。这个模块记录为什么这样分工、每一层怎么划分、Agent 嵌进来之后权限与会话边界画在哪，以及哪些能力已经验证、哪些还不能过度承诺。

## 阅读顺序

1. [我为什么做 Codial：先看懂工程，再让 Agent 改代码](codial-why-static-first.md)——不连 Agent 也能扫描分析，Agent 只做复核与规划。
2. [Codial 的 L0–L5：从源码事实到业务域](codial-l0-to-l5.md)——一次“取消量化任务”逐层追到跨工程契约。
3. [把大厂 Agent 嵌进来：ACP 托管安装与权限边界](codial-acp-managed-agents.md)——托管安装不改 PATH，验证通过不等于有模型权限。
4. [Spec 不是写文档：FR / AC / T / N 怎么互相追踪](codial-spec-trace.md)——需求、验收、任务和代码节点用编号闭环。
5. [Agent 会话恢复为什么需要三个 ID](codial-agent-session-restore.md)——长期历史、运行时进程和 Agent 原生会话分开管理。
6. [不截图猜界面：Codial 如何预览工程里的真实组件](codial-ui-component-preview.md)——在真实组件上拾取源码、批注和修改文案。
7. [Codial 的三个数据目录别搞混](codial-workspace-data-backup.md)——索引、状态和工程资料分别保存，备份要整目录复制。
8. [测试通过了，窗口还没验收：Codial 桌面端复盘](codial-desktop-acceptance.md)——哪些结论已经有证据，哪些仍待现场验收。

后面还会写跨工程契约缺边排查，以及便携包正式发布时的构建与分发。
