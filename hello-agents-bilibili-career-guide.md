# 3 年 Java 后端转型 AI Agent 研发指南：从《Hello-Agents》到 B 站工业级岗位

> **适用画像**：**3 年 Java 后端开发经验**（熟练掌握 Spring Boot、关系型数据库、Redis 缓存与常规业务 CRUD），计划以 **Datawhale《Hello-Agents》** 为切入点系统转型，目标精准冲刺 **Bilibili（哔哩哔哩）「AI agent研发工程师」（职位编号 30257）**。
>
> 本文档基于 **B 站 30257 岗位最新 JD 逐条拆解** 与 **《Hello-Agents》完整 16 章 + 社区精选目录**，完成能力迁移映射、差距诊断、分阶段学习路线、工业级实战项目改造方案、简历重构与面试高频题预演。
>
> 🔗 **配套前置手册**：由于目标岗位明确要求熟练掌握 `Python / Go / TypeScript` 至少一门（未将 Java 列为主栈），建议先花 3~4 天配合阅读 [python-agent-crash-course-for-java-devs.md](./python-agent-crash-course-for-java-devs.md) 完成语言与异步运行时切换。

---

## 目录

- [一、 目标岗位画像：Bilibili「AI agent研发工程师（30257）」完整拆解](#一-目标岗位画像bilibiliai-agent研发工程师30257完整拆解)
- [二、 教程解析：Datawhale《Hello-Agents》16 章与社区精选](#二-教程解析datawhalehello-agents16-章与社区精选)
- [三、 3 年 Java 后端转型定位：你的隐藏优势与核心短板](#三-3-年-java-后端转型定位你的隐藏优势与核心短板)
- [四、 课程覆盖度诊断与精准补盲策略（《Hello-Agents》+ 微软选修）](#四-课程覆盖度诊断与精准补盲策略hello-agents-微软选修)
- [五、 3 年 Java 后端 6 周转型冲刺路线图](#五-3-年-java-后端-6-周转型冲刺路线图)
- [六、 工业级项目落地指南：用你的 DB + Redis + 工程强项降维打击](#六-工业级项目落地指南用你的-db--redis--工程强项降维打击)
- [七、 简历重构策略与面试高频系统设计题预演](#七-简历重构策略与面试高频系统设计题预演)

---

## 一、 目标岗位画像：Bilibili「AI agent研发工程师（30257）」完整拆解

* **岗位链接**：[哔哩哔哩招聘 - 职位 30257](https://jobs.bilibili.com/social/positions/30257)
* **基础信息**：`上海 · 全职 · AI类 · 2026-08-31 发布`
* **业务方向**：B 站创作中心 / 创作 Agent 运行时与执行底座（让 Agent 不只是对话问答，而是直接在创作中心帮 UP 主把事情做完）
* **经验要求**：**1～3 年研发经验**（优秀者不受此限制）—— **3 年 Java 后端经验正好踩在最佳年限窗口内**。

### 1. 七大核心工作职责逐条拆解

| 职责模块 | JD 原文核心诉求 | 技术关键词 |
| :--- | :--- | :--- |
| **1. Agent 运行时建设** | 参与创作 Agent 运行时设计与研发，保障长任务在弱网、多端、跨会话场景下稳定运行 | 会话管理、沙盒生命周期、进程隔离与权限收敛、**分层状态模型**（进程内 / 会话级 / 持久化事件日志）、**基于事件日志与游标（Cursor）的断线重连与回放** |
| **2. Harness 与工具体系** | 建设可配置的 Agent 执行框架，支持角色与工具集的低成本热切换，并沉淀可复用资产 | Prompt / **Skill** / **MCP** / 工具集 / 子 Agent 编排、**前置/后置 Hook 责任链**、热切换、Skill 资产沉淀 |
| **3. 端上协作能力** | 建设 Agent 与前端页面的协作通道，让 Agent 在创作中心里直接执行任务 | 页面能力白名单 SDK、双向事件通道、**人在回路（Human-in-the-loop）确认与接管** |
| **4. 记忆与知识** | 解决「越用越懂你」的问题 | 用户级长期记忆存储、创作领域知识库、**RAG 检索与重排（Rerank）**、上下文构建 |
| **5. Agent 互联** | 制定并落地站内 Agent 接入标准，统一翻译不同业务方 Agent 输出 | 统一接入协议、可感知进度与动作的**标准化事件流** |
| **6. 评测与数据闭环** | 把线上真实交互变成可持续迭代的燃料 | 执行轨迹（Trajectory）采集、评估函数（Eval）、离线经验蒸馏与能力回流 |
| **7. 性能与成本** | 在效果、体验与成本之间做出可解释的取舍 | **首响延迟（TTFT）**、冷启动优化、上下文长度裁剪、推理成本控制 |

### 2. 六项任职硬要求与三项核心加分项

* **硬要求（必须逐项对标）**：
  1. **学历与基础**：计算机/数学或相关理工科本科及以上，1~3 年研发经验，**数据结构、算法、操作系统、网络、数据库**基础扎实。
  2. **编程语言（关键卡点）**：熟练掌握 **Python / Go / TypeScript** 中至少一门，具备良好工程习惯与系统调试能力，能独立完成从方案设计到上线交付的全过程。
  3. **Agent 技术体系**：熟悉 **Agent Loop、Tool Use / Function Calling、MCP、Skill、Planning、Reflection、Memory、Multi-Agent、Human-in-the-loop**；理解上下文与状态管理、工具路由、结果校验、异常恢复、长任务执行。
  4. **生产化工程认知**：清楚 **Demo 到线上可用产品之间隔着什么**，能主动为稳定性、可观测性、延迟与成本负责。
  5. **AI 实践与提效工具**：对 AI 有超出工作范畴的热情与动手作品；**熟练使用 AI 编程工具（Claude Code / Cursor 等）**提升研发效率。
  6. **自驱与破局能力**：能快速进入陌生领域，在没有现成答案的问题上独立推理出方案并落地结果。
* **核心加分项（决定能否拿到高定级 / 脱颖而出）**：
  1. 有 **Agent 框架 / Harness 二次开发或自研经验**，或对主流框架（**Claude Agent SDK、LangGraph、OpenAI Agents SDK、AutoGen**）的设计取舍有清晰判断。
  2. 有**沙盒运行时、会话服务、Serverless / 容器化、事件驱动架构、长连接（SSE / WebSocket）**经验。
  3. 有 **RAG、记忆系统、向量检索、知识库建设**经验，了解嵌入模型与推理服务工程部署。

> **核心洞察**：仔细看 JD 可以发现，这不是一个“调参/训模型”的算法岗，而是一个**极其偏重后端架构与系统工程的 Agent Runtime / Harness 研发岗**。它本质上是在找“懂高可用分布式后端工程、又深刻理解 Agent 执行范式”的复合型工程师——这正是 3 年 Java 后端工程师最容易发力弯道超车的方向！

---

## 二、 教程解析：Datawhale《Hello-Agents》16 章与社区精选

* **项目地址**：[github.com/datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents)
* **在线文档**：[datawhalechina.github.io/hello-agents](https://datawhalechina.github.io/hello-agents/#/)
* **核心定位**：明确区分了「软件工程/工作流类 Agent（Dify/Coze/n8n）」与「AI 原生（AI Native）Agent」。教程主打**第一性原理与白盒手写**，基于 OpenAI 原生 API 从零搭建自研框架 `HelloAgents`，避免停留在黑盒调包层面。

### 1. 正文 16 章全景与 B 站岗位优先级标注

| 模块 | 章节 | 核心内容与技术栈 | 针对 B 站 30257 岗位学习优先级 |
| :--- | :--- | :--- | :--- |
| **第一部分：基础篇** | 第 1～3 章 | 初识智能体、发展史、LLM 基础（Transformer/Prompt/API 局限） | ⭐⭐⭐ **快速通读（1~2 天）**，建立统一术语体系 |
| **第二部分：单体与框架** | **第 4 章** | **经典范式手写**：ReAct、Plan-and-Solve、Reflection | ⭐⭐⭐⭐⭐ **精读手写**，直击要求 3 核心范式 |
| | 第 5 章 | 低代码平台：Coze、Dify、n8n | ⭐⭐ **浏览了解**，知道工作流编排与 AI Native 边界即可 |
| | **第 6 章** | **主流框架实战**：**AutoGen、AgentScope、LangGraph** | ⭐⭐⭐⭐⭐ **精读并对比架构**，直击加分项 1（框架取舍判断） |
| | **第 7 章** | **从零手写 Agent 框架（HelloAgents）**：Message/Config/Agent/Tool 抽象与 Loop 调度 | ⭐⭐⭐⭐⭐ **核心中的核心**，直击职责 2 与加分项 1（自研 Harness） |
| **第三部分：高级扩展** | **第 8 章** | **记忆与检索**：四层记忆架构、RAG、存储与检索 | ⭐⭐⭐⭐⭐ **精读实操**，直击职责 4 与加分项 3 |
| | **第 9 章** | **上下文工程**：持续交互的情境理解、动态窗口与 Prompt 压缩 | ⭐⭐⭐⭐⭐ **精读实操**，直击职责 4、7 与要求 3 |
| | **第 10 章** | **通信协议**：**MCP、A2A、ANP** 协议原理与工具集成 | ⭐⭐⭐⭐⭐ **精读实操**，直击职责 2、5 与要求 3 |
| | 第 11 章 | **Agentic-RL**：从 SFT 到 GRPO 的模型训练实战 | ⭐⭐ **战略略读（懂概念即可）**，B 站此岗偏工程 Runtime，无需死磕 GPU 炼丹 |
| | **第 12 章** | **智能体性能评估**：核心指标、基准测试与评估框架 | ⭐⭐⭐⭐ **重点掌握**，直击职责 6（评测与轨迹数据闭环） |
| **第四部分：综合实战** | 第 13 章 | 智能旅行助手（MCP + 多智能体协作） | ⭐⭐⭐⭐ **参考实践**，学习多工具协同 |
| | **第 14 章** | **自动化深度研究智能体（DeepResearch）**：长任务、多角色协作、多轮检索研报 | ⭐⭐⭐⭐⭐ **强烈推荐作为简历主项目原型**，高度贴合 B 站长任务场景 |
| | 第 15 章 | 构建赛博小镇（Agent + 游戏社交沙盒模拟） | ⭐⭐⭐ **选读**，理解多 Agent 状态演进 |
| **第五部分：展望篇** | 第 16 章 | 毕业设计：构建完整多智能体应用 | ⭐⭐⭐⭐ 用作最终项目整合检验 |

### 2. 不可忽视的宝藏：《Hello-Agents》社区贡献精选（直击 JD 隐形考点）

很多人只看正文 16 章，却漏掉了官网首页的**社区贡献精选**——其中好几篇恰好精准补齐了 B 站 JD 中的高频关键词：

| 社区文章编号与主题 | 对应 B 站 30257 岗位精准命中点 |
| :--- | :--- |
| **`05-Agent Skills与MCP对比解读` & `08-如何写出好的Skill`** | 直击职责 2（Harness 编排 Skill 与 MCP、沉淀可复用 Skill 资产）与要求 3（Skill） |
| **`06-GUI Agent科普与实战` & `11-WebAgent科普与实战`** | 呼应职责 3（端上协作能力：理解 Agent 如何感知与操作网页/前端页面） |
| **`09-Agent应用开发实践踩坑与经验分享`** | 呼应要求 4（理解 Demo 到线上的真实坑点）与要求 5（Code Agent 实战认知） |
| **`02-上下文工程内容补充`** | 强化职责 4 & 7（长对话上下文裁剪与成本优化） |
| **`01-Agent面试题总结` & `01-Agent面试题答案`** | 面试前系统查漏补缺 |

---

## 三、 3 年 Java 后端转型定位：你的隐藏优势与核心短板

不要因为自己过去 3 年主要做 Spring Boot + DB + Redis + CRUD 而产生“跨行焦虑”。在面试 B 站这类**工程型 Agent Runtime 岗位**时，你的 3 年后端功底其实是极强的差异化壁垒，关键在于完成**“能力翻译”**并补齐**“5 块关键拼图”**。

### 1. 你的隐藏优势（Java 后端技能 → Agent Runtime 架构直接迁移）

| 你已经熟练掌握的 Java 后端能力 | 在 B 站 Agent 岗位中的直接映射 | 面试加分价值 |
| :--- | :--- | :--- |
| **Spring Boot 分层架构、Filter / Interceptor / AOP 责任链** | **Agent Harness 前置/后置 Hook 责任链**（职责 2） | 你天生理解如何在不侵入核心 Loop 的前提下做输入校验、鉴权、日志、格式纠偏、热插拔 |
| **MySQL / PostgreSQL 表结构设计与状态机流转** | **分层状态模型与持久化事件日志（Event Log + Cursor）**（职责 1） | 你能立刻设计出清晰的 `sessions`、`runs`、`run_events(run_id, cursor_id, ...)` 索引与幂等防重方案 |
| **Redis 缓存、过期策略、分布式锁、Streams / PubSub** | **会话热状态缓存、SSE 多端断线重连事件缓冲、用户长期记忆热层**（职责 1、4） | 比纯 Python 脚本开发者更懂如何支撑多端弱网重连、并发写冲突与高可用 |
| **CRUD 之外的生产稳定性意识（超时、重试、熔断、幂等、TraceId）** | **工具调用异常恢复、LLM 限流降级、全链路可观测性**（要求 4） | 精准回应 JD “清楚 Demo 到线上之间隔着什么，能主动为稳定性负责” |
| **3 年完整业务交付经历** | **1~3 年研发经验，独立从方案设计到上线交付**（要求 1、2） | 具备工程规范、调试排障和跨端联调能力，远胜纯学术背景候选人 |

### 2. 必须正视并集中突破的 5 大核心短板

1. **短板 1：主编程语言切换（最硬性门槛）**
   * JD 要求熟练掌握 `Python / Go / TypeScript` 中至少一门。你在面试手撕代码或聊 Agent 生态时，**必须以 Python 为第一主力语言**（FastAPI + `asyncio` + Pydantic v2 + `uv`），不要停留在只用 Spring AI 套壳。
   * **解法**：立即按 [python-agent-crash-course-for-java-devs.md](./python-agent-crash-course-for-java-devs.md) 完成 3~4 天语言与异步运行时突击。
2. **短板 2：思维范式切换（从确定性 CRUD → 概率性 Agent Loop）**
   * CRUD 的执行路径是写死的 `Controller -> Service -> DAO`；而 Agent 是 `LLM 自主推理 -> 工具路由 -> 结构化校验 -> 观察反思 -> 异常自愈` 的动态循环。
   * **解法**：亲手用原生 API 写通《Hello-Agents》第 4 章（ReAct/Plan-and-Solve/Reflection）和第 7 章（自研框架）。
3. **短板 3：Agent 专属协议与框架生态（MCP / Skill / 主流 SDK 取舍）**
   * 需要真正写过 MCP Server/Client、设计过可热切换的 Skill 规范，并对 **Claude Agent SDK、LangGraph、OpenAI Agents SDK、AutoGen** 的设计哲学有自己的工程判断。
   * **解法**：《Hello-Agents》第 6、10 章 + 社区篇 05/08 + 快速通读 Claude Agent SDK / OpenAI Agents SDK 官方文档设计理念。
4. **短板 4：异步流式架构与端上双向协作（SSE / WebSocket / HITL）**
   * 传统 Spring MVC 以同步 Request-Response 为主；Agent 运行时长任务需依赖 **SSE / WebSocket + Event Sourcing + Cursor 回放 + 人在回路（HITL）暂停与恢复**。
   * **解法**：在实战项目中用 FastAPI + Redis Streams + SSE 完整落地。
5. **短板 5：AI 基础设施与工程实战素养（RAG / 沙盒 / 观测 / AI 编程工具）**
   * 包含向量检索与重排（Rerank）、Docker/容器轻量沙盒隔离、Langfuse/OTel 追踪、TTFT 与 Token 成本优化，以及日常深度使用 **Cursor / Claude Code** 提效（JD 要求 5 明确点名）。

---

## 四、 课程覆盖度诊断与精准补盲策略（《Hello-Agents》+ 微软选修）

### 1. 学完《Hello-Agents》能去应聘吗？

**结论：完全具备核心理论与骨架竞争力（覆盖度约 75%~80%），但“只照抄教程脚本”不足以稳拿 Offer。**

* **教程强项（直接覆盖）**：底层 Agent Loop、经典范式、手写框架、AutoGen/LangGraph 对比、Memory & RAG、上下文工程、MCP/A2A 协议、性能评估、Skill 概念、DeepResearch 长任务案例。
* **必须补齐的“工程鸿沟”（教程偏单机脚本，B 站要分布式后端服务）**：
  1. **长任务弱网重连**：事件溯源 + 游标（Cursor）持久化回放；
  2. **生产级可配置 Harness**：前置/后置 Hook 责任链 + Skill/MCP 热切换；
  3. **端上协作与 HITL**：前端白名单能力调用协议 + 敏感操作人工确认/接管断点；
  4. **安全与沙盒隔离**：Prompt 注入防护 + Docker/gVisor/E2B 沙盒进程隔离与权限收敛；
  5. **线上性能与观测**：TTFT 首响优化、上下文裁剪、Langfuse / OpenTelemetry Tracing、Token 成本治理。

### 2. 微软《AI Agents for Beginners》精准选修补盲清单

无需从头刷完微软 18 课（与《Hello-Agents》重叠约 50%~60%），**仅精准选修以下 4 课**即可补齐企业级安全、端上自动化与生产部署盲区（仓库：[microsoft/ai-agents-for-beginners](https://github.com/microsoft/ai-agents-for-beginners)）：

| 微软课程编号 | 对应主题 | 针对 B 站 30257 岗位的精准补盲点 |
| :--- | :--- | :--- |
| **Lesson 06** | **构建可信赖的人工智能代理** | **人在回路（HITL）**、安全护栏（Guardrails）、敏感写操作人工授权确认 |
| **Lesson 10** | **生产环境中的 AI 代理** | 线上延迟优化（TTFT）、**Tracing 链路追踪**、故障自动恢复与重试策略 |
| **Lesson 15** | **构建计算机使用代理（CUA）** | 网页/端上能力控制、Playwright 自动化、理解 Agent 与页面交互机制 |
| **Lesson 18** | **保障 AI 代理安全** | Prompt 注入攻击防御、**代码执行沙盒隔离**、最小权限原则 |

### 3. 主流框架设计取舍速查（应对加分项 1 面试追问）

除了《Hello-Agents》第 6 章的 AutoGen / AgentScope / LangGraph，建议花半天调研并内化以下 **JD 点名的 4 大框架对比**：

| 框架 / SDK | 核心抽象与设计哲学 | 优势 | 生产落地局限（自研 Harness 的理由） |
| :--- | :--- | :--- | :--- |
| **LangGraph** | 有向有环状态图（StateGraph + Checkpointer） | 状态持久化、分支/循环控制与 HITL `interrupt()` 支持成熟 | 图 DSL 较重，动态热切换工具/Skill 和细粒度自定义流式事件协议略显繁琐 |
| **OpenAI Agents SDK** | 极简轻量原语（Agent + Tool + Handoff + Guardrail） | 抽象干净、学习成本低、内置 Tracing 与 Guardrails 护栏 | 偏 OpenAI 生态范式，复杂业务层的分布式会话/游标回放/沙盒仍需自建运行时 |
| **Claude Agent SDK** | 面向长任务与工具/文件/Bash 环境的 Agentic Harness | 强调 Skill、MCP、Subagent、Hook 生命周期与上下文压缩，**与 B 站 JD 职责 2 理念最接近** | 强绑定特定模型生态，站内多模型路由与创作中心定制协议需自研适配 |
| **AutoGen** | 多智能体异步消息对话与事件驱动架构 | 多 Agent 协作编排灵活、支持代码执行容器隔离 | 对话式协商在确定性业务流程中易发散、Token 成本与延迟较难收敛 |

---

## 五、 3 年 Java 后端 6 周转型冲刺路线图

假设利用下班 + 周末（或脱产可压缩至 3~4 周），按“**先过语言关 → 再啃核心范式与底座 → 补齐工程鸿沟 → 打造工业级代表作 → 简历面试闭环**”推进：

| 阶段 | 时间 | 核心输入（学什么） | 里程碑产出（交付什么） |
| :--- | :--- | :--- | :--- |
| **Phase 1：语言与异步运行时切换** | **第 1 周前半**（3~4 天） | 通关 [python-agent-crash-course-for-java-devs.md](./python-agent-crash-course-for-java-devs.md)；日常全程启用 **Cursor / Claude Code** 辅助编码 | 用 `uv` + FastAPI + Pydantic v2 + `asyncio` 跑通一个带 `Last-Event-ID` 游标重连和 Hook 责任链的迷你异步 Agent 服务 |
| **Phase 2：范式与自研骨架** | **第 1 周后半 ~ 第 2 周** | 《Hello-Agents》第 1~4 章（手写 ReAct / Plan-and-Solve / Reflection）+ **第 6 章**（LangGraph / AutoGen 对比）+ **第 7 章**（自研 HelloAgents 框架）+ 社区篇 `05`、`08`（Skill vs MCP） | 在 GitHub 提交白盒手写的轻量 Agent Harness，支持 `@tool` 注册、前置/后置 Hook 责任链、Skill 配置热加载 |
| **Phase 3：记忆、协议、评估与安全** | **第 3 周** | 《Hello-Agents》**第 8 章**（记忆/RAG）、**第 9 章**（上下文工程）、**第 10 章**（MCP/A2A/ANP）、**第 12 章**（评估；第 11 章 RL 略读 2 小时懂概念即可）+ 微软选修 **Lesson 06/10/15/18** | 亲手实现 1 个标准 MCP Server、1 套混合检索 + Rerank Demo，并整理主流 4 大框架对比笔记 |
| **Phase 4：工业级实战项目改造** | **第 4 ~ 5 周** | 以《Hello-Agents》**第 14 章（DeepResearch）** + **第 7 章自研 Harness** 为基座，叠加你的 **DB + Redis + 工程能力**完成工业级改造（见第六章） | 交付可在线演示/本地一键 `docker compose up` 运行的 **企业级创作研究 Agent Runtime**（含 SSE 游标重连、HITL 确认、MCP/Skill 热插拔、Docker 沙盒、Langfuse 面板） |
| **Phase 5：简历重构与面试冲刺** | **第 6 周** | 重构简历（突出“3 年高可用后端工程 + 自研 Agent Runtime 实战”）；刷《Hello-Agents》社区 `01-面试题` + 本指南高频系统设计题 | 完成 2~3 轮模拟面试（含 Python/算法手撕、Agent 系统设计深挖、过往 Java 高并发/排障复盘） |

---

## 六、 工业级项目落地指南：用你的 DB + Redis + 工程强项降维打击

> **避坑铁律**：绝对不要拿着纯控制台打印的 `python main.py` 脚本去面试 B 站！要把《Hello-Agents》第 14 章（DeepResearch）+ 第 7 章（自研框架）升级为一个**贴合创作场景（如“UP 主选题研究与脚本创作 Agent 运行时”）的准生产级异步服务**，把你 3 年 Java 后端最擅长的 **数据库表设计、Redis 缓存/流、责任链、可观测性** 全部亮出来！

### 1. 架构设计图（精准对标 B 站 7 大职责）

```text
                    前端创作工作台 / Web 客户端
                   (支持双向事件 + 页面白名单动作 + HITL 确认弹窗)
                     │           ▲                    │
   1. 提交创作/研究任务 │           │ 2. SSE 实时事件流  │ 4. 人工确认/接管
   POST /api/runs    │           │    (递增 cursor_id)│    POST /api/runs/{id}/approve
                     │           │ 3. 断线重连携带     │
                     ▼           │    Last-Event-ID   ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                    FastAPI 异步 Agent 运行时 (Runtime)                  │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │        自研可配置 Harness 调度引擎 (基于 HelloAgents 改造)          │  │
│  │  • 前置/后置 Hook 责任链：鉴权/敏感词拦截/Token 预算/格式纠偏/审计  │  │
│  │  • 配置热切换：Prompt + Skill (Markdown/YAML) + MCP + SubAgent     │  │
│  │  • 异步状态机：PLAN → EXECUTE → WAITING_APPROVAL(HITL) → REFLECT   │  │
│  └───────────────┬───────────────────────────────────┬───────────────┘  │
│                  │                                   │                  │
│        分层状态与记忆存储                    工具、协议与安全执行层       │
│  ┌───────────────────────────────┐   ┌───────────────────────────────┐  │
│  │ 1. 进程内：asyncio Task/Event │   │ • MCP Client 统一接入：        │  │
│  │ 2. 热缓存/事件流：Redis       │   │   Search / WebReader / Notes  │  │
│  │    (Streams XADD/XREAD 补发)  │   │ • 轻量代码执行沙盒：           │  │
│  │ 3. 持久化：PostgreSQL/MySQL   │   │   Docker (限 CPU/内存/断网)    │  │
│  │    (sessions / runs / events) │   │ • 前端能力白名单 SDK 协议：    │  │
│  │ 4. 知识库：向量库 + Rerank    │   │   client_action 双向事件下发   │  │
│  └───────────────────────────────┘   └───────────────────────────────┘  │
└────────────────────────────────────┬────────────────────────────────────┘
                                     ▼
                可观测性与评测闭环 (Langfuse / OpenTelemetry + Offline Eval)
                • 全链路 Trace / 步骤瀑布图 / TTFT 首响延迟 / Token 成本监控
                • 采集成功与失败执行轨迹 (Trajectory)，跑 LLM-as-a-Judge 回归集
```

### 2. 五大核心工程改造（每一项都直击 JD 得分点）

#### 改造 1：分层状态模型 + 基于游标（Cursor）的断线无损重连（职责 1，发挥 DB + Redis 强项）
* **三层状态清晰解耦**：
  1. **进程内态**：当前运行中的 `asyncio.Task`、用于 HITL 阻塞等待的 `asyncio.Event`。
  2. **热层 / 实时总线（Redis）**：利用 **Redis Streams**（`XADD run:{run_id}:events * ...`）或递增序号缓存实时事件，多端同时订阅同一任务进度。
  3. **持久化层（MySQL / PostgreSQL）**：设计 `agent_sessions`、`agent_runs`、`agent_run_events(run_id, cursor_id, event_type, payload, created_at)`，建立 `(run_id, cursor_id)` 唯一索引，确保服务重启后仍可完整回放。
* **断线重连协议**：
  * 后端每产生一步事件（`thought` / `plan` / `tool_call` / `tool_result` / `approval_required` / `token_delta` / `final`），分配严格单调递增的 `cursor_id`。
  * 前端断网或刷新后重连 `GET /api/runs/{run_id}/events`，携带标准 SSE Header `Last-Event-ID: 102`（或 Query `?cursor=102`）。
  * 后端先查询 `cursor_id > 102` 的历史事件批量补发，再无缝切入实时订阅流，保证不丢、不重、有序。

#### 改造 2：可配置 Harness + Hook 责任链 + Skill/MCP 热切换（职责 2，发挥 Spring 拦截器思维）
* **Hook 责任链**：抽象 `AgentHook` 协议，提供 `before_llm`、`after_llm`、`before_tool`、`after_tool` 四个生命周期切点，按优先级串联执行（类似 Spring `HandlerInterceptor` / Servlet `FilterChain`）：
  * 前置 Hook：输入安全校验（防 Prompt 注入）、上下文超长自动压缩裁剪、Token 预算检查；
  * 后置 Hook：工具出参脱敏、JSON 格式异常自动触发重试纠偏、执行耗时与轨迹落库。
* **Skill + MCP 资产解耦**：
  * **MCP** 负责“标准化的外部工具连接”（如搜索、网页抓取、数据库只读查询）；
  * **Skill** 负责“领域 SOP 与行为封装”（如 `video_script_skill.yaml` 声明角色 Prompt、推荐工具子集、输出模板与校验规则），支持按需热加载切换角色而不重启服务。

#### 改造 3：人在回路（HITL）与端上白名单协作协议（职责 3）
* 当 Agent 规划完研究大纲，或准备触发敏感写操作（例如“覆盖当前草稿箱脚本”），状态机流转至 `WAITING_APPROVAL`，推送 `event: approval_required` 事件（附带 `action_id` 与待确认参数）并持久化检查点后挂起。
* 前端弹窗展示给用户点击“同意 / 修改参数 / 拒绝”，回调 `POST /api/runs/{run_id}/approve`，唤醒运行时继续流转或按用户修改后的指令接管。
* 在前后端事件协议中定义标准 `client_action` 类型（白名单校验，如 `insert_draft`、`highlight_paragraph`），演示 Agent 驱动前端页面的双向协作闭环。

#### 改造 4：RAG 长期记忆 + 轻量容器沙盒隔离（职责 1、4）
* **记忆与知识**：实现用户级偏好记忆（如 UP 主常用风格、禁用词）+ 创作知识库（向量检索 + BM25 混合检索 + Rerank 重排）。
* **安全沙盒**：若允许 Agent 运行 Python 数据分析/图表脚本，使用 Docker 容器运行（配置 `--network=none --memory=256m --cpus=0.5 --read-only` 与超时自动销毁），严格收敛权限。

#### 改造 5：可观测性、离线评测与性能成本优化（职责 6、7）
* **Langfuse Tracing**：记录每个 Run 的全链路 Span（Plan / Search / Rerank / Summarize）、每步耗时、TTFT 首响时间和 Token 费用。
* **可量化性能优化**（面试必问数字）：
  * 使用 `asyncio.gather` 将串行多源检索改为**并发检索**，端到端耗时降低 35%~50%；
  * 结合流式首字输出 + 骨架规划前置，显著降低用户感知的 **TTFT（首响延迟）**；
  * 实现滑动窗口 + 工具大文本摘要裁剪（Context Pruning），避免多轮循环 Token 爆炸；
* **评测闭环**：准备 20~30 条真实测试集，导出执行轨迹（Trajectory），用自动化断言 + LLM-as-a-Judge 评测工具调用准确率、最终答案忠实度与平均成本。

---

## 七、 简历重构策略与面试高频系统设计题预演

### 1. 3 年 Java 后端转型的简历包装黄金法则

很多转型者容易犯两个错误：① 把 3 年 Java 经历全删了显得像应届生；② 全篇只写“负责 XX 模块 CRUD 增删改查”。**正确姿势是“用 3 年工程底座背书稳定性，用深度 Agent 项目证明赛道切换力”**：

* **技术栈栏写法**：
  * **核心语言**：Python（熟练，FastAPI / asyncio / Pydantic）、Java（3 年生产经验，Spring Boot / JVM / 并发编程）
  * **Agent 与 AI 工程**：自研 Agent Harness（ReAct / Plan-and-Solve / Reflection）、MCP、Skill 体系、LangGraph / Claude Agent SDK 调研、RAG（向量检索 + 重排）、上下文工程、Langfuse 可观测性、AI 编程提效（Cursor / Claude Code）
  * **后端与基础设施**：MySQL / PostgreSQL、Redis（缓存 / Streams / 分布式锁）、SSE / WebSocket 长连接、Docker 容器化与沙盒隔离、消息队列
* **过往 Java 经历如何“去 CRUD 化”**（紧扣 B 站 JD 要求 1、2、4）：
  * 重点挑出你做过的：**高并发接口优化 / 慢 SQL 与缓存治理 / 异步解耦与幂等重试 / 复杂状态机流转 / 线上故障排障与监控告警体系**，证明你具备“从方案设计到上线交付”和“为线上稳定性负责”的能力。
* **核心 Agent 实战项目描述示范（置于项目经历第一条）**：

> **项目名称：创作研究智能体异步运行时与 Harness 平台（Creator-DeepResearch Runtime）**  
> **技术栈**：Python、FastAPI、asyncio、Pydantic v2、Redis Streams、PostgreSQL、MCP、Docker、Langfuse
> * **自研可配置 Harness 底座**：基于第一性原理自研轻量级 Agent 编排引擎，融合 Plan-and-Solve 与 ReAct/Reflection 范式；设计**前置/后置 Hook 责任链**（输入防注入校验、上下文自动裁剪、工具格式自愈与审计日志），支持 Prompt、**Skill** 与 **MCP** 工具集的配置化低成本热切换。
> * **生产级长任务运行时与断线恢复**：设计**进程内 / Redis 热流 / PostgreSQL 持久化**三层状态模型；基于 FastAPI + SSE 与 **Redis Streams + 递增 Cursor 游标事件日志**，支持客户端携带 `Last-Event-ID` 断线无损重连与跨会话回放，稳定支撑 3~5 分钟复杂长任务。
> * **人在回路（HITL）与安全执行**：在状态机中实现 `WAITING_APPROVAL` 检查点暂停/恢复机制，支持高风险操作与研究大纲的人工确认及参数接管；对代码执行工具采用受限 Docker 沙盒（禁网/限资源/超时回收）进行隔离。
> * **记忆检索、观测与成本治理**：搭建用户偏好记忆 + 混合检索与 Rerank 知识库；接入 **Langfuse** 建立全链路 Tracing 与离线轨迹评测集；通过 `asyncio` 子任务并发检索与工具长输出动态裁剪，端到端 P90 耗时降低 40%，单次长任务 Token 消耗下降 30%。

---

### 2. 面试高频系统设计题与转型追问预演

#### Q1：一个 Agent 长任务要跑 3~5 分钟，用户刷新页面、切换手机端或弱网断联了，状态模型和重连机制怎么设计？
* **答题要点（展现你的 DB + Redis 后端功底）**：
  1. **执行与连接解耦**：`POST /runs` 立即创建任务记录并投递后台协程/Worker 执行，返回 `run_id`，绝对不把执行生命周期绑定在单次 HTTP 请求连接上。
  2. **三层状态模型**：
     * 进程内状态：活跃协程句柄、HITL 唤醒信号；
     * 会话/热流层（Redis）：任务实时状态与 **Redis Streams** 事件流，支撑多端低延迟扇出；
     * 持久化事件日志（MySQL/PG）：按 `(run_id, cursor_id)` 唯一递增顺序落盘每一条 `thought / tool_call / tool_result / token / status` 事件。
  3. **Cursor 游标无损回放**：客户端每次消费后记录最新 `cursor_id`，断线重连在 SSE Header 中携带 `Last-Event-ID`；后端优先从 Redis（未命中则回源 DB）拉取 `cursor > last_id` 的增量事件补发，补发完毕无缝衔接实时流，并在边界处按 `cursor_id` 去重，保证**不丢、不乱序、可跨端同步**。

#### Q2：为什么考虑自研 Harness，而不是直接用 LangGraph / Claude Agent SDK / OpenAI Agents SDK / AutoGen？
* **答题要点（精准命中加分项 1）**：
  1. **清晰点评各框架定位**：
     * `LangGraph` 擅长显式状态图与持久化 Checkpointer，但在高度动态的 Skill/工具热切换与自定义流式协议上抽象较重；
     * `OpenAI Agents SDK` 原语极简优雅，但偏单一模型生态且不含分布式会话/沙盒运行时；
     * `Claude Agent SDK` 在 Skill、MCP、Hook、上下文管理上理念非常先进，但站内业务需要多模型路由与创作中心深度定制；
     * `AutoGen` 偏多 Agent 自由对话，工业场景下延迟和成本可控性弱。
  2. **自研轻量 Harness 的价值**：核心 Agent Loop 代码量并不大，自研可以**完全掌控责任链 Hook、细粒度统一事件流、多模型路由降级、上下文裁剪策略与原生 MCP 协议适配**，排查线上问题无黑盒障碍。

#### Q3：Skill 和 MCP 有什么本质区别？如何通过 Hook 责任链实现工具和角色的低成本热切换？
* **答题要点（精准命中职责 2）**：
  1. **职责边界**：**MCP（Model Context Protocol）** 解决的是 **“能力连接标准（USB-C）”**——统一工具、资源与外部系统的通信协议；**Skill** 解决的是 **“领域知识与工作流 SOP 封装”**——定义特定任务场景下的指令规范、渐进式加载的上下文说明、以及允许调用的 MCP 工具子集。
  2. **热切换设计**：将角色定义、Skill 元数据与 MCP Server 路由表配置化存储（如配置中心/DB + Redis 缓存），每次 Run 初始化或子 Agent 切换时按需动态组装 `RunConfig`（Prompt + Allowed Tools + Hooks），无需重启进程即可生效。
  3. **Hook 责任链**：在 LLM 调用前后与 Tool 执行前后注入可编排的 Hook 链表（鉴权、白名单拦截、敏感词过滤、参数纠偏、审计落盘），保证不同业务 Skill 共享统一的安全与观测底座。

#### Q4：如果 Agent 要直接操作创作中心前端页面或执行代码，如何做安全隔离和人在回路（HITL）？
* **答题要点（精准命中职责 1、3 与微软 Lesson 06/18）**：
  1. **端上白名单 SDK**：前端仅暴露显式注册的受控能力（Schema 强校验 + 权限分级），后端对 Agent 发出的 `client_action` 做二次白名单校验，杜绝越权操作。
  2. **分层执行沙盒**：代码执行/文件处理全部放入轻量容器沙盒（Docker / gVisor / Firecracker / E2B），做到文件系统只读隔离、外网白名单或断网、CPU/内存硬配额、进程超时强杀与按会话销毁。
  3. **HITL 中断与接管**：将操作分为“只读自动执行”与“写操作/高风险需审批”；命中高风险动作时，状态机持久化快照并进入 `WAITING_APPROVAL`，推送前端卡片确认，支持用户“批准 / 修改参数后执行 / 拒绝并人工接管”。

#### Q5：线上 Agent 首响慢（TTFT 高）、长任务 Token 成本飙升，你有哪些系统级优化手段？
* **答题要点（精准命中职责 7）**：
  1. **降 TTFT（首响延迟）**：流式输出（Streaming）贯穿全链路；利用 Prompt Caching（固定 System Prompt 与工具定义前缀缓存）；在真正触发慢工具前先流式吐出规划状态与进度事件降低用户等待焦虑；热点 Skill/MCP 连接池预热减少冷启动。
  2. **降端到端耗时**：识别无依赖的多个工具调用（如多路检索），使用 `asyncio.gather` 并发执行；路由分级（简单意图分类/摘要走轻量快模型，复杂规划走强推理模型）。
  3. **控上下文与 Token 成本**：工具返回的大段网页/日志不直接全量塞进历史上下文，先做结构化提取或落盘给摘要引用；多轮长会话采用“近期原文保留 + 历史阶段摘要压缩”的分层上下文裁剪策略。

#### Q6：你过去 3 年一直在写 Java Spring Boot 和 CRUD，为什么想转 AI Agent？凭什么觉得自己能胜任？
* **高情商高说服力回答框架**：
  1. **正向动机（技术演进 + 动手热情）**：在日常开发中深度使用 Cursor / Claude Code 感受到软件形态正从“人点表单的确定性 CRUD”演进为“Agent 协同完成的任务闭环”，业余时间系统学习了《Hello-Agents》并独立用 Python 从零搭了一套完整运行时 Demo，确认这是自己想长期深耕的方向。
  2. **核心迁移优势**：B 站创作 Agent 岗位最难的不是调一次 LLM API，而是**把不稳定的概率模型封装成高可用、可恢复、可观测、低成本的分布式后端服务**。我 3 年积累的**状态机持久化、MySQL/Redis 设计、责任链架构、线上容错与排障经验**可以直接平移到 Agent Runtime 建设中。
  3. **消除语言顾虑**：我已经系统切入 Python 异步工程栈（FastAPI + `asyncio` + Pydantic + `uv`），并独立完成了完整可运行的项目交付（顺势引导面试官深挖你的简历主项目）。
