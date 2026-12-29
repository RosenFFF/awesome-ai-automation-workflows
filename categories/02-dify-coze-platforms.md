# 02. Dify / Coze / FastGPT / Activepieces 编排底座

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-automation-workflows/#cat=dify-coze-platforms) · [📥 待补充留空区](../BACKLOG.md)

> 全面覆盖以 Dify、Coze Studio、FastGPT、RAGFlow、Activepieces、Sim Studio、Langflow、Windmill、Kestra 等为核心的开源 AI 工作流与自动化编排底座，涵盖架构选型、许可证商业化边界、插件/MCP 生态与落地模板。

**本专题统计**：收录 **20** 条精选资源 ｜ GitHub 累计 **711,184** Stars ｜ 预留追踪槽位 **7** 个

## 🧭 专题深度综述与选型指南

### 专题定位与格局演进

开源 AI 工作流与自动化编排底座已从早期的“Prompt 拖拽玩具”全面演进为**企业级智能体生产基础设施**。2025–2026 年该赛道呈现三大剧变：一是**大厂级底座开源**（字节跳动以 Apache 2.0 开源 `Coze Studio` 与 `Coze Loop`）彻底拉高了免费商用基线；二是**插件化与 MCP 协议普及**（`Dify` v1.x 插件市场、`Activepieces` 与 `Sim Studio` 原生 MCP 双向集成），编排画布开始与 Claude Code / Cursor 等编程智能体互通；三是**行业洗牌加速**（`Flowise` 被 Workday 收购后于 2026 年 8 月只读归档），倒逼团队重视底层可维护性与持久执行（Durable Execution）能力。

### 核心选型决策矩阵

- **通用 AI 应用与快速交付**：首选 **Dify**（生态最全、插件与模板最丰富）或 **Coze Studio**（Go + Eino 架构、纯 Apache 2.0 无多租户限制）。
- **重度非结构化文档与企业知识库**：首选 **RAGFlow**（深度版面/表格/OCR 解析）搭配 **Dify / FastGPT** 做上层对话编排；IT 运维团队零代码嵌入可选 **MaxKB**，金融政务强合规可选 **Bisheng**。
- **SaaS 连接器与企业级自动化**：白标嵌入式 Zapier 替代选 **Activepieces**（MIT 许可）；工程师代码优先内部工具选 **Windmill**；海量数据 ETL 与向量管道调度选 **Kestra**；需要长达数周异步等待与人工审批的后台 Agent 重点关注 **Sim Studio**。

### 实战打法与商业化变现避坑

1. **严守开源协议红线**：`Dify` 与 `FastGPT` 均采用修改版 Apache 2.0，**严禁未经授权去除官方 Logo 或直接套壳运营多租户商业 SaaS**；`MaxKB`（GPL-3.0）及 `Windmill`/`Automatisch`（AGPL-3.0）存在强传染性条款。若计划构建白标多租户 SaaS 变现，优先选择 **Coze Studio**（Apache 2.0）、**Activepieces**（MIT）或 **Sim Studio**（Apache 2.0 核心）。
2. **解耦架构防绑定**：不要把全部业务逻辑死锁在单一画布节点里——采用「**Kestra/RAGFlow 负责数据清洗入库 + Dify/Coze Studio 负责编排路由 + Coze Loop 负责评测观测 + MCP 协议对外暴露工具**」的分层架构。
3. **远离停更生态，拥抱“代码+画布”混合体**：吸取 Flowise 归档教训，核心工作流务必坚持 DSL（YAML/JSON）入 Git 版本库管理，优先引入支持 Python/TS 原生脚本（Langflow、Windmill）或 Agent Skill 导出的底座（Refly、dify-mcp），避免可视化画布成为复杂业务的天花板。

## ⚡ 实操落地路线

