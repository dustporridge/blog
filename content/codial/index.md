---
title: Codial 开发记录
description: Codial 整体设计与六个子模块的开发记录：Agent、Spec、Found、Classifier、UI Design 与 Desktop。
date: 2026-12-27 20:50:00
tags:
  - Codial
  - 开发工具
---

# Codial 开发记录

Codial 是我做的一个本机多工程代码理解工具：先用静态分析把工程看懂，再让大厂 Agent 在看懂的基础上改代码。

这里按两层整理：**整体文档直接放在 Codial 目录下，子模块文档分别放进对应子目录。**

## Codial 整体

- [我为什么做 Codial：先看懂工程，再让 Agent 改代码](codial-why-static-first.md)——不连 Agent 也能扫描分析，Agent 只做复核与规划。

## 子模块

- [Agent](agent/index.md)——ACP 接入、托管安装、权限、模型配置与会话交接。
- [Spec](spec/index.md)——需求、验收、任务与代码节点的追踪和状态流转。
- [Found](found/index.md)——工作区与工程登记、数据目录和备份恢复。
- [Classifier](classifier/index.md)——源码事实、职责分类、功能链路与跨工程契约。
- [UI Design](ui-design/index.md)——真实组件预览、批注、修改快照与原型设计稿。
- [Desktop](desktop/index.md)——GPUI 桌面端布局、画布交互、打包与验收。
