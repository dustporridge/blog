---
title: Codial UI Design
description: 真实组件沙箱、画面批注、修改快照与原型设计稿的开发记录。
date: 2026-12-27 21:20:00
tags:
  - Codial
---

# Codial UI Design

真实组件沙箱、画面批注、修改快照与原型设计稿的开发记录。

## 阅读顺序

1. [真实组件怎样在沙箱里单独跑起来](codial-ui-component-preview.md)——Codial 为 Vite + Vue 3 / React 工程复用本地虚拟 Vite 沙箱，推断组件 Props、配合场景 Mock 和截图缓存，让真实组件脱离完整页面也能预览。
2. [在画面上圈出来，Agent 怎样知道改哪里](codial-ui-annotation-snapshot.md)——Codial 在原生 WebView 中预览真实组件，用右键拾取、批注和文案修改生成修改快照，再通过 /ui-design 把元素、源码位置和截图一起交给 Agent。
3. [原型设计稿和真实组件修改是两条链路](codial-ui-prototype-revisions.md)——Codial 把 Page / Component 原型设计稿、外部链接和设计图独立管理，用 revisions 与 pins 保存版本和批注，不把设计保存误认为业务源码已经实现。
