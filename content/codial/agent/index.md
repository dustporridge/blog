---
title: Codial Agent
description: ACP 接入、模型配置、跨 Agent 会话、消息执行、指令、工具与权限的开发记录。
date: 2026-12-27 21:20:00
tags:
  - Codial
---

# Codial Agent

ACP 接入、模型配置、跨 Agent 会话、消息执行、指令、工具与权限的开发记录。

## 阅读顺序

1. [把大厂 Agent 嵌进来：ACP 接入、托管安装与卸载清理](codial-acp-managed-agents.md)——Codial 不自研 Agent，而是通过 ACP 启动本机 Agent；发现、安装、登录、连接和卸载是五件不同的事，必须分别判断。
2. [模型切换后，推理档位为什么不能直接沿用](codial-agent-model-config.md)——Agent、模型、推理强度和速度看似在同一个选择器里，实际来自能力缓存、桌面偏好、会话覆盖和当前 ACP 会话四层数据。
3. [一条主会话，多个 Agent 子会话](codial-agent-session-restore.md)——Codial 用一条主会话保存完整历史，每个 Agent 保留自己的原生子会话、同步游标和共享记忆，切换时只补缺失范围。
4. [消息发出去以后，怎样避免重复执行](codial-agent-turn-receipts.md)——Codial 用请求 ID、阶段回执和主会话互斥区分未执行、已完成与结果未知，断流时宁可停下来核对，也不自动重发。
5. [斜杠指令不是一段提示词](codial-agent-slash-actions.md)——Codial 把斜杠指令拆成展示文本、实际正文、业务动作和目标 ID，平台指令、Spec 入口、UI 快照与 Agent 原生命令走不同路径。
6. [MCP 工具看得见，不等于能调用](codial-agent-mcp-skill-tools.md)——Codial 让工具列表与实际调用共用同一允许集合，并区分内置 MCP、外部 MCP、共享 Skill、工作区 Skill 与 Agent 原生工具。
7. [Review、Auto、Turbo 到底允许什么](codial-agent-permission-modes.md)——Codial 的权限模式只决定收到 ACP 权限请求后是否自动选择允许项；Profile、只读状态、专用路径和适配器报告类型都会改变结果。
8. [Agent 模块重构复盘：235 项测试和四轮真实交接](codial-agent-refactor-regression.md)——Codial Agent 重构保留 ACP、MCP 与 HTTP/SSE，把接入、模型、会话、执行、指令、工具和权限拆清，并用自动化与真实 Agent 交接验收。
