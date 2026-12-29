# 01. n8n 自动化引擎与高星工作流模板库

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-automation-workflows/#cat=n8n-ecosystem) · [📥 待补充留空区](../BACKLOG.md)

> 系统盘点 n8n 自动化引擎核心仓库、私有化 AI 部署栈、官方及高星开源可导入工作流模板库、2025–2026 爆发的 MCP Server 与 Agent Skills 协同生态，以及高价值社区节点与二开脚手架，覆盖从零部署、AI 辅助搭建到商业化交付的完整闭环。

**本专题统计**：收录 **22** 条精选资源 ｜ GitHub 累计 **371,908** Stars ｜ 预留追踪槽位 **6** 个

## 🧭 专题深度综述与选型指南

### 1. 生态定位与选型对比
2025–2026 年间，`n8n-io/n8n` 凭借“确定性业务编排 + 原生 AI Agent”双轨架构爆发式跃升至 215k+ Stars。与 Zapier/Make 等纯 SaaS 平台按单步任务计费不同，n8n 支持 Fair-code 自托管，高频循环与批量数据处理边际成本极低；与 Dify/Coze 等偏重对话应用构建的平台相比，n8n 拥有 400+ 成熟企业集成与 JS/Python 代码节点，更适合充当跨系统数据总线与后台异步自动化引擎。

### 2. 四层高效落地实战打法
当前最高效的 n8n 工程范式已从“纯手工拖线”升级为四层协同：
- **底座层**：本地隐私与低成本验证优先选用官方 `self-hosted-ai-starter-kit` 或 `coleam00/local-ai-packaged` 一键拉起 Ollama + 向量库；生产上线则参照 `n8n-io/n8n-hosting` 拆分数据库与反代。
- **模板层**：先在 `n8n.io/workflows`（14,000+ 模板）、`enescingoz/awesome-n8n-templates` 与 `Zie619/n8n-workflows` 检索最接近的 JSON 蓝图，拆解复用其核心触发器与数据结构。
- **AI 研发层**：在 Claude Code 或 Cursor 中挂载 `czlonkowski/n8n-mcp` + `n8n-skills`（或配合官方原生实例级 MCP Server 与 `n8n-io/skills`），让 AI 直接读写实例、校验表达式并依据真实执行日志闭环排错。
- **扩展层**：开启 `N8N_COMMUNITY_PACKAGES_ENABLED=true`，以 Firecrawl/Apify 补齐 AI 网页数据采集，以 Evolution API / Feishu Lite 补齐海内外私域与办公触达，以 `n8n-nodes-globals` 替代自托管环境变量痛点。

### 3. 商业化变现与合规避坑要点
变现前务必厘清 n8n 的 **Sustainable Use License（SUL）** 红线：免费自托管**允许**企业内部自动化、代理商/自由职业者代客搭建并收取咨询维护费、以及作为隐藏后台引擎支撑自家 SaaS 业务；**严禁**面向外部客户转售托管版 PaaS、开放工作流画布账号给终端用户自助编辑或白标去版权（此类场景须购买官方商业/企业授权）。工程交付上切忌照搬社区 JSON 模板直接上线，必须清理硬编码配置、补充独立 `Error Trigger` 告警链路、先用单条 Mock 数据试跑验证，并对第三方 npm 社区节点源码做好安全审计。

## ⚡ 实操落地路线

