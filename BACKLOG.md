# 📥 未来更新留空区与定时发现池 — Awesome AI Automation Workflows & RPA Playbook

[← 返回 README](README.md) · [📋 全量索引表](INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-automation-workflows/)

> 最后同步时间：`2026-12-29`。本文件用于集中管理后续新增条目、各方向追踪清单以及每周 GitHub Actions 自动发现的新项目候选。

## 1. 顶层预留主题槽位（Reserved Slots）

| 槽位 ID | 目标分类 | 预留扩展方向 | 当前状态 | 说明 |
| :--- | :--- | :--- | :-: | :--- |
| `AUTO-01` | `n8n-ecosystem` | 2026+ AI Agent 原生 n8n 多智能体协同模板包 | 🟡 待补充 | 持续追踪高转化可一键导入的行业 JSON 模板 |
| `AUTO-02` | `browser-rpa-gui` | 零选择器视觉 GUI RPA（跨桌面与浏览器无脆弱定位） | 🟡 待补充 | 跟踪下一代 Computer-Use 自动化执行器 |
| `AUTO-03` | `commercial-packaging` | 企业自动化交付报价表、需求访谈清单与 SLA 合同模板 | 🟡 待补充 | 预留真实接单复盘与 ROI 测算案例 |

## 2. 定时巡检自动发现候选池（Auto-Discovered Inbox）

> 🟢 当前候选池为空。每周一定时工作流（或手动运行 `scheduled-update.yml`）会自动将新发现的高星项目填充到此处与 `data/pending_inbox.json`。

## 3. 手动快速录入模板（复制到 `data/catalog.json` 对应分类后运行 `python scripts/render_docs.py`）

```json
{
  "id": "custom-01",
  "name": "待补充项目或文章名称",
  "url": "https://github.com/owner/repo",
  "github_repo": "owner/repo",
  "category_id": "n8n-ecosystem",
  "category_title": "n8n 自动化引擎与高星工作流模板库",
  "subcategory": "子分类名",
  "resource_type": "GitHub Repo",
  "summary": "一句话清晰说明核心价值与适用场景",
  "highlights": "关键亮点或实测指标",
  "tags": [
    "Tag1",
    "Tag2"
  ],
  "author_or_org": "作者或机构",
  "year_or_status": "2026",
  "install_or_usage": "可选安装命令或入口",
  "recommended_level": "强烈推荐"
}
```

## 4. 12 大分类细分追踪清单（Watchlist）

### 01. n8n 自动化引擎与高星工作流模板库

- [ ] n8n 原生实例级 MCP Server、AI Workflow Builder 与官方 `n8n-io/skills` 的能力演进及工作流自动评测（Evaluation）体系
- [ ] n8n Verified Community Nodes 官方认证与安全沙箱机制的扩展，以及社区节点在 n8n Cloud 与自托管环境间的兼容性变化
- [ ] 面向生产级高并发场景的 Queue Mode（Redis + 多 Worker）、Kubernetes Helm 弹性伸缩与执行成本基准测试方案
- [ ] 工作流工程化与 DevOps 工具链：n8n 工作流 GitOps 双向同步、CI/CD 自动化回归测试与多环境凭据隔离开源方案
- [ ] 中国本土生态（飞书、企业微信、钉钉、微信生态及国内大模型 API）高星维护社区节点与垂直行业工作流模板增量
- [ ] n8n Sustainable Use License（SUL）商业授权边界调整动态，以及自托管企业版（`.ee`）多租户与嵌入式场景替代评估

### 02. Dify / Coze / FastGPT / Activepieces 编排底座

- [ ] Coze Studio 与 Coze Loop 开源社区生态：持续追踪字节跳动 coze-dev 系列仓库的第三方插件增长、多模态工作流节点以及与 CloudWeGo Eino 引擎的协同演进。
- [ ] Durable Execution（持久执行）与后台自主智能体底座：重点关注 Sim Studio 等支持长周期等待、断点续跑、容错重试与人工审批介入（Human-in-the-Loop）的新一代 Agent 运行时平台。
- [ ] Coding Agent 与可视化画布的双向融合（Vibe Workflow）：追踪 dify-mcp、Refly 等允许 Claude Code / Cursor 直接生成、调试、测试并版本化管理工作流 DSL 与 Agent Skills 的新工作范式。
- [ ] MCP 与 A2A 协议标准化落地：监控 Dify、Activepieces、Langflow、FastGPT 对 Streamable HTTP MCP、跨平台 Agent-to-Agent（A2A）通信及细粒度 OAuth 权限代理的原生支持深度。
- [ ] Agent-Native 文档访问层（DAL）演进：跟踪 RAGFlow 等深度文档理解引擎在复杂扫描 PDF、跨页表格解析、精准溯源引用以及与上层编排引擎解耦集成上的基准突破。
- [ ] 开源编排赛道的并购归档与许可证变更预警：借鉴 Flowise 被 Workday 收购后归档的行业教训，持续追踪头部开源底座的多租户许可条款变化、核心团队活跃度与社区维护 Fork 动态。
- [ ] 端云协同与本地开源模型深度适配：跟踪主流编排底座对 Ollama、vLLM、LiteLLM 路由网关以及低成本私有化硬件集群的一键部署与推理成本治理能力。

