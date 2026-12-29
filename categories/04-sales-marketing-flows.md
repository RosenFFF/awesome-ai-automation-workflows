# 04. 销售线索抓取、CRM 跟进与营销自动化

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-automation-workflows/#cat=sales-marketing-flows) · [📥 待补充留空区](../BACKLOG.md)

> 聚焦 B2B/B2C 销售线索抓取、多源瀑布流富化、邮箱真实性校验、开源 CRM 客户资产沉淀、日程分流预约、邮件与社媒全渠道营销自动化以及 n8n 与 AI SDR 编排闭环，精选 22 个经核实的标杆开源项目、MCP 工具与实战模板库。

**本专题统计**：收录 **20** 条精选资源 ｜ GitHub 累计 **534,177** Stars ｜ 预留追踪槽位 **7** 个

## 🧭 专题深度综述与选型指南

### 核心选型对比：商业 GTM 栈 vs 开源自托管栈
现代 B2B 获客与营销自动化已迈入 **GTM 工程（Go-To-Market Engineering）**时代。以 Clay、HubSpot、Apollo 为代表的商业 SaaS 虽开箱即用，但多工具叠加的订阅费与数据点数加价高昂。2025–2026 年，基于开源组件拼装的私有化增长栈日趋成熟：
- **CRM 与预约层**：**Twenty CRM** 以现代化界面、GraphQL/REST API 及 MCP 扩展能力成为技术团队首选；**EspoCRM** 胜在轻量稳定与内置 BPMN 工作流；**Atomic CRM** 适合基于 Supabase 深度二开；配合 **Cal.com** 实现线索轮询分流与会议回写。
- **数据抓取与富化层**：追求极限效率可采用 **Clay**（150+ 数据源瀑布流与 Claygent）搭配 **Apify Actors**；追求零平台加价与数据主权，则可用 **Crawlee / Google Maps Scraper** 采源，结合 **Firecrawl + Fire Enrich** 构建开源版 AI 背调与结构化富化表，并在外联前经 **Reacher** 执行无发信 SMTP 校验。
- **触达、培育与分发层**：复杂多步培育选 **Mautic**，高并发 Newsletter 选 **Listmonk**，自主多渠道 AI 外联看 **AgentSDR**，社媒矩阵分发选支持 MCP 的 **Postiz**（PHP 栈可选 **Mixpost**），底层发信基础设施则可在 **Postal / BillionMail** 与 Amazon SES 间灵活切换，全部链路统一由 **n8n** 编排串联。

### 端到端实战打法
标准开源获客飞轮遵循「采集 → 富化 → 校验 → 编排 → 触达 → 沉淀」闭环：通过 Apify 或 Crawlee 定时拉取目标行业线索，经 Firecrawl 抓取企业官网动态并由 LLM 评估 ICP 匹配度；通过 Reacher 剔除无效与高风险邮箱后，交由 n8n 按分数分流——高意向线索进入 AgentSDR 个性化外联与 Cal.com 预约，中低意向进入 Mautic/Listmonk 长期培育，同时利用 Postiz 将高频客户痛点自动转化为多平台内容反哺入站流量，全生命周期事件双向同步至 Twenty CRM。

### 商业化变现与合规避坑要点
1. **发信声誉隔离铁律**：切忌直接用主业务域名或单台裸机 MTA 群发冷邮件。务必拆分二级发信域、配齐 SPF/DKIM/DMARC 并完成 2–4 周预热，且将冷外联通道与事务/订阅邮件通道物理隔离。
2. **正视开源数据层缺口**：开源 AI SDR 与富化引擎本身不含 B2B 联系人库，需采用「低价主源优先 + 多源 Waterfall 补全 + 退信率控在 2% 内」策略控制单条线索成本。
3. **合规与开源协议红线**：严格落实 GDPR/CAN-SPAM 退订机制与公开采集速率限制；若面向客户打包交付代运营 SaaS，需提前核查 Twenty、Postiz（AGPL-3.0）及 n8n（Fair-code）的商业授权边界，避免交付合规风险。

## ⚡ 实操落地路线