1. 环境选型与部署：本地 AI 验证直接使用 n8n-io/self-hosted-ai-starter-kit 或 coleam00/local-ai-packaged；生产环境依据 n8n-io/n8n-hosting 配置 PostgreSQL、反向代理与 N8N_COMMUNITY_PACKAGES_ENABLED=true。
2. 蓝图检索与骨架导入：在 n8n.io/workflows、enescingoz/awesome-n8n-templates 或 Zie619/n8n-workflows 中按业务场景筛选最贴近的 JSON 模板，导入画布并通读节点数据流向。
3. 接入 AI 辅助研发链路：在 Claude Code 或 Cursor 中配置 czlonkowski/n8n-mcp 与 n8n-skills（或 n8n 实例原生 MCP Server + n8n-io/skills），以自然语言迭代节点表达式并读取实时运行报错自动修复。
4. 按需装配高价值社区节点：根据业务缺口安装经审计的社区包（如 Firecrawl/Apify 做数据采集、Evolution API/飞书节点做消息触达、n8n-nodes-globals 管理全局参数），必要时基于 n8n-nodes-starter 封装企业私有接口。
5. 沙箱验证与生产加固：替换所有 API Credentials，使用单条 Mock 载荷执行 Test Execution 核验边界数据；为每条核心工作流绑定独立 Error Trigger 告警分支并定期导出 JSON 至 Git 仓库做版本备份。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
    A["AI 编程助手 (Claude / Cursor)"] -->|"MCP 协议 + Skills"| B["n8n-mcp / 原生 MCP Server"]
    C["高星模板库 (官方 / Zie619 / enescingoz)"] -->|"JSON 导入与拆解"| D["n8n 自动化引擎 (自托管 / Cloud)"]
    B -->|"自动构建与日志排错"| D
    E["本地 AI 栈 (Ollama / Qdrant / Supabase)"] <-->|"私有推理与 RAG"| D
    D -->|"社区节点扩展"| F["数据抓取与私域触达 (Firecrawl / Apify / Evolution API / 飞书)"]
    D -->|"Error Trigger 监控"| G["生产告警与业务交付 (Slack / Telegram / 企业系统)"]