### 03. 浏览器自动化、开源 RPA 与桌面 Computer-Use

- [ ] 原生强化学习 GUI 基础模型（如 UI-TARS、Seed-VL、Qwen-VL 后续代际）在长链路跨应用任务中的端到端成功率与推理延迟突破
- [ ] AI 浏览器接入协议标准化演进：Playwright MCP、Chrome DevTools MCP、Agent Skills 与 Snapshot+Ref 极简上下文方案的生态收敛
- [ ] Computer-Use 2.0 混合执行架构成熟度：代码/API、操作系统 UIA/无障碍树与纯视觉定位之间的动态自适应路由
- [ ] 面向高并发 Agent 的轻量级跨 OS 沙箱（macOS / Windows / Linux / 移动端云机）冷启动速度与单会话算力成本优化
- [ ] “探索一次、编译固化”范式演进：AI 代理自动探索业务流程后沉淀为可审计、零 Token 消耗的确定性 Playwright/YAML 脚本
- [ ] 网站侧反机器人策略与 Agent 合规授权协议（受控凭据托管、OAuth 代理与人机接管标准）的行业规范落地
- [ ] 端侧小参数视觉模型结合轻量化屏幕解析器（OmniParser 类工具）在本地离线隐私办公自动化场景的商业化普及

### 04. 销售线索抓取、CRM 跟进与营销自动化

- [ ] MCP 协议驱动的 GTM 工具互操作标准：追踪 Twenty CRM、Postiz、Apify、Firecrawl 与 n8n 间基于 MCP 的端到端自主获客代理演进
- [ ] 开源版 Clay 电子表格与瀑布流富化引擎成熟度：持续关注 Fire Enrich、OpenGTM、Bricks 等项目在批量并发、多供应商路由与人工审核交互上的突破
- [ ] 多模态与全渠道 AI SDR 闭环：追踪 AgentSDR、OpenOutreach 等开源外联代理在邮件、LinkedIn、WhatsApp 及 AI 语音外呼上的合规落地与转化率基准
- [ ] 自托管发信基础设施的智能 IP 声誉自治：关注 Postal、BillionMail 与开源预热/黑名单监控工具的联动，降低冷启动投递进箱门槛
- [ ] 实时买方意图信号（Intent Signals）自动化捕获：追踪基于 GitHub Stars、招聘变更、融资公告与竞品评论监控的开源线索触发器
- [ ] 开源 CRM 原生工作流与 AI 副驾驶能力升级：持续跟踪 Twenty CRM、EspoCRM 与 Atomic CRM 的内置自动化编排及无代码数据建模进展
- [ ] 全球隐私合规与反垃圾邮件新规适配：追踪 Gmail/Yahoo/Microsoft 发信强认证政策、GDPR/CCPA 合规抓取与退订链路自动化审计工具

### 05. AI 智能客服、工单分流与多渠道 IM 机器人

- [ ] MCP 协议在主流工单系统（Chatwoot / Zammad / Frappe / Jira Service Management）中的标准化 Tool Schema 与权限审批演进
- [ ] 实时全双工语音与视频多模态 AI 客服（WebRTC + 端到端语音模型）在电话呼叫中心与售后排障中的开源替代方案
- [ ] 企微官方 AI 机器人、飞书卡片流式交互与 Meta WhatsApp Cloud API 新规下的零封号官方长连接接入实践
- [ ] 面向高合规行业（金融、医疗、跨境电商）的 Agent 行为护栏、防越权策略验证与自动化红队评测框架
- [ ] 从“回答问题”走向“端到端工单自愈”：客服 Agent 结合数据库只读查询、订单退款审批与运维自动化执行的闭环架构
- [ ] 已解决历史工单自动脱敏、反哺知识库切片更新与 RAG 幻觉率持续监控（LLMOps for CX）的开源工具链