1. 协议与架构定型：先明确商业化边界——白标多租户 SaaS 优先选用 Coze Studio（Apache 2.0）、Activepieces（MIT）或 Sim Studio（Apache 2.0 核心），企业私有化内部使用或 API 后端首选 Dify、RAGFlow 或 Windmill，按“数据解析 + 流程编排 + 观测评测”三层解耦规划架构。
2. 容器化最小闭环部署：使用官方 Docker Compose（或 npx sim-setup）在测试环境拉起底座服务，统一对接 OpenAI 兼容模型网关、火山方舟 Ark 或本地 Ollama/vLLM 与向量数据库，验证基础连通性。
3. 模板复用与能力扩展：从 aircrushin/awesome-dify-workflow 或平台内置模板导入高频场景 DSL，通过 langgenius/dify-official-plugins、Activepieces 自定义 Piece 或 E2B 代码沙箱挂载业务 API、Webhook 与人工审批（Human-in-the-Loop）节点。
4. MCP 协议打通与 Git 版本治理：借助 YanxingLiu/dify-mcp-server、alexjiaguo/dify-mcp 或原生 MCP 网关将成熟工作流暴露给 Claude Code、Cursor 等外部智能体，同时把全部工作流 DSL（YAML/JSON）纳入 Git 版本库管理以支持审查、CI 测试与跨环境回滚。
5. 自动化评测与生产灰度上线：接入 Coze Loop 或内置 Trace 系统构建黄金测试集，重点回归验证检索准确率、幻觉率、长任务容错重试与 Token 成本阈值，完成限流与权限审计后再全量切入生产流量。

## 🗺️ 领域生态图谱

```mermaid
flowchart TD
    Req["业务需求与商业化评估"] --> License{"是否需白标多租户SaaS"}
    License -->|是| Permissive["宽松协议底座: Coze Studio / Activepieces / Sim Studio"]
    License -->|否| Scene{"核心业务场景侧重"}
    Scene -->|全能AI应用与插件| DifyLine["Dify / FastGPT / Langflow"]
    Scene -->|复杂文档深度解析| RagLine["RAGFlow (文档解析) + MaxKB / Bisheng"]
    Scene -->|工程脚本与数据编排| EngLine["Windmill / Kestra / Sim Studio"]
    Permissive --> Bridge["协议互通与版本化 (MCP Server / DSL入Git)"]
    DifyLine --> Bridge
    RagLine --> Bridge
    EngLine --> Bridge
    Bridge --> Obs["自动化评测与观测 (Coze Loop) 及生产上线"]
```

