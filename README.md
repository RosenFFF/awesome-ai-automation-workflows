# Awesome AI Automation Workflows & RPA Playbook

> AI 企业级自动化工作流与 RPA 模板全景库：n8n、Dify、Coze、浏览器 RPA、客服/财务/HR 自动化、MCP 生态与商业代部署变现

[![Interactive Portal](https://img.shields.io/badge/🌐_在线交互式可视化门户-GitHub_Pages-1B4DFF?style=for-the-badge)](https://rosenfff.github.io/awesome-ai-automation-workflows/) [![Items](https://img.shields.io/badge/精选收录-227_条-0D9488?style=for-the-badge)](#完整分类索引表) [![Stars](https://img.shields.io/badge/覆盖_GitHub_Stars-7,127,630-D97706?style=for-the-badge)](INDEX.md) [![Auto Update](https://img.shields.io/github/actions/workflow/status/RosenFFF/awesome-ai-automation-workflows/scheduled-update.yml?style=for-the-badge&label=定时自动更新)](https://github.com/RosenFFF/awesome-ai-automation-workflows/actions/workflows/scheduled-update.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-475569?style=for-the-badge)](LICENSE)

**最后同步日期**：`2026-12-29` ｜ **GitHub 已核验开源项目**：`209` 个 ｜ **未来追踪留空槽位**：`82` 个 ｜ **自动更新频率**：每周一 10:00 (UTC+8) 自动同步

## 🌐 快速入口

- **交互式可视化门户**：👉 [https://rosenfff.github.io/awesome-ai-automation-workflows/](https://rosenfff.github.io/awesome-ai-automation-workflows/)（支持全文搜索、多维筛选、统计图表、索引表/卡片/架构视图切换与一键复制；本地 clone 后直接双击 `docs/index.html` 同样可用）
- **一页全量索引大表**：👉 [INDEX.md](INDEX.md)（全部条目扁平汇总，方便 `Ctrl+F` 极速检索）
- **未来留空扩展与定时发现池**：👉 [BACKLOG.md](BACKLOG.md)（预留更新槽位 + 定时巡检候选队列）
- **更新日志与贡献指南**：👉 [CHANGELOG.md](CHANGELOG.md) · [CONTRIBUTING.md](CONTRIBUTING.md)

## 🗺️ 知识体系全景架构

```mermaid
flowchart LR
    T["触发源与采集层<br>Webhook / 定时 / 智能爬虫"] --> O["编排引擎核心<br>n8n / Dify / Coze / RPA"] --> B["业务自动化场景<br>销售 / 客服 / 财务 / HR / 监控"] --> M["私有化部署与商业变现<br>模板包 / 企业代部署 / AAA"]
```

## 🗂️ 12 大核心方向分类总览

| 编号 | 分类方向 | 精选数 | 累计 Stars | 核心定位 | 深度专题文档 | 留空槽位 |
| :-: | :--- | :-: | :-: | :--- | :-: | :-: |
| 01 | [**n8n 自动化引擎与高星工作流模板库**](#cat-01-n8n-ecosystem) | **22** | ⭐ 371.9k | 系统盘点 n8n 自动化引擎核心仓库、私有化 AI 部署栈、官方及高星开源可导入工作流模板库、2025–2026 爆发的 MCP Server 与 Agent Skills… | [专题指南 →](categories/01-n8n-ecosystem.md) | 6 项 |
| 02 | [**Dify / Coze / FastGPT / Activepieces 编排底座**](#cat-02-dify-coze-platforms) | **20** | ⭐ 711.2k | 全面覆盖以 Dify、Coze Studio、FastGPT、RAGFlow、Activepieces、Sim Studio、Langflow、Windmill、Kestra… | [专题指南 →](categories/02-dify-coze-platforms.md) | 7 项 |
| 03 | [**浏览器自动化、开源 RPA 与桌面 Computer-Use**](#cat-03-browser-rpa-gui) | **22** | ⭐ 729.8k | 全面收录 2025–2026 年最具代表性的 AI 浏览器代理、MCP 浏览器控制协议、反检测沙箱基建、桌面 Computer-Use / 多模态 GUI Agent 以及经… | [专题指南 →](categories/03-browser-rpa-gui.md) | 7 项 |
| 04 | [**销售线索抓取、CRM 跟进与营销自动化**](#cat-04-sales-marketing-flows) | **20** | ⭐ 534.2k | 聚焦 B2B/B2C 销售线索抓取、多源瀑布流富化、邮箱真实性校验、开源 CRM 客户资产沉淀、日程分流预约、邮件与社媒全渠道营销自动化以及 n8n 与 AI SDR 编排闭… | [专题指南 →](categories/04-sales-marketing-flows.md) | 7 项 |
| 05 | [**AI 智能客服、工单分流与多渠道 IM 机器人**](#cat-05-support-ops-bots) | **20** | ⭐ 676.4k | 系统梳理 2025–2026 年开源全渠道 AI 客服平台、企业工单分流系统、WhatsApp 与企微/飞书/钉钉多渠道 IM 机器人框架、OpenClaw 国内办公接入生态… | [专题指南 →](categories/05-support-ops-bots.md) | 6 项 |
| 06 | [**财务发票对账、HR 简历筛选与企业后台自动化**](#cat-06-finance-hr-backoffice) | **21** | ⭐ 397.4k | 聚焦企业财务与 HR/行政后台开源自动化全栈生态，涵盖发票 OCR 归档与 AI 解析（Paperless-ngx/AI/GPT、Docling、Invoice2data）、… | [专题指南 →](categories/06-finance-hr-backoffice.md) | 7 项 |
| 07 | [**数据采集 ETL、网页变更监控与自动报表告警**](#cat-07-data-etl-monitoring) | **20** | ⭐ 658.4k | 覆盖非结构化网页变更监控、热点信息聚合、现代轻量化与分布式 ETL 管道编排、开源 BI 自动报表生成、服务拨测与 AIOps 告警降噪，以及多渠道自托管推送网关的全链路开源… | [专题指南 →](categories/07-data-etl-monitoring.md) | 7 项 |
| 08 | [**自动化必备 MCP Servers 与 Agent Skills 生态**](#cat-08-mcp-automation-hub) | **19** | ⭐ 620.6k | 系统梳理 2025–2026 打通业务系统与企业自动化的核心 MCP Servers 与 Agent Skills 生态，涵盖官方基座与注册表、iPaaS 聚合平台、研发/办… | [专题指南 →](categories/08-mcp-automation-hub.md) | 7 项 |
| 09 | [**企业私有化部署、模型网关与低成本自托管栈**](#cat-09-local-private-deploy) | **21** | ⭐ 1239.6k | 聚焦企业私有化 AI 落地与中小团队极致降本增效，全面梳理从边缘零信任穿透、自动 HTTPS 反代、低成本自托管 PaaS、开源密钥托管、本地/集群 LLM 推理引擎到多模型… | [专题指南 →](categories/09-local-private-deploy.md) | 7 项 |
| 10 | [**AI 智能爬虫、网页转 Markdown 与结构化抽取**](#cat-10-scraping-extraction) | **15** | ⭐ 629.0k | 系统梳理面向 AI Agent、RAG 知识库与企业自动化流水线的开源网页采集、反检测渲染、多模态文档转 Markdown 及 LLM 强类型结构化抽取工具链，覆盖 Fire… | [专题指南 →](categories/10-scraping-extraction.md) | 7 项 |
| 11 | [**工作流产品化、代部署交付 SOP 与商业变现路径**](#cat-11-commercial-packaging) | **12** | ⭐ 100.5k | 系统梳理 AI 自动化代理机构（AAA）与独立开发者将 n8n/Make/Dify 工作流转化为可售数字商品、标准化代部署服务及白标微 SaaS 的全链路商业化方案，涵盖模板… | [专题指南 →](categories/11-commercial-packaging.md) | 7 项 |
| 12 | [**高星自动化模板合集、Agent 示例与真实案例库**](#cat-12-awesome-case-studies) | **15** | ⭐ 458.8k | 系统收录 GitHub 最高星 AI Agent 与 LLM 实战代码合集、n8n / Dify DSL 即用工作流模板库、LangGraph / CrewAI / Clau… | [专题指南 →](categories/12-awesome-case-studies.md) | 7 项 |

## 📑 完整分类索引表

> 💡 提示：点击每个分类标题后的 **「深度综述与图谱」** 可阅读该方向的系统方法论、选型对比、实操路线与专属 Mermaid 图。

<a id="cat-01-n8n-ecosystem"></a>

### 01. n8n 自动化引擎与高星工作流模板库（22 条）

> 系统盘点 n8n 自动化引擎核心仓库、私有化 AI 部署栈、官方及高星开源可导入工作流模板库、2025–2026 爆发的 MCP Server 与 Agent Skills 协同生态，以及高价值社区节点与二开脚手架，覆盖从零部署、AI 辅助搭建到商业化交付的完整闭环。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/01-n8n-ecosystem.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**n8n 核心工作流自动化平台**](https://github.com/n8n-io/n8n) | 核心自动化引擎 | `Platform` | 必看核心 | ⭐ 215.9k | Fair-code 开源工作流与 AI Agent 编排旗舰平台，融合可视化节点连线与全代码灵活性，支持自托管与云端运行，是当前 GitHub 关注度最高的企业级自动化与多智能体落地底座。 |
| [**Zie619 n8n Workflows 检索归档库**](https://github.com/Zie619/n8n-workflows) | 工作流模板库与导航 | `Workflow` | 必看核心 | ⭐ 57.7k | GitHub 上极具影响力的超大规模 n8n 工作流归档与索引系统，将海量分散工作流按营销、销售、DevOps、AI 等维度结构化入库，极大提升寻找参考蓝图与复用节点模式的效率。 |
| [**Awesome n8n Templates**](https://github.com/enescingoz/awesome-n8n-templates) | 工作流模板库与导航 | `Template` | 必看核心 | ⭐ 27.0k | GitHub 头部高星 n8n 工作流精选仓库，囊括 Gmail、Slack、Telegram、Discord、WhatsApp、Notion、Google Drive 集成以及 AI Agent、RAG 问答、文档处理与 DevOps 实战模板。 |
| [**n8n-mcp Server**](https://github.com/czlonkowski/n8n-mcp) | MCP 与 AI 编程协同 | `MCP Server` | 必看核心 | ⭐ 23.5k | n8n 生态最具爆发力的开源 MCP 服务器，让 AI 编程助手精准读取节点属性、自动组装 JSON、校验参数并在真实 n8n 实例上执行测试与排错，将工作流开发从手动拖拽推向 AI 原生交付。 |
| [**Self-Hosted AI Starter Kit**](https://github.com/n8n-io/self-hosted-ai-starter-kit) | 自托管与 AI 基础设施栈 | `Template` | 必看核心 | ⭐ 15.5k | n8n 官方推出的开箱即用本地 AI 自动化启动模板，集成 Ollama 本地大模型推理、Qdrant 向量数据库与 PostgreSQL，无需云端 API 即可快速跑通私有化 RAG 与 AI Agent 工作流。 |
| [**n8n-skills 专家技能包**](https://github.com/czlonkowski/n8n-skills) | MCP 与 AI 编程协同 | `Agent Skill` | 必看核心 | ⭐ 6.87k | 面向 AI 编程智能体的 n8n 专项技能合集，系统教会大模型正确编写 n8n 表达式、规避节点配置陷阱并高效调度 n8n-mcp 工具，显著提高复杂工作流的一次生成成功率。 |
| [**n8n Nodes Starter 节点开发脚手架**](https://github.com/n8n-io/n8n-nodes-starter) | 社区节点与二次开发 | `Framework` | 必看核心 | ⭐ 1.21k | 构建自定义 n8n 社区节点的官方标准模板仓库，完整示范凭据定义、UI 参数声明、TypeScript 类型约束与节点打包流程，是企业封装内部私有接口节点的必备起点。 |
| [**n8n 官方工作流模板市场**](https://n8n.io/workflows) | 工作流模板库与导航 | `Platform` | 必看核心 | — | n8n 官方运营的全球最大可导入工作流模板中心，覆盖 AI Agent、RAG、CRM 同步、营销增长、电商与 DevOps 等核心业务流，所有模板均提供标准 JSON 结构与节点编排说明。 |
| [**n8n Free Templates**](https://github.com/wassupjay/n8n-free-templates) | 工作流模板库与导航 | `Template` | 强烈推荐 | ⭐ 6.28k | 广受社区欢迎的免费 n8n 模板集合，主打面向实战的即插即用设计，特别适合快速搭建融合大语言模型、向量检索与常规办公工具的 AI 自动化流水线。 |
| [**Local AI Packaged**](https://github.com/coleam00/local-ai-packaged) | 自托管与 AI 基础设施栈 | `GitHub Repo` | 强烈推荐 | ⭐ 3.80k | 社区高人气本地全栈 AI 自动化集成包，将 n8n、Ollama、Supabase、Open WebUI 等组件封装为统一编排栈，大幅降低构建私有化智能体与知识库系统的联调成本。 |
| [**n8n-nodes-mcp 客户端节点**](https://github.com/nerding-io/n8n-nodes-mcp) | 社区节点与二次开发 | `Tool` | 强烈推荐 | ⭐ 3.05k | 广受欢迎的 n8n 社区 MCP 客户端节点实现，使工作流与内置 AI Agent 能直接消费 GitHub、数据库、文件系统等海量外部 MCP 工具服务，大幅扩展可编排边界。 |
| [**Awesome n8n 生态导航清单**](https://github.com/restyler/awesome-n8n) | 工作流模板库与导航 | `Awesome List` | 强烈推荐 | ⭐ 3.02k | 持续维护的 n8n 开源生态索引列表，系统收录优质工作流库、第三方社区节点（含热度指标）、辅助工具与最佳实践资料，方便快速建立全局视野。 |
| [**n8n Official Hosting Templates**](https://github.com/n8n-io/n8n-hosting) | 自托管与 AI 基础设施栈 | `GitHub Repo` | 强烈推荐 | ⭐ 1.79k | n8n 官方整理的各类自托管基础设施配置仓库，提供从单机 Docker 到 Kubernetes 集群及反向代理的标准部署模板，助力团队规范落地生产级自动化环境。 |
| [**leonardsellem n8n-mcp-server**](https://github.com/leonardsellem/n8n-mcp-server) | MCP 与 AI 编程协同 | `MCP Server` | 强烈推荐 | ⭐ 1.63k | 专注于 n8n REST API 封装的开源 MCP Server，提供简洁稳定的工作流查询、管理、触发测试与执行监控工具集，适合轻量级快速接入与二次定制。 |
| [**Firecrawl 官方 n8n 节点**](https://github.com/firecrawl/n8n-nodes-firecrawl) | 社区节点与二次开发 | `Tool` | 强烈推荐 | ⭐ 52 | 将任意网站抓取并清洗为 LLM 友好型 Markdown 或结构化 JSON 的核心爬虫节点，极大提升 n8n RAG 知识库采集、竞品情报监测与自主搜索智能体的数据质量。 |
| [**Apify 官方 n8n 节点**](https://github.com/apify/n8n-nodes-apify) | 社区节点与二次开发 | `Tool` | 强烈推荐 | ⭐ 5 | 将 Apify 云端爬虫与浏览器自动化生态无缝融入 n8n 工作流的官方扩展，广泛应用于跨境电商选品监控、社媒舆情追踪与 B2B 获客线索自动化富化。 |
| [**n8n Official Skills**](https://github.com/n8n-io/skills) | MCP 与 AI 编程协同 | `Agent Skill` | 前沿追踪 | ⭐ 698 | n8n 官方发布的智能体技能包仓库，旨在让编码助手在构建、重构与排查 n8n 工作流前掌握官方最新规范，结合实时运行错误日志形成端到端自愈调试闭环。 |
| [**n8nworkflows.xyz 模板合集**](https://github.com/nusquama/n8nworkflows.xyz) | 工作流模板库与导航 | `Template` | 进阶扩展 | ⭐ 2.56k | 开源维护的 n8n 工作流目录与模板合集仓库，适合自动化咨询团队与企业内部研发作为多行业集成案例参考与二级模板库补充。 |
| [**n8n-nodes-puppeteer 浏览器自动化节点**](https://github.com/drudge/n8n-nodes-puppeteer) | 社区节点与二次开发 | `Tool` | 进阶扩展 | ⭐ 587 | 将 Puppeteer 无头浏览器能力引入 n8n 的经典社区节点，专门攻克常规 HTTP Request 节点无法解析的重度 SPA/JavaScript 动态站点抓取、网页截图存档与自动报表 PDF 导出场景。 |
| [**n8n-nodes-globals 全局变量节点**](https://github.com/umanamente/n8n-nodes-globals) | 社区节点与二次开发 | `Tool` | 进阶扩展 | ⭐ 351 | 轻量实用的社区增强节点，通过在凭据层定义全局常量字典，让中小团队在免费自托管版 n8n 中也能统一维护多工作流共享的域名、Webhook 与业务配置参数，提升可维护性。 |
| [**飞书轻量化社区节点（n8n-nodes-feishu-lite）**](https://github.com/other-blowsnow/n8n-nodes-feishu-lite) | 社区节点与二次开发 | `Tool` | 进阶扩展 | ⭐ 234 | 面向中文团队与国内企业办公自动化的高星飞书社区节点，补齐 n8n 官方对本土协同办公软件支持的短板，常与大模型节点组合落地飞书机器人、多维表格数据同步与审批提醒。 |
| [**Evolution API WhatsApp 社区节点**](https://github.com/oriondesign2015/n8n-nodes-evolution-api) | 社区节点与二次开发 | `Tool` | 进阶扩展 | ⭐ 233 | 连接开源 WhatsApp 协议网关 Evolution API 的必备社区节点，帮助跨境电商、海外客服与私域增长团队以低成本构建高可控的自托管 WhatsApp AI 客服与营销机器人。 |

<details><summary>📥 本分类预留更新槽位（6 项待追踪，点击展开）</summary>

- [ ] n8n 原生实例级 MCP Server、AI Workflow Builder 与官方 `n8n-io/skills` 的能力演进及工作流自动评测（Evaluation）体系
- [ ] n8n Verified Community Nodes 官方认证与安全沙箱机制的扩展，以及社区节点在 n8n Cloud 与自托管环境间的兼容性变化
- [ ] 面向生产级高并发场景的 Queue Mode（Redis + 多 Worker）、Kubernetes Helm 弹性伸缩与执行成本基准测试方案
- [ ] 工作流工程化与 DevOps 工具链：n8n 工作流 GitOps 双向同步、CI/CD 自动化回归测试与多环境凭据隔离开源方案
- [ ] 中国本土生态（飞书、企业微信、钉钉、微信生态及国内大模型 API）高星维护社区节点与垂直行业工作流模板增量
- [ ] n8n Sustainable Use License（SUL）商业授权边界调整动态，以及自托管企业版（`.ee`）多租户与嵌入式场景替代评估

</details>

<a id="cat-02-dify-coze-platforms"></a>

### 02. Dify / Coze / FastGPT / Activepieces 编排底座（20 条）

> 全面覆盖以 Dify、Coze Studio、FastGPT、RAGFlow、Activepieces、Sim Studio、Langflow、Windmill、Kestra 等为核心的开源 AI 工作流与自动化编排底座，涵盖架构选型、许可证商业化边界、插件/MCP 生态与落地模板。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/02-dify-coze-platforms.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**Dify**](https://github.com/langgenius/dify) | 核心 LLM 与 Agent 可视化编排底座 | `Platform` | 必看核心 | ⭐ 163.9k | 全球影响力领先的开源 LLM 应用开发与 LLMOps 平台，集可视化工作流编排、RAG 知识库、Prompt 工程、Agent 策略与企业级 API 发布于一体。采用修改版 Apache 2.0 协议，企业内部自用免费，但多租户商业 SaaS 与… |
| [**RAGFlow**](https://github.com/infiniflow/ragflow) | 企业级 RAG 与合规知识库编排引擎 | `Platform` | 必看核心 | ⭐ 96.3k | 采用 Apache 2.0 开源的深度文档理解 RAG 引擎与 Agent 原生知识底座，专注解决非结构化长文档在普通切片算法下检索失真的痛点，常作为底层文档解析与检索服务与 Dify、Coze Studio 等上层编排平台强强联合。 |
| [**FastGPT**](https://github.com/labring/FastGPT) | 核心 LLM 与 Agent 可视化编排底座 | `Platform` | 必看核心 | ⭐ 30.2k | 由 Sealos 团队打造的开源企业级知识库问答与可视化工作流编排平台，深耕智能客服、复杂条件路由、API/数据库集成与多轮对话调试。采用 FastGPT Open Source License（修改版 Apache 2.0），禁止未经授权搭建多租… |
| [**Activepieces**](https://github.com/activepieces/activepieces) | 通用业务自动化与工程级编排底座 | `Platform` | 必看核心 | ⭐ 26.4k | 现代化开源无代码业务自动化与 AI 工作流平台，被广泛视为 Zapier 的开源商业友好替代品。凭借清晰步骤式画布、丰富连接器生态及原生 MCP 能力，在企业业务流自动化与嵌入式集成变现场景极具优势。 |
| [**Coze Studio（扣子开发平台开源版）**](https://github.com/coze-dev/coze-studio) | 核心 LLM 与 Agent 可视化编排底座 | `Platform` | 必看核心 | ⭐ 21.9k | 字节跳动开源的一站式 AI Agent 可视化开发与编排平台，基于领域驱动设计（DDD）、Go（Eino 引擎）与 React/TypeScript 构建，提供拖拽式工作流画布、插件商店、RAG 与提示词管理，是商业化自由度极高的企业级自托管底座。 |
| [**Langflow**](https://github.com/langflow-ai/langflow) | 核心 LLM 与 Agent 可视化编排底座 | `Framework` | 强烈推荐 | ⭐ 157.6k | Python 原生开源可视化 Agent 与 RAG 编排框架，深度兼容 LangChain 及 Python AI 生态，兼顾低代码画布的直观原型能力与工程师级源码可控性。在 Flowise 归档后成为欧美开发者与 Python 团队的核心可视化… |
| [**Kestra**](https://github.com/kestra-io/kestra) | 通用业务自动化与工程级编排底座 | `Platform` | 强烈推荐 | ⭐ 30.6k | 事件驱动的开源声明式数据与工作流编排平台，面向数据工程师与平台工程团队，能够高可靠地承接 AI 基础设施底层的数据摄取、清洗、向量化同步及批量推理调度，与前端对话编排平台形成理想互补。 |
| [**MaxKB（Max Knowledge Brain）**](https://github.com/1Panel-dev/MaxKB) | 企业级 RAG 与合规知识库编排引擎 | `Platform` | 强烈推荐 | ⭐ 23.8k | 面向企业 IT 与运维团队的开源 AI 智能体与知识库问答平台，以开箱即用、低运维成本与零代码嵌入能力见长。仓库采用 GPL-3.0 协议，非常适合中小企业快速搭建内部知识中枢，但二次闭源分发需严格注意 GPL 开源义务。 |
| [**Windmill**](https://github.com/windmill-labs/windmill) | 通用业务自动化与工程级编排底座 | `Platform` | 强烈推荐 | ⭐ 19.3k | 开发者优先（Code-first）的开源工作流引擎与企业内部工具平台，弥合了纯代码开发与可视化编排之间的鸿沟，尤其适合技术团队实现高性能、强逻辑控制的 AI 后端与微服务自动化。采用 AGPL-3.0 协议，对外提供托管服务需留意开源条款。 |
| [**CloudWeGo Eino**](https://github.com/cloudwego/eino) | 底层运行引擎、观测评测与生态扩展 | `Framework` | 强烈推荐 | ⭐ 14.0k | 字节跳动 CloudWeGo 开源的 Go 语言大模型应用与智能体编排框架，支撑了 Coze Studio 的底层执行能力，适合需要突破低代码画布性能瓶颈、用 Go 构建高并发定制化编排内核的研发团队。 |
| [**Coze Loop（扣子罗盘）**](https://github.com/coze-dev/coze-loop) | 底层运行引擎、观测评测与生态扩展 | `Platform` | 强烈推荐 | ⭐ 5.83k | 字节跳动同步开源的新一代 AI Agent 全生命周期优化与可观测平台，专门解决复杂工作流上线后“黑盒难排查、提示词改动难回归”的痛点，为编排底座提供工程级评测与监控护航。 |
| [**Dify Official Plugins**](https://github.com/langgenius/dify-official-plugins) | 底层运行引擎、观测评测与生态扩展 | `GitHub Repo` | 强烈推荐 | ⭐ 646 | Dify 官方维护的模块化插件仓库，完整呈现了模型、外部工具、Agent 推理策略与扩展端点的解耦实现标准，极大降低了团队为 Dify 编写私有企业工具和定制推理节点的门槛。 |
| [**Awesome Dify Workflow**](https://github.com/aircrushin/awesome-dify-workflow) | 底层运行引擎、观测评测与生态扩展 | `Awesome List` | 强烈推荐 | ⭐ 44 | 高口碑社区精选 Dify 工作流 DSL 模板合集，汇集大量开箱即用的生产级节点编排范式，适合团队快速学习变量聚合、条件路由、HTTP 编排技巧并直接复用落地商业场景。 |
| [**Sim Studio (Sim)**](https://github.com/simstudioai/sim) | 核心 LLM 与 Agent 可视化编排底座 | `Platform` | 前沿追踪 | ⭐ 30.4k | 2025–2026 年爆发式增长的开源后台智能体与企业工作流编排底座（28k+ Stars），基于 Next.js、Bun、PostgreSQL、ReactFlow 与 Trigger.dev 构建，核心采用 Apache 2.0 协议（企业目录为… |
| [**Refly**](https://github.com/refly-ai/refly) | 核心 LLM 与 Agent 可视化编排底座 | `Platform` | 前沿追踪 | ⭐ 7.62k | 新兴开源 Agent Skills 与 Vibe Workflow 可视化构建平台（7.3k+ Stars），致力于将零散业务 API 与 Prompt 逻辑封装为可版本控制、确定性执行的标准化 Agent 技能包。个人及个体商用免费，企业组织级商… |
| [**Dify MCP & Agent Skill Suite (dify-mcp)**](https://github.com/alexjiaguo/dify-mcp) | 底层运行引擎、观测评测与生态扩展 | `Agent Skill` | 前沿追踪 | ⭐ 35 | 面向下一代“AI 自动编排 AI 工作流”范式的 Dify 全能 MCP Server、命令行与 Agent Skill 套件，将原本局限于浏览器拖拽的 Dify 画布运维彻底程序化与智能体化，大幅提升大规模工作流团队的迭代效率。 |
| [**Flowise（已归档 / 选型警示标杆）**](https://github.com/FlowiseAI/Flowise) | 核心 LLM 与 Agent 可视化编排底座 | `GitHub Repo` | 进阶扩展 | ⭐ 55.6k | 早期极具代表性的 TypeScript 低代码 LLM 与多智能体编排工具。其被 Workday 收购后官方正式停更归档的演进轨迹，为技术团队评估开源底座的厂商锁定风险、纯低代码画布边界与生态迁移预案提供了重要行业样本。 |
| [**Automatisch**](https://github.com/automatisch/automatisch) | 通用业务自动化与工程级编排底座 | `Tool` | 进阶扩展 | ⭐ 14.1k | 轻量级、注重数据隐私的自托管开源工作流自动化工具（AGPL-3.0），定位为简洁版 Zapier/Make 替代方案。虽不如 Dify 或 Sim Studio 专注复杂多智能体循环，但在低配服务器运行轻量 API/Webhook 联动时具备显著部… |
| [**Bisheng（毕昇）**](https://github.com/dataelement/bisheng) | 企业级 RAG 与合规知识库编排引擎 | `Platform` | 进阶扩展 | ⭐ 12.7k | DataElement 团队基于 Apache 2.0 开源的企业级大模型应用开发平台，聚焦高合规行业在数据安全、私有化部署、专业文档解析与端到端 LLMOps 治理方面的刚需，适合中大型企业级架构师选型评估。 |
| [**Dify MCP Server**](https://github.com/YanxingLiu/dify-mcp-server) | 底层运行引擎、观测评测与生态扩展 | `MCP Server` | 进阶扩展 | ⭐ 278 | 专注于将 Dify 工作流转化为 Model Context Protocol（MCP）工具的开源桥接服务，使外部 AI 编程助手与桌面客户端能够直接调用在 Dify 画布中沉淀的企业知识库与复杂业务流。 |

<details><summary>📥 本分类预留更新槽位（7 项待追踪，点击展开）</summary>

- [ ] Coze Studio 与 Coze Loop 开源社区生态：持续追踪字节跳动 coze-dev 系列仓库的第三方插件增长、多模态工作流节点以及与 CloudWeGo Eino 引擎的协同演进。
- [ ] Durable Execution（持久执行）与后台自主智能体底座：重点关注 Sim Studio 等支持长周期等待、断点续跑、容错重试与人工审批介入（Human-in-the-Loop）的新一代 Agent 运行时平台。
- [ ] Coding Agent 与可视化画布的双向融合（Vibe Workflow）：追踪 dify-mcp、Refly 等允许 Claude Code / Cursor 直接生成、调试、测试并版本化管理工作流 DSL 与 Agent Skills 的新工作范式。
- [ ] MCP 与 A2A 协议标准化落地：监控 Dify、Activepieces、Langflow、FastGPT 对 Streamable HTTP MCP、跨平台 Agent-to-Agent（A2A）通信及细粒度 OAuth 权限代理的原生支持深度。
- [ ] Agent-Native 文档访问层（DAL）演进：跟踪 RAGFlow 等深度文档理解引擎在复杂扫描 PDF、跨页表格解析、精准溯源引用以及与上层编排引擎解耦集成上的基准突破。
- [ ] 开源编排赛道的并购归档与许可证变更预警：借鉴 Flowise 被 Workday 收购后归档的行业教训，持续追踪头部开源底座的多租户许可条款变化、核心团队活跃度与社区维护 Fork 动态。
- [ ] 端云协同与本地开源模型深度适配：跟踪主流编排底座对 Ollama、vLLM、LiteLLM 路由网关以及低成本私有化硬件集群的一键部署与推理成本治理能力。

</details>

<a id="cat-03-browser-rpa-gui"></a>

### 03. 浏览器自动化、开源 RPA 与桌面 Computer-Use（22 条）

> 全面收录 2025–2026 年最具代表性的 AI 浏览器代理、MCP 浏览器控制协议、反检测沙箱基建、桌面 Computer-Use / 多模态 GUI Agent 以及经典开源 RPA 框架，助力团队构建高可靠、低成本的“确定性引擎 + AI 自愈视觉”混合自动化生产线。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/03-browser-rpa-gui.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**Browser Use**](https://github.com/browser-use/browser-use) | AI 浏览器代理与自适应工作流 | `Framework` | 必看核心 | ⭐ 124.6k | 面向 AI Agent 的开源浏览器自动化旗舰框架，让大模型通过自然语言自主规划并操控真实浏览器完成多步 Web 任务。 |
| [**Playwright**](https://github.com/microsoft/playwright) | 确定性浏览器自动化底座 | `Framework` | 必看核心 | ⭐ 103.8k | 微软开源的跨浏览器端到端测试与自动化核心引擎，原生支持 Chromium、Firefox 与 WebKit。 |
| [**Playwright MCP**](https://github.com/microsoft/playwright-mcp) | 浏览器 MCP 与 Agent 协议 | `MCP Server` | 必看核心 | ⭐ 41.6k | 微软官方基于 Playwright 打造的 Model Context Protocol（MCP）服务端，让 LLM 通过标准协议安全操控浏览器。 |
| [**UI-TARS Desktop & Agent TARS**](https://github.com/bytedance/UI-TARS-desktop) | 桌面 Computer-Use 与多模态 GUI Agent | `Platform` | 必看核心 | ⭐ 39.6k | 基于 UI-TARS 与多模态模型的开源桌面级 GUI 智能体应用及 Agent TARS 通用多模态工作流技术栈。 |
| [**Stagehand**](https://github.com/browserbase/stagehand) | AI 浏览器代理与自适应工作流 | `Framework` | 必看核心 | ⭐ 26.4k | 由 Browserbase 开源的 AI 原生浏览器自动化 SDK（支持 TypeScript/Python/Go），融合 Playwright 代码控制与自然语言自愈原语。 |
| [**Microsoft OmniParser V2**](https://github.com/microsoft/OmniParser) | 屏幕视觉解析与坐标定位 | `Tool` | 必看核心 | ⭐ 25.7k | 微软研究院开源的纯视觉屏幕解析引擎，将任意 UI 截图结构化为带数字编号与功能描述的可交互控件框。 |
| [**Midscene.js**](https://github.com/web-infra-dev/midscene) | 视觉 UI 自动化与跨端测试 | `Framework` | 必看核心 | ⭐ 16.1k | 字节跳动 Web Infra 团队开源的纯视觉驱动 UI 自动化与自然语言 E2E 测试框架，以人类视角理解屏幕并执行操作。 |
| [**PyAutoGUI**](https://github.com/asweigart/pyautogui) | 经典开源 RPA 与键鼠自动化 | `Tool` | 必看核心 | ⭐ 12.8k | 最经典的跨平台 Python GUI 键鼠自动化标准库，用于以编程方式精确控制鼠标、键盘与屏幕图像匹配。 |
| [**UI-TARS**](https://github.com/bytedance/UI-TARS) | 桌面 Computer-Use 与多模态 GUI Agent | `GitHub Repo` | 必看核心 | ⭐ 11.7k | 字节跳动开源的原生 GUI Agent 多模态大模型家族，专为跨桌面、浏览器与移动端的端到端图形界面操控而训练。 |
| [**Open Interpreter**](https://github.com/openinterpreter/openinterpreter) | 本地自然语言代码与系统操控 | `Tool` | 强烈推荐 | ⭐ 69.1k | 知名开源本地自然语言代码解释器，让大模型直接在用户电脑上编写并运行 Python、Shell 与 JavaScript 完成系统任务。 |
| [**Chrome DevTools MCP**](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 浏览器 MCP 与 Agent 协议 | `MCP Server` | 强烈推荐 | ⭐ 64.9k | Google Chrome DevTools 团队官方开源的 MCP 服务端，专注为 AI 编程代理提供运行时深度调试与性能剖析能力。 |
| [**Skyvern**](https://github.com/Skyvern-AI/skyvern) | AI 浏览器代理与自适应工作流 | `Platform` | 强烈推荐 | ⭐ 23.8k | 结合大语言模型与计算机视觉的开源企业级浏览器 RPA 平台，提供无代码工作流编排与 Playwright 兼容 SDK。 |
| [**Microsoft UFO (UFO² / UFO³)**](https://github.com/microsoft/UFO) | 桌面 Computer-Use 与多模态 GUI Agent | `Framework` | 强烈推荐 | ⭐ 10.3k | 微软研究院开源的 Windows 操作系统级多智能体桌面框架，通过 Host Agent 与 App Agent 协同接管跨应用办公流程。 |
| [**Steel Browser**](https://github.com/steel-dev/steel-browser) | 浏览器沙箱与反检测基建 | `Platform` | 强烈推荐 | ⭐ 8.16k | 专为 AI Agent 打造的开源容器化浏览器沙箱与会话托管基础设施，提供开箱即用的浏览器 API 运行时。 |
| [**Robocorp RPA Framework**](https://github.com/robocorp/rpaframework) | 经典开源 RPA 与键鼠自动化 | `Framework` | 强烈推荐 | ⭐ 1.59k | 企业级开源 RPA 组件库集合，同时支持 Python 与 Robot Framework，提供完备的办公软件与业务系统自动化能力。 |
| [**Vercel Agent Browser**](https://github.com/vercel-labs/agent-browser) | 浏览器 MCP 与 Agent 协议 | `Tool` | 前沿追踪 | ⭐ 57.0k | Vercel Labs 专为 AI 编程代理设计的高性能 Rust 浏览器自动化 CLI，以极简上下文占用实现快速稳定的网页交互。 |
| [**Cua (Computer-Use Infrastructure)**](https://github.com/trycua/cua) | 桌面 Computer-Use 与多模态 GUI Agent | `Platform` | 前沿追踪 | ⭐ 37.3k | 面向 Computer-Use 2.0 的开源全栈基础设施，集跨操作系统沙箱、原生执行驱动与评测基准于一体。 |
| [**Nanobrowser**](https://github.com/nanobrowser/nanobrowser) | AI 浏览器代理与自适应工作流 | `Tool` | 前沿追踪 | ⭐ 14.7k | 开源本地优先的 Chrome 浏览器扩展型 AI 代理，直接在浏览器侧边栏自动化执行多步网页任务。 |
| [**Agent-S**](https://github.com/simular-ai/Agent-S) | 桌面 Computer-Use 与多模态 GUI Agent | `Framework` | 前沿追踪 | ⭐ 13.4k | 由 Simular AI 开源的自主桌面操作智能体框架，旨在让 AI 如人类般规划并执行跨操作系统复杂任务。 |
| [**Camoufox**](https://github.com/daijro/camoucat) | 浏览器沙箱与反检测基建 | `Tool` | 进阶扩展 | ⭐ 15.3k | 基于 Firefox 深度定制的开源反检测浏览器，在浏览器引擎源码层进行指纹仿真。 |
| [**TagUI**](https://github.com/aisingapore/TagUI) | 经典开源 RPA 与键鼠自动化 | `Tool` | 进阶扩展 | ⭐ 6.36k | 由 AI Singapore 发起的免费开源命令行数字流程自动化（RPA）工具，支持跨平台网页、桌面与命令行流程编排。 |
| [**Patchright**](https://github.com/Kaliiiiiiiiii-Vinyzu/patchright) | 浏览器沙箱与反检测基建 | `Tool` | 进阶扩展 | ⭐ 5.56k | 面向反检测场景打补丁的开源 Playwright 分支，在底层消除常见 CDP 自动化暴露特征。 |

<details><summary>📥 本分类预留更新槽位（7 项待追踪，点击展开）</summary>

- [ ] 原生强化学习 GUI 基础模型（如 UI-TARS、Seed-VL、Qwen-VL 后续代际）在长链路跨应用任务中的端到端成功率与推理延迟突破
- [ ] AI 浏览器接入协议标准化演进：Playwright MCP、Chrome DevTools MCP、Agent Skills 与 Snapshot+Ref 极简上下文方案的生态收敛
- [ ] Computer-Use 2.0 混合执行架构成熟度：代码/API、操作系统 UIA/无障碍树与纯视觉定位之间的动态自适应路由
- [ ] 面向高并发 Agent 的轻量级跨 OS 沙箱（macOS / Windows / Linux / 移动端云机）冷启动速度与单会话算力成本优化
- [ ] “探索一次、编译固化”范式演进：AI 代理自动探索业务流程后沉淀为可审计、零 Token 消耗的确定性 Playwright/YAML 脚本
- [ ] 网站侧反机器人策略与 Agent 合规授权协议（受控凭据托管、OAuth 代理与人机接管标准）的行业规范落地
- [ ] 端侧小参数视觉模型结合轻量化屏幕解析器（OmniParser 类工具）在本地离线隐私办公自动化场景的商业化普及

</details>

<a id="cat-04-sales-marketing-flows"></a>

### 04. 销售线索抓取、CRM 跟进与营销自动化（20 条）

> 聚焦 B2B/B2C 销售线索抓取、多源瀑布流富化、邮箱真实性校验、开源 CRM 客户资产沉淀、日程分流预约、邮件与社媒全渠道营销自动化以及 n8n 与 AI SDR 编排闭环，精选 22 个经核实的标杆开源项目、MCP 工具与实战模板库。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/04-sales-marketing-flows.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**Firecrawl**](https://github.com/firecrawl/firecrawl) | 线索抓取、瀑布流富化与数据清洗 | `GitHub Repo` | 必看核心 | ⭐ 225.1k | AI 原生网页数据基础设施，取代脆弱的 CSS 选择器与正则规则，使任何团队都能以极低成本复刻类似 Claygent 的企业深度背调与非结构化意图信号提取能力。 |
| [**Twenty CRM**](https://github.com/twentyhq/twenty) | 开源 CRM 与日程预约 | `GitHub Repo` | 必看核心 | ⭐ 62.9k | 新一代开源现代化 CRM（Salesforce/HubSpot 替代方案），基于 NestJS、React 与 PostgreSQL 构建，支持自定义数据对象、看板视图、权限体系与 AI 代理集成，适合追求数据主权与高扩展性的技术型增长团队。 |
| [**Cal.com**](https://github.com/calcom/cal.diy) | 开源 CRM 与日程预约 | `GitHub Repo` | 必看核心 | ⭐ 51.2k | 开发者优先的开源日程预约与会议路由基础设施（Calendly 开源替代），基于 Next.js、Prisma 与 PostgreSQL 构建，广泛用于将官网线索表单与外联回复无缝转化为销售 Demo 会议并自动归因至 CRM。 |
| [**Postiz**](https://github.com/gitroomhq/postiz-app) | 社媒矩阵与内容营销分发 | `GitHub Repo` | 必看核心 | ⭐ 44.7k | 面向 AI Agent 时代的开源全渠道社媒排期与增长自动化平台（Buffer/Hootsuite 开源替代），以 AGPL-3.0 协议开放完整核心能力，助力个人创作者与增长团队用工作流自动化运营多平台内容矩阵。 |
| [**Listmonk**](https://github.com/knadh/listmonk) | 邮件营销、培育与发信基础设施 | `GitHub Repo` | 必看核心 | ⭐ 24.9k | 极致轻量与高性能的开源自托管 Newsletter 及邮件列表管理系统（Mailchimp/Buttondown 开源替代），在单机低配环境下即可流畅支撑高吞吐批量广播与事务邮件触发。 |
| [**Postal**](https://github.com/postalserver/postal) | 邮件营销、培育与发信基础设施 | `GitHub Repo` | 必看核心 | ⭐ 17.0k | 功能完备的开源邮件投递与路由服务器（SendGrid/Mailgun/Postmark 自建替代），让技术团队彻底掌控底层发信队列、IP 声誉与投递遥测，大幅压降规模化营销邮件的第三方 Relay 成本。 |
| [**Mautic**](https://github.com/mautic/mautic) | 邮件营销、培育与发信基础设施 | `GitHub Repo` | 必看核心 | ⭐ 11.3k | 功能最全面的开源营销自动化引擎（HubSpot Marketing/Marketo 开源替代），覆盖入站线索捕获、自动化滴灌培育、客户行为追踪与多渠道活动编排，是构建完整私有化 MarTech 中台的核心组件。 |
| [**Apify Actors & Apify Store**](https://apify.com/store) | 线索抓取、瀑布流富化与数据清洗 | `Platform` | 必看核心 | — | 全球最大的云端网页采集与自动化微应用（Actors）生态平台，大幅降低多站点反爬维护成本，是绝大多数低代码获客流（n8n/Make/Clay）首选的外部公开数据源。 |
| [**Clay (Waterfall Enrichment & Claygent)**](https://www.clay.com) | 线索抓取、瀑布流富化与数据清洗 | `Platform` | 必看核心 | — | 现代 GTM 工程与 B2B 线索富化领域的商业架构标杆，以电子表格交互统合多供应商瀑布流补全、意图信号监控与 AI 深度背调，其「双计量 + 多源瀑布流」范式定义了当下开源替代方案的设计蓝图。 |
| [**Crawlee**](https://github.com/apify/crawlee) | 线索抓取、瀑布流富化与数据清洗 | `Framework` | 强烈推荐 | ⭐ 26.9k | Apify 开源的工业级爬虫底层框架，兼顾 HTTP 极速抓取与 Playwright/Puppeteer 渲染，是工程团队构建可控、高稳定、零平台抽成的自研垂类线索采集器的事实标准。 |
| [**Reacher Email Verifier**](https://github.com/reacherhq/check-if-email-exists) | 邮件营销、培育与发信基础设施 | `GitHub Repo` | 强烈推荐 | ⭐ 10.7k | 开源 Rust 邮箱真实性校验引擎，是自建线索清洗管道中保护发信域名信誉、将冷邮件硬退信率压低至 2% 以下的关键防线。 |
| [**Google Maps Scraper**](https://github.com/gosom/google-maps-scraper) | 线索抓取、瀑布流富化与数据清洗 | `Tool` | 强烈推荐 | ⭐ 9.04k | 专注本地商业与 SMB 线下服务商获客的高并发开源采集神器，特别适合跨境独立站服务商、本地 SEO 机构与 B2B 代理团队零抽成批量构建区域商户潜客池。 |
| [**EspoCRM**](https://github.com/espocrm/espocrm) | 开源 CRM 与日程预约 | `GitHub Repo` | 强烈推荐 | ⭐ 3.76k | 成熟稳健、功能完备的轻量级开源 CRM 套件（PHP + MySQL/MariaDB），涵盖线索、客户、商机、工单、邮件营销与报表管理，适合预算有限但需要开箱即用传统业务逻辑的中小企业与代运营团队。 |
| [**n8n Official Lead Generation & Sales Templates**](https://n8n.io/workflows?categories=Lead%20Generation) | 工作流编排与 AI SDR 自主外联 | `Template` | 强烈推荐 | — | n8n 官方维护的高复用销售与获客工作流模板库，提供经过社区实战检验的端到端蓝图，是快速验证自动化获客 MVP 与复用最佳编排模式的捷径。 |
| [**Apify MCP Server**](https://github.com/apify/apify-mcp-server) | 线索抓取、瀑布流富化与数据清洗 | `MCP Server` | 前沿追踪 | ⭐ 23.0k | 将整个 Apify 采集生态直接暴露给大语言模型与自主智能体的官方 MCP 服务，推动线索抓取从静态定时脚本向「按需自主调用工具的 AI 增长代理」演进。 |
| [**BillionMail**](https://github.com/Billionmail/BillionMail) | 邮件营销、培育与发信基础设施 | `GitHub Repo` | 前沿追踪 | ⭐ 16.6k | 2025–2026 年迅速走红的一体化开源自托管邮件服务器与营销系统，旨在消除传统「MTA + 前端营销工具」分离部署的运维门槛，适合中小团队零月费搭建完整私有发信与营销闭环。 |
| [**Fire Enrich**](https://github.com/firecrawl/fire-enrich) | 线索抓取、瀑布流富化与数据清洗 | `GitHub Repo` | 前沿追踪 | ⭐ 1.32k | 由 Firecrawl 团队推出的开源 AI 多智能体数据富化应用，直击 Clay 高昂月费痛点，演示了「开源表格交互 + 实时全网抓取 + BYOK 模型抽取」的新一代自建线索富化范式。 |
| [**AgentSDR**](https://github.com/Kandid-ai/AgentSDR) | 工作流编排与 AI SDR 自主外联 | `GitHub Repo` | 前沿追踪 | ⭐ 151 | 2025–2026 年代表性的开源多渠道 AI 销售开发代表（AI SDR）平台，旨在替代高额按席位收费的商业 AI SDR SaaS，将个性化序列触达与回复分类闭环完全收归私有部署。 |
| [**Mixpost**](https://github.com/inovector/mixpost) | 社媒矩阵与内容营销分发 | `GitHub Repo` | 进阶扩展 | ⭐ 4.09k | 隐私优先的开源自托管社媒管理平台，采用开源核心（MIT Lite）+ 商业 Pro 扩展模式，在多客户工作区治理与低资源部署体验上表现突出。 |
| [**Atomic CRM**](https://github.com/marmelab/atomic-crm) | 开源 CRM 与日程预约 | `GitHub Repo` | 进阶扩展 | ⭐ 1.53k | 面向全栈开发者的轻量级、高可定制开源 CRM 工具包，旨在以最小架构复杂度替代臃肿的企业级 CRM，适合独立开发者、咨询工作室或垂直 SaaS 团队将其作为可塑性极强的客户管理底座。 |

<details><summary>📥 本分类预留更新槽位（7 项待追踪，点击展开）</summary>

- [ ] MCP 协议驱动的 GTM 工具互操作标准：追踪 Twenty CRM、Postiz、Apify、Firecrawl 与 n8n 间基于 MCP 的端到端自主获客代理演进
- [ ] 开源版 Clay 电子表格与瀑布流富化引擎成熟度：持续关注 Fire Enrich、OpenGTM、Bricks 等项目在批量并发、多供应商路由与人工审核交互上的突破
- [ ] 多模态与全渠道 AI SDR 闭环：追踪 AgentSDR、OpenOutreach 等开源外联代理在邮件、LinkedIn、WhatsApp 及 AI 语音外呼上的合规落地与转化率基准
- [ ] 自托管发信基础设施的智能 IP 声誉自治：关注 Postal、BillionMail 与开源预热/黑名单监控工具的联动，降低冷启动投递进箱门槛
- [ ] 实时买方意图信号（Intent Signals）自动化捕获：追踪基于 GitHub Stars、招聘变更、融资公告与竞品评论监控的开源线索触发器
- [ ] 开源 CRM 原生工作流与 AI 副驾驶能力升级：持续跟踪 Twenty CRM、EspoCRM 与 Atomic CRM 的内置自动化编排及无代码数据建模进展
- [ ] 全球隐私合规与反垃圾邮件新规适配：追踪 Gmail/Yahoo/Microsoft 发信强认证政策、GDPR/CCPA 合规抓取与退订链路自动化审计工具

</details>

<a id="cat-05-support-ops-bots"></a>

### 05. AI 智能客服、工单分流与多渠道 IM 机器人（20 条）

> 系统梳理 2025–2026 年开源全渠道 AI 客服平台、企业工单分流系统、WhatsApp 与企微/飞书/钉钉多渠道 IM 机器人框架、OpenClaw 国内办公接入生态、RAG 知识库客服与 Agent 行为治理方案，助力快速落地高可用、合规可控的智能客服闭环。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/05-support-ops-bots.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**AstrBot**](https://github.com/AstrBotDevs/AstrBot) | 跨境与国内多渠道 IM 网关 | `Framework` | 必看核心 | ⭐ 49.0k | 一站式可扩展多渠道 AI Agent 机器人平台，原生覆盖 QQ、个人微信、公众号、企业微信、飞书、钉钉、Telegram 与 Slack，并深度集成 MCP 生态。 |
| [**Chatwoot**](https://github.com/chatwoot/chatwoot) | 全渠道客服与共享收件箱 | `Platform` | 必看核心 | ⭐ 42.1k | 头部开源全渠道客户互动与实时客服平台（Intercom/Zendesk 开源替代），统一承接 Web、Email、WhatsApp、Instagram、Telegram 等渠道并提供 Captain AI 与人工坐席协同。 |
| [**LangBot**](https://github.com/langbot-app/LangBot) | 跨境与国内多渠道 IM 网关 | `Framework` | 必看核心 | ⭐ 27.7k | 生产级跨平台 IM AI Agent 应用框架，兼顾国内办公生态与海外主流聊天工具，擅长将知识库、工作流与 Dify/Coze 智能体直接嵌入日常聊天群组。 |
| [**Botpress**](https://github.com/botpress/botpress) | 对话流构建与客服 Agent 治理 | `Framework` | 必看核心 | ⭐ 15.0k | 面向开发者的开源 LLM 对话机器人构建平台与集成中枢，结合可视化流程 Studio、代码扩展与丰富 Hub 连接器，广泛用于全渠道自动化客服构建。 |
| [**Evolution API**](https://github.com/evolution-foundation/evolution-api) | 跨境与国内多渠道 IM 网关 | `Tool` | 必看核心 | ⭐ 10.4k | 跨境出海 WhatsApp 自动化事实标准开源网关，打通非官方与官方双协议，一键串联 Chatwoot、Typebot、Dify 与大语言模型客服栈。 |
| [**Zammad**](https://github.com/zammad/zammad) | 全渠道客服与共享收件箱 | `Platform` | 必看核心 | ⭐ 6.24k | 成熟稳健的企业级开源 Helpdesk 与 IT 服务工单系统，是中大型 B2B 售后支持、工单自动分类与 SLA 闭环管理的核心开源底座。 |
| [**ChatGPT-on-WeChat (CowAgent)**](https://github.com/zhayujie/CowAgent) | 跨境与国内多渠道 IM 网关 | `Framework` | 强烈推荐 | ⭐ 48.6k | 经典开源多渠道 AI 助手并全面升级为自主智能体框架 CowAgent，覆盖微信生态、企微、飞书、钉钉与 QQ，支持多模态交互与长记忆任务执行。 |
| [**Rasa**](https://github.com/RasaHQ/rasa) | 对话流构建与客服 Agent 治理 | `Framework` | 强烈推荐 | ⭐ 21.4k | 老牌企业级开源对话式 AI 框架，依托 CALM 架构解决纯 Prompt 机器人在复杂流程办理、高合规金融与电信客服中容易跑偏的痛点。 |
| [**Typebot**](https://github.com/baptisteArno/typebot.io) | 对话流构建与客服 Agent 治理 | `Tool` | 强烈推荐 | ⭐ 10.8k | 可自托管的开源可视化对话流与交互式表单构建工具（Landbot 开源替代），以极低开发成本实现高转化售前引导与结构化客服分流。 |
| [**FreeScout (含官方 AiIntegration)**](https://github.com/freescout-help-desk/freescout) | 全渠道客服与共享收件箱 | `Platform` | 强烈推荐 | ⭐ 4.75k | 极轻量开源共享邮箱与客户工单系统（Help Scout 开源替代），以极低运维开销和原生多模型 AI 辅助模块深受独立站与中小团队青睐。 |
| [**OpenClaw-Docker-CN-IM**](https://github.com/justlovemaki/openclaw-china-docker) | OpenClaw 与企微/飞书/钉钉接入 | `Template` | 强烈推荐 | ⭐ 3.67k | 面向中国开发者与中小企业的 OpenClaw 一站式国内 IM 整合 Docker 镜像与 Compose 部署模板，开箱即用支持飞书、钉钉、企微与 QQ。 |
| [**Dify-on-WeChat**](https://github.com/hanfangyuan4396/dify-on-wechat) | 跨境与国内多渠道 IM 网关 | `GitHub Repo` | 强烈推荐 | ⭐ 2.81k | 将开源 LLMOps 平台 Dify 的知识库、Agent 与工作流快速桥接至微信、企业微信、公众号、飞书与钉钉的高频开源集成项目。 |
| [**OpenClaw**](https://github.com/openclaw/openclaw) | OpenClaw 与企微/飞书/钉钉接入 | `Framework` | 前沿追踪 | ⭐ 397.0k | 现象级跨平台开源自主 AI Agent 运行时（曾用名 Clawdbot/Moltbot），凭借官方与社区渠道插件成为企业通过飞书、钉钉、企微驱动自主执行型 Agent 的核心底座。 |
| [**Parlant**](https://github.com/emcie-co/parlant) | 对话流构建与客服 Agent 治理 | `Framework` | 前沿追踪 | ⭐ 18.4k | 专为生产级 B2C/B2B 客户体验（CX）Agent 打造的开源对话行为治理与对齐引擎，确保 AI 客服在复杂业务规则下严格守规、不乱承诺。 |
| [**PandaWiki**](https://github.com/chaitin/PandaWiki) | 知识库 RAG 客服与智能工单分流 | `Platform` | 前沿追踪 | ⭐ 10.7k | 长亭科技开源的 AI 驱动智能知识库与产品帮助中心系统，集文档协同创作、AI 语义检索与 7×24 智能问答客服于一体。 |
| [**OpenClaw-China**](https://github.com/BytePioneer-AI/openclaw-china) | OpenClaw 与企微/飞书/钉钉接入 | `GitHub Repo` | 前沿追踪 | ⭐ 3.93k | 专门针对国内办公协作生态优化的 OpenClaw 多渠道插件聚合包与连接网关，一站式打通飞书、钉钉、企业微信、QQ 与微信通道。 |
| [**Zammad AI**](https://github.com/it-at-m/zammad-ai) | 知识库 RAG 客服与智能工单分流 | `Workflow` | 前沿追踪 | ⭐ 30 | 德国慕尼黑市政 IT 团队开源的 Zammad GenAI 旁路集成架构，示范了大型组织通过事件驱动与 Qdrant RAG 落地工单自动分流的生产级范式。 |
| [**Zammad MCP Server**](https://github.com/openticketai/zammad-mcp-server) | 知识库 RAG 客服与智能工单分流 | `MCP Server` | 前沿追踪 | ⭐ 7 | 面向 Zammad 工单系统的标准 Model Context Protocol (MCP) 服务器，打通对话式 AI Agent 与后端工单流转系统的标准化工具调用链路。 |
| [**Frappe Helpdesk**](https://github.com/frappe/helpdesk) | 全渠道客服与共享收件箱 | `Platform` | 进阶扩展 | ⭐ 3.57k | Frappe 生态出品的 100% 开源现代客服工单台，主打清爽体验、SLA 自动化路由与 ERP/CRM 深度联动，适合重视业务上下文闭环的成长型企业。 |
| [**OpenMozi**](https://github.com/oujingzhou/openmozi) | OpenClaw 与企微/飞书/钉钉接入 | `Framework` | 进阶扩展 | ⭐ 187 | 轻量级类 OpenClaw 开源 AI 助手框架，主打国产大模型与国内主流企业 IM 长连接原生适配，适合轻量级内部答疑与工单触发场景。 |

<details><summary>📥 本分类预留更新槽位（6 项待追踪，点击展开）</summary>

- [ ] MCP 协议在主流工单系统（Chatwoot / Zammad / Frappe / Jira Service Management）中的标准化 Tool Schema 与权限审批演进
- [ ] 实时全双工语音与视频多模态 AI 客服（WebRTC + 端到端语音模型）在电话呼叫中心与售后排障中的开源替代方案
- [ ] 企微官方 AI 机器人、飞书卡片流式交互与 Meta WhatsApp Cloud API 新规下的零封号官方长连接接入实践
- [ ] 面向高合规行业（金融、医疗、跨境电商）的 Agent 行为护栏、防越权策略验证与自动化红队评测框架
- [ ] 从“回答问题”走向“端到端工单自愈”：客服 Agent 结合数据库只读查询、订单退款审批与运维自动化执行的闭环架构
- [ ] 已解决历史工单自动脱敏、反哺知识库切片更新与 RAG 幻觉率持续监控（LLMOps for CX）的开源工具链

</details>

<a id="cat-06-finance-hr-backoffice"></a>

### 06. 财务发票对账、HR 简历筛选与企业后台自动化（21 条）

> 聚焦企业财务与 HR/行政后台开源自动化全栈生态，涵盖发票 OCR 归档与 AI 解析（Paperless-ngx/AI/GPT、Docling、Invoice2data）、开票与复式记账 ERP（Invoice Ninja、Actual Budget、Firefly III、Midday、Bigcapital、Odoo、ERPNext）、开源电子签（DocuSeal、Documenso）、AI 简历筛选与面试排期（Resume Matcher、Hirepanel、Frappe HR、Horilla、Cal.com）以及 2025-2026 前沿财务文档 MCP Server 生态。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/06-finance-hr-backoffice.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**Docling**](https://github.com/docling-project/docling) | 发票文档归档与 OCR | `Framework` | 必看核心 | ⭐ 72.5k | 面向生成式 AI 管线的开源文档解析与转换工具包，可将 PDF、DOCX、PPTX 与扫描件精准提取为结构化数据与表格。 |
| [**Odoo**](https://github.com/odoo/odoo) | 开源 ERP 与企业后台中枢 | `Platform` | 必看核心 | ⭐ 56.7k | 全球装机量领先的模块化开源企业 ERP 平台，原生涵盖财务会计、发票核销、采购应付、员工报销、HR 招聘与 CRM 全流程。 |
| [**Paperless-ngx**](https://github.com/paperless-ngx/paperless-ngx) | 发票文档归档与 OCR | `Platform` | 必看核心 | ⭐ 50.0k | 社区驱动的头部开源文档管理系统（DMS），通过内置 OCR 将纸质单据、PDF 发票、合同与收据批量数字化并建立全文可检索档案库。 |
| [**Actual Budget**](https://github.com/actualbudget/actual) | 开票、记账与财务对账 | `Tool` | 必看核心 | ⭐ 31.1k | 本地优先（Local-First）的开源信封预算与现金流管理应用，兼具极速交互与可编程对账能力，适合轻量团队资金池与预算管控。 |
| [**Resume Matcher**](https://github.com/srbhr/Resume-Matcher) | HR 简历筛选、ATS 与面试排期 | `GitHub Repo` | 必看核心 | ⭐ 29.8k | 开源 AI 简历解析与 ATS 岗位匹配引擎，通过语义对齐与关键词差距分析将候选人简历与职位描述（JD）高效结构化比对。 |
| [**Firefly III**](https://github.com/firefly-iii/firefly-iii) | 开票、记账与财务对账 | `Platform` | 必看核心 | ⭐ 25.6k | 基于复式记账法的自托管开源财务管理器，支持多账户流转、预算控制、周期性账单与规则驱动的自动记账对账。 |
| [**DocuSeal**](https://github.com/docusealco/docuseal) | 开源电子签与合同审批 | `Platform` | 必看核心 | ⭐ 19.4k | DocuSign 的头部开源自托管替代方案，提供高颜值、轻量级 PDF 表单创建、在线填写与防篡改数字电子签署平台。 |
| [**Invoice Ninja**](https://github.com/invoiceninja/invoiceninja) | 开票、记账与财务对账 | `Platform` | 必看核心 | ⭐ 10.8k | 基于 Laravel 构建的自托管开票、报价、项目工时追踪与费用报销套件，广泛应用于中小企业与自由职业者的应收账款自动化。 |
| [**Frappe HR (HRMS)**](https://github.com/frappe/hrms) | HR 简历筛选、ATS 与面试排期 | `Platform` | 必看核心 | ⭐ 9.35k | 基于 Frappe 框架的企业级开源人力资源管理系统，提供从招聘流程（ATS）到薪酬财务入账的一体化 HR 后台底座。 |
| [**Paperless-AI**](https://github.com/clusterzx/paperless-ai) | 发票文档归档与 OCR | `Tool` | 必看核心 | ⭐ 6.35k | 面向 Paperless-ngx 的下一代 AI 伴侣与智能档案系统，自动完成发票/单据命名、标签分类、往来单位识别，并支持对全库档案进行 RAG 对话检索。 |
| [**ERPNext**](https://github.com/frappe/erpnext) | 开源 ERP 与企业后台中枢 | `Platform` | 强烈推荐 | ⭐ 42.6k | 基于 Frappe 框架构建的全开源企业级 ERP 系统，提供完整财务总账、发票对账、采购库存与项目管理能力。 |
| [**Documenso**](https://github.com/documenso/documenso) | 开源电子签与合同审批 | `Platform` | 强烈推荐 | ⭐ 16.2k | 主打透明信任与隐私优先的开源电子签名基础设施，面向注重合规审计与自定义集成能力的企业法务与 HR 场景。 |
| [**Bigcapital**](https://github.com/bigcapitalhq/bigcapital) | 开票、记账与财务对账 | `Platform` | 强烈推荐 | ⭐ 4.36k | 面向中小企业的开源自托管复式会计与财务报表平台，定位为 QuickBooks 与 Xero 的现代化开源替代方案。 |
| [**Paperless-GPT**](https://github.com/icereed/paperless-gpt) | 发票文档归档与 OCR | `Tool` | 强烈推荐 | ⭐ 2.93k | 基于 LLM 与多模态视觉 OCR 的 Paperless-ngx 自动化增强层，提供可视化 Prompt 编排与文档智能关联能力，大幅提升复杂票据识别效果。 |
| [**Horilla HRMS**](https://github.com/horilla/horilla-hr) | HR 简历筛选、ATS 与面试排期 | `Platform` | 强烈推荐 | ⭐ 1.59k | 基于 Django 构建的全功能开源 HRMS，内置可视化招聘看板、候选人管道、入职、考勤、请假、资产与发薪模块。 |
| [**Midday**](https://github.com/midday-ai/midday) | 开票、记账与财务对账 | `Platform` | 前沿追踪 | ⭐ 15.2k | 面向中小微团队与独立开发者的现代化开源财务中枢，融合开票、工时、收据智能收件箱、流水自动对账与嵌入式 AI 财务问答。 |
| [**Hirepanel**](https://github.com/punit2911/Hirepanel) | HR 简历筛选、ATS 与面试排期 | `Workflow` | 前沿追踪 | ⭐ 165 | 2025-2026 新一代本地化多智能体 AI 简历筛选系统，主打证据溯源评分、防注入安全防护与人机协同招聘审批。 |
| [**Paperless-ngx MCP Server**](https://github.com/baruchiro/paperless-mcp) | 财务与文档 AI Agent MCP 生态 | `MCP Server` | 前沿追踪 | ⭐ 163 | 将 Paperless-ngx 票据与合同档案库接入 Model Context Protocol 的开源 MCP Server，让 AI Agent 直接检索、归纳与批量整理企业文档。 |
| [**Actual Budget MCP Server**](https://github.com/agigante80/actual-mcp-server) | 财务与文档 AI Agent MCP 生态 | `MCP Server` | 前沿追踪 | ⭐ 95 | 面向 Actual Budget 的高完备度 MCP Server，使 AI 助手能够通过自然语言深度查询交易流水、核对预算并编排分类规则。 |
| [**Firefly III MCP Server**](https://github.com/etnperlong/firefly-iii-mcp) | 财务与文档 AI Agent MCP 生态 | `MCP Server` | 前沿追踪 | ⭐ 91 | 连接 Firefly III 复式记账系统与大模型客户端的开源 MCP Server，支持对话式账户查询、交易分类核验与预算跟踪。 |
| [**Invoice2data**](https://github.com/invoice-x/invoice2data) | 发票文档归档与 OCR | `Tool` | 进阶扩展 | ⭐ 2.27k | 经典的开源 Python 发票抽取库与命令行工具，通过可扩展模板规则从结构相对固定的 PDF 商业发票中快速提取金额、税率与往来信息。 |

<details><summary>📥 本分类预留更新槽位（7 项待追踪，点击展开）</summary>

- [ ] 数电票与各国电子发票（e-Invoicing / PEPPOL / UBL）原生解析与税务合规直连插件演进
- [ ] Open Banking（GoCardless/Plaid/银行直连）自动化流水拉取与多币种智能核销对账方案
- [ ] 本地化轻量化视觉大模型（VLM）替代云端 API 实现财务票据与合同零出域 OCR 抽取
- [ ] ERP 与财务账本 MCP Server 的细粒度 RBAC 权限治理、写操作审批流与完整审计追踪标准
- [ ] AI 简历筛选反算法偏见、可解释原文引证机制与 EU AI Act 等全球招聘合规框架适配
- [ ] 基于多智能体（Multi-Agent）的自动化月结关账（Close-the-Books）与异常交易风控预警实践
- [ ] n8n / Dify 社区企业级后台自动化蓝图（AP 应付三单匹配、HR 入离职全周期编排）持续沉淀与版本维护

</details>

<a id="cat-07-data-etl-monitoring"></a>

### 07. 数据采集 ETL、网页变更监控与自动报表告警（20 条）

> 覆盖非结构化网页变更监控、热点信息聚合、现代轻量化与分布式 ETL 管道编排、开源 BI 自动报表生成、服务拨测与 AIOps 告警降噪，以及多渠道自托管推送网关的全链路开源自动化技术栈。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/07-data-etl-monitoring.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**Uptime Kuma**](https://github.com/louislam/uptime-kuma) | 服务拨测、管道观测与 AIOps 告警 | `Tool` | 必看核心 | ⭐ 96.0k | 颜值与功能兼备的自托管服务可用性监控工具，支持 HTTP(s)、TCP、Ping、DNS、Docker 容器与 Push 心跳拨测，并自带公开状态页与丰富告警通道。 |
| [**Metabase**](https://github.com/metabase/metabase) | 开源 BI 与自动报表推送 | `Platform` | 必看核心 | ⭐ 51.2k | 主打开箱即用与自助式探索的开源 BI 平台，兼具友好的业务可视化查询、定时自动报表订阅及异常阈值告警，最适合快速搭建商业数据看板。 |
| [**RSSHub**](https://github.com/DIYgod/RSSHub) | 网页变更监控与信息聚合 | `Tool` | 必看核心 | ⭐ 47.9k | 开源“万物皆可 RSS”生成器，通过社区驱动的海量路由适配器，将无订阅源的网页与平台转化为标准信息流，是自动化信息采集的基础设施。 |
| [**changedetection.io**](https://github.com/dgtlmoon/changedetection.io) | 网页变更监控与信息聚合 | `Tool` | 必看核心 | ⭐ 36.7k | 最受欢迎的自托管开源网页变更检测、价格追踪与内容异动监控平台，支持可视化元素选择、Playwright 渲染与精细 Diff 告警。 |
| [**Airbyte**](https://github.com/airbytehq/airbyte) | 数据采集与现代 ETL 编排 | `Platform` | 必看核心 | ⭐ 22.6k | 开源数据集成（EL）领域事实标准平台，以海量预置连接器与可视化管理界面著称，帮助团队快速将分散的业务系统数据同步至数据仓库或数据湖。 |
| [**dlt (data load tool)**](https://github.com/dlt-hub/dlt) | 数据采集与现代 ETL 编排 | `Framework` | 必看核心 | ⭐ 6.26k | 代码优先（Code-first）的 Python 原生数据加载框架，将杂乱的 REST API、网页抓取 JSON 或文件零基础设施开销地转化为结构化数仓表。 |
| [**Apache Superset**](https://github.com/apache/superset) | 开源 BI 与自动报表推送 | `Platform` | 强烈推荐 | ⭐ 76.2k | 企业级开源数据探索、多维大屏可视化与定时报表调度平台，支持几乎所有主流 SQL 引擎，适合数据团队构建高定制、无席位费限制的分析中台。 |
| [**ntfy**](https://github.com/binwiederhier/ntfy) | 多渠道通知与自托管推送网关 | `Tool` | 强烈推荐 | ⭐ 36.4k | 基于简单 HTTP 请求的开源发布-订阅推送通知服务，以极致零门槛集成体验成为运维脚本、网页监控与个人自动化告警的首选触达端。 |
| [**Apprise**](https://github.com/caronc/apprise) | 多渠道通知与自托管推送网关 | `Tool` | 强烈推荐 | ⭐ 18.3k | 统一的多渠道消息推送库、CLI 工具与网关引擎，让任意采集脚本、ETL 管道或监控系统无需逐个适配第三方 SDK 即可一次对接 80+ 通知服务。 |
| [**Gotify**](https://github.com/gotify/server) | 多渠道通知与自托管推送网关 | `Tool` | 强烈推荐 | ⭐ 16.6k | 完全私有化的自托管实时消息推送服务器，通过轻量 REST API 发送告警并经 WebSocket 实时推送至 Web 与移动端，保障内网监控数据绝对自主可控。 |
| [**Healthchecks**](https://github.com/healthchecks/healthchecks) | 服务拨测、管道观测与 AIOps 告警 | `Tool` | 强烈推荐 | ⭐ 10.7k | 开源定时任务（Cron）与后台 ETL 作业心跳监控平台，确保数据同步、备份与报表生成任务按时成功执行，并在异常超时或静默宕机时第一时间报警。 |
| [**Evidence**](https://github.com/evidence-dev/evidence) | 开源 BI 与自动报表推送 | `Framework` | 强烈推荐 | ⭐ 7.24k | 代码驱动的现代开源商业智能与数据叙事框架，用 Markdown + SQL 构建版本化、可自动定时编译发布的高性能交互式数据报表站点。 |
| [**Crawl4AI**](https://github.com/unclecode/crawl4ai) | 数据采集与现代 ETL 编排 | `Framework` | 前沿追踪 | ⭐ 89.5k | 面向 AI 与现代数据工程的开源异步网页爬取与提取框架，兼顾无头浏览器动态渲染性能与面向大模型的高信噪比结构化输出。 |
| [**TrendRadar**](https://github.com/sansan0/TrendRadar) | 网页变更监控与信息聚合 | `Tool` | 前沿追踪 | ⭐ 64.9k | AI 驱动的跨平台热点舆情与 RSS 监控推送助手，支持关键词精准过滤、趋势聚合摘要与多渠道定时播报，适合商业情报与热点追踪。 |
| [**Keep**](https://github.com/keephq/keep) | 服务拨测、管道观测与 AIOps 告警 | `Platform` | 前沿追踪 | ⭐ 12.7k | 开源 AIOps 与统一告警编排平台，专门解决多监控源告警风暴与割裂问题，实现告警去重降噪、数据自动丰富与分级自动化响应。 |
| [**Elementary**](https://github.com/elementary-data/elementary) | 服务拨测、管道观测与 AIOps 告警 | `Framework` | 前沿追踪 | ⭐ 2.46k | dbt 原生开源数据可观测性与自动数据质量监控平台，帮助数据团队实时发现 ETL 脏数据、Schema 漂移与指标异常，并自动分发质量告警报表。 |
| [**Bruin**](https://github.com/bruin-data/bruin) | 数据采集与现代 ETL 编排 | `Tool` | 前沿追踪 | ⭐ 1.84k | 新兴全栈开源数据工程 CLI 工具，统一数据摄取（EL）、转换（T）与数据质量测试，让开发团队像管理普通代码一样维护整条 ETL 管道。 |
| [**Huginn**](https://github.com/huginn/huginn) | 网页变更监控与信息聚合 | `Platform` | 进阶扩展 | ⭐ 50.9k | 经典自托管事件驱动自动化 Agent 平台，能够定时抓取网页、解析数据、监控关键词变化并在满足自定义条件时触发邮件或 Webhook 动作。 |
| [**Apache SeaTunnel**](https://github.com/apache/seatunnel) | 数据采集与现代 ETL 编排 | `Framework` | 进阶扩展 | ⭐ 9.92k | 企业级分布式高性能批流一体数据同步框架，专为大规模异构数据库、数据湖与实时流平台之间的数据高速搬运与容错同步打造。 |
| [**webchanges**](https://github.com/mborsetti/webchanges) | 网页变更监控与信息聚合 | `Tool` | 进阶扩展 | ⭐ 53 | 轻量级 Python 命令行网页与命令输出变更监控工具，无需重型数据库或 Web 服务，极适合配合 Cron 或 GitHub Actions 运行低成本定时巡检。 |

<details><summary>📥 本分类预留更新槽位（7 项待追踪，点击展开）</summary>

- [ ] MCP 原生监控与 Agent 双向交互：跟踪 changedetection.io、Metabase、TrendRadar 等 MCP Server 在多 Agent 自动巡检与根因问答中的标准化演进
- [ ] 多模态视觉变更检测：关注基于视觉大模型（VLM）的页面截图语义比对方案，解决 Canvas、反爬混淆及动态广告导致的传统 DOM Diff 误报问题
- [ ] “零数仓”边缘轻量分析栈：持续追踪 dlt + DuckDB + Evidence 在单机 VPS / GitHub Actions 中实现近零成本自动采集与静态周报发布的最佳实践
- [ ] AI 驱动的自适应爬虫自愈（Self-Healing Scrapers）：追踪 Firecrawl /agent、Crawl4AI 等在目标网页改版后自动修复提取 Schema 的工程落地
- [ ] AIOps 告警自愈闭环：跟踪 Keep 与 Kestra 深度联动，实现告警触发后自动执行诊断脚本、数据回补或容器重启的自治运维工作流
- [ ] 数据契约（Data Contracts）与实时可观测性：关注 Elementary 与 Bruin 在 Schema 漂移拦截、行级质量阈值告警与 CI/CD 数据门禁上的演进
- [ ] 开源商业化协议变动与替代方案：持续追踪 Airbyte 等核心 ETL 工具的开源许可策略变化，以及 Apache 2.0/MIT 许可替代生态的成熟度

</details>

<a id="cat-08-mcp-automation-hub"></a>

### 08. 自动化必备 MCP Servers 与 Agent Skills 生态（19 条）

> 系统梳理 2025–2026 打通业务系统与企业自动化的核心 MCP Servers 与 Agent Skills 生态，涵盖官方基座与注册表、iPaaS 聚合平台、研发/办公/数据库原生 MCP、浏览器无 API 兜底以及 Agent Skills 开放标准与全栈开发框架，助力构建低成本、高可靠的“MCP 连接 + Skills 编排”生产级自动化底座。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/08-mcp-automation-hub.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**Anthropic Official Skills**](https://github.com/anthropics/skills) | Agent Skills 生态与开发框架 | `Agent Skill` | 必看核心 | ⭐ 213.2k | Anthropic 官方维护的 Agent Skills 核心开源仓库，集中展示如何用轻量 `SKILL.md` 搭配可执行脚本，稳定交付复杂办公文档处理与多步业务自动化。 |
| [**Awesome MCP Servers**](https://github.com/punkpeye/awesome-mcp-servers) | 官方基座与发现生态 | `Awesome List` | 必看核心 | ⭐ 99.7k | 社区驱动的全景式 MCP Servers 精选索引库，系统收录覆盖数据库、云设施、CRM、客服、浏览器与开发者工具的数千个生产级及实验性 MCP 实现。 |
| [**Model Context Protocol Reference Servers**](https://github.com/modelcontextprotocol/servers) | 官方基座与发现生态 | `GitHub Repo` | 必看核心 | ⭐ 93.3k | MCP 协议指导小组维护的官方参考服务器集合，集中示范如何基于官方 TypeScript 与 Python SDK 构建安全、标准化的本地及远端工具集成。 |
| [**GitHub MCP Server**](https://github.com/github/github-mcp-server) | 核心业务与研发协作 MCP | `MCP Server` | 必看核心 | ⭐ 35.6k | GitHub 官方开源的 Go 实现 MCP Server，是研发自动化、CI/CD 故障自愈、开源社区 Issue 运营与跨仓库代码协同的核心连接组件。 |
| [**Composio (MCP Integration Layer)**](https://github.com/ComposioHQ/composio) | iPaaS 与跨应用聚合平台 | `Platform` | 必看核心 | ⭐ 31.8k | 专为 AI Agent 打造的开源及云端一体化工具集成层与统一 MCP 网关，解决多租户 SaaS 鉴权、会话隔离与大规模工具动态检索难题。 |
| [**FastMCP**](https://github.com/PrefectHQ/fastmcp) | Agent Skills 生态与开发框架 | `Framework` | 必看核心 | ⭐ 29.2k | 由 Prefect 维护的高层次 Python MCP 全栈框架，屏蔽底层 JSON-RPC 与传输层样板代码，让团队以极低工程成本将自有业务系统封装为可鉴权、可组合的私有 MCP 服务。 |
| [**Model Context Protocol Official Registry**](https://github.com/modelcontextprotocol/registry) | 官方基座与发现生态 | `Platform` | 必看核心 | ⭐ 7.61k | MCP 官方开源服务注册表与发现协议仓库，用于统一发布、检索、校验与治理各类公私域 MCP Servers，是企业管控 Agent 工具接入的核心基础设施。 |
| [**Notion MCP Server (Remote & Open Source)**](https://developers.notion.com/docs/mcp) | 核心业务与研发协作 MCP | `MCP Server` | 必看核心 | ⭐ 4.76k | Notion 官方提供的知识库与数据库 MCP 方案，让 AI Agent 高效执行工作区语义检索、Markdown 页面编辑、Database 属性更新与评论协作。 |
| [**Postgres MCP Pro**](https://github.com/crystaldba/postgres-mcp) | 数据库、办公套件与无 API 兜底 | `MCP Server` | 必看核心 | ⭐ 3.57k | Crystal DBA 开源的企业级 PostgreSQL MCP Server，为数据分析 Agent 与后端自动化提供安全受控的 SQL 执行、性能诊断与索引调优能力。 |
| [**Lark / Feishu OpenAPI MCP**](https://github.com/larksuite/lark-openapi-mcp) | 核心业务与研发协作 MCP | `MCP Server` | 必看核心 | ⭐ 898 | 飞书 / Lark 官方开源的 OpenAPI MCP Server，打通国内最核心的企业办公协同底座，让 AI Agent 端到端自动处理多维表格 CRM、文档沉淀、消息通知与会议排期。 |
| [**Zapier MCP**](https://zapier.com/mcp) | iPaaS 与跨应用聚合平台 | `Platform` | 必看核心 | ⭐ 478 | Zapier 官方托管的远程 MCP 服务，让任意 MCP 兼容 AI 客户端免代码、免运维接入海量商业 SaaS 动作与跨应用工作流，极大缩短自动化 PoC 验证周期。 |
| [**Agent Skills Open Standard (agentskills.io)**](https://agentskills.io) | Agent Skills 生态与开发框架 | `Guide` | 必看核心 | — | 定义跨平台 AI Agent 技能封装的开放规范，明确划分“MCP 负责工具连接、Skills 负责流程专家知识”的现代分层架构，彻底解决海量提示词与工具撑爆上下文难题。 |
| [**Awesome Claude Skills**](https://github.com/ComposioHQ/awesome-claude-skills) | Agent Skills 生态与开发框架 | `Awesome List` | 强烈推荐 | ⭐ 82.4k | 社区最活跃的 Agent Skills 与插件精选导航库，持续收录面向 Claude Code 及兼容 Open Standard 宿主的实用商业自动化技能与 MCP 组合模板。 |
| [**Google Workspace MCP (Gmail & Calendar)**](https://github.com/taylorwilsdon/google_workspace_mcp) | 数据库、办公套件与无 API 兜底 | `MCP Server` | 强烈推荐 | ⭐ 3.71k | 高活跃度开源 Google Workspace 全家桶 MCP Server，补齐 Gmail 自动化客诉/线索分诊、日历智能调度与表格同步等个人及出海商业办公核心环节。 |
| [**Supabase MCP**](https://github.com/supabase/mcp) | 数据库、办公套件与无 API 兜底 | `MCP Server` | 强烈推荐 | ⭐ 3.08k | Supabase 官方开源及托管的 MCP Server，将 Postgres 数据库、鉴权存储与边缘函数全链路暴露给 AI 助手，实现全栈项目自动化运维与数据洞察。 |
| [**Slack Official MCP & Skills Plugin**](https://github.com/slackapi/slack-skills-plugin) | 核心业务与研发协作 MCP | `MCP Server` | 强烈推荐 | ⭐ 187 | Slack 官方推出的 MCP 与 Agent Skills 套件，在企业合规审批框架内赋予 AI 频道消息检索、发送通知、读取 Canvas 与协作文件等高频协同自动化能力。 |
| [**Linear MCP Server**](https://linear.app/docs/mcp) | 核心业务与研发协作 MCP | `MCP Server` | 强烈推荐 | — | Linear 官方集中托管的远程 MCP 服务，使研发与运营 Agent 在终端或 IDE 内直接检索、创建和流转 Issue、Projects、Cycles 与评论上下文。 |
| [**Make MCP Server**](https://www.make.com/en/help/app/model-context-protocol) | iPaaS 与跨应用聚合平台 | `Platform` | 强烈推荐 | — | Make 官方托管的云端 MCP Server，允许 Claude、ChatGPT、Cursor 等 AI 宿主直接触发 Make 自动化场景、管理 Webhook、数据存储与团队资源。 |
| [**mcp-use**](https://github.com/mcp-use/mcp-use) | Agent Skills 生态与开发框架 | `Framework` | 前沿追踪 | ⭐ 11.1k | 构建在官方 MCP SDK 之上的全栈框架，打通后端工具执行与对话内交互式前端微应用（MCP Apps），为“人机协同审批、表单确认与可视化看板”商业自动化开辟新范式。 |

<details><summary>📥 本分类预留更新槽位（7 项待追踪，点击展开）</summary>

- [ ] MCP OAuth 2.1 企业级联邦鉴权（SSO/RBAC）与细粒度策略审计网关的标准化落地
- [ ] MCP Apps 交互式 UI 协议（Chat 内直接渲染审批表单与可视化面板）的跨宿主互通演进
- [ ] 国产协同与 ERP 生态（钉钉、企业微信、金蝶、用友、影刀等）官方 Remote MCP 与 Skills 插件扩展
- [ ] Agent Skills 跨平台安全沙箱、依赖签名验证与供应链防投毒（Supply Chain Security）治理体系
- [ ] 超大规模工具集（1,000+ Tools）的动态语义路由（Tool Search）与极简 Token 压缩协议
- [ ] 面向长周期异步自动化任务（小时级/天级审批与批处理）的 MCP 异步回调与断点续跑规范
- [ ] 垂直行业“私有化 MCP + 可复用商业 Agent Skills”打包分发与按结果计费市场（Marketplace）演进

</details>

<a id="cat-09-local-private-deploy"></a>

### 09. 企业私有化部署、模型网关与低成本自托管栈（21 条）

> 聚焦企业私有化 AI 落地与中小团队极致降本增效，全面梳理从边缘零信任穿透、自动 HTTPS 反代、低成本自托管 PaaS、开源密钥托管、本地/集群 LLM 推理引擎到多模型统一网关与计费分发的完整开源基础设施栈。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/09-local-private-deploy.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**Ollama**](https://github.com/ollama/ollama) | 私有化推理与交互层 | `Tool` | 必看核心 | ⭐ 191.8k | 本地与单机大模型运行的事实标准工具，以类似 Docker 的命令行体验管理并运行开源 LLM 与多模态模型。 |
| [**vLLM**](https://github.com/vllm-project/vllm) | 私有化推理与交互层 | `Framework` | 必看核心 | ⭐ 99.8k | 企业生产级高吞吐大模型推理与服务引擎，专为团队共享 GPU 服务器与多并发推理集群打造。 |
| [**Caddy**](https://github.com/caddyserver/caddy) | 反向代理与零信任穿透 | `Tool` | 必看核心 | ⭐ 80.6k | 以默认自动 HTTPS 与极简配置闻名的现代开源 Web 服务器与反向代理工具，深受低运维成本自托管团队青睐。 |
| [**Coolify**](https://github.com/coollabsio/coolify) | 自托管 PaaS 与容器运维 | `Platform` | 必看核心 | ⭐ 68.8k | 开源自托管 PaaS 领军平台，将任意廉价 VPS 或裸金属服务器变成媲美 Vercel、Heroku、Netlify 的私有云应用托管中心。 |
| [**LiteLLM**](https://github.com/BerriAI/litellm) | 模型网关与统一路由 | `Framework` | 必看核心 | ⭐ 66.3k | 开源 Python SDK 与企业级 LLM 代理网关，将 OpenAI、Anthropic、Gemini、AWS Bedrock、Vertex AI 及本地 Ollama/vLLM 统一封装为标准 OpenAI 协议接口。 |
| [**Traefik**](https://github.com/traefik/traefik) | 反向代理与零信任穿透 | `Tool` | 必看核心 | ⭐ 66.2k | 云原生动态反向代理与边缘负载均衡器，专为 Docker 容器与微服务架构的自动化路由及 SSL 管理而生。 |
| [**New API**](https://github.com/QuantumNous/new-api) | 模型网关与统一路由 | `GitHub Repo` | 必看核心 | ⭐ 54.4k | 新一代开源 AI 模型接口聚合与商业分发管理系统，支持将多家大模型供应商 API 统一聚合、二次分发、按 Token 精准计费与额度管控。 |
| [**Tailscale**](https://tailscale.com) | 反向代理与零信任穿透 | `Platform` | 必看核心 | ⭐ 41.9k | 基于 WireGuard 的零配置 Mesh VPN 与零信任组网平台，免公网 IP 安全互联多地服务器、办公内网与私有模型推理节点。 |
| [**Dokploy**](https://github.com/Dokploy/dokploy) | 自托管 PaaS 与容器运维 | `Platform` | 必看核心 | ⭐ 39.3k | 高速崛起的现代轻量级开源 PaaS 与容器编排平台，在极简开发体验与底层 Docker Compose/Swarm 控制力间取得绝佳平衡。 |
| [**Infisical**](https://github.com/Infisical/infisical) | 密钥安全与私有 AI 模板 | `Platform` | 必看核心 | ⭐ 34.6k | 面向开发与运维团队的开源密钥、环境变量与证书集中管理平台，统一守护大模型 API Key 与数据库核心凭据。 |
| [**Cloudflare Tunnel (cloudflared)**](https://github.com/cloudflare/cloudflared) | 反向代理与零信任穿透 | `Tool` | 必看核心 | ⭐ 17.1k | Cloudflare 官方开源内网穿透守护进程，零服务器带宽成本安全暴露家庭实验室与企业内网私有化应用。 |
| [**OpenRouter**](https://openrouter.ai) | 模型网关与统一路由 | `Platform` | 必看核心 | — | 行业主流的托管式大模型统一路由与聚合市场平台，通过单一 OpenAI 兼容端点无缝路由至全球 700+ 商用与开源模型供应商。 |
| [**Open WebUI**](https://github.com/open-webui/open-webui) | 私有化推理与交互层 | `GitHub Repo` | 强烈推荐 | ⭐ 162.4k | 功能完备的自托管 AI 对话与知识库门户前端，让企业非技术成员通过浏览器安全使用私有化部署的大模型能力。 |
| [**llama.cpp**](https://github.com/ggml-org/llama.cpp) | 私有化推理与交互层 | `GitHub Repo` | 强烈推荐 | ⭐ 141.1k | 开源本地与边缘端大模型推理的底层基石库（原 ggerganov/llama.cpp），赋能极端资源受限环境下的高性能模型运行。 |
| [**Portainer**](https://github.com/portainer/portainer) | 自托管 PaaS 与容器运维 | `Tool` | 强烈推荐 | ⭐ 39.1k | 久经考验的企业级轻量容器可视化管理面板，统一纳管单机 Docker、Swarm、Podman 及 Kubernetes 运行时环境。 |
| [**One API**](https://github.com/songquanpeng/one-api) | 模型网关与统一路由 | `GitHub Repo` | 强烈推荐 | ⭐ 37.6k | 经典的开源大模型 API 管理与二次分发系统，通过标准 OpenAI 接口统一纳管 OpenAI、Claude、Gemini、DeepSeek 等数十家主流与本地模型渠道。 |
| [**SGLang**](https://github.com/sgl-project/sglang) | 私有化推理与交互层 | `Framework` | 前沿追踪 | ⭐ 40.3k | 面向复杂 Agent 工作流与结构化输出优化的高性能 LLM/VLM 服务框架，深度释放数据中心 GPU 推理吞吐。 |
| [**Pangolin**](https://github.com/fosrl/pangolin) | 反向代理与零信任穿透 | `GitHub Repo` | 前沿追踪 | ⭐ 24.4k | 开源、身份感知的隧道反向代理与自托管 VPN 网关，免开本地端口穿透 CGNAT 且保留 100% 流量隐私控制权。 |
| [**Komodo**](https://github.com/moghtech/komodo) | 自托管 PaaS 与容器运维 | `GitHub Repo` | 前沿追踪 | ⭐ 13.3k | 基于 Rust 构建的高性能多服务器构建与容器生命周期管理平台，面向需要轻量化管理分布式机群的进阶团队。 |
| [**Bifrost**](https://github.com/maximhq/bifrost) | 模型网关与统一路由 | `GitHub Repo` | 前沿追踪 | ⭐ 10.7k | 面向高吞吐、超低延迟场景打造的新一代 Go 语言开源 AI 网关，集大模型路由、MCP 协议代理、语义缓存与虚拟 Key 管理于一体。 |
| [**OpenBao**](https://github.com/openbao/openbao) | 密钥安全与私有 AI 模板 | `Tool` | 进阶扩展 | ⭐ 9.89k | Linux 基金会 OpenSSF 托管的 HashiCorp Vault 完全开源分支，提供无商业授权限制的基础设施级密钥引擎与动态凭据服务。 |

<details><summary>📥 本分类预留更新槽位（7 项待追踪，点击展开）</summary>

- [ ] AI 网关与 MCP (Model Context Protocol) 统一代理融合：追踪 Bifrost、LiteLLM 等网关对 MCP 工具权限鉴权、审计日志与语义缓存的原生支持演进。
- [ ] 异构算力与 MoE 模型分布式推理优化：持续关注 vLLM 与 SGLang 在多机多卡 PD 分离（Prefill/Decode Disaggregation）、FP8/FP4 量化及 DeepSeek/Qwen 大参数 MoE 推理吞吐上的新特性。
- [ ] 去中心化自托管内网穿透生态：追踪 Pangolin（WireGuard 身份感知反代）、NetBird 与 Headscale 在替代商业 SaaS 隧道（Cloudflare Tunnel / Tailscale 控制面）方面的企业高可用实践。
- [ ] Rust 化与极轻量化自托管运维平台：观察 Komodo、Dokploy 与 Coolify 在多节点集群编排、无停机蓝绿发布及自动 S3 灾难恢复上的性能与资源占用演进。
- [ ] AI 密钥安全与动态凭据注入：跟进 Infisical 与 OpenBao 在 Agent 短期临时令牌（Ephemeral Credentials）签发、防 Prompt 注入泄密及零信任密钥轮换方面的落地能力。
- [ ] 边缘端与消费级硬件本地推理突破：跟踪 llama.cpp（GGUF 量化生态）与 Ollama 对多模态模型、统一内存加速（Apple Silicon / AMD ROCm / NPU）及长上下文显存压缩的支持进展。
- [ ] 开源协议变更与 Open-Core 商用风险监控：持续监测自托管核心组件（网关、PaaS、密钥库）的开源许可证变化及免费版功能边界，提前储备无商业限制的替代栈。

</details>

<a id="cat-10-scraping-extraction"></a>

### 10. AI 智能爬虫、网页转 Markdown 与结构化抽取（15 条）

> 系统梳理面向 AI Agent、RAG 知识库与企业自动化流水线的开源网页采集、反检测渲染、多模态文档转 Markdown 及 LLM 强类型结构化抽取工具链，覆盖 Firecrawl、Crawl4AI、Jina Reader、Crawlee、Scrapling、Docling、MarkItDown、Instructor 等 22 款核实标杆与 2025–2026 前沿开源项目。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/10-scraping-extraction.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**MarkItDown**](https://github.com/microsoft/markitdown) | 文档解析与多模态转 Markdown | `Tool` | 必看核心 | ⭐ 205.2k | 微软开源的轻量全能文件转 Markdown 工具库，主打低开销、广格式兼容与开箱即用，极适合作为自动化工作流与 AI Agent 的通用非结构化文件前置转换器。 |
| [**Instructor**](https://github.com/567-labs/instructor) | LLM 结构化抽取与溯源验证 | `Framework` | 必看核心 | ⭐ 14.2k | Python 生态事实标准的 LLM 结构化输出与数据校验库，将杂乱的网页 Markdown 与文档文本稳定转化为强类型、可直接入库的 Pydantic 数据对象。 |
| [**Jina Reader**](https://github.com/jina-ai/reader) | AI 网页抓取与全站转 Markdown | `Tool` | 必看核心 | ⭐ 12.4k | 极简 URL 转 Markdown 开源网关与托管服务，以“零配置前缀即读”著称，极适合在工作流、Prompt 与 Agent 工具调用中快速读取实时单页内容。 |
| [**Firecrawl MCP Server**](https://github.com/firecrawl/firecrawl-mcp-server) | Agent 浏览器自动化与 MCP 工具链 | `MCP Server` | 必看核心 | ⭐ 8.16k | Firecrawl 官方 Model Context Protocol 服务端，让 AI 编程助手与自动化智能体无需编写爬虫代码即可通过自然语言直接完成全网检索、站点抓取与 Markdown 读取。 |
| [**Scrapling**](https://github.com/D4Vinci/Scrapling) | 工程级爬虫框架与高速发现 | `Framework` | 强烈推荐 | ⭐ 110.9k | 2025–2026 备受瞩目的高性能 Python 自适应解析与爬虫框架，无缝衔接轻量 HTTP 指纹请求与无头浏览器渲染，兼顾极速解析与抗页面结构改版韧性。 |
| [**MinerU**](https://github.com/opendatalab/MinerU) | 文档解析与多模态转 Markdown | `Framework` | 强烈推荐 | ⭐ 88.5k | 专为高难度科研论文、金融研报与教材扫描件打造的开源高精度 PDF 解析引擎，在中文混排、公式与复杂表格保真度上表现突出。 |
| [**Marker**](https://github.com/datalab-to/marker) | 文档解析与多模态转 Markdown | `Tool` | 强烈推荐 | ⭐ 41.4k | 兼顾高吞吐与高版面精度的开源文档转 Markdown 引擎，在 GPU 批量处理大规模 PDF 文献与商业文档场景下具备极佳性价比。 |
| [**ScrapeGraphAI**](https://github.com/ScrapeGraphAI/Scrapegraph-ai) | LLM 结构化抽取与溯源验证 | `Framework` | 强烈推荐 | ⭐ 33.3k | 基于 LLM 与图计算流水线的声明式智能爬虫库，无需编写繁琐解析规则即可用自然语言快速抽取异构网页的结构化 JSON 数据。 |
| [**Katana**](https://github.com/projectdiscovery/katana) | 工程级爬虫框架与高速发现 | `Tool` | 强烈推荐 | ⭐ 18.1k | Go 编写的新一代超高速递归爬虫与端点发现框架，源自安全测绘生态，擅长在自动化数据采集前极速摸清大型网站的全量页面与接口拓扑。 |
| [**ExtractThinker**](https://github.com/enoch3712/ExtractThinker) | LLM 结构化抽取与溯源验证 | `Framework` | 强烈推荐 | ⭐ 1.61k | 面向复杂业务单据的开源 LLM 文档智能抽取框架，专注解决多页混合扫描件的自动切分、分类与强类型字段落库问题。 |
| [**Lightpanda Browser**](https://github.com/lightpanda-io/browser) | 反检测隐匿浏览器与轻量内核 | `Tool` | 前沿追踪 | ⭐ 44.0k | 专为 AI Agent、自动化与大规模网页渲染从零打造的超轻量无头浏览器，彻底摆脱传统 Chromium 的高内存瓶颈。 |
| [**LangExtract**](https://github.com/google/langextract) | LLM 结构化抽取与溯源验证 | `Framework` | 前沿追踪 | ⭐ 40.1k | Google 开源的带精确原文溯源定位能力的结构化信息抽取库，专为医疗病历、金融公告、法律合同等“零幻觉、需人工复核”的高敏非结构化文本抽取而生。 |
| [**Trafilatura**](https://github.com/adbar/trafilatura) | AI 网页抓取与全站转 Markdown | `Tool` | 进阶扩展 | ⭐ 7.40k | 工业级静态网页正文与元数据抽取 Python 库及 CLI 工具，广泛用于海量语料库清洗与高性价比 RAG 预处理管道。 |
| [**Spider (spider-rs)**](https://github.com/spider-rs/spider) | 工程级爬虫框架与高速发现 | `Framework` | 进阶扩展 | ⭐ 2.91k | 高性能 Rust 并发网页爬虫与抓取核心，主打极致速度、低内存开销与高吞吐全站索引，常作为大规模 RAG 与数据工程底层引擎。 |
| [**Playwright Stealth**](https://github.com/AtuboDad/playwright_stealth) | 反检测隐匿浏览器与轻量内核 | `GitHub Repo` | 进阶扩展 | ⭐ 995 | Playwright 生态经典的轻量级 JavaScript 层隐匿补丁库，用于消除默认无头浏览器的显性自动化指纹标识，降低常规公开站点的误拦截率。 |

<details><summary>📥 本分类预留更新槽位（7 项待追踪，点击展开）</summary>

- [ ] 端到端原生 Markdown 渲染小模型（如 ReaderLM 系列）在边缘端替代传统规则清洗器的性价比演进
- [ ] 浏览器原生 MCP 协议与 WebMCP 标准落地：网站主动向 AI Agent 暴露结构化动作与数据接口的新范式
- [ ] 超轻量非 Chromium 无头浏览器（如 Lightpanda）对复杂现代前端框架与 WebAssembly 的兼容度突破
- [ ] 多模态 VLM 端到端文档解析引擎（融合版面分析、跨页复杂表格、图表反演与公式 LaTeX 还原）的统一基准评测
- [ ] AI 爬虫合规与商业授权协议（robots.txt 扩展、llms.txt 标准、按抓取付费微结算机制）的生态采纳进展
- [ ] 带精准字符/边界框级溯源（Source Grounding）的结构化抽取框架在金融、医疗、法律高敏场景的零幻觉工程实践
- [ ] 自适应 DOM 追踪与“一次 LLM 生成解析器 + 永久零 Token 复用”混合架构的开源自动化框架演进

</details>

<a id="cat-11-commercial-packaging"></a>

### 11. 工作流产品化、代部署交付 SOP 与商业变现路径（12 条）

> 系统梳理 AI 自动化代理机构（AAA）与独立开发者将 n8n/Make/Dify 工作流转化为可售数字商品、标准化代部署服务及白标微 SaaS 的全链路商业化方案，涵盖模板市场与授权变现平台、交付 SOP 资产、多租户隔离代部署运维栈、SLA 监控以及开源 CRM/电子签约/项目管理/按量计费基础设施。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/11-commercial-packaging.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**Lago**](https://github.com/getlago/lago) | 需求调研、签约、交付与开源计费栈 | `Framework` | 必看核心 | ⭐ 11.0k | 领先的开源按量计费与实时计量引擎（Stripe Billing/Orb 开源替代），专为将工作流或 AI Agent 封装为微 SaaS 并实施“基础月费 + 用量超额计费”的团队设计。 |
| [**Polar**](https://github.com/polarsource/polar) | 数字商品与全球税务(MoR)变现平台 | `Platform` | 必看核心 | ⭐ 10.6k | 2025–2026 年迅速崛起的开源开发者友好型全球收单商户（Merchant of Record）与变现平台，专为出售工作流模板、AI 微 SaaS 及开源商业授权打造。 |
| [**Dify Marketplace & Official Plugins**](https://github.com/langgenius/dify-plugins) | 工作流产品化与模板市场生态 | `GitHub Repo` | 必看核心 | ⭐ 575 | Dify 1.0+ 推出的模块化插件仓库与官方应用市场生态（marketplace.dify.ai），将大模型工具、Agent 推理策略与工作流扩展标准化打包分发。 |
| [**Gumroad**](https://gumroad.com) | 数字商品与全球税务(MoR)变现平台 | `Platform` | 必看核心 | — | 独立创作者和自动化开发者冷启动数字产品变现的经典平台，目前仍是 n8n/Make 工作流模板 JSON 文件与 SOP 指南的最大现货交易渠道之一。 |
| [**n8n Creators & Embed (OEM)**](https://n8n.io/creators) | 工作流产品化与模板市场生态 | `Platform` | 必看核心 | — | n8n 官方创作者目录、社区模板库及 OEM 嵌入式 iPaaS 商业授权体系，是全球自动化开发者建立行业背书、获取代部署线索及进行 SaaS 集成的核心阵地。 |
| [**Plane**](https://github.com/makeplane/plane) | 需求调研、签约、交付与开源计费栈 | `Tool` | 强烈推荐 | ⭐ 64.8k | 开源项目管理与交付协作平台（Jira/Linear 替代方案），支撑自动化代理机构并行推进多客户定制开发、迭代排期、需求变更控制与知识文档移交。 |
| [**AI-Agency-Starter-Kit**](https://github.com/rdxcodex/AI-Agency-Starter-Kit) | AAA代理机构SOP与模板资产库 | `Template` | 强烈推荐 | ⭐ 5 | 专为 AI 自动化与语音智能体代理机构打造的开源商业与技术启动套件，打包了从销售谈单、价值报价到客户交付交接的全套可复用文档与小工具。 |
| [**Make Partners & Templates**](https://make.com/en/partners) | 工作流产品化与模板市场生态 | `Platform` | 强烈推荐 | — | Make.com 官方合作伙伴网络与场景模板市场，为自动化代理机构提供认证背书、官方客户撮合、联盟分润及场景蓝图导出复用能力。 |
| [**Whop**](https://whop.com) | 数字商品与全球税务(MoR)变现平台 | `Platform` | 强烈推荐 | — | 以付费社群、数字工具包与会员制内容为核心的新一代数字商业平台，成为 2025–2026 年头部 AI 自动化机构与创作者打包变现的主流阵地。 |
| [**AWS Sample SOP MCP Server**](https://github.com/aws-samples/sample-sop-mcp) | AAA代理机构SOP与模板资产库 | `MCP Server` | 前沿追踪 | ⭐ 10 | AWS 官方示例项目，演示如何通过 Model Context Protocol（MCP）将多步骤标准作业程序（SOP）注入 AI 编程与运维助手，确保复杂交付流程的可审计性与确定性。 |
| [**Formbricks**](https://github.com/formbricks/formbricks) | 需求调研、签约、交付与开源计费栈 | `Tool` | 进阶扩展 | ⭐ 13.5k | 开源自托管问卷与体验管理平台（Typeform/Qualtrics 替代方案），为代理机构提供低摩擦的客户需求调研表单、入驻信息收集及项目验收反馈闭环。 |
| [**Lemon Squeezy**](https://lemonsqueezy.com) | 数字商品与全球税务(MoR)变现平台 | `Platform` | 进阶扩展 | — | 曾广受 SaaS 与自动化模板卖家青睐的一站式全球税务代缴（MoR）与软件授权平台，被 Stripe 收购后正处于业务整合与产品路线过渡阶段。 |

<details><summary>📥 本分类预留更新槽位（7 项待追踪，点击展开）</summary>

- [ ] AI Agent 按结果计费（Outcome-Based Billing）与混合 Token 计量标准在开源计费引擎中的落地演进
- [ ] MCP Server 商业化应用商店、OAuth 鉴权网关与按调用次数分润（Pay-per-Tool-Call）生态成熟度
- [ ] Lemon Squeezy 并入 Stripe 生态（2026–2027 过渡期）后全球独立开发者 MoR 平台的格局迁徙与费率竞争
- [ ] n8n、Dify 等主流工作流引擎在多租户 SaaS 封装、OEM 嵌入式白标授权与插件分成政策上的最新变化
- [ ] 面向工作流后端的零代码白标客户端门户（Client Portal / Wrapper）与一键微 SaaS 打包工具的开源替代方案
- [ ] AI 自动化代理机构针对 LLM 提示词漂移、外部 API 弃用及语音 Agent 延迟的自动化 SLA 可观测性与回归测试工具
- [ ] 面向中小企业的 AI 自动化合规交付套件（数据脱敏、凭据金库轮换、审计日志与 EU AI Act/GDPR 合规模板）

</details>

<a id="cat-12-awesome-case-studies"></a>

### 12. 高星自动化模板合集、Agent 示例与真实案例库（15 条）

> 系统收录 GitHub 最高星 AI Agent 与 LLM 实战代码合集、n8n / Dify DSL 即用工作流模板库、LangGraph / CrewAI / Claude / OpenAI / Agno 官方业务案例、MCP 与 Agent Skills 前沿生态，以及 ZenML、Google Cloud、LangChain、McKinsey、Anthropic 等企业级真实生产案例与 ROI 权威报告，助力团队从原型验证平滑迈向高 ROI 商业落地。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/12-awesome-case-studies.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**Awesome LLM Apps**](https://github.com/Shubhamsaboo/awesome-llm-apps) | 综合 Agent 与 LLM 应用大合集 | `GitHub Repo` | 必看核心 | ⭐ 149.8k | 收录涵盖投资研究、AI 客服、法律与医疗助手、语音 Agent、多智能体协作团队与 MCP 集成的完整可运行 LLM 应用代码合集，支持主流闭源大模型及开源本地模型。 |
| [**Claude Cookbooks (原 Anthropic Cookbook)**](https://github.com/anthropics/claude-cookbooks) | 主流 Agent 框架官方实战案例库 | `Guide` | 必看核心 | ⭐ 57.0k | Anthropic 官方实战代码食谱库，系统提供基于 Claude 构建高可靠工具调用、检索增强与多步 Agentic 工作流的权威范例与评测脚本。 |
| [**LangGraph & 官方图编排案例集**](https://github.com/langchain-ai/langgraph) | 主流 Agent 框架官方实战案例库 | `Framework` | 必看核心 | ⭐ 46.9k | 面向高可控、有状态、循环式多智能体应用的开源图编排框架及其官方生产级参考架构示例集合。 |
| [**GenAI Agents**](https://github.com/NirDiamant/GenAI_Agents) | 综合 Agent 与 LLM 应用大合集 | `GitHub Repo` | 必看核心 | ⭐ 25.4k | 面向工程师的生成式 AI Agent 全链路教程与实战实现仓库，系统拆解从简单对话代理到复杂多智能体编排的核心设计模式与业务案例。 |
| [**Awesome-Dify-Workflow**](https://github.com/svcvit/Awesome-Dify-Workflow) | Dify DSL 工作流与可视化编排案例 | `Workflow` | 必看核心 | ⭐ 10.8k | 社区最具影响力的 Dify Workflow DSL 案例库，提供丰富的高复用 YAML 工作流文件与详尽节点配置拆解，助力开发者快速落地可视化 LLM 应用。 |
| [**CrewAI Examples**](https://github.com/crewAIInc/crewAI-examples) | 主流 Agent 框架官方实战案例库 | `GitHub Repo` | 必看核心 | ⭐ 6.17k | CrewAI 官方多智能体业务案例大合集，完整呈现角色分工（Role-Playing）、状态机流程（Flows）与外部商业工具集成的最佳实践。 |
| [**Anthropic Engineering: Building Effective Agents**](https://www.anthropic.com/engineering/building-effective-agents) | 企业级真实生产案例与 ROI 报告 | `Guide` | 必看核心 | — | Anthropic 工程团队基于数十个企业生产实践总结的 Agent 架构指南，核心倡导“极简、可组合、确定性优先”的高 ROI 落地方法论。 |
| [**Google Cloud Real-World Gen AI Use Cases**](https://cloud.google.com/transform/101-real-world-generative-ai-use-cases) | 企业级真实生产案例与 ROI 报告 | `Guide` | 必看核心 | — | Google Cloud 官方持续扩充的全球企业真实生成式 AI 与 Agent 落地案例全集，覆盖零售、金融、汽车、制造与医疗等核心行业的生产级实践。 |
| [**ZenML LLMOps Database**](https://www.zenml.io/llmops-database) | 企业级真实生产案例与 ROI 报告 | `Platform` | 必看核心 | — | 持续更新的全球企业级生产 LLM 与 AI Agent 案例数据库，系统归档真实线上架构选型、工程踩坑教训与规模化运维策略。 |
| [**Agno (原 Phidata) Agent 框架与 Cookbook 案例库**](https://github.com/agno-agi/agno) | 主流 Agent 框架官方实战案例库 | `Framework` | 强烈推荐 | ⭐ 43.7k | 高性能轻量级多模态 Agent 构建框架，内置丰富且即跑即用的企业业务 Cookbook 案例库，兼顾开发效率与高并发运行时性能。 |
| [**OpenAI Agents Python SDK & Examples**](https://github.com/openai/openai-agents-python) | 主流 Agent 框架官方实战案例库 | `Framework` | 强烈推荐 | ⭐ 31.6k | OpenAI 官方推出的轻量级多智能体编排框架与内置实战示例集，专注多 Agent 交接路由、工具安全护栏与可追踪生产执行。 |
| [**E2B Awesome AI Agents**](https://github.com/e2b-dev/awesome-ai-agents) | 综合 Agent 与 LLM 应用大合集 | `Awesome List` | 强烈推荐 | ⭐ 31.5k | 由云端代码沙箱厂商 E2B 维护的权威 AI 自主智能体导航清单，全面追踪开源/闭源自主 Agent 项目与开发者基础设施。 |
| [**LangChain State of Agent Engineering / AI Agents Report**](https://www.langchain.com/state-of-agent-engineering) | 企业级真实生产案例与 ROI 报告 | `Guide` | 强烈推荐 | — | LangChain 发布的全球 AI Agent 工程现状年度权威报告，全面呈现企业生产部署比例、核心卡点、评测成熟度与工具栈演进趋势。 |
| [**McKinsey: The State of AI (企业 ROI 与 Agentic 转型报告)**](https://www.mckinsey.com/capabilities/quantumblack/our-insights/the-state-of-ai) | 企业级真实生产案例与 ROI 报告 | `Guide` | 强烈推荐 | — | 麦肯锡全球企业 AI 与智能体商业化年度基准报告，以硬核财务指标揭示 AI 采用率与真实利润（EBIT）回报之间的差距及破局法则。 |
| [**Agentic Awesome Skills**](https://github.com/sickn33/agentic-awesome-skills) | MCP 生态、Agent Skills 与前沿工作流 | `Agent Skill` | 前沿追踪 | ⭐ 55.8k | 面向新一代终端与 IDE 编程智能体的海量可复用 Agent Skills 合集，大幅提升跨项目工作流沉淀与团队能力复用效率。 |

<details><summary>📥 本分类预留更新槽位（7 项待追踪，点击展开）</summary>

- [ ] 持续追踪面向企业 ERP/SAP/飞书/钉钉/微信生态的国产化 n8n 与 Dify DSL 私有化生产模板库
- [ ] 跟踪 MCP (Model Context Protocol) 标准化企业认证与权限治理模板（OAuth 2.1 / 细粒度审计）的开源最佳实践
- [ ] 监控跨终端 Agent Skills（如 Claude Code、Cursor、Gemini CLI 通用技能包）的自动化评测基准与版本安全审计工具
- [ ] 收集 2026–2027 年垂直行业（跨境电商、金融合规、工业制造、医疗病历）公开披露 Token 成本与真实 EBIT/ROI 回报周期的企业复盘案例
- [ ] 追踪多智能体协同协议（MCP + A2A）在跨组织自动化业务流中的开源参考实现与故障恢复模板
- [ ] 关注低代码工作流平台向“自然语言自动生成并自检 DSL / JSON 工作流”演进的高星 Skill 与生成器项目
- [ ] 持续补录 AI Agent 生产可观测性、防提示词注入（Prompt Injection）与成本熔断（Token Budget Guardrails）标准化落地样板

</details>

## 🗓️ 未来更新留空区与定时自动更新机制

### 1. 预留重点扩充槽位（Reserved Slots）

| 槽位编号 | 所属分类 | 预留主题 | 状态 | 备注 |
| :--- | :--- | :--- | :-: | :--- |
| `AUTO-01` | `n8n-ecosystem` | 2026+ AI Agent 原生 n8n 多智能体协同模板包 | 🟡 待补充 | 持续追踪高转化可一键导入的行业 JSON 模板 |
| `AUTO-02` | `browser-rpa-gui` | 零选择器视觉 GUI RPA（跨桌面与浏览器无脆弱定位） | 🟡 待补充 | 跟踪下一代 Computer-Use 自动化执行器 |
| `AUTO-03` | `commercial-packaging` | 企业自动化交付报价表、需求访谈清单与 SLA 合同模板 | 🟡 待补充 | 预留真实接单复盘与 ROI 测算案例 |

当前待审核自动发现候选数：**0** 条（详见 [BACKLOG.md](BACKLOG.md) 与 `data/pending_inbox.json`）。

### 2. GitHub Actions 定时自动更新流水线

本仓库内置完整的自动化巡检与文档重渲染管线，无需人工手动维护数据：

1. **定时触发**：`.github/workflows/scheduled-update.yml` 每周一 `02:00 UTC`（北京时间 `10:00`）自动运行，也可在 GitHub Actions 页面一键点击 **Run workflow** 手动触发。
2. **元数据保鲜**：`scripts/scheduled_update.py` 通过 GitHub GraphQL API 批量刷新 `data/catalog.json` 中全部开源仓库的最新 Stars、Forks、最近推送日期与归档状态。
3. **增量趋势发现**：按 `data/watch_queries.json` 中的关键词检索新晋高星项目，自动去重后写入 `data/pending_inbox.json` 留空候选池，绝不破坏已精选主表结构。
4. **文档与可视化同步**：自动调用 `scripts/render_docs.py` 重新渲染 `README.md`、`INDEX.md`、`BACKLOG.md`、`categories/*.md` 与 `docs/` 数据，并触发 GitHub Pages 自动部署。

```bash
# 本地一键重渲染全部 Markdown 文档与可视化门户数据
python scripts/render_docs.py
```

## 📄 License

本项目采用 [MIT License](LICENSE) 开源，欢迎 Star、Fork 或通过 [Issue 表单](.github/ISSUE_TEMPLATE/submit-resource.yml) 提交优质新资源。