### 06. 财务发票对账、HR 简历筛选与企业后台自动化

- [ ] 数电票与各国电子发票（e-Invoicing / PEPPOL / UBL）原生解析与税务合规直连插件演进
- [ ] Open Banking（GoCardless/Plaid/银行直连）自动化流水拉取与多币种智能核销对账方案
- [ ] 本地化轻量化视觉大模型（VLM）替代云端 API 实现财务票据与合同零出域 OCR 抽取
- [ ] ERP 与财务账本 MCP Server 的细粒度 RBAC 权限治理、写操作审批流与完整审计追踪标准
- [ ] AI 简历筛选反算法偏见、可解释原文引证机制与 EU AI Act 等全球招聘合规框架适配
- [ ] 基于多智能体（Multi-Agent）的自动化月结关账（Close-the-Books）与异常交易风控预警实践
- [ ] n8n / Dify 社区企业级后台自动化蓝图（AP 应付三单匹配、HR 入离职全周期编排）持续沉淀与版本维护

### 07. 数据采集 ETL、网页变更监控与自动报表告警

- [ ] MCP 原生监控与 Agent 双向交互：跟踪 changedetection.io、Metabase、TrendRadar 等 MCP Server 在多 Agent 自动巡检与根因问答中的标准化演进
- [ ] 多模态视觉变更检测：关注基于视觉大模型（VLM）的页面截图语义比对方案，解决 Canvas、反爬混淆及动态广告导致的传统 DOM Diff 误报问题
- [ ] “零数仓”边缘轻量分析栈：持续追踪 dlt + DuckDB + Evidence 在单机 VPS / GitHub Actions 中实现近零成本自动采集与静态周报发布的最佳实践
- [ ] AI 驱动的自适应爬虫自愈（Self-Healing Scrapers）：追踪 Firecrawl /agent、Crawl4AI 等在目标网页改版后自动修复提取 Schema 的工程落地
- [ ] AIOps 告警自愈闭环：跟踪 Keep 与 Kestra 深度联动，实现告警触发后自动执行诊断脚本、数据回补或容器重启的自治运维工作流
- [ ] 数据契约（Data Contracts）与实时可观测性：关注 Elementary 与 Bruin 在 Schema 漂移拦截、行级质量阈值告警与 CI/CD 数据门禁上的演进
- [ ] 开源商业化协议变动与替代方案：持续追踪 Airbyte 等核心 ETL 工具的开源许可策略变化，以及 Apache 2.0/MIT 许可替代生态的成熟度

### 08. 自动化必备 MCP Servers 与 Agent Skills 生态

- [ ] MCP OAuth 2.1 企业级联邦鉴权（SSO/RBAC）与细粒度策略审计网关的标准化落地
- [ ] MCP Apps 交互式 UI 协议（Chat 内直接渲染审批表单与可视化面板）的跨宿主互通演进
- [ ] 国产协同与 ERP 生态（钉钉、企业微信、金蝶、用友、影刀等）官方 Remote MCP 与 Skills 插件扩展
- [ ] Agent Skills 跨平台安全沙箱、依赖签名验证与供应链防投毒（Supply Chain Security）治理体系
- [ ] 超大规模工具集（1,000+ Tools）的动态语义路由（Tool Search）与极简 Token 压缩协议
- [ ] 面向长周期异步自动化任务（小时级/天级审批与批处理）的 MCP 异步回调与断点续跑规范
- [ ] 垂直行业“私有化 MCP + 可复用商业 Agent Skills”打包分发与按结果计费市场（Marketplace）演进

### 09. 企业私有化部署、模型网关与低成本自托管栈

