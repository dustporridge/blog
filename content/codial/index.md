---
title: Codial 开发记录
description: Codial 的三篇核心记录：实现了什么、Classifier 如何分类、Spec 如何把需求变更落到真实节点、任务和测试上。
date: 2026-12-30 15:45:00
tags:
  - Codial
  - 开发工具
---

# Codial 开发记录

Codial 是我做的一个本机多工程代码理解与变更工作台：先用静态分析把工程看懂，再让现成 Agent 在看懂的基础上改代码，最后用 Spec 记录一次变更改了哪里、怎样验证。

这里只保留三篇核心文章，按下面顺序读就够了：

1. [Codial 实现了什么：看清多工程代码，再把改动做成可验收任务](https://dustporridge.github.io/blog/codial/codial-overview)——多工程工作区、代码画布、ACP Agent、MCP 工程工具、UI 设计模式和当前边界。
2. [Codial Classifier 如何分类：从源码事实到功能链、模块与业务域](https://dustporridge.github.io/blog/codial/codial-classifier)——语言驱动、横向 5+1 分类、规则仲裁、L0–L5 纵向组织、Agent 复核与增量缓存。
3. [Codial Spec 如何落地：需求、任务、测试与节点状态的闭环](https://dustporridge.github.io/blog/codial/codial-spec)——真实节点关联、FR/AC/T/V/N 追踪、四阶段生命周期、Agent 协作和常驻状态文档。