1. 第 1 步（确定 ICP 与采集源）：明确目标客户画像与合规公开来源，使用 Apify Actors、Google Maps Scraper 或自研 Crawlee 爬虫定时抓取原始公司域名与基础联系人列表，写入 PostgreSQL 或临时数据表。
2. 第 2 步（瀑布流富化与 AI 背调）：通过 Clay（高效率商业栈）或自建 Firecrawl + Fire Enrich 管道，按多源瀑布流补全企业规模、融资与技术栈信息，并抓取目标官网近况交由 LLM 生成 ICP 评分与定制破冰钩子。
3. 第 3 步（邮箱预校验与发信基础设施隔离）：在触达前统一调用 Reacher（check-if-email-exists）剔除无效与高风险 Catch-all 邮箱；同时为冷外联与订阅培育拆分独立二级域名，部署 Postal/BillionMail 或对接 SES 并完成 SPF/DKIM/DMARC 与域名预热。
4. 第 4 步（搭建 n8n 中枢编排与分级触达）：导入 n8n 官方销售/获客模板改造为自有中枢，根据 ICP 分数自动路由——高意向潜客推入 AgentSDR 执行个性化外联，中低意向同步至 Mautic 多步滴灌旅程或 Listmonk 行业周刊持续培育。
5. 第 5 步（商机预约转化与 CRM 资产沉淀）：在触达 CTA 中嵌入 Cal.com 轮询预约链接，客户预约或回复后通过 Webhook 自动在 Twenty CRM（或 EspoCRM）创建/更新商机卡片、分配销售负责人并向团队 IM 推送会议简报。
6. 第 6 步（内容反哺与数据复盘闭环）：定期将 CRM 中高频成交痛点与异议提炼为多平台社媒内容，通过 Postiz（支持 MCP/API）自动排期分发获取自然入站线索，并持续监控打开率、回复率、退信率（<2%）与单条线索获客成本（CPL）迭代工作流。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
  A["线索采集层 (Apify / Crawlee / Maps)"] --> B["富化与背调层 (Clay / Firecrawl / Fire Enrich)"]
  B --> C["邮箱预校验 (Reacher SMTP)"]
  C --> D["编排与 AI 评分中枢 (n8n / AI Agents)"]
  D --> E["外联与培育触达 (Mautic / Listmonk / AgentSDR)"]
  D --> F["社媒内容分发 (Postiz / Mixpost)"]
  E --> G["投递基础设施 (Postal / BillionMail / SES)"]
  E --> H["商机预约与转化 (Cal.com)"]
  H --> I["客户数据沉淀 (Twenty CRM / EspoCRM)"]
  I --> D