- [ ] AI 网关与 MCP (Model Context Protocol) 统一代理融合：追踪 Bifrost、LiteLLM 等网关对 MCP 工具权限鉴权、审计日志与语义缓存的原生支持演进。
- [ ] 异构算力与 MoE 模型分布式推理优化：持续关注 vLLM 与 SGLang 在多机多卡 PD 分离（Prefill/Decode Disaggregation）、FP8/FP4 量化及 DeepSeek/Qwen 大参数 MoE 推理吞吐上的新特性。
- [ ] 去中心化自托管内网穿透生态：追踪 Pangolin（WireGuard 身份感知反代）、NetBird 与 Headscale 在替代商业 SaaS 隧道（Cloudflare Tunnel / Tailscale 控制面）方面的企业高可用实践。
- [ ] Rust 化与极轻量化自托管运维平台：观察 Komodo、Dokploy 与 Coolify 在多节点集群编排、无停机蓝绿发布及自动 S3 灾难恢复上的性能与资源占用演进。
- [ ] AI 密钥安全与动态凭据注入：跟进 Infisical 与 OpenBao 在 Agent 短期临时令牌（Ephemeral Credentials）签发、防 Prompt 注入泄密及零信任密钥轮换方面的落地能力。
- [ ] 边缘端与消费级硬件本地推理突破：跟踪 llama.cpp（GGUF 量化生态）与 Ollama 对多模态模型、统一内存加速（Apple Silicon / AMD ROCm / NPU）及长上下文显存压缩的支持进展。
- [ ] 开源协议变更与 Open-Core 商用风险监控：持续监测自托管核心组件（网关、PaaS、密钥库）的开源许可证变化及免费版功能边界，提前储备无商业限制的替代栈。

### 10. AI 智能爬虫、网页转 Markdown 与结构化抽取

- [ ] 端到端原生 Markdown 渲染小模型（如 ReaderLM 系列）在边缘端替代传统规则清洗器的性价比演进
- [ ] 浏览器原生 MCP 协议与 WebMCP 标准落地：网站主动向 AI Agent 暴露结构化动作与数据接口的新范式
- [ ] 超轻量非 Chromium 无头浏览器（如 Lightpanda）对复杂现代前端框架与 WebAssembly 的兼容度突破
- [ ] 多模态 VLM 端到端文档解析引擎（融合版面分析、跨页复杂表格、图表反演与公式 LaTeX 还原）的统一基准评测
- [ ] AI 爬虫合规与商业授权协议（robots.txt 扩展、llms.txt 标准、按抓取付费微结算机制）的生态采纳进展
- [ ] 带精准字符/边界框级溯源（Source Grounding）的结构化抽取框架在金融、医疗、法律高敏场景的零幻觉工程实践
- [ ] 自适应 DOM 追踪与“一次 LLM 生成解析器 + 永久零 Token 复用”混合架构的开源自动化框架演进

### 11. 工作流产品化、代部署交付 SOP 与商业变现路径

- [ ] AI Agent 按结果计费（Outcome-Based Billing）与混合 Token 计量标准在开源计费引擎中的落地演进
- [ ] MCP Server 商业化应用商店、OAuth 鉴权网关与按调用次数分润（Pay-per-Tool-Call）生态成熟度
- [ ] Lemon Squeezy 并入 Stripe 生态（2026–2027 过渡期）后全球独立开发者 MoR 平台的格局迁徙与费率竞争
- [ ] n8n、Dify 等主流工作流引擎在多租户 SaaS 封装、OEM 嵌入式白标授权与插件分成政策上的最新变化
- [ ] 面向工作流后端的零代码白标客户端门户（Client Portal / Wrapper）与一键微 SaaS 打包工具的开源替代方案
- [ ] AI 自动化代理机构针对 LLM 提示词漂移、外部 API 弃用及语音 Agent 延迟的自动化 SLA 可观测性与回归测试工具
- [ ] 面向中小企业的 AI 自动化合规交付套件（数据脱敏、凭据金库轮换、审计日志与 EU AI Act/GDPR 合规模板）

### 12. 高星自动化模板合集、Agent 示例与真实案例库

- [ ] 持续追踪面向企业 ERP/SAP/飞书/钉钉/微信生态的国产化 n8n 与 Dify DSL 私有化生产模板库
- [ ] 跟踪 MCP (Model Context Protocol) 标准化企业认证与权限治理模板（OAuth 2.1 / 细粒度审计）的开源最佳实践
- [ ] 监控跨终端 Agent Skills（如 Claude Code、Cursor、Gemini CLI 通用技能包）的自动化评测基准与版本安全审计工具
- [ ] 收集 2026–2027 年垂直行业（跨境电商、金融合规、工业制造、医疗病历）公开披露 Token 成本与真实 EBIT/ROI 回报周期的企业复盘案例
- [ ] 追踪多智能体协同协议（MCP + A2A）在跨组织自动化业务流中的开源参考实现与故障恢复模板
- [ ] 关注低代码工作流平台向“自然语言自动生成并自检 DSL / JSON 工作流”演进的高星 Skill 与生成器项目
- [ ] 持续补录 AI Agent 生产可观测性、防提示词注入（Prompt Injection）与成本熔断（Token Budget Guardrails）标准化落地样板
