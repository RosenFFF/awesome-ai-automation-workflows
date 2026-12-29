# 06. 财务发票对账、HR 简历筛选与企业后台自动化

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-automation-workflows/#cat=finance-hr-backoffice) · [📥 待补充留空区](../BACKLOG.md)

> 聚焦企业财务与 HR/行政后台开源自动化全栈生态，涵盖发票 OCR 归档与 AI 解析（Paperless-ngx/AI/GPT、Docling、Invoice2data）、开票与复式记账 ERP（Invoice Ninja、Actual Budget、Firefly III、Midday、Bigcapital、Odoo、ERPNext）、开源电子签（DocuSeal、Documenso）、AI 简历筛选与面试排期（Resume Matcher、Hirepanel、Frappe HR、Horilla、Cal.com）以及 2025-2026 前沿财务文档 MCP Server 生态。

**本专题统计**：收录 **21** 条精选资源 ｜ GitHub 累计 **397,380** Stars ｜ 预留追踪槽位 **7** 个

## 🧭 专题深度综述与选型指南

## 一、架构选型与梯队对比

企业后台自动化正从「人工录入 + 零散 SaaS 拼接」演进为「自托管开源底座 + 多模态解析 + AI Agent MCP 调度」三层架构。选型应按团队规模分层：
- **小微团队与工作室（敏捷拼装）**：采用 `Paperless-ngx` + `Paperless-AI` 负责票据 OCR 归档，`Invoice Ninja` 或 `Midday` 处理开票与收据匹配，辅以 `Actual Budget` / `Firefly III` 做现金流与复式记账，`DocuSeal` 承接合同电子签，`Cal.com` 打通面试排期，整体以 Docker Compose 低成本落地。
- **成长型与中大型企业（业财人一体）**：优先选用 `Odoo` 或全开源 `ERPNext` + `Frappe HR`（或轻量 Django 方案 `Horilla`），统一总账、应付应收、招聘 ATS 与薪酬核算，再经 API 或 MCP Server 接入大模型能力。

## 二、高 ROI 实战落地打法

1. **财务票据混合解析与 HITL 复核**：高频固定供应商 PDF 先用 `Invoice2data` 或 `Docling` 做低成本结构化提取，非标票据交由 `Paperless-AI` / `Paperless-GPT` 调用视觉模型抽取 JSON；入账前必须做发票号哈希去重，并对低置信度单据设置人工复核闸门，防止 AI 幻觉污染总账。
2. **HR 招聘全链路自动化**：用 `Resume Matcher` 或本地多智能体工具 `Hirepanel` 执行 JD 对齐与原文引证打分，高分候选人经 Webhook 自动触发 `Cal.com` 约面，终面通过即由 `DocuSeal` 签发电子 Offer 并回写 `Frappe HR` 建档。

## 三、商业化变现与合规避坑要点

- **开源协议红线**：`Firefly III`、`DocuSeal`、`Midday` 采用 AGPL-3.0，`Paperless-ngx` 为 GPL-3.0，`Invoice Ninja` 为 Elastic License v2。自用安全，若打包为公有云 SaaS 售卖须严守传染性条款与商用授权边界，建议基于 MIT 组件（`Actual Budget`、`Paperless-AI`、`cal.diy`）封装，或走「私有化部署实施 + 定制自动化运维」服务变现。
- **安全与合规防线**：财务 MCP Server 默认只读，写操作须经审批与幂等校验；AI 简历筛选务必启用防 Prompt 注入与敏感信息脱敏，规避招聘偏见与隐私风险。

## ⚡ 实操落地路线

