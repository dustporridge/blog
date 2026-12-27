---
title: Codial Desktop
description: GPUI 桌面端布局、画布交互、主题与国际化、Sidecar 运行与验收的开发记录。
date: 2026-12-27 21:20:00
tags:
  - Codial
---

# Codial Desktop

GPUI 桌面端布局、画布交互、主题与国际化、Sidecar 运行与验收的开发记录。

## 阅读顺序

1. [三栏桌面端怎样不打断画布看源码](codial-desktop-layout-code-view.md)——Codial 桌面端把工程树、画布和 Agent 分成三栏，画布固定首标签，Code View 就地切换源码目录，让看结构和查源码互不打断。
2. [画布连线为什么不能靠名字猜](codial-desktop-canvas-interaction.md)——Codial 画布用原位高亮、三档完整度和显隐开关控制信息密度；跨工程连线必须有契约证据，缺线时按服务端契约、功能归属和业务域筛选排查。
3. [主题和语言切换，为什么只改界面不改内容](codial-desktop-theme-i18n.md)——Codial 桌面端用 L0-L3 明度层级组织日夜主题，用 Fluent 管理中英文界面文案；源码、Spec、状态文档和历史对话保持原始语言。
4. [双击桌面端时，服务端是谁启动的](codial-desktop-sidecar.md)——Codial 桌面端启动时先探测本机已有服务，没有可用服务才拉起内置 Sidecar；退出时只回收自己拉起的进程，不误杀外部手动启动的服务。
5. [测试通过了，窗口还没验收：Codial 桌面端复盘](codial-desktop-acceptance.md)——自动化与打包已有证据，窗口交互、真实登录和长时间运行仍待验收。