```

## 📚 精选索引表（共 20 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**Firecrawl**](https://github.com/firecrawl/firecrawl) | 线索抓取、瀑布流富化与数据清洗 | `GitHub Repo` | 必看核心 | ⭐ 225.1k<br><sub>2026-12-28</sub> | AI 原生网页数据基础设施，取代脆弱的 CSS 选择器与正则规则，使任何团队都能以极低成本复刻类似 Claygent 的企业深度背调与非结构化意图信号提取能力。<br><sub>💡 面向 LLM 的开源网页抓取与结构化提取引擎；自动去除广告与导航噪声，将目标公司官网、博客与定价页转为干净 Markdown 或按 JSON Schema 抽取商机属性。</sub> | `支持 Docker 自托管或云 API 调用，在 n8n 或自定义脚本中传入线索域名，瞬间提取公司融资、核心产品与定制破冰点。` |
| 2 | [**Twenty CRM**](https://github.com/twentyhq/twenty) | 开源 CRM 与日程预约 | `GitHub Repo` | 必看核心 | ⭐ 62.9k<br><sub>2026-12-29</sub> | 新一代开源现代化 CRM（Salesforce/HubSpot 替代方案），基于 NestJS、React 与 PostgreSQL 构建，支持自定义数据对象、看板视图、权限体系与 AI 代理集成，适合追求数据主权与高扩展性的技术型增长团队。<br><sub>💡 Notion/Linear 级现代化交互体验；元数据驱动 GraphQL/REST API 与 TypeScript 扩展体系；原生内置工作流引擎并支持通过 MCP 与 AI Agent…</sub> | `官方提供 Docker Compose 一键自托管部署（依赖 PostgreSQL 与 Redis），通过 GraphQL/REST AP…` |
| 3 | [**Cal.com**](https://github.com/calcom/cal.diy) | 开源 CRM 与日程预约 | `GitHub Repo` | 必看核心 | ⭐ 51.2k<br><sub>2026-12-25</sub> | 开发者优先的开源日程预约与会议路由基础设施（Calendly 开源替代），基于 Next.js、Prisma 与 PostgreSQL 构建，广泛用于将官网线索表单与外联回复无缝转化为销售 Demo 会议并自动归因至 CRM。<br><sub>💡 51k+ Stars 开源日程基础设施；原生支持销售团队轮询分配（Round-Robin）、路由表单、动态可用时段与白标嵌入；完善的 REST API 与 Webhook 事件流。</sub> | `支持 Docker 自托管或官方云端接入，通过预约成功/取消 Webhook 自动触发 n8n 更新 CRM 商机阶段并发送会前资料。` |
| 4 | [**Postiz**](https://github.com/gitroomhq/postiz-app) | 社媒矩阵与内容营销分发 | `GitHub Repo` | 必看核心 | ⭐ 44.7k<br><sub>2026-12-28</sub> | 面向 AI Agent 时代的开源全渠道社媒排期与增长自动化平台（Buffer/Hootsuite 开源替代），以 AGPL-3.0 协议开放完整核心能力，助力个人创作者与增长团队用工作流自动化运营多平台内容矩阵。<br><sub>💡 43k+ Stars AI 原生开源社媒排期与营销平台；支持 30+ 渠道（含 X、LinkedIn、Instagram、TikTok、YouTube、Bluesky 等）；原生内置 MC…</sub> | `基于 Docker Compose 自托管（含 PostgreSQL、Redis、Temporal），配置各社媒开发者应用密钥后，可由 C…` |
| 5 | [**Listmonk**](https://github.com/knadh/listmonk) | 邮件营销、培育与发信基础设施 | `GitHub Repo` | 必看核心 | ⭐ 24.9k<br><sub>2026-12-28</sub> | 极致轻量与高性能的开源自托管 Newsletter 及邮件列表管理系统（Mailchimp/Buttondown 开源替代），在单机低配环境下即可流畅支撑高吞吐批量广播与事务邮件触发。<br><sub>💡 23.8k+ Stars 高性能单 Go 二进制部署；基于 PostgreSQL 支持百万级订阅者毫秒级 SQL 条件分群、并发批量投递、事务邮件 API 与模板媒体管理。</sub> | `使用官方 Docker Compose 启动 Listmonk 与 PostgreSQL，接入 Postal/Amazon SES SMT…` |
| 6 | [**Postal**](https://github.com/postalserver/postal) | 邮件营销、培育与发信基础设施 | `GitHub Repo` | 必看核心 | ⭐ 17.0k<br><sub>2026-12-18</sub> | 功能完备的开源邮件投递与路由服务器（SendGrid/Mailgun/Postmark 自建替代），让技术团队彻底掌控底层发信队列、IP 声誉与投递遥测，大幅压降规模化营销邮件的第三方 Relay 成本。<br><sub>💡 17k+ Stars 完整自托管邮件传输代理（MTA）；原生集成 DKIM 签名、退信（Bounce）自动解析、点击/打开追踪、入站路由 Webhook 与多发信域名管理。</sub> | `部署在具备干净独立 IP 与 25 端口放行的 VPS 上，配置 rDNS/SPF/DKIM/DMARC 后作为 Listmonk 或 M…` |
| 7 | [**Mautic**](https://github.com/mautic/mautic) | 邮件营销、培育与发信基础设施 | `GitHub Repo` | 必看核心 | ⭐ 11.3k<br><sub>2026-12-28</sub> | 功能最全面的开源营销自动化引擎（HubSpot Marketing/Marketo 开源替代），覆盖入站线索捕获、自动化滴灌培育、客户行为追踪与多渠道活动编排，是构建完整私有化 MarTech 中台的核心组件。<br><sub>💡 11k+ Stars 企业级开源全渠道营销自动化平台；原生提供线索打分（Lead Scoring）、可视化多分支培育旅程、动态受众分群、落地页与表单行为追踪。</sub> | `通过 Docker 或 PHP 环境自托管，配置外部 SMTP（如 Postal 或 Amazon SES）承接投递，并通过 API/插件…` |
| 8 | [**Apify Actors & Apify Store**](https://apify.com/store) | 线索抓取、瀑布流富化与数据清洗 | `Platform` | 必看核心 | —<br><sub>持续扩张 / 获客采集主流生态 (20…</sub> | 全球最大的云端网页采集与自动化微应用（Actors）生态平台，大幅降低多站点反爬维护成本，是绝大多数低代码获客流（n8n/Make/Clay）首选的外部公开数据源。<br><sub>💡 云端 Serverless 采集应用市场，汇聚数千个开箱即用 Actors（覆盖 Google Maps、LinkedIn、Instagram、电商与 B2B 目录）；原生支持定时调度、住…</sub> | `按用量付费调用现成 Actor API，或在 n8n 中直接使用官方 Apify 节点触发采集并将结果流式写入数据库与 CRM。` |
| 9 | [**Clay (Waterfall Enrichment & Claygent)**](https://www.clay.com) | 线索抓取、瀑布流富化与数据清洗 | `Platform` | 必看核心 | —<br><sub>商业 GTM 行业标杆 (2025-2…</sub> | 现代 GTM 工程与 B2B 线索富化领域的商业架构标杆，以电子表格交互统合多供应商瀑布流补全、意图信号监控与 AI 深度背调，其「双计量 + 多源瀑布流」范式定义了当下开源替代方案的设计蓝图。<br><sub>💡 集成 150+ 数据源的瀑布流富化（Waterfall Enrichment）与 AI 网页背调代理 Claygent；全档位不限团队席位，Growth 档位起开放 HTTP API、We…</sub> | `通过官网免费版起步验证表结构，规模化阶段结合 BYOK（自备 OpenAI/Anthropic 与数据源 API Key）及 Webhoo…` |
| 10 | [**Crawlee**](https://github.com/apify/crawlee) | 线索抓取、瀑布流富化与数据清洗 | `Framework` | 强烈推荐 | ⭐ 26.9k<br><sub>2026-12-28</sub> | Apify 开源的工业级爬虫底层框架，兼顾 HTTP 极速抓取与 Playwright/Puppeteer 渲染，是工程团队构建可控、高稳定、零平台抽成的自研垂类线索采集器的事实标准。<br><sub>💡 支持 Node.js/TypeScript 与 Python 的企业级开源爬虫与无头浏览器自动化框架；内置自动代理轮换、浏览器指纹伪装、会话池管理与弹性并发扩容。</sub> | `通过 npm/pip 安装并在自有服务器运行，针对高频固定数据源编写私有爬虫，彻底规避商业平台按条采集的长期边际成本。` |
| 11 | [**Reacher Email Verifier**](https://github.com/reacherhq/check-if-email-exists) | 邮件营销、培育与发信基础设施 | `GitHub Repo` | 强烈推荐 | ⭐ 10.7k<br><sub>2026-12-16</sub> | 开源 Rust 邮箱真实性校验引擎，是自建线索清洗管道中保护发信域名信誉、将冷邮件硬退信率压低至 2% 以下的关键防线。<br><sub>💡 Rust 编写的高性能异步邮箱验证核心；无需真实发送邮件即可完成语法校验、MX 查询、SMTP 握手测试、一次性邮箱识别与 Catch-all 服务器判定。</sub> | `支持 CLI 本地执行或作为 Docker HTTP API 微服务部署，在 n8n 获客流发信节点前置接入，自动过滤无效与高风险地址。` |
| 12 | [**Google Maps Scraper**](https://github.com/gosom/google-maps-scraper) | 线索抓取、瀑布流富化与数据清洗 | `Tool` | 强烈推荐 | ⭐ 9.04k<br><sub>2026-12-27</sub> | 专注本地商业与 SMB 线下服务商获客的高并发开源采集神器，特别适合跨境独立站服务商、本地 SEO 机构与 B2B 代理团队零抽成批量构建区域商户潜客池。<br><sub>💡 Go 语言编写的高性能开源本地商户采集工具；支持网格化区域切分批量提取电话、官网、邮箱、社媒链接与评分，提供 CLI、Web UI、REST API 与 AI Agent/MCP 能力。</sub> | `通过 Docker 或二进制文件启动，配置代理池按城市与行业关键词批量抓取本地商家列表，直接输出 CSV 或经 API 推送至 n8n 清…` |
| 13 | [**EspoCRM**](https://github.com/espocrm/espocrm) | 开源 CRM 与日程预约 | `GitHub Repo` | 强烈推荐 | ⭐ 3.76k<br><sub>2026-12-28</sub> | 成熟稳健、功能完备的轻量级开源 CRM 套件（PHP + MySQL/MariaDB），涵盖线索、客户、商机、工单、邮件营销与报表管理，适合预算有限但需要开箱即用传统业务逻辑的中小企业与代运营团队。<br><sub>💡 十余年生产验证，资源占用极低（256-512MB 内存即可稳定运行）；开箱内置无代码 Entity Manager、细粒度角色/团队 ACL、原生邮件群发与 BPMN 业务流程自动化。</sub> | `支持 Docker 或常规 PHP/MySQL VPS 部署，通过 Web 端实体管理器无需写代码即可搭建行业专属销售字段与自动化规则。` |
| 14 | [**n8n Official Lead Generation & Sales Templates**](https://n8n.io/workflows?categories=Lead%20Generation) | 工作流编排与 AI SDR 自主外联 | `Template` | 强烈推荐 | —<br><sub>持续更新 / 3,000+ 销售与获客…</sub> | n8n 官方维护的高复用销售与获客工作流模板库，提供经过社区实战检验的端到端蓝图，是快速验证自动化获客 MVP 与复用最佳编排模式的捷径。<br><sub>💡 官方模板市场聚合 1,000+ 线索生成模板与 2,200+ 销售自动化工作流；覆盖 Google Maps/LinkedIn 采集、ICP 自动评分、AI 破冰邮件起草及 CRM 同步。</sub> | `按分类筛选所需场景模板，一键复制或下载标准 JSON 文件导入自托管 n8n 实例，替换 API 凭证后数分钟内跑通业务流。` |
| 15 | [**Apify MCP Server**](https://github.com/apify/apify-mcp-server) | 线索抓取、瀑布流富化与数据清洗 | `MCP Server` | 前沿追踪 | ⭐ 23.0k<br><sub>2026-12-28</sub> | 将整个 Apify 采集生态直接暴露给大语言模型与自主智能体的官方 MCP 服务，推动线索抓取从静态定时脚本向「按需自主调用工具的 AI 增长代理」演进。<br><sub>💡 Apify 官方 Model Context Protocol (MCP) 服务器，让 Claude、Cursor 与自研 AI 销售代理动态检索并按需调用数千款 Apify Store…</sub> | `通过 npx 或托管端点一键接入支持 MCP 的 AI 客户端或 Agent 编排层，用自然语言即可完成目标行业线索抓取与竞品侦察。` |
| 16 | [**BillionMail**](https://github.com/Billionmail/BillionMail) | 邮件营销、培育与发信基础设施 | `GitHub Repo` | 前沿追踪 | ⭐ 16.6k<br><sub>2026-06-11</sub> | 2025–2026 年迅速走红的一体化开源自托管邮件服务器与营销系统，旨在消除传统「MTA + 前端营销工具」分离部署的运维门槛，适合中小团队零月费搭建完整私有发信与营销闭环。<br><sub>💡 一体化融合开源邮件服务器、Newsletter 与营销管理；支持一键部署与自动化 MX/SPF/DKIM/DMARC 配置指引，内置 AI 邮件文案撰写与活动追踪分析。</sub> | `通过 Docker 或 aaPanel 面板一键脚本部署在独立服务器，完成域名 DNS 校验与 IP 预热后即可直接创建发信活动。` |
| 17 | [**Fire Enrich**](https://github.com/firecrawl/fire-enrich) | 线索抓取、瀑布流富化与数据清洗 | `GitHub Repo` | 前沿追踪 | ⭐ 1.32k<br><sub>2026-10-26</sub> | 由 Firecrawl 团队推出的开源 AI 多智能体数据富化应用，直击 Clay 高昂月费痛点，演示了「开源表格交互 + 实时全网抓取 + BYOK 模型抽取」的新一代自建线索富化范式。<br><sub>💡 基于 Next.js 与多智能体架构打造的开源版 Clay 富化表格；拖拽上传包含工作邮箱或域名的 CSV，自动调用 Firecrawl 与 LLM 补全融资、技术栈、员工规模并附带来源…</sub> | `克隆仓库配置 Firecrawl API 与自有 LLM Key 本地或云端运行，零 SaaS 订阅加价完成批量 B2B 客户画像富化并导…` |
| 18 | [**AgentSDR**](https://github.com/Kandid-ai/AgentSDR) | 工作流编排与 AI SDR 自主外联 | `GitHub Repo` | 前沿追踪 | ⭐ 151<br><sub>2026-12-27</sub> | 2025–2026 年代表性的开源多渠道 AI 销售开发代表（AI SDR）平台，旨在替代高额按席位收费的商业 AI SDR SaaS，将个性化序列触达与回复分类闭环完全收归私有部署。<br><sub>💡 全栈开源自托管 AI SDR 自主外联工作台（Next.js + PostgreSQL）；支持 Email、LinkedIn 与 WhatsApp 多渠道外联序列，内置 AI CRM 自动…</sub> | `自托管部署并接入自有 LLM API Key（BYOK）及外联发信账号，对接上游富化清洗后的目标联系人表，实现人机协同外联转化。` |
| 19 | [**Mixpost**](https://github.com/inovector/mixpost) | 社媒矩阵与内容营销分发 | `GitHub Repo` | 进阶扩展 | ⭐ 4.09k<br><sub>2026-12-28</sub> | 隐私优先的开源自托管社媒管理平台，采用开源核心（MIT Lite）+ 商业 Pro 扩展模式，在多客户工作区治理与低资源部署体验上表现突出。<br><sub>💡 基于 PHP/Laravel 打造，天然契合代运营机构的多工作区隔离、可视化内容日历与团队审批流；提供 REST API 与 Webhook，核心 Lite 版采用宽松 MIT 协议。</sub> | `部署在常规 PHP/Laravel 环境或 Docker 容器中，适合需为多个客户品牌提供独立白标工作区的代理商与内容运营团队。` |
| 20 | [**Atomic CRM**](https://github.com/marmelab/atomic-crm) | 开源 CRM 与日程预约 | `GitHub Repo` | 进阶扩展 | ⭐ 1.53k<br><sub>2026-12-23</sub> | 面向全栈开发者的轻量级、高可定制开源 CRM 工具包，旨在以最小架构复杂度替代臃肿的企业级 CRM，适合独立开发者、咨询工作室或垂直 SaaS 团队将其作为可塑性极强的客户管理底座。<br><sub>💡 极简模块化代码库，基于 React、shadcn/ui 与 Supabase 构建；支持联系人管理、看板式交易漏斗、任务提醒与邮件自动转跟进笔记（Email-to-Note）。</sub> | `克隆仓库并配置 Supabase 实例即可快速上线，前端与数据库表结构清晰透明，极易按垂直行业需求深度二次开发。` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] MCP 协议驱动的 GTM 工具互操作标准：追踪 Twenty CRM、Postiz、Apify、Firecrawl 与 n8n 间基于 MCP 的端到端自主获客代理演进
- [ ] 开源版 Clay 电子表格与瀑布流富化引擎成熟度：持续关注 Fire Enrich、OpenGTM、Bricks 等项目在批量并发、多供应商路由与人工审核交互上的突破
- [ ] 多模态与全渠道 AI SDR 闭环：追踪 AgentSDR、OpenOutreach 等开源外联代理在邮件、LinkedIn、WhatsApp 及 AI 语音外呼上的合规落地与转化率基准
- [ ] 自托管发信基础设施的智能 IP 声誉自治：关注 Postal、BillionMail 与开源预热/黑名单监控工具的联动，降低冷启动投递进箱门槛
- [ ] 实时买方意图信号（Intent Signals）自动化捕获：追踪基于 GitHub Stars、招聘变更、融资公告与竞品评论监控的开源线索触发器
- [ ] 开源 CRM 原生工作流与 AI 副驾驶能力升级：持续跟踪 Twenty CRM、EspoCRM 与 Atomic CRM 的内置自动化编排及无代码数据建模进展
- [ ] 全球隐私合规与反垃圾邮件新规适配：追踪 Gmail/Yahoo/Microsoft 发信强认证政策、GDPR/CCPA 合规抓取与退订链路自动化审计工具

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