1. 第一步（底座容器化部署）：使用 Docker Compose 在内网或私有云部署核心组合——财务侧启动 Paperless-ngx + Paperless-AI 与 Firefly III（或 Actual Budget / Odoo），HR 与行政侧部署 Frappe HR（或 Horilla）、DocuSeal 与 Cal.com，并统一接入反向代理与定时加密备份。
2. 第二步（票据自动采集与混合 OCR 对账）：配置专用财务收票邮箱与扫描消费目录，通过 n8n 或 Paperless 规则串联 Docling / Invoice2data（高频固定格式）与 Paperless-AI / Paperless-GPT（非标票据 VLM 抽取），输出严格 JSON Schema，经发票号去重与金额校验后将高置信度单据自动推入总账，低置信度单据推送 Slack/企微进入人工复核（HITL）队列。
3. 第三步（AI 简历初筛与防注入校验）：通过邮箱 IMAP 或投递表单监听新简历，调用 Docling 解析 PDF/DOCX 正文，接入 Resume Matcher 或本地 Ollama 驱动的 Hirepanel 进行 JD 语义匹配、敏感信息盲审脱敏与「原文引证式」打分，并启用 Prompt 注入拦截规则，自动分层归类至 HR 招聘看板。
4. 第四步（自动面试排期与电子签入职闭环）：对达标候选人通过 Webhook 自动发送 Cal.com 轮询排期链接完成多轮面试预约；终面审批通过后，触发 DocuSeal API 自动填充薪资与岗位模板生成电子 Offer/劳动合同，监听签署完成事件后自动回写 Frappe HR / Horilla 完成员工建档并归档合同副本至 Paperless-ngx。
5. 第五步（MCP Server 接入与权限治理）：为财务与管理层按需挂载 `paperless-mcp`、`actual-mcp-server` 或 `firefly-iii-mcp`，默认授予只读权限用于自然语言查账、费用异常分析与合同条款检索；涉及批量打标或草稿入账的写工具必须叠加人工二次确认与操作审计日志。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
  A["发票与收据输入 (邮箱/扫描)"] --> B["Paperless-ngx + AI OCR (Docling/Paperless-AI)"]
  B --> C{"置信度与去重校验 (HITL)"}
  C -->|通过| D["记账与ERP核销 (Firefly III/Actual/Odoo)"]
  C -->|异常| E["财务人工复核队列"]
  F["候选人简历投递 (表单/邮箱)"] --> G["AI 简历解析与评分 (Resume Matcher/Hirepanel)"]
  G --> H{"匹配分达标且原文引证通过"}
  H -->|通过| I["自动面试排期 (Cal.com)"]
  I --> J["Offer 与合同签署 (DocuSeal)"]
  J --> K["员工档案入库 (Frappe HR/Horilla)"]
  D --> L["AI Agent MCP 统一审计问答"]
  K --> L
