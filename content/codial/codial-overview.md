---
title: Codial 实现了什么：看清多工程代码，再把改动做成可验收任务
description: Codial 在本机登记多个工程，用静态分析生成可核查的代码地图，通过 ACP 接入现成 Agent，再用 Spec 把一次变更落到真实节点、任务和测试上。
date: 2026-12-30 15:30:00
aliases:
  - codial/codial-why-static-first
  - codial/codial-acp-managed-agents
  - codial/codial-agent-session-restore
  - codial/codial-workspace-data-backup
  - codial/codial-desktop-acceptance
  - codial/codial-ui-component-preview
  - codial/agent/index
  - codial/agent/codial-acp-managed-agents
  - codial/agent/codial-agent-mcp-skill-tools
  - codial/agent/codial-agent-model-config
  - codial/agent/codial-agent-permission-modes
  - codial/agent/codial-agent-refactor-regression
  - codial/agent/codial-agent-session-restore
  - codial/agent/codial-agent-slash-actions
  - codial/agent/codial-agent-turn-receipts
  - codial/found/index
  - codial/found/codial-found-project-registration
  - codial/found/codial-workspace-data-backup
  - codial/desktop/index
  - codial/desktop/codial-desktop-acceptance
  - codial/desktop/codial-desktop-canvas-interaction
  - codial/desktop/codial-desktop-layout-code-view
  - codial/desktop/codial-desktop-sidecar
  - codial/desktop/codial-desktop-theme-i18n
  - codial/ui-design/index
  - codial/ui-design/codial-ui-annotation-snapshot
  - codial/ui-design/codial-ui-component-preview
  - codial/ui-design/codial-ui-prototype-revisions
tags:
  - Codial
  - Rust
  - 静态分析
  - Agent
  - 开发工具
---

# Codial 实现了什么：看清多工程代码，再把改动做成可验收任务

这段时间我一直在做一个叫 Codial 的工具。之前我按 Agent、Classifier、Spec、Found、Desktop、UI Design 六个内部模块写了二十多篇笔记，拆得越细，越像一份只有我自己看得懂的开发索引。重新整理后，我只保留三篇核心文章。这一篇先回答最基本的问题：**Codial 到底实现了什么？**

一句话说，Codial 是一个本机多工程代码理解与变更工作台。它先用静态分析把多个工程看懂，再让现成的大厂 Agent 在看懂的基础上工作，最后用 Spec 记录一次变更改了哪里、怎样验证。

我做它不是因为缺一个聊天框。现在用 Agent 改代码已经很方便，真正麻烦的是改之前：一个功能从页面点下去，经过哪个接口、落到哪个服务、最后访问了什么资源，靠目录树和全局搜索拼凑，既慢又容易漏。Agent 也能读代码，但如果它和我都只在对话上下文里猜结构，结论很难复核，换一个 Agent 又要重新解释。

所以 Codial 的顺序一直没变：**静态分析先行，Agent 后置，变更留痕。**

## 一个工作区，装下多个工程

Codial 的一个工作区绑定一个根目录和一个项目工作台。前端、后端、计算服务、脚本或数据服务可以分别登记进来，不需要先合并代码库，工程也可以位于工作区目录之外。

这样分开有两个好处。单个工程仍然保持自己的仓库、依赖和构建方式；到了工作台这一层，又能把它们放在一起看跨工程协作。不同项目群则用不同工作区隔离扫描缓存、Spec、设计稿和状态文档，不会互相污染。

新工程还没有代码时，也可以先把 Spec 和常驻文档挂在工作台下。Codial 不要求先有一堆源码，才允许规划需求和架构。

静态扫描、画布浏览、源码阅读和 Spec 管理都可以在本机离线运行。第一次打开 Codial，不需要先登录 Agent，也不需要把代码上传到某个云端服务。

## 看清：从源码事实到跨工程工作台

登记工程后，Classifier 会扫描源码，提取声明、方法、调用、路由、依赖注入、组件关系和资源出口，再判断每个单元主要承担什么职责。目前主要覆盖 Java 与 Spring/MyBatis、Python 与 FastAPI/SQLAlchemy、TypeScript/JavaScript 与 Vue 3/React。

