---
title: Codial Classifier
description: 静态分析、纵向分层、复核门禁、扩展缓存与分析验收的开发记录。
date: 2026-12-27 21:20:00
tags:
  - Codial
---

# Codial Classifier

静态分析、纵向分层、复核门禁、扩展缓存与分析验收的开发记录。

## 阅读顺序

1. [源码进 Codial 后，先变成事实，再变成职责](codial-classifier-static-pipeline.md)——Codial 的 Classifier 如何按工程证据激活语言与框架分析，先还原声明和调用，再用规则投票与仲裁判定入口、核心、出口、支撑、数据体和未分类。
2. [Codial 的纵向分层：从方法到项目工作台](codial-l0-to-l5.md)——用“取消量化任务”串起方法、单元、功能链路、业务模块、工程、跨工程契约、业务域和项目工作台，解释 Codial 的 L0–L5 为什么不是一棵简单的树。
3. [静态分析不准时，哪些可以接受，哪些必须修](codial-classifier-review-gates.md)——Codial 如何区分不可接受的源码事实错误与可接受的未分类、低置信和业务语义未知，并用 L1、L3、L5 门禁、指纹证据和复核覆盖层控制 Agent 与人工裁决。
4. [新增语言和框架时，缓存为什么最容易骗人](codial-classifier-extension-cache.md)——Codial 扩展语言与框架时如何划分驱动、框架分析和规则投票，并用文件缓存、绑定缓存与工程签名避免旧声明、旧调用目标和旧配置继续冒充新结果。
5. [怎样证明分类没有越改越差](codial-classifier-acceptance.md)——Codial Classifier 如何用正反例、Java 独立语法对照、固定四工程基线和精确率召回率，区分行为保持、预期修复与真正的分析退化。
