# 08. 自动化必备 MCP Servers 与 Agent Skills 生态

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-automation-workflows/#cat=mcp-automation-hub) · [📥 待补充留空区](../BACKLOG.md)

> 系统梳理 2025–2026 打通业务系统与企业自动化的核心 MCP Servers 与 Agent Skills 生态，涵盖官方基座与注册表、iPaaS 聚合平台、研发/办公/数据库原生 MCP、浏览器无 API 兜底以及 Agent Skills 开放标准与全栈开发框架，助力构建低成本、高可靠的“MCP 连接 + Skills 编排”生产级自动化底座。

**本专题统计**：收录 **19** 条精选资源 ｜ GitHub 累计 **620,626** Stars ｜ 预留追踪槽位 **7** 个

## 🧭 专题深度综述与选型指南

### 生态演进：从“单一连接”迈向“MCP + Agent Skills”双轮驱动

2025 至 2026 年，企业级 AI 自动化已完成架构分水岭：**MCP（Model Context Protocol）**负责标准化的**系统连接层与工具原语**，正从早期本地 Stdio 快速演进为托管式 Remote Streamable HTTP 与 OAuth 2.1 动态鉴权；**Agent Skills（`SKILL.md`）**则承担**领域知识与 SOP 编排层**，借助“发现→激活→执行”渐进式披露机制，避免海量工具描述撑爆上下文。同时行业已开启洗牌整合（如 Smithery 代理停服并入 Arcade 转为纯目录、Rube 下线整合回 Composio 主平台），选型更需聚焦头部协议与厂商原生端点。

### 核心选型矩阵对比

| 架构流派 | 代表方案 | 核心优势 | 适用场景 |
| :--- | :--- | :--- | :--- |
| **厂商原生 Remote MCP** | GitHub、Notion、Linear、Slack、飞书 | 官方维护、Token 压缩优化、细粒度 OAuth | 研发协作、知识库与核心 IM 闭环 |
| **托管聚合与 iPaaS MCP** | Zapier MCP、Make MCP、Composio | 零运维直连数千应用、统一凭证托管 | 快速 PoC 验证、多 SaaS 轻量化跨端联动 |
| **开源私有化与自建栈** | Activepieces、n8n-mcp、Postgres Pro、FastMCP | 数据不出内网、零按次溢价、深度定制 | 强合规政企、高频自动化降本与商业交付 |

### 实战打法与商业化变现避坑

1. **严防工具膨胀（Context Bloat）**：切忌一次性向宿主挂载超过 30 个细粒度 MCP 工具，否则模型路由准确率骤降且 Token 账单失控。最佳实践是用 Composio 动态检索或 **Agent Skills 按需路由**，仅在命中业务场景时激活对应工具子集。
2. **权限隔离与防注入**：数据库（如 Postgres MCP Pro）默认启用受限只读模式，一切资金、外发邮件与删改写入必须经由确定性工作流（Make/Activepieces/n8n）或人工确认节点兜底，杜绝外部文档中的间接提示词注入引发越权操作。
3. **商业化交付防“过路费”吞噬利润**：面向 B 端交付自动化系统时，切忌将客户高频流水线绑死在按 Task 计费的商业 iPaaS 上导致毛利倒挂；推荐采用 **“官方原生 MCP + Activepieces/n8n 私有化执行 + 沉淀行业专属 Agent Skills + Playwright MCP 兜底无 API 遗留后台”** 的混合架构，将商业壁垒建立在可复用 Skill 资产与稳定 SLA 之上。

## ⚡ 实操落地路线

1. 1. 盘点业务系统与分层选型：梳理高频读写系统清单，优先选用官方 Remote MCP（GitHub/Notion/Linear/Slack/飞书）；跨多 SaaS 快速验证接入 Zapier/Make/Composio，高频批处理与敏感数据落盘至私有化 Activepieces 或 n8n。
2. 2. 建立最小权限与只读安全护栏：数据库接入 Postgres MCP Pro 强制开启 `--access-mode=restricted` 只读模式；Linear/Slack/飞书按最小 OAuth Scope 授权，并通过企业私有 MCP Registry 实施白名单准入。
3. 3. 封装领域 SOP 为 Agent Skills：遵循 `agentskills.io` 规范编写模块化的 `SKILL.md`，明确“触发条件、工具调用顺序、异常处理与输出校验清单”，将提示词与业务规则从 MCP 连接层彻底解耦。
4. 4. 补齐私有系统与无 API 死角：针对内部 ERP、定制风控接口使用 `PrefectHQ/fastmcp` 快速封装私有 MCP Server；针对无开放接口的传统 Web 后台挂载 `microsoft/playwright-mcp` 走无障碍树自动化兜底。
5. 5. 灰度压测、成本观测与商业打包：在沙箱环境用真实脏数据回归测试 Token 消耗与错误恢复率，必要时借助 `mcp-use` 增加关键节点人工确认 UI 视图，最终以“私有化部署包 + 垂直行业 Skill 库”形态标准化复制交付。