横向职责只有五类加一个兜底：

- **入口**接收请求、事件、定时任务或页面操作；
- **核心**承载业务编排和领域逻辑；
- **出口**访问数据库、缓存、HTTP 服务等外部资源；
- **支撑**提供配置、过滤器、工具和通用基础设施；
- **数据体**承载实体、DTO、模型和类型契约；
- **未分类**表示静态证据不足，不强行猜一个答案。

纵向再把方法、单元、功能链路、业务模块、工程、跨工程契约和业务域组织起来。单工程画布默认突出入口、核心、出口这条主链，数据体和支撑层按需显示；选中类或方法时，原位高亮相关节点和调用路径。项目工作台则按工程展示模块和业务域，只绘制有 HTTP 方法、路径等契约证据支持的跨工程连线。

这里我刻意不让图“看起来完整”压过证据。名字相似、目录相似、业务上觉得应该调用，都不能生成一条跨工程连线。没有证据时宁可没有线，再逐层检查出口、入口、契约匹配、功能归属和业务域过滤。

画布也不是源码的替代品。左侧工程树可以在结构视图和真实文件目录之间切换，点击源码文件会在中间打开只读标签页；工作台和工程画布固定在第一位，不会因为看文件把画布误关。我的使用方式很简单：在画布上定位关系，再跳回源码核对声明和调用。