```

## 📚 精选索引表（共 21 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**Docling**](https://github.com/docling-project/docling) | 发票文档归档与 OCR | `Framework` | 必看核心 | ⭐ 72.5k<br><sub>2026-12-28</sub> | 面向生成式 AI 管线的开源文档解析与转换工具包，可将 PDF、DOCX、PPTX 与扫描件精准提取为结构化数据与表格。<br><sub>💡 高精度还原复杂多栏表格与版面结构，既可用于财务明细发票解析，也是 HR 批量解析多格式 PDF/DOCX 简历的底层利器</sub> | `执行 `pip install docling` 集成到 Python/FastAPI 或 n8n 后端微服务，将原始票据与简历转为结构化…` |
| 2 | [**Odoo**](https://github.com/odoo/odoo) | 开源 ERP 与企业后台中枢 | `Platform` | 必看核心 | ⭐ 56.7k<br><sub>2026-12-29</sub> | 全球装机量领先的模块化开源企业 ERP 平台，原生涵盖财务会计、发票核销、采购应付、员工报销、HR 招聘与 CRM 全流程。<br><sub>💡 全业务模块天然共享同一数据底座，支持通过 XML-RPC/JSON-RPC 及社区 MCP Server（如 `jeevanism/odoo-accounting-mcp`）实现 AI 查…</sub> | `使用官方 Docker 镜像搭配 PostgreSQL 部署社区版，按需启用会计、发票、费用报销与招聘模块并结合 OCA 社区插件扩展` |
| 3 | [**Paperless-ngx**](https://github.com/paperless-ngx/paperless-ngx) | 发票文档归档与 OCR | `Platform` | 必看核心 | ⭐ 50.0k<br><sub>2026-12-29</sub> | 社区驱动的头部开源文档管理系统（DMS），通过内置 OCR 将纸质单据、PDF 发票、合同与收据批量数字化并建立全文可检索档案库。<br><sub>💡 支持多语言 OCR、邮箱自动收单、自定义字段与工作流规则，拥有最庞大的自托管文档归档插件与 MCP 生态</sub> | `通过官方 Docker Compose（PostgreSQL + Redis + Tika/Gotenberg）一键部署，配置消费目录或…` |
| 4 | [**Actual Budget**](https://github.com/actualbudget/actual) | 开票、记账与财务对账 | `Tool` | 必看核心 | ⭐ 31.1k<br><sub>2026-12-28</sub> | 本地优先（Local-First）的开源信封预算与现金流管理应用，兼具极速交互与可编程对账能力，适合轻量团队资金池与预算管控。<br><sub>💡 MIT 宽松协议且支持多端端到端加密同步，内置规则引擎、银行账单同步与 ActualQL 查询语言，社区 MCP 自动化生态极为活跃</sub> | `使用官方 Docker Compose 启动 `actual-server` 同步节点，配置银行同步器或脚本定期导入对账流水` |
| 5 | [**Resume Matcher**](https://github.com/srbhr/Resume-Matcher) | HR 简历筛选、ATS 与面试排期 | `GitHub Repo` | 必看核心 | ⭐ 29.8k<br><sub>2026-12-28</sub> | 开源 AI 简历解析与 ATS 岗位匹配引擎，通过语义对齐与关键词差距分析将候选人简历与职位描述（JD）高效结构化比对。<br><sub>💡 内置 ATS 解析逻辑与语义匹配引擎，兼容本地与云端 LLM，既可反向诊断简历与 JD 的契合度，也可改造嵌入企业招聘初筛打分微服务</sub> | `克隆仓库并通过本地 Python/Node 环境或 Docker 运行，接入 Ollama 或云端 LLM API 对批量简历与岗位 JD…` |
| 6 | [**Firefly III**](https://github.com/firefly-iii/firefly-iii) | 开票、记账与财务对账 | `Platform` | 必看核心 | ⭐ 25.6k<br><sub>2026-12-28</sub> | 基于复式记账法的自托管开源财务管理器，支持多账户流转、预算控制、周期性账单与规则驱动的自动记账对账。<br><sub>💡 采用严谨复式记账架构，内置强大条件规则引擎、Webhook 与配套数据导入器，可将自动化分类与账单核销做到极致</sub> | `通过官方 Docker Compose 部署核心服务与 Data Importer，结合 REST API 或定时任务自动同步银行流水并触…` |
| 7 | [**DocuSeal**](https://github.com/docusealco/docuseal) | 开源电子签与合同审批 | `Platform` | 必看核心 | ⭐ 19.4k<br><sub>2026-12-28</sub> | DocuSign 的头部开源自托管替代方案，提供高颜值、轻量级 PDF 表单创建、在线填写与防篡改数字电子签署平台。<br><sub>💡 支持拖拽式 PDF 签署模板构建、多方顺序会签、移动端免装签字及完善 API/Webhook，是 HR Offer 签发与供应商对账单自动归档的标配组件</sub> | `支持单容器或多容器 Docker Compose 极速自托管，在招聘或财务流末尾调用 API 自动生成签署链接并监听签署完成 Webhook` |
| 8 | [**Invoice Ninja**](https://github.com/invoiceninja/invoiceninja) | 开票、记账与财务对账 | `Platform` | 必看核心 | ⭐ 10.8k<br><sub>2026-12-29</sub> | 基于 Laravel 构建的自托管开票、报价、项目工时追踪与费用报销套件，广泛应用于中小企业与自由职业者的应收账款自动化。<br><sub>💡 支持周期性自动开票、逾期催款提醒、多支付网关对账与客户自助门户，Webhook 与 REST API 完备，极易对接外部审批与记账流</sub> | `使用官方 Docker Compose（含 Nginx/PHP/Laravel 队列/MySQL）部署，并配置定时队列实现自动发单与催收` |
| 9 | [**Frappe HR (HRMS)**](https://github.com/frappe/hrms) | HR 简历筛选、ATS 与面试排期 | `Platform` | 必看核心 | ⭐ 9.35k<br><sub>2026-12-24</sub> | 基于 Frappe 框架的企业级开源人力资源管理系统，提供从招聘流程（ATS）到薪酬财务入账的一体化 HR 后台底座。<br><sub>💡 覆盖招聘、入职、考勤、绩效、发薪与报销全周期，原生直连 ERPNext 财务凭证；社区已衍生 `shyampandey1104/frappe-ai-hr-recruiter` 等 AI 简…</sub> | `通过 Frappe Bench 或官方 Docker 安装，搭配 Webhook 或社区 AI 招聘扩展模块实现简历自动解析、ATS 打分…` |
| 10 | [**Paperless-AI**](https://github.com/clusterzx/paperless-ai) | 发票文档归档与 OCR | `Tool` | 必看核心 | ⭐ 6.35k<br><sub>2026-12-28</sub> | 面向 Paperless-ngx 的下一代 AI 伴侣与智能档案系统，自动完成发票/单据命名、标签分类、往来单位识别，并支持对全库档案进行 RAG 对话检索。<br><sub>💡 集成局部 PaddleOCR 与带出处引文的 RAG 检索问答，兼容 OpenAI、Claude、Azure 及本地 Ollama，兼顾精准分类与数据隐私</sub> | `以 Docker Compose 容器作为 Paperless-ngx 伴侣服务运行，填入 Paperless API Token 与 L…` |
| 11 | [**ERPNext**](https://github.com/frappe/erpnext) | 开源 ERP 与企业后台中枢 | `Platform` | 强烈推荐 | ⭐ 42.6k<br><sub>2026-12-29</sub> | 基于 Frappe 框架构建的全开源企业级 ERP 系统，提供完整财务总账、发票对账、采购库存与项目管理能力。<br><sub>💡 100% 开源无核心模块商业墙，支持多公司多币种总账、自动银行对账、三单匹配与审批流，且与 Frappe HR 共享统一底层框架</sub> | `通过 Frappe Docker 或 Bench CLI 部署，配合 Webhook、Server Script 与自定义 Python…` |
| 12 | [**Documenso**](https://github.com/documenso/documenso) | 开源电子签与合同审批 | `Platform` | 强烈推荐 | ⭐ 16.2k<br><sub>2026-12-24</sub> | 主打透明信任与隐私优先的开源电子签名基础设施，面向注重合规审计与自定义集成能力的企业法务与 HR 场景。<br><sub>💡 强调开放信任基础设施（Open Trust Infrastructure）、端到端签名透明性与企业级隐私控制，现代 TypeScript 全栈架构便于二次开发与合规审计</sub> | `通过 Docker Compose 搭配 PostgreSQL 与数字证书部署自托管实例，通过 API 嵌入企业审批门户或入职流程` |
| 13 | [**Bigcapital**](https://github.com/bigcapitalhq/bigcapital) | 开票、记账与财务对账 | `Platform` | 强烈推荐 | ⭐ 4.36k<br><sub>2026-12-28</sub> | 面向中小企业的开源自托管复式会计与财务报表平台，定位为 QuickBooks 与 Xero 的现代化开源替代方案。<br><sub>💡 具备规范的复式记账引擎、应收应付管理、自动交易分类与银行对账规则，适合作为 n8n + AI 发票抽取管线的下游总账接收端</sub> | `通过 Docker Compose 自托管部署，经由开放 REST API 承接上游 OCR/LLM 抽取的发票与费用凭证自动入账` |
| 14 | [**Paperless-GPT**](https://github.com/icereed/paperless-gpt) | 发票文档归档与 OCR | `Tool` | 强烈推荐 | ⭐ 2.93k<br><sub>2026-12-26</sub> | 基于 LLM 与多模态视觉 OCR 的 Paperless-ngx 自动化增强层，提供可视化 Prompt 编排与文档智能关联能力，大幅提升复杂票据识别效果。<br><sub>💡 支持针对发票、合同等不同单据配置专属多步 AI 流水线与自定义 Prompt，内置 OCR Playground 便于快速调试视觉识别准确率</sub> | `使用 Docker 部署并连接 Paperless-ngx API，在 Web UI 中为特定标签配置 Vision OCR 与字段抽取工…` |
| 15 | [**Horilla HRMS**](https://github.com/horilla/horilla-hr) | HR 简历筛选、ATS 与面试排期 | `Platform` | 强烈推荐 | ⭐ 1.59k<br><sub>2026-12-28</sub> | 基于 Django 构建的全功能开源 HRMS，内置可视化招聘看板、候选人管道、入职、考勤、请假、资产与发薪模块。<br><sub>💡 Python/Django 技术栈对 AI 工程师极其友好，社区广泛基于其招聘模块扩展邮箱自动拉取简历、LLM 0-100 分打分推荐与日历面试自动排期</sub> | `通过 Docker 或标准 Django 流程快速启动，利用 Python 生态直接接入 LLM API 与 Gmail/Outlook…` |
| 16 | [**Midday**](https://github.com/midday-ai/midday) | 开票、记账与财务对账 | `Platform` | 前沿追踪 | ⭐ 15.2k<br><sub>2026-06-13</sub> | 面向中小微团队与独立开发者的现代化开源财务中枢，融合开票、工时、收据智能收件箱、流水自动对账与嵌入式 AI 财务问答。<br><sub>💡 独创「Magic Inbox」可自动抓取邮箱收据与发票并匹配对应银行流水，内置 AI 财务助手支持自然语言盘点收支与税务凭证</sub> | `基于现代 TypeScript/Next.js 全栈架构，支持云端使用或按仓库说明自托管部署并接入邮箱与银行数据源` |
| 17 | [**Hirepanel**](https://github.com/punit2911/Hirepanel) | HR 简历筛选、ATS 与面试排期 | `Workflow` | 前沿追踪 | ⭐ 165<br><sub>2026-11-14</sub> | 2025-2026 新一代本地化多智能体 AI 简历筛选系统，主打证据溯源评分、防注入安全防护与人机协同招聘审批。<br><sub>💡 强制每项评分必须附带简历原文引证以消除 AI 幻觉，内置防 Prompt 注入护盾、盲审脱敏（Blind Redaction）、人工复核流及 n8n/FastAPI 自动化接口</sub> | `通过本地 Ollama 加载开源大模型并启动 FastAPI 服务，可无缝对接 n8n 或 Discord 实现合规级自动化初筛工作流` |
| 18 | [**Paperless-ngx MCP Server**](https://github.com/baruchiro/paperless-mcp) | 财务与文档 AI Agent MCP 生态 | `MCP Server` | 前沿追踪 | ⭐ 163<br><sub>2026-11-29</sub> | 将 Paperless-ngx 票据与合同档案库接入 Model Context Protocol 的开源 MCP Server，让 AI Agent 直接检索、归纳与批量整理企业文档。<br><sub>💡 TypeScript 重构增强版，支持文档全文搜索、下载、批量编辑以及标签/往来单位/文档类型管理；同生态还有 `nloui/paperless-mcp` 与 Docker 化 43 工具…</sub> | `在 Claude Desktop、Cursor 或自建 Agent 中配置 MCP stdio/HTTP 服务，传入 Paperless-…` |
| 19 | [**Actual Budget MCP Server**](https://github.com/agigante80/actual-mcp-server) | 财务与文档 AI Agent MCP 生态 | `MCP Server` | 前沿追踪 | ⭐ 95<br><sub>2026-12-28</sub> | 面向 Actual Budget 的高完备度 MCP Server，使 AI 助手能够通过自然语言深度查询交易流水、核对预算并编排分类规则。<br><sub>💡 内置 60+ 精细化工具，支持本地与远程 HTTP 传输、运行时多账本切换、原生 ActualQL 交易查询、规则/收款方管理及银行同步触发</sub> | `部署本地或远程 HTTP MCP 服务并绑定 Actual Budget 同步服务器与加密密码，赋能 AI Agent 执行预算分析与异常…` |
| 20 | [**Firefly III MCP Server**](https://github.com/etnperlong/firefly-iii-mcp) | 财务与文档 AI Agent MCP 生态 | `MCP Server` | 前沿追踪 | ⭐ 91<br><sub>2025-06-12</sub> | 连接 Firefly III 复式记账系统与大模型客户端的开源 MCP Server，支持对话式账户查询、交易分类核验与预算跟踪。<br><sub>💡 同时支持本地 Claude Desktop（stdio）与 Web 应用（Express/SSE）接入，助力 AI Agent 直接读取复式账本账户、预算与交易明细完成自然语言对账</sub> | `配置 Firefly III 个人访问令牌（PAT）并通过 stdio 或 SSE 启动 MCP 服务，建议生产环境配合只读策略与人工审批…` |
| 21 | [**Invoice2data**](https://github.com/invoice-x/invoice2data) | 发票文档归档与 OCR | `Tool` | 进阶扩展 | ⭐ 2.27k<br><sub>2026-12-29</sub> | 经典的开源 Python 发票抽取库与命令行工具，通过可扩展模板规则从结构相对固定的 PDF 商业发票中快速提取金额、税率与往来信息。<br><sub>💡 零大模型 Token 消耗且输出确定性极高，适合在 AI 发票管道中作为高频固定供应商单据的前置解析层，显著压降 API 成本</sub> | `通过 `pip install invoice2data` 安装，编写供应商 YAML 正则模板后经 CLI 或 Python SDK 批…` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] 数电票与各国电子发票（e-Invoicing / PEPPOL / UBL）原生解析与税务合规直连插件演进
- [ ] Open Banking（GoCardless/Plaid/银行直连）自动化流水拉取与多币种智能核销对账方案
- [ ] 本地化轻量化视觉大模型（VLM）替代云端 API 实现财务票据与合同零出域 OCR 抽取
- [ ] ERP 与财务账本 MCP Server 的细粒度 RBAC 权限治理、写操作审批流与完整审计追踪标准
- [ ] AI 简历筛选反算法偏见、可解释原文引证机制与 EU AI Act 等全球招聘合规框架适配
- [ ] 基于多智能体（Multi-Agent）的自动化月结关账（Close-the-Books）与异常交易风控预警实践
- [ ] n8n / Dify 社区企业级后台自动化蓝图（AP 应付三单匹配、HR 入离职全周期编排）持续沉淀与版本维护

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