## 🗺️ 领域生态图谱

```mermaid
flowchart TD
    U["业务入口与 AI 宿主 (Claude / Cursor / 自研 Agent)"] --> S["指令编排层: Agent Skills (SKILL.md 渐进式披露)"]
    S --> G["发现与路由层 (MCP Registry / 动态 Tool Search)"]
    G --> P1["iPaaS 与聚合网关 (Zapier / Make / Composio / Activepieces / n8n)"]
    G --> P2["核心 SaaS 原生 MCP (GitHub / Notion / Linear / Slack / 飞书)"]
    G --> P3["数据与办公套件 MCP (Postgres Pro / Supabase / Gmail & Calendar)"]
    G --> P4["自研封装与无 API 兜底 (FastMCP / mcp-use / Playwright MCP)"]
    P1 --> A["权限护栏、审批确认与审计日志回传"]
    P2 --> A
    P3 --> A
    P4 --> A
```

## 📚 精选索引表（共 19 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**Anthropic Official Skills**](https://github.com/anthropics/skills) | Agent Skills 生态与开发框架 | `Agent Skill` | 必看核心 | ⭐ 213.2k<br><sub>2026-12-22</sub> | Anthropic 官方维护的 Agent Skills 核心开源仓库，集中展示如何用轻量 `SKILL.md` 搭配可执行脚本，稳定交付复杂办公文档处理与多步业务自动化。<br><sub>💡 官方权威参考范本，不仅包含企业级工作流组织方式，还开源了生产级 `docx`、`pdf`、`pptx`、`xlsx` 文档自动化处理技能架构，是编写商业 SOP Skill 的教科书。</sub> | `克隆仓库或通过支持 Skill 管理的客户端直接导入指定技能目录，复用其目录结构与 Trigger 编写范式定制业务专属 Skill。` |
| 2 | [**Awesome MCP Servers**](https://github.com/punkpeye/awesome-mcp-servers) | 官方基座与发现生态 | `Awesome List` | 必看核心 | ⭐ 99.7k<br><sub>2026-12-23</sub> | 社区驱动的全景式 MCP Servers 精选索引库，系统收录覆盖数据库、云设施、CRM、客服、浏览器与开发者工具的数千个生产级及实验性 MCP 实现。<br><sub>💡 全网社区覆盖最广的 MCP 选型词典，按业务域与运行形态清晰分类，帮助自动化架构师在数分钟内定位冷门垂直 SaaS 或私有系统的现成 MCP 方案。</sub> | `直接在线检索分类目录，并结合官方 Registry 与 Smithery 目录交叉核验仓库活跃度、鉴权方式与安全审计状态。` |
| 3 | [**Model Context Protocol Reference Servers**](https://github.com/modelcontextprotocol/servers) | 官方基座与发现生态 | `GitHub Repo` | 必看核心 | ⭐ 93.3k<br><sub>2026-12-26</sub> | MCP 协议指导小组维护的官方参考服务器集合，集中示范如何基于官方 TypeScript 与 Python SDK 构建安全、标准化的本地及远端工具集成。<br><sub>💡 协议官方标杆实现，涵盖 Filesystem、Git、Memory、Fetch 等高频基础原语，代码结构规范，是自研业务 MCP Server 的首选对照模板。</sub> | `通过 npx（如 `npx -y @modelcontextprotocol/server-filesystem`）或 uvx 直接启动参…` |
| 4 | [**GitHub MCP Server**](https://github.com/github/github-mcp-server) | 核心业务与研发协作 MCP | `MCP Server` | 必看核心 | ⭐ 35.6k<br><sub>2026-12-28</sub> | GitHub 官方开源的 Go 实现 MCP Server，是研发自动化、CI/CD 故障自愈、开源社区 Issue 运营与跨仓库代码协同的核心连接组件。<br><sub>💡 Go 语言原生编写，性能与安全性极佳；支持零容器托管远端 OAuth 与本地 Docker 双模式，完美打通代码语义搜索、Issue 自动分诊、PR 审查与 Actions 流水线监控。</sub> | `优先使用 GitHub 托管远端端点通过 OAuth 一键接入，或本地运行官方镜像 `docker run -i --rm -e GITH…` |
| 5 | [**Composio (MCP Integration Layer)**](https://github.com/ComposioHQ/composio) | iPaaS 与跨应用聚合平台 | `Platform` | 必看核心 | ⭐ 31.8k<br><sub>2026-12-29</sub> | 专为 AI Agent 打造的开源及云端一体化工具集成层与统一 MCP 网关，解决多租户 SaaS 鉴权、会话隔离与大规模工具动态检索难题。<br><sub>💡 覆盖 2,000+ 商业与开发工具，提供动态工具搜索（避免上下文膨胀）、多租户托管 OAuth 与沙箱执行；已全面承接下线的 Rube 通用路由能力，配套 `ComposioHQ/comp…</sub> | `在客户端直接配置远程流式端点 `https://connect.composio.dev/mcp`，或在自研 Agent 代码中通过 Co…` |
| 6 | [**FastMCP**](https://github.com/PrefectHQ/fastmcp) | Agent Skills 生态与开发框架 | `Framework` | 必看核心 | ⭐ 29.2k<br><sub>2026-12-29</sub> | 由 Prefect 维护的高层次 Python MCP 全栈框架，屏蔽底层 JSON-RPC 与传输层样板代码，让团队以极低工程成本将自有业务系统封装为可鉴权、可组合的私有 MCP 服务。<br><sub>💡 Python 生态事实标准的 MCP 开发框架，随 3.0 版本正式迁入 PrefectHQ；通过极简装饰器自动生成 Schema 与参数校验，支持 Server 组合、代理转发与 Fas…</sub> | `执行 `pip install fastmcp` 或 `uv add fastmcp`，用 `@mcp.tool` 装饰器即可在数十行 P…` |
| 7 | [**Model Context Protocol Official Registry**](https://github.com/modelcontextprotocol/registry) | 官方基座与发现生态 | `Platform` | 必看核心 | ⭐ 7.61k<br><sub>2026-12-29</sub> | MCP 官方开源服务注册表与发现协议仓库，用于统一发布、检索、校验与治理各类公私域 MCP Servers，是企业管控 Agent 工具接入的核心基础设施。<br><sub>💡 提供标准 `/v0.1/servers` 发现与版本追踪 API，已获 GitHub Copilot 等主流企业宿主接入，可自建企业私有 MCP 白名单注册中心以管控供应链安全。</sub> | `可调用官方公开 Registry API 检索已认证 Server，或克隆仓库按规范在企业内网部署私有 Registry 并通过客户端策略…` |
| 8 | [**Notion MCP Server (Remote & Open Source)**](https://developers.notion.com/docs/mcp) ([GitHub](https://github.com/makenotion/notion-mcp-server)) | 核心业务与研发协作 MCP | `MCP Server` | 必看核心 | ⭐ 4.76k<br><sub>2026-12-18</sub> | Notion 官方提供的知识库与数据库 MCP 方案，让 AI Agent 高效执行工作区语义检索、Markdown 页面编辑、Database 属性更新与评论协作。<br><sub>💡 官方现主推托管 Remote MCP（`https://mcp.notion.com/mcp`），针对 Agent 专门优化了语义搜索与原生 Markdown 页面读写，相比旧版自托管开源…</sub> | `执行 `claude mcp add --transport http notion https://mcp.notion.com/mcp…` |
| 9 | [**Postgres MCP Pro**](https://github.com/crystaldba/postgres-mcp) | 数据库、办公套件与无 API 兜底 | `MCP Server` | 必看核心 | ⭐ 3.57k<br><sub>2026-12-25</sub> | Crystal DBA 开源的企业级 PostgreSQL MCP Server，为数据分析 Agent 与后端自动化提供安全受控的 SQL 执行、性能诊断与索引调优能力。<br><sub>💡 超越基础 SQL 查询的 DBA 级能力：内置受限只读模式、Schema 智能感知、EXPLAIN 执行计划剖析、索引建议与健康巡检，是连接业务核心关系型数据库的生产级首选。</sub> | `支持 Docker（`crystaldba/postgres-mcp`）或 Python `pip`/`uvx` 运行，通过 `--acc…` |
| 10 | [**Lark / Feishu OpenAPI MCP**](https://github.com/larksuite/lark-openapi-mcp) | 核心业务与研发协作 MCP | `MCP Server` | 必看核心 | ⭐ 898<br><sub>2025-08-14</sub> | 飞书 / Lark 官方开源的 OpenAPI MCP Server，打通国内最核心的企业办公协同底座，让 AI Agent 端到端自动处理多维表格 CRM、文档沉淀、消息通知与会议排期。<br><sub>💡 官方将飞书开放平台海量 OpenAPI 一键包装为标准 MCP 工具，覆盖飞书云文档、多维表格（Bitable）、群聊机器人与日程管理，是中文企业与出海团队落地自动化刚需首选。</sub> | `通过 `npx -y @larksuiteoapi/lark-mcp mcp -a <app_id> -s <app_secret>` 快…` |
| 11 | [**Zapier MCP**](https://zapier.com/mcp) ([GitHub](https://github.com/zapier/mcp)) | iPaaS 与跨应用聚合平台 | `Platform` | 必看核心 | ⭐ 478<br><sub>2026-12-18</sub> | Zapier 官方托管的远程 MCP 服务，让任意 MCP 兼容 AI 客户端免代码、免运维接入海量商业 SaaS 动作与跨应用工作流，极大缩短自动化 PoC 验证周期。<br><sub>💡 直接打通 10,000+ 应用与 40,000+ Actions，托管 OAuth 凭证、自动限流并支持 Cron/Webhook 后台调度；官方 GitHub 仓库同步提供插件清单与客户…</sub> | `在 Zapier MCP 控制台勾选需暴露的 Actions 获取专属密钥，并在客户端通过 Remote MCP 端点 `https://…` |
| 12 | [**Agent Skills Open Standard (agentskills.io)**](https://agentskills.io) | Agent Skills 生态与开发框架 | `Guide` | 必看核心 | —<br><sub>2025–2026 行业事实标准</sub> | 定义跨平台 AI Agent 技能封装的开放规范，明确划分“MCP 负责工具连接、Skills 负责流程专家知识”的现代分层架构，彻底解决海量提示词与工具撑爆上下文难题。<br><sub>💡 确立了以文件夹 + `SKILL.md`（YAML 元数据 + 指南 + 附带脚本）为核心的渐进式披露模型（发现→激活→执行），已被 Claude Code、Cursor、GitHub C…</sub> | `按官网规范在项目或全局技能目录中创建 `<skill-name>/SKILL.md`，将企业 SOP、防错约束与 MCP 工具组合策略封装…` |
| 13 | [**Awesome Claude Skills**](https://github.com/ComposioHQ/awesome-claude-skills) | Agent Skills 生态与开发框架 | `Awesome List` | 强烈推荐 | ⭐ 82.4k<br><sub>2026-09-18</sub> | 社区最活跃的 Agent Skills 与插件精选导航库，持续收录面向 Claude Code 及兼容 Open Standard 宿主的实用商业自动化技能与 MCP 组合模板。<br><sub>💡 聚合覆盖增长营销、代码审计、竞品分析、数据处理与 MCP 联动的高质量社区 Skills，避免从零手写 Prompt 与脚本，直接加速垂直业务 Skill 拼装落地。</sub> | `浏览仓库分类清单挑选目标 Skill，审阅其 `SKILL.md` 与附带脚本安全性后下载至本地 `.agents/skills` 或 C…` |
| 14 | [**Google Workspace MCP (Gmail & Calendar)**](https://github.com/taylorwilsdon/google_workspace_mcp) | 数据库、办公套件与无 API 兜底 | `MCP Server` | 强烈推荐 | ⭐ 3.71k<br><sub>2026-12-27</sub> | 高活跃度开源 Google Workspace 全家桶 MCP Server，补齐 Gmail 自动化客诉/线索分诊、日历智能调度与表格同步等个人及出海商业办公核心环节。<br><sub>💡 一站式打通 Gmail 邮件收发分诊、Google Calendar 日程排期及 Drive/Docs/Sheets 读写，支持面向 Claude Code/Codex 的 CLI 与 C…</sub> | `在 Google Cloud Console 配置 OAuth 2.0 桌面凭据后，通过 `uvx` 或 Python 本地运行并挂载至…` |
| 15 | [**Supabase MCP**](https://github.com/supabase/mcp) | 数据库、办公套件与无 API 兜底 | `MCP Server` | 强烈推荐 | ⭐ 3.08k<br><sub>2026-12-24</sub> | Supabase 官方开源及托管的 MCP Server，将 Postgres 数据库、鉴权存储与边缘函数全链路暴露给 AI 助手，实现全栈项目自动化运维与数据洞察。<br><sub>💡 支持远端 HTTP 托管与本地 CLI 双形态，统一管理表结构变更、安全 SQL 查询、Edge Functions 部署与实时日志排查，极大加速 AI 全栈 SaaS 与自动化后端落地。</sub> | `按官方仓库文档配置远程 MCP 端点或运行本地 Supabase MCP CLI，并建议为 Agent 绑定最小权限的只读/开发环境 To…` |
| 16 | [**Slack Official MCP & Skills Plugin**](https://github.com/slackapi/slack-skills-plugin) | 核心业务与研发协作 MCP | `MCP Server` | 强烈推荐 | ⭐ 187<br><sub>2026-12-28</sub> | Slack 官方推出的 MCP 与 Agent Skills 套件，在企业合规审批框架内赋予 AI 频道消息检索、发送通知、读取 Canvas 与协作文件等高频协同自动化能力。<br><sub>💡 将 Slack 官方 Remote MCP（`https://mcp.slack.com/mcp`）与面向 Claude Code/Cursor/Codex 的官方 Skills 打包结合…</sub> | `在支持的客户端安装 `slackapi/slack-skills-plugin` 插件，或使用 `npx add-mcp 'https:/…` |
| 17 | [**Linear MCP Server**](https://linear.app/docs/mcp) | 核心业务与研发协作 MCP | `MCP Server` | 强烈推荐 | —<br><sub>2025–2026 官方正式版</sub> | Linear 官方集中托管的远程 MCP 服务，使研发与运营 Agent 在终端或 IDE 内直接检索、创建和流转 Issue、Projects、Cycles 与评论上下文。<br><sub>💡 基于 Streamable HTTP 与 OAuth 2.1 动态客户端注册，特别提供独立只读端点（`/readonly`）满足安全审计与只读研发助手需求；需自托管时社区亦有 `cosmi…</sub> | `通过 `claude mcp add --transport http linear-server https://mcp.linear.…` |
| 18 | [**Make MCP Server**](https://www.make.com/en/help/app/model-context-protocol) | iPaaS 与跨应用聚合平台 | `Platform` | 强烈推荐 | —<br><sub>2025–2026 官方正式上线</sub> | Make 官方托管的云端 MCP Server，允许 Claude、ChatGPT、Cursor 等 AI 宿主直接触发 Make 自动化场景、管理 Webhook、数据存储与团队资源。<br><sub>💡 支持按 OAuth Scope 精细控制只读/执行权限，不仅能触发 On-Demand Scenarios 与操作 Data Stores，还原生配套 Markdown 格式的 Make…</sub> | `在支持 Streamable HTTP 的 MCP 客户端中填入官方云端端点 `https://mcp.make.com`，通过 Make…` |
| 19 | [**mcp-use**](https://github.com/mcp-use/mcp-use) | Agent Skills 生态与开发框架 | `Framework` | 前沿追踪 | ⭐ 11.1k<br><sub>2026-12-28</sub> | 构建在官方 MCP SDK 之上的全栈框架，打通后端工具执行与对话内交互式前端微应用（MCP Apps），为“人机协同审批、表单确认与可视化看板”商业自动化开辟新范式。<br><sub>💡 面向 2026 下一代“MCP Apps”形态的全栈开发框架，提供强类型 Tool-to-UI 契约与一等公民 Views，支持将交互式 UI 组件直接渲染进 Claude/ChatGPT…</sub> | `参照仓库文档安装 Python/TypeScript 套件，定义带 UI 视图的 MCP 工具并借助内置 Inspector 调试与无状态…` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] MCP OAuth 2.1 企业级联邦鉴权（SSO/RBAC）与细粒度策略审计网关的标准化落地
- [ ] MCP Apps 交互式 UI 协议（Chat 内直接渲染审批表单与可视化面板）的跨宿主互通演进
- [ ] 国产协同与 ERP 生态（钉钉、企业微信、金蝶、用友、影刀等）官方 Remote MCP 与 Skills 插件扩展
- [ ] Agent Skills 跨平台安全沙箱、依赖签名验证与供应链防投毒（Supply Chain Security）治理体系
- [ ] 超大规模工具集（1,000+ Tools）的动态语义路由（Tool Search）与极简 Token 压缩协议
- [ ] 面向长周期异步自动化任务（小时级/天级审批与批处理）的 MCP 异步回调与断点续跑规范
- [ ] 垂直行业“私有化 MCP + 可复用商业 Agent Skills”打包分发与按结果计费市场（Marketplace）演进

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