Classifier 的完整实现单独写在[《Codial Classifier 如何分类》](https://dustporridge.github.io/blog/codial/codial-classifier)。

## 改动：不自研 Agent，而是把现成 Agent 嵌进来

Codial 没有再做一个自己的大模型 Agent。我的判断是，模型、工具调用和编码能力已经由 Codex、Claude Code、Gemini CLI、Antigravity 等产品持续迭代，Codial 更应该提供它们缺少的工程结构和变更载体。

接入方式是 ACP。Codial 作为宿主启动本机 Agent，管理安装、登录状态、会话、模型与权限模式，并把流式输出、工具调用和审批放回同一个桌面工作台。Agent 使用用户自己的账号和订阅，Codial 不把订阅包装成自己的模型服务。

反过来，Codial 通过本机 MCP 把工程事实提供给 Agent：查询工程和节点、读取分类待办、提交分类复核、规划模块与业务域、管理 Spec、读取 UI 设计稿和修改快照。Agent 不必每次从零搜索整个仓库，也不能只凭一段自然语言总结就改写分类；复核提案要带理由、证据和当前结构指纹。

会话也不是简单把聊天记录塞给下一个 Agent。Codial 保存主会话历史，每个 Agent 保留自己的原生子会话、同步游标和共享记忆。切换 Agent 时只补它还没看过的范围，并明确区分哪些是原始对话、哪些是摘要。摘要能帮助接续，但我不会假装它等同于完整上下文。

权限同样需要边界。只读、自动执行和更激进的模式解决的是操作摩擦，不等于操作系统级沙箱。Agent 能调用什么工具、哪些动作需要确认、一次请求到底有没有真正发出，都应该在界面上看得见。尤其是已经正式派发的任务，不能因为界面没收到结果就自动重发一遍。

## 验收：Spec 把一次变更钉在真实节点上

看懂工程之后，还需要一个地方记录“这次到底要改什么”。Codial 用 Spec 承载一次功能变更：一份 Spec 可以关联多个工程、模块或业务域节点，并区分核心节点、协作节点和只作参考的节点。

每份 Spec 至少有需求和开发两份文档。需求侧用 FR 写功能需求、AC 写验收标准；开发侧用 T 写任务、V 写测试，并通过编号互相引用。系统会检查重复编号、无效引用和覆盖缺口，例如某条验收标准没有任务负责，或者任务引用了不存在的节点。

Agent 可以通过 `/spec-create` 结合真实节点起草，`/spec-update` 修订，`/spec-run` 按任务实施，`/spec-check` 只读核对需求、代码和测试证据。创建草稿不会自动执行代码，规划和实施仍然是两个动作。

Spec 的状态现在收口为 Draft、Running、Done、Archived 四阶段。任务和测试全部完成并通过后可以自动进入 Done，也可以人工标记完成；完成后还能 reopen。长期知识则沉淀到工作区、工程、业务域、模块四层常驻状态文档，Agent 只能提出更新提案，由人看过差异后采纳或拒绝。

这部分单独写在[《Codial Spec 如何落地》](https://dustporridge.github.io/blog/codial/codial-spec)。

## UI 设计模式：直接改真实组件

除了代码结构和 Spec，Codial 还有一个 UI 设计模式。它面向 Vite 加 Vue 3 或 React 工程，在本地沙箱里复用工程自己的依赖、别名和 Vite 配置，隔离预览真实业务组件，不需要为了看一个组件先启动完整应用、登录再点到对应页面。

在真实渲染结果上右键元素，可以拾取源码位置、打批注、直接试改文案；按住 Alt 查看尺寸和间距。Props 可以从组件定义推断，也可以覆盖成空态、长文本、极端数据等场景，并保存场景预设和项目级 Mock。

批注、文案修改、源码定位和截图会组成结构化修改快照。勾选需要提交的条目后，可以一键发给右侧 Agent，也可以通过 `/ui-design` 引用。它解决的不是生成一张好看的效果图，而是把“我指着页面说这里要改”变成 Agent 能定位、能执行的输入。

原型设计稿是另一条线：Agent 可以生成可交互 HTML/CSS 原型，Codial 管理多版本修订和批注。保存设计稿不等于修改业务源码，这条边界必须分清。

## 本机形态：Rust 服务端加 GPUI 桌面端

Codial 当前主客户端是纯 Rust、GPU 加速的 GPUI 桌面端，后面连接一个本地 Rust 服务端。服务端按 found、classifier、agent、spec、ui 五个业务模块组织，加上 app 和 shared，一共七个 crate，最终生成一个 `codial` 程序。Web 客户端与桌面端共用服务端，但桌面端是当前主线。

便携版里，桌面端通过 Sidecar 自动拉起内置服务端，退出时清理自己启动的进程。开发时也可以分别运行服务端和桌面端。界面支持日间、夜间主题，以及简体中文、英文和跟随系统；服务端保存语言无关的语义标识，切换语言不需要重新扫描。

数据留在本机，但不等于随便堆在一个目录里。用户级索引、工作区状态数据库、生成的文档和 Skill 分开存放。重扫可以重建静态事实，却重建不了人工裁决、模块确认和验收证据，所以备份时要完整复制工作区状态与工程资料。

## 现在的边界

Codial 已经能跑通多工程扫描、画布、Agent、Spec 和 UI 预览这条主线，但我不想把“功能写了”说成“产品已经成熟”。

- 静态分析优先保证声明、签名、引用和调用可追溯；动态反射、运行时注册和纯业务语义仍然需要 Agent 或人工复核。
- 分类允许未分类和低置信度，宁可暴露未知，也不为了图好看硬凑结论。
- 跨工程连线依赖契约证据，缺边时需要逐层排查，不能靠手工补线掩盖。
- 桌面端自动化测试和 Windows 便携包验证已经做过，但窗口实操、真实第三方账号登录、长时间运行和正式发布签收还不能混为一谈。
- Web 与 SDK 仍在同步接口，macOS 真机验证和正式分发也需要继续收尾。

这些边界不是免责声明，而是 Codial 的设计前提：能由源码证明的，就回到源码；需要判断的，就把判断过程留下来；还没验收的，就不要写成已经完成。

## 总结

Codial 现在实现的是三件事：

> 用静态分析把多工程代码变成可核查的地图；用 ACP 和 MCP 让现成 Agent 在地图上工作；用 Spec 把一次变更落到真实节点、任务和测试上。

Agent 会越来越强，但工程结构不该只存在于某次对话的上下文里。Codial 想留下的，正是这层可以被人和不同 Agent 共同复用的事实与状态。