## 📚 精选索引表（共 20 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**Dify**](https://github.com/langgenius/dify) | 核心 LLM 与 Agent 可视化编排底座 | `Platform` | 必看核心 | ⭐ 163.9k<br><sub>2026-12-29</sub> | 全球影响力领先的开源 LLM 应用开发与 LLMOps 平台，集可视化工作流编排、RAG 知识库、Prompt 工程、Agent 策略与企业级 API 发布于一体。采用修改版 Apache 2.0 协议，企业内部自用免费，但多租户商业 SaaS 与去 Logo 白标需官方商业授…<br><sub>💡 v1.0+ 全面插件化架构解耦模型/工具/Agent策略；支持 Chatflow 与复杂 Workflow 编排；可通过 MCP 与外部 Coding Agent 联动操作工作流 DSL。</sub> | `克隆仓库后进入 docker 目录复制 .env.example 为 .env，执行 docker compose up -d 即可本地拉…` |
| 2 | [**RAGFlow**](https://github.com/infiniflow/ragflow) | 企业级 RAG 与合规知识库编排引擎 | `Platform` | 必看核心 | ⭐ 96.3k<br><sub>2026-12-29</sub> | 采用 Apache 2.0 开源的深度文档理解 RAG 引擎与 Agent 原生知识底座，专注解决非结构化长文档在普通切片算法下检索失真的痛点，常作为底层文档解析与检索服务与 Dify、Coze Studio 等上层编排平台强强联合。<br><sub>💡 深度文档理解与版面分析（集成 PaddleOCR 等引擎），攻克复杂 PDF、财报与跨页表格；向 Agent 原生确定性文档访问层（DAL）演进；支持精准原文引用溯源与内置 Agent 编…</sub> | `按官方硬件建议确保内存充足（推荐 16GB+），克隆仓库进入 docker 目录配置参数后执行 docker compose up -d…` |
| 3 | [**FastGPT**](https://github.com/labring/FastGPT) | 核心 LLM 与 Agent 可视化编排底座 | `Platform` | 必看核心 | ⭐ 30.2k<br><sub>2026-12-29</sub> | 由 Sealos 团队打造的开源企业级知识库问答与可视化工作流编排平台，深耕智能客服、复杂条件路由、API/数据库集成与多轮对话调试。采用 FastGPT Open Source License（修改版 Apache 2.0），禁止未经授权搭建多租户 SaaS 或去除控制台品牌…<br><sub>💡 模块化 fastgpt-plugin 热插拔插件与 MCP 工具集成；可视化分支与循环调试体验成熟；适合高频企业客服与结构化 QA 知识库场景。</sub> | `官方提供标准 Docker Compose 编排文件（配套 MongoDB 与向量数据库），修改 config.json 配置模型渠道后执…` |
| 4 | [**Activepieces**](https://github.com/activepieces/activepieces) | 通用业务自动化与工程级编排底座 | `Platform` | 必看核心 | ⭐ 26.4k<br><sub>2026-12-28</sub> | 现代化开源无代码业务自动化与 AI 工作流平台，被广泛视为 Zapier 的开源商业友好替代品。凭借清晰步骤式画布、丰富连接器生态及原生 MCP 能力，在企业业务流自动化与嵌入式集成变现场景极具优势。<br><sub>💡 核心采用 MIT 宽松协议极适合商业 SaaS 嵌入式白标；内置 AI 原生工具链、MCP Server 桥接以及 Human-in-the-Loop 人工审批暂停节点；非研发团队也能快速…</sub> | `支持单容器 Docker 快速体验或官方 Docker Compose 集群部署，开发者可用 TypeScript 编写自定义 Piece…` |
| 5 | [**Coze Studio（扣子开发平台开源版）**](https://github.com/coze-dev/coze-studio) | 核心 LLM 与 Agent 可视化编排底座 | `Platform` | 必看核心 | ⭐ 21.9k<br><sub>2026-07-29</sub> | 字节跳动开源的一站式 AI Agent 可视化开发与编排平台，基于领域驱动设计（DDD）、Go（Eino 引擎）与 React/TypeScript 构建，提供拖拽式工作流画布、插件商店、RAG 与提示词管理，是商业化自由度极高的企业级自托管底座。<br><sub>💡 纯 Apache 2.0 宽松开源协议无多租户限制；Go + CloudWeGo Eino 微服务架构性能优异；支持沙箱化 Python 代码节点与可视化单步调试。</sub> | `最低约 2-4 核 CPU 与 4-8GB 内存即可运行；克隆仓库配置模型 API（如 OpenAI 或火山方舟 Ark）后通过 dock…` |
| 6 | [**Langflow**](https://github.com/langflow-ai/langflow) | 核心 LLM 与 Agent 可视化编排底座 | `Framework` | 强烈推荐 | ⭐ 157.6k<br><sub>2026-12-29</sub> | Python 原生开源可视化 Agent 与 RAG 编排框架，深度兼容 LangChain 及 Python AI 生态，兼顾低代码画布的直观原型能力与工程师级源码可控性。在 Flowise 归档后成为欧美开发者与 Python 团队的核心可视化替代方案。<br><sub>💡 画布中每个组件直接映射底层 Python 代码可随时二次魔改；内置交互式 Playground 调试；支持将编排好的流一键暴露为 REST API 或 MCP Server。</sub> | `可通过 uv pip install langflow 或 Docker 镜像快速启动本地可视化工作台，亦支持导出 JSON Flow 嵌…` |
| 7 | [**Kestra**](https://github.com/kestra-io/kestra) | 通用业务自动化与工程级编排底座 | `Platform` | 强烈推荐 | ⭐ 30.6k<br><sub>2026-12-29</sub> | 事件驱动的开源声明式数据与工作流编排平台，面向数据工程师与平台工程团队，能够高可靠地承接 AI 基础设施底层的数据摄取、清洗、向量化同步及批量推理调度，与前端对话编排平台形成理想互补。<br><sub>💡 声明式 YAML 即代码与可视化拓扑双向编辑；Apache 2.0 宽松许可与海量数据/云基础设施插件；擅长向量库定期同步、RAG ETL 数据管道与大规模批量 LLM 任务调度。</sub> | `可通过官方单行 docker run 命令启动本地体验实例，生产环境采用 Docker Compose 或 Kubernetes Helm…` |
| 8 | [**MaxKB（Max Knowledge Brain）**](https://github.com/1Panel-dev/MaxKB) | 企业级 RAG 与合规知识库编排引擎 | `Platform` | 强烈推荐 | ⭐ 23.8k<br><sub>2026-12-29</sub> | 面向企业 IT 与运维团队的开源 AI 智能体与知识库问答平台，以开箱即用、低运维成本与零代码嵌入能力见长。仓库采用 GPL-3.0 协议，非常适合中小企业快速搭建内部知识中枢，但二次闭源分发需严格注意 GPL 开源义务。<br><sub>💡 深度集成 1Panel 运维面板实现极简部署与升级；主打零代码网页悬浮窗快速嵌入第三方业务系统；支持文档解析、网页抓取、可视化工作流节点与 MCP 工具调用。</sub> | `可通过 1Panel 应用商店一键安装，或直接运行官方 Docker 镜像（docker run）在几分钟内上线内部知识库与问答助手。` |
| 9 | [**Windmill**](https://github.com/windmill-labs/windmill) | 通用业务自动化与工程级编排底座 | `Platform` | 强烈推荐 | ⭐ 19.3k<br><sub>2026-12-29</sub> | 开发者优先（Code-first）的开源工作流引擎与企业内部工具平台，弥合了纯代码开发与可视化编排之间的鸿沟，尤其适合技术团队实现高性能、强逻辑控制的 AI 后端与微服务自动化。采用 AGPL-3.0 协议，对外提供托管服务需留意开源条款。<br><sub>💡 将 Python、TypeScript、Go、Bash、SQL 脚本作为一等公民并自动生成参数表单 UI；适合构建高可控性 AI Agent 循环、自定义工具服务与内部审批后台。</sub> | `下载官方 docker-compose.yml 后执行 docker compose up -d 即可部署工作区与 Worker 节点，支…` |
| 10 | [**CloudWeGo Eino**](https://github.com/cloudwego/eino) | 底层运行引擎、观测评测与生态扩展 | `Framework` | 强烈推荐 | ⭐ 14.0k<br><sub>2026-12-14</sub> | 字节跳动 CloudWeGo 开源的 Go 语言大模型应用与智能体编排框架，支撑了 Coze Studio 的底层执行能力，适合需要突破低代码画布性能瓶颈、用 Go 构建高并发定制化编排内核的研发团队。<br><sub>💡 Coze Studio 底层核心编排引擎；Go 语言强类型 Graph/Chain 编排与完整流式（Streaming）处理机制；Apache 2.0 许可且契合高并发微服务落地。</sub> | `在 Go 项目中通过 go get github.com/cloudwego/eino 引入，可作为自研高并发 AI 编排服务或深度定制…` |
| 11 | [**Coze Loop（扣子罗盘）**](https://github.com/coze-dev/coze-loop) | 底层运行引擎、观测评测与生态扩展 | `Platform` | 强烈推荐 | ⭐ 5.83k<br><sub>2026-11-17</sub> | 字节跳动同步开源的新一代 AI Agent 全生命周期优化与可观测平台，专门解决复杂工作流上线后“黑盒难排查、提示词改动难回归”的痛点，为编排底座提供工程级评测与监控护航。<br><sub>💡 纯 Apache 2.0 开源；涵盖 Prompt 版本开发、多维度自动化评测（Evaluation）与生产环境全链路 Trace 观测监控，与 Coze Studio 形成完整闭环。</sub> | `克隆仓库并配置环境变量后通过 Docker Compose 一键启动，可独立接入各类自研或开源编排底座执行 Trace 上报与效果回归评测。` |
| 12 | [**Dify Official Plugins**](https://github.com/langgenius/dify-official-plugins) | 底层运行引擎、观测评测与生态扩展 | `GitHub Repo` | 强烈推荐 | ⭐ 646<br><sub>2026-12-29</sub> | Dify 官方维护的模块化插件仓库，完整呈现了模型、外部工具、Agent 推理策略与扩展端点的解耦实现标准，极大降低了团队为 Dify 编写私有企业工具和定制推理节点的门槛。<br><sub>💡 覆盖 Dify v1.0+ Marketplace 官方模型接入、领域工具、ReAct/CoT 智能体推理策略及 HTTP Webhook 扩展源码，是自定义插件开发的权威范本。</sub> | `可在 Dify 控制台插件市场直接安装使用，或克隆仓库参考标准目录结构与 Manifest 规范开发并打包私有业务插件。` |
| 13 | [**Awesome Dify Workflow**](https://github.com/aircrushin/awesome-dify-workflow) | 底层运行引擎、观测评测与生态扩展 | `Awesome List` | 强烈推荐 | ⭐ 44<br><sub>2026-12-29</sub> | 高口碑社区精选 Dify 工作流 DSL 模板合集，汇集大量开箱即用的生产级节点编排范式，适合团队快速学习变量聚合、条件路由、HTTP 编排技巧并直接复用落地商业场景。<br><sub>💡 收录 RAG、自主智能体、Deep Research、搜索增强、专业翻译与 SEO 自动化等多类完整 .yml DSL 模板，可直接导入画布二次改造。</sub> | `下载或复制仓库中的 .yml DSL 文件，在 Dify 工作室选择“导入 DSL 文件”即可还原全部节点拓扑、条件分支与变量聚合逻辑。` |
| 14 | [**Sim Studio (Sim)**](https://github.com/simstudioai/sim) | 核心 LLM 与 Agent 可视化编排底座 | `Platform` | 前沿追踪 | ⭐ 30.4k<br><sub>2026-12-29</sub> | 2025–2026 年爆发式增长的开源后台智能体与企业工作流编排底座（28k+ Stars），基于 Next.js、Bun、PostgreSQL、ReactFlow 与 Trigger.dev 构建，核心采用 Apache 2.0 协议（企业目录为 EE 许可），专注将公司流程…<br><sub>💡 原生 Durable Execution 支持长达 30 天等待与 Human-in-the-Loop 审批暂停；内置 280+ 应用与 5900+ 动作连接器；支持 Ollama/vLL…</sub> | `支持执行 npx sim-setup 一键配置并启动容器栈，或克隆仓库后运行 docker compose -f docker-compo…` |
| 15 | [**Refly**](https://github.com/refly-ai/refly) | 核心 LLM 与 Agent 可视化编排底座 | `Platform` | 前沿追踪 | ⭐ 7.62k<br><sub>2026-12-23</sub> | 新兴开源 Agent Skills 与 Vibe Workflow 可视化构建平台（7.3k+ Stars），致力于将零散业务 API 与 Prompt 逻辑封装为可版本控制、确定性执行的标准化 Agent 技能包。个人及个体商用免费，企业组织级商业部署需遵循其附加商用条款。<br><sub>💡 主打“Vibe Workflow”与可复用 Agent Skills 画布；强调确定性执行与版本控制；支持通过 CLI 与 MCP 将编排技能无缝导出到 Claude Code 和 Cur…</sub> | `克隆仓库进入 deploy/docker，复制 env.example 为 .env 并按需填入密钥后执行 docker compose…` |
| 16 | [**Dify MCP & Agent Skill Suite (dify-mcp)**](https://github.com/alexjiaguo/dify-mcp) | 底层运行引擎、观测评测与生态扩展 | `Agent Skill` | 前沿追踪 | ⭐ 35<br><sub>2026-12-18</sub> | 面向下一代“AI 自动编排 AI 工作流”范式的 Dify 全能 MCP Server、命令行与 Agent Skill 套件，将原本局限于浏览器拖拽的 Dify 画布运维彻底程序化与智能体化，大幅提升大规模工作流团队的迭代效率。<br><sub>💡 提供超 200 个细粒度操作工具，集 MCP Server、CLI 与 Agent Skill 于一体；支持外部编程智能体免浏览器完成 Dify 工作流审查、画布编写、DSL 迁移与自动化…</sub> | `按仓库说明安装 CLI 或配置为 Claude Code / Codex 的 MCP Server 与 Agent Skill，通过自然语…` |
| 17 | [**Flowise（已归档 / 选型警示标杆）**](https://github.com/FlowiseAI/Flowise) | 核心 LLM 与 Agent 可视化编排底座 | `GitHub Repo` | 进阶扩展 | ⭐ 55.6k<br><sub>2026-08-13</sub> | 早期极具代表性的 TypeScript 低代码 LLM 与多智能体编排工具。其被 Workday 收购后官方正式停更归档的演进轨迹，为技术团队评估开源底座的厂商锁定风险、纯低代码画布边界与生态迁移预案提供了重要行业样本。<br><sub>💡 曾获超 42k Stars 的 Node.js/TS 拖拽式 LLM 编排先驱；2025 年 8 月被 Workday 收购，2026 年 7 月发布终版 flowise@3.1.4 并停…</sub> | `不建议新项目直接选型；存量用户可锁定 flowise@3.1.4 镜像过渡，或基于 Apache 2.0 源码自行维护，长期建议迁移至 L…` |
| 18 | [**Automatisch**](https://github.com/automatisch/automatisch) | 通用业务自动化与工程级编排底座 | `Tool` | 进阶扩展 | ⭐ 14.1k<br><sub>2026-02-11</sub> | 轻量级、注重数据隐私的自托管开源工作流自动化工具（AGPL-3.0），定位为简洁版 Zapier/Make 替代方案。虽不如 Dify 或 Sim Studio 专注复杂多智能体循环，但在低配服务器运行轻量 API/Webhook 联动时具备显著部署优势。<br><sub>💡 架构精简、隐私优先、服务器资源占用低；开箱即用的步骤式 Webhook 与常用 SaaS API 串联，无冗余复杂模块。</sub> | `通过官方 Docker Compose 配置即可在小型 VPS 上自托管部署，适合中小型团队低成本维护日常自动化任务。` |
| 19 | [**Bisheng（毕昇）**](https://github.com/dataelement/bisheng) | 企业级 RAG 与合规知识库编排引擎 | `Platform` | 进阶扩展 | ⭐ 12.7k<br><sub>2026-12-29</sub> | DataElement 团队基于 Apache 2.0 开源的企业级大模型应用开发平台，聚焦高合规行业在数据安全、私有化部署、专业文档解析与端到端 LLMOps 治理方面的刚需，适合中大型企业级架构师选型评估。<br><sub>💡 深耕金融、政务、工业等强合规私有化场景；擅长高精度非结构化文档信息抽取与企业数据治理；提供完整的 Prompt/RAG 编排、权限管控与评测闭环。</sub> | `克隆仓库后通过官方 Docker Compose 部署脚本在私有化内网服务器启动，适配企业自有模型服务与内部数据源连接器。` |
| 20 | [**Dify MCP Server**](https://github.com/YanxingLiu/dify-mcp-server) | 底层运行引擎、观测评测与生态扩展 | `MCP Server` | 进阶扩展 | ⭐ 278<br><sub>2025-04-20</sub> | 专注于将 Dify 工作流转化为 Model Context Protocol（MCP）工具的开源桥接服务，使外部 AI 编程助手与桌面客户端能够直接调用在 Dify 画布中沉淀的企业知识库与复杂业务流。<br><sub>💡 轻量 Python 实现，支持通过 uvx 零配置拉起；通过 DIFY_BASE_URL 与 DIFY_APP_SKS 或 config.yaml 一键将多个 Dify 应用映射为标准 M…</sub> | `在 Claude Desktop、Cursor 等 MCP 客户端配置中通过 uvx --from git+https://github.…` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] Coze Studio 与 Coze Loop 开源社区生态：持续追踪字节跳动 coze-dev 系列仓库的第三方插件增长、多模态工作流节点以及与 CloudWeGo Eino 引擎的协同演进。
- [ ] Durable Execution（持久执行）与后台自主智能体底座：重点关注 Sim Studio 等支持长周期等待、断点续跑、容错重试与人工审批介入（Human-in-the-Loop）的新一代 Agent 运行时平台。
- [ ] Coding Agent 与可视化画布的双向融合（Vibe Workflow）：追踪 dify-mcp、Refly 等允许 Claude Code / Cursor 直接生成、调试、测试并版本化管理工作流 DSL 与 Agent Skills 的新工作范式。
- [ ] MCP 与 A2A 协议标准化落地：监控 Dify、Activepieces、Langflow、FastGPT 对 Streamable HTTP MCP、跨平台 Agent-to-Agent（A2A）通信及细粒度 OAuth 权限代理的原生支持深度。
- [ ] Agent-Native 文档访问层（DAL）演进：跟踪 RAGFlow 等深度文档理解引擎在复杂扫描 PDF、跨页表格解析、精准溯源引用以及与上层编排引擎解耦集成上的基准突破。
- [ ] 开源编排赛道的并购归档与许可证变更预警：借鉴 Flowise 被 Workday 收购后归档的行业教训，持续追踪头部开源底座的多租户许可条款变化、核心团队活跃度与社区维护 Fork 动态。
- [ ] 端云协同与本地开源模型深度适配：跟踪主流编排底座对 Ollama、vLLM、LiteLLM 路由网关以及低成本私有化硬件集群的一键部署与推理成本治理能力。

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