```

## 📚 精选索引表（共 22 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**n8n 核心工作流自动化平台**](https://github.com/n8n-io/n8n) | 核心自动化引擎 | `Platform` | 必看核心 | ⭐ 215.9k<br><sub>2026-12-29</sub> | Fair-code 开源工作流与 AI Agent 编排旗舰平台，融合可视化节点连线与全代码灵活性，支持自托管与云端运行，是当前 GitHub 关注度最高的企业级自动化与多智能体落地底座。<br><sub>💡 突破 215,600+ Stars，兼具 400+ 原生节点、JS/Python 代码扩展、LangChain AI Agent 编排与原生实例级 MCP Server。</sub> | `docker run -it --rm --name n8n -p 5678:5678 -v n8n_data:/home/node/.n…` |
| 2 | [**Zie619 n8n Workflows 检索归档库**](https://github.com/Zie619/n8n-workflows) | 工作流模板库与导航 | `Workflow` | 必看核心 | ⭐ 57.7k<br><sub>2026-06-24</sub> | GitHub 上极具影响力的超大规模 n8n 工作流归档与索引系统，将海量分散工作流按营销、销售、DevOps、AI 等维度结构化入库，极大提升寻找参考蓝图与复用节点模式的效率。<br><sub>💡 归档数千个开源与官方生态工作流，内置 SQLite FTS5 秒级全文检索、Web 可视化界面与多平台 Docker 支持。</sub> | `可直接通过其 GitHub Pages 网页检索下载 JSON，或克隆仓库本地运行 Python/Docker 检索服务按业务与集成服务筛选` |
| 3 | [**Awesome n8n Templates**](https://github.com/enescingoz/awesome-n8n-templates) | 工作流模板库与导航 | `Template` | 必看核心 | ⭐ 27.0k<br><sub>2026-09-12</sub> | GitHub 头部高星 n8n 工作流精选仓库，囊括 Gmail、Slack、Telegram、Discord、WhatsApp、Notion、Google Drive 集成以及 AI Agent、RAG 问答、文档处理与 DevOps 实战模板。<br><sub>💡 拥有 27,000+ Stars，按约 18 个业务垂类精选 280+ 免费生产级 JSON 工作流，覆盖主流 SaaS 与 AI 场景。</sub> | `在仓库对应分类目录下载目标 .json 文件，于 n8n 画布点击 Import from File 导入并配置对应 API Creden…` |
| 4 | [**n8n-mcp Server**](https://github.com/czlonkowski/n8n-mcp) | MCP 与 AI 编程协同 | `MCP Server` | 必看核心 | ⭐ 23.5k<br><sub>2026-12-28</sub> | n8n 生态最具爆发力的开源 MCP 服务器，让 AI 编程助手精准读取节点属性、自动组装 JSON、校验参数并在真实 n8n 实例上执行测试与排错，将工作流开发从手动拖拽推向 AI 原生交付。<br><sub>💡 23,300+ Stars（MIT），打通 Claude/ChatGPT/Cursor/Windsurf 与 n8n，实现自然语言构建、校验与调试工作流。</sub> | `通过 npx 或 Docker 启动 MCP Server，配置 N8N_API_URL 与 N8N_API_KEY 并挂载至 Claud…` |
| 5 | [**Self-Hosted AI Starter Kit**](https://github.com/n8n-io/self-hosted-ai-starter-kit) | 自托管与 AI 基础设施栈 | `Template` | 必看核心 | ⭐ 15.5k<br><sub>2026-12-05</sub> | n8n 官方推出的开箱即用本地 AI 自动化启动模板，集成 Ollama 本地大模型推理、Qdrant 向量数据库与 PostgreSQL，无需云端 API 即可快速跑通私有化 RAG 与 AI Agent 工作流。<br><sub>💡 官方维护的本地隐私优先 AI 套件，Docker Compose 一键编排 n8n + Ollama + Qdrant + PostgreSQL。</sub> | `git clone https://github.com/n8n-io/self-hosted-ai-starter-kit.git 后配…` |
| 6 | [**n8n-skills 专家技能包**](https://github.com/czlonkowski/n8n-skills) | MCP 与 AI 编程协同 | `Agent Skill` | 必看核心 | ⭐ 6.87k<br><sub>2026-12-08</sub> | 面向 AI 编程智能体的 n8n 专项技能合集，系统教会大模型正确编写 n8n 表达式、规避节点配置陷阱并高效调度 n8n-mcp 工具，显著提高复杂工作流的一次生成成功率。<br><sub>💡 专为配合 n8n-mcp 打造的专家级 Agent Skill 包，内置 n8n 表达式语法、核心节点模式与高频排错规范。</sub> | `将仓库中的技能目录安装至 Claude Code 或兼容 Agent Skills 规范的编程助手，与 n8n-mcp 联合调用` |
| 7 | [**n8n Nodes Starter 节点开发脚手架**](https://github.com/n8n-io/n8n-nodes-starter) | 社区节点与二次开发 | `Framework` | 必看核心 | ⭐ 1.21k<br><sub>2026-12-28</sub> | 构建自定义 n8n 社区节点的官方标准模板仓库，完整示范凭据定义、UI 参数声明、TypeScript 类型约束与节点打包流程，是企业封装内部私有接口节点的必备起点。<br><sub>💡 官方节点开发脚手架，配合 @n8n/node-cli 支持声明式 HTTP API 集成与编程式自定义 execute 节点。</sub> | `执行 npm create @n8n/node 或基于本模板仓库创建节点工程，按规范打包发布至 npm（带 n8n-community-n…` |
| 8 | [**n8n 官方工作流模板市场**](https://n8n.io/workflows) | 工作流模板库与导航 | `Platform` | 必看核心 | —<br><sub>官方运营（14,000+ 活跃模板）</sub> | n8n 官方运营的全球最大可导入工作流模板中心，覆盖 AI Agent、RAG、CRM 同步、营销增长、电商与 DevOps 等核心业务流，所有模板均提供标准 JSON 结构与节点编排说明。<br><sub>💡 收录超过 14,000 个官方与社区审核模板，支持在 n8n 编辑器 Templates 标签页内直接一键导入。</sub> | `访问网页检索场景模板，复制 JSON 或直接点击 Use for free 导入至本地/云端 n8n 实例并替换凭据` |
| 9 | [**n8n Free Templates**](https://github.com/wassupjay/n8n-free-templates) | 工作流模板库与导航 | `Template` | 强烈推荐 | ⭐ 6.28k<br><sub>2025-08-01</sub> | 广受社区欢迎的免费 n8n 模板集合，主打面向实战的即插即用设计，特别适合快速搭建融合大语言模型、向量检索与常规办公工具的 AI 自动化流水线。<br><sub>💡 6,300+ Stars 即插即用模板库，强聚焦传统 SaaS 自动化与 LLM、Embeddings、向量数据库的混合编排。</sub> | `浏览仓库目录获取对应工作流 JSON，导入 n8n 后替换模型与向量库凭据即可测试运行` |
| 10 | [**Local AI Packaged**](https://github.com/coleam00/local-ai-packaged) | 自托管与 AI 基础设施栈 | `GitHub Repo` | 强烈推荐 | ⭐ 3.80k<br><sub>2026-05-25</sub> | 社区高人气本地全栈 AI 自动化集成包，将 n8n、Ollama、Supabase、Open WebUI 等组件封装为统一编排栈，大幅降低构建私有化智能体与知识库系统的联调成本。<br><sub>💡 在官方 AI 套件基础上整合 Supabase、Open WebUI、Ollama 与 n8n，形成全栈私有 AI 工作台。</sub> | `克隆仓库按 README 填写环境变量并运行启动脚本，统一拉起本地模型、对话前端、向量存储与 n8n 编排层` |
| 11 | [**n8n-nodes-mcp 客户端节点**](https://github.com/nerding-io/n8n-nodes-mcp) | 社区节点与二次开发 | `Tool` | 强烈推荐 | ⭐ 3.05k<br><sub>2026-01-02</sub> | 广受欢迎的 n8n 社区 MCP 客户端节点实现，使工作流与内置 AI Agent 能直接消费 GitHub、数据库、文件系统等海量外部 MCP 工具服务，大幅扩展可编排边界。<br><sub>💡 让 n8n 工作流内部作为 MCP Client 直接发现并调用任意外部 MCP Server 工具，打通双向 MCP 生态。</sub> | `启用自托管社区节点后安装 n8n-nodes-mcp，配置外部 MCP Server 连接参数（SSE/STDIO 等）即可作为节点或 A…` |
| 12 | [**Awesome n8n 生态导航清单**](https://github.com/restyler/awesome-n8n) | 工作流模板库与导航 | `Awesome List` | 强烈推荐 | ⭐ 3.02k<br><sub>2026-11-25</sub> | 持续维护的 n8n 开源生态索引列表，系统收录优质工作流库、第三方社区节点（含热度指标）、辅助工具与最佳实践资料，方便快速建立全局视野。<br><sub>💡 聚合 n8n 生态工具、热门社区节点包、模板资源与部署教程的精选 Awesome 导航清单。</sub> | `作为 n8n 生态调研与选型手册在线查阅，快速定位高星社区节点与周边工具仓库` |
| 13 | [**n8n Official Hosting Templates**](https://github.com/n8n-io/n8n-hosting) | 自托管与 AI 基础设施栈 | `GitHub Repo` | 强烈推荐 | ⭐ 1.79k<br><sub>2026-12-23</sub> | n8n 官方整理的各类自托管基础设施配置仓库，提供从单机 Docker 到 Kubernetes 集群及反向代理的标准部署模板，助力团队规范落地生产级自动化环境。<br><sub>💡 涵盖 Docker Compose、Kubernetes Helm Chart 与反向代理的官方生产部署样板库。</sub> | `克隆仓库后按目标环境选择 docker-compose 或 kubernetes 目录模板修改域名、数据库与 TLS 配置即可上线` |
| 14 | [**leonardsellem n8n-mcp-server**](https://github.com/leonardsellem/n8n-mcp-server) | MCP 与 AI 编程协同 | `MCP Server` | 强烈推荐 | ⭐ 1.63k<br><sub>2025-07-09</sub> | 专注于 n8n REST API 封装的开源 MCP Server，提供简洁稳定的工作流查询、管理、触发测试与执行监控工具集，适合轻量级快速接入与二次定制。<br><sub>💡 轻量级 n8n API MCP 桥接服务，便于 Claude Desktop 与 Cursor 以自然语言管理工作流及执行记录。</sub> | `通过 npm / npx 安装并在 MCP 客户端配置目标 n8n 实例地址与 API Token 后启用` |
| 15 | [**Firecrawl 官方 n8n 节点**](https://github.com/firecrawl/n8n-nodes-firecrawl) | 社区节点与二次开发 | `Tool` | 强烈推荐 | ⭐ 52<br><sub>2026-11-29</sub> | 将任意网站抓取并清洗为 LLM 友好型 Markdown 或结构化 JSON 的核心爬虫节点，极大提升 n8n RAG 知识库采集、竞品情报监测与自主搜索智能体的数据质量。<br><sub>💡 Firecrawl 官方节点，支持 Scrape/Crawl/Map/Search/Extract，并可直接作为 AI Agent Tool Node 供智能体调用。</sub> | `开启 N8N_COMMUNITY_PACKAGES_ENABLED=true 后，在 n8n 设置中安装 @mendable/n8n-no…` |
| 16 | [**Apify 官方 n8n 节点**](https://github.com/apify/n8n-nodes-apify) | 社区节点与二次开发 | `Tool` | 强烈推荐 | ⭐ 5<br><sub>2026-12-26</sub> | 将 Apify 云端爬虫与浏览器自动化生态无缝融入 n8n 工作流的官方扩展，广泛应用于跨境电商选品监控、社媒舆情追踪与 B2B 获客线索自动化富化。<br><sub>💡 3,000+ Stars 官方节点，一键接入 Apify Store 数千个网页采集、社媒监控与线索挖掘 Actor。</sub> | `在 n8n Community Nodes 页面安装对应 npm 包并绑定 Apify API Token，即可异步触发 Actor 并拉…` |
| 17 | [**n8n Official Skills**](https://github.com/n8n-io/skills) | MCP 与 AI 编程协同 | `Agent Skill` | 前沿追踪 | ⭐ 698<br><sub>2026-12-24</sub> | n8n 官方发布的智能体技能包仓库，旨在让编码助手在构建、重构与排查 n8n 工作流前掌握官方最新规范，结合实时运行错误日志形成端到端自愈调试闭环。<br><sub>💡 n8n 官方出品 Agent Skills，协同实例级原生 MCP Server 注入官方最佳实践，降低生成错误率与 Token 消耗。</sub> | `在支持的 AI Coding CLI / Claude Code 中加载官方 skills，并连接开启了实例级 MCP Server 的…` |
| 18 | [**n8nworkflows.xyz 模板合集**](https://github.com/nusquama/n8nworkflows.xyz) | 工作流模板库与导航 | `Template` | 进阶扩展 | ⭐ 2.56k<br><sub>2026-12-17</sub> | 开源维护的 n8n 工作流目录与模板合集仓库，适合自动化咨询团队与企业内部研发作为多行业集成案例参考与二级模板库补充。<br><sub>💡 2,600+ Stars 社区高频引用工作流目录库，覆盖多行业通用集成与业务自动化蓝图。</sub> | `从仓库按分类提取目标工作流 JSON 文件，导入 n8n 实例完成节点参数与触发器适配` |
| 19 | [**n8n-nodes-puppeteer 浏览器自动化节点**](https://github.com/drudge/n8n-nodes-puppeteer) | 社区节点与二次开发 | `Tool` | 进阶扩展 | ⭐ 587<br><sub>2026-05-08</sub> | 将 Puppeteer 无头浏览器能力引入 n8n 的经典社区节点，专门攻克常规 HTTP Request 节点无法解析的重度 SPA/JavaScript 动态站点抓取、网页截图存档与自动报表 PDF 导出场景。<br><sub>💡 在 n8n 中驱动无头 Chrome 渲染动态网页、截取长图、导出 PDF 与执行点击交互。</sub> | `于自托管 Docker 镜像中确保具备 Chromium 依赖并安装 n8n-nodes-puppeteer 社区节点后使用` |
| 20 | [**n8n-nodes-globals 全局变量节点**](https://github.com/umanamente/n8n-nodes-globals) | 社区节点与二次开发 | `Tool` | 进阶扩展 | ⭐ 351<br><sub>2026-12-25</sub> | 轻量实用的社区增强节点，通过在凭据层定义全局常量字典，让中小团队在免费自托管版 n8n 中也能统一维护多工作流共享的域名、Webhook 与业务配置参数，提升可维护性。<br><sub>💡 在自托管社区版中优雅管理跨工作流共享常量与环境参数，有效规避企业版 Variables 付费墙限制。</sub> | `在自托管 n8n 社区节点面板安装 n8n-nodes-globals，通过凭据形式维护全局键值对并在任意工作流引用` |
| 21 | [**飞书轻量化社区节点（n8n-nodes-feishu-lite）**](https://github.com/other-blowsnow/n8n-nodes-feishu-lite) | 社区节点与二次开发 | `Tool` | 进阶扩展 | ⭐ 234<br><sub>2026-07-29</sub> | 面向中文团队与国内企业办公自动化的高星飞书社区节点，补齐 n8n 官方对本土协同办公软件支持的短板，常与大模型节点组合落地飞书机器人、多维表格数据同步与审批提醒。<br><sub>💡 针对国内团队高频办公场景深度适配飞书消息、多维表格、文档与事件回调的轻量化社区节点。</sub> | `在自托管 n8n 中安装 n8n-nodes-feishu-lite，填入飞书开放平台应用 App ID 与 App Secret 即可调…` |
| 22 | [**Evolution API WhatsApp 社区节点**](https://github.com/oriondesign2015/n8n-nodes-evolution-api) | 社区节点与二次开发 | `Tool` | 进阶扩展 | ⭐ 233<br><sub>2025-03-20</sub> | 连接开源 WhatsApp 协议网关 Evolution API 的必备社区节点，帮助跨境电商、海外客服与私域增长团队以低成本构建高可控的自托管 WhatsApp AI 客服与营销机器人。<br><sub>💡 对接开源 WhatsApp 网关 Evolution API，支持文本、多媒体、语音与模板消息收发，出海私域自动化核心节点。</sub> | `在自托管 n8n 中安装 n8n-nodes-evolution-api，配置自建 Evolution API 服务地址与全局/实例 AP…` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] n8n 原生实例级 MCP Server、AI Workflow Builder 与官方 `n8n-io/skills` 的能力演进及工作流自动评测（Evaluation）体系
- [ ] n8n Verified Community Nodes 官方认证与安全沙箱机制的扩展，以及社区节点在 n8n Cloud 与自托管环境间的兼容性变化
- [ ] 面向生产级高并发场景的 Queue Mode（Redis + 多 Worker）、Kubernetes Helm 弹性伸缩与执行成本基准测试方案
- [ ] 工作流工程化与 DevOps 工具链：n8n 工作流 GitOps 双向同步、CI/CD 自动化回归测试与多环境凭据隔离开源方案
- [ ] 中国本土生态（飞书、企业微信、钉钉、微信生态及国内大模型 API）高星维护社区节点与垂直行业工作流模板增量
- [ ] n8n Sustainable Use License（SUL）商业授权边界调整动态，以及自托管企业版（`.ee`）多租户与嵌入式场景替代评估

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
