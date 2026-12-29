# 03. 浏览器自动化、开源 RPA 与桌面 Computer-Use

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-automation-workflows/#cat=browser-rpa-gui) · [📥 待补充留空区](../BACKLOG.md)

> 全面收录 2025–2026 年最具代表性的 AI 浏览器代理、MCP 浏览器控制协议、反检测沙箱基建、桌面 Computer-Use / 多模态 GUI Agent 以及经典开源 RPA 框架，助力团队构建高可靠、低成本的“确定性引擎 + AI 自愈视觉”混合自动化生产线。

**本专题统计**：收录 **22** 条精选资源 ｜ GitHub 累计 **729,798** Stars ｜ 预留追踪槽位 **7** 个

## 🧭 专题深度综述与选型指南

### 一、技术范式演进与选型对比

浏览器自动化与桌面 RPA 正经历从“确定性脚本”向“多模态智能体（GUI Agent）”的结构性跃迁，目前形成四条清晰路线：
1. **确定性引擎与传统 RPA**：以 `Playwright`、`Robocorp RPA Framework`、`PyAutoGUI` 为代表，执行毫秒级、零 Token 成本、审计可控，但极度依赖 DOM 选择器或固定像素坐标，页面改版即失效。
2. **语义混合型 AI 浏览器代理**：`Browser Use`、`Stagehand`、`Skyvern` 将无障碍树/DOM 与大模型规划结合，用 `act()`、`extract()` 等原语实现跨站泛化与节点自愈，是当前 Web 自动化的主力生产层。
3. **协议化与低 Token 编码接入**：`Playwright MCP`、`Chrome DevTools MCP`、`Vercel Agent Browser` 主打为 AI 编程助手提供极简快照引用（如 `@e1`）与实时网络/控制台诊断，将单步上下文开销压降一个数量级。
4. **纯视觉与桌面 Computer-Use**：`Midscene.js`、`UI-TARS`、`Microsoft UFO`、`OmniParser V2`、`Cua`、`Agent-S` 突破浏览器边界，通过屏幕视觉解析、系统 UIA 控件树与隔离虚拟机接管原生桌面及移动端应用。

### 二、工业级实战打法

生产落地切忌“全链路纯视觉大模型硬刚”，最佳实践是**分层混合路由**：用 `Playwright`、API 或录制缓存承担 80% 稳定路径，仅在页面结构突变、非标弹窗或长尾站点触发 `Stagehand` / `Midscene` / `OmniParser` 视觉自愈；同时将探索成功的 Agent 轨迹沉淀为确定性脚本或缓存动作，兼顾泛化率与吞吐量。底座层面建议搭配 `Steel Browser` 或 `Cua` 实现会话复用、状态持久化与环境隔离。

### 三、商业化变现与避坑要点

商业交付常见三大深坑：一是**成本倒挂**，高频业务每步上传高清截图调用旗舰 VLM 极易吞噬毛利，应优先采用无障碍树文本快照 + 轻量端侧解析（如 `OmniParser V2` + `UI-TARS`）；二是**可靠性幻觉**，AI Agent 单步 95% 准确率在 20 步链路下综合成功率仅约 36%，必须拆分原子任务并叠加结果校验与断点重试；三是**合规与安全红线**，涉及登录认证、验证码、支付转账与隐私数据操作时，严禁绕过平台安全机制，务必设计 HITL（人机协同接管）门禁与最小权限沙箱，以“按成功业务结果计费”的垂直行业 RPA/代运营方案替代通用工具售卖。

## ⚡ 实操落地路线

1. 步骤 1（业务分级与选型）：将目标流程拆解为原子步骤，优先识别可用官方 API、CLI 或本地代码（Open Interpreter / RPA Framework）替代的环节，剩余界面操作按“稳定 Web / 动态 Web / 原生桌面”分别映射到 Playwright、Stagehand/Browser Use 与 Midscene/UI-TARS/UFO。
2. 步骤 2（搭建隔离沙箱与持久化会话）：Web 并发场景部署 Steel Browser 或容器化浏览器会话池，桌面级 Computer-Use 使用 Cua（macOS/Linux/Windows 虚拟机）或 Docker 桌面环境，严格隔离宿主机权限并做好登录态（user_data_dir/Cookie）加密托管。
3. 步骤 3（协议接入与低 Token 编排）：面向 AI 编程与日常工具调用优先接入 Playwright MCP、Chrome DevTools MCP 或 Vercel Agent Browser，利用无障碍树快照与 @e1 极简引用大幅压缩上下文，避免每步传输全量 DOM 或高分辨率截图。
4. 步骤 4（混合路由与视觉自愈兜底）：核心主干采用 Stagehand 或 Playwright 编写确定性动作并开启缓存；仅在选择器失效、Canvas/Electron 非标界面或跨端弹窗出现时，按需触发 OmniParser V2、Midscene.js 或 UI-TARS 进行视觉定位兜底。
5. 步骤 5（植入合规安全与人工接管门禁）：在涉及账号二次验证、验证码校验、财务支付、不可逆删除或敏感外发节点设置 HITL（Human-in-the-Loop）中断挂起，结合最大步数限制、域名白名单与动作超时熔断防止 Agent 死循环或越权操作。
6. 步骤 6（全链路可观测与轨迹固化降本）：记录每步 Trace、网络日志、截图与 Token 账单，定期将跑通的高频 AI 探索轨迹提炼固化为确定性 Playwright / YAML 回归脚本，实现成功率持续提升与边际推理成本断崖式下降。

## 🗺️ 领域生态图谱

```mermaid
flowchart TD
    A["业务自动化任务触发"] --> B{"目标环境与结构稳定性"}
    B -->|"高稳定 Web 或办公套件"| C["确定性引擎 (Playwright / RPA Framework)"]
    B -->|"跨站动态页面与非标表单"| D["AI 浏览器代理 (Browser Use / Stagehand / Skyvern)"]
    B -->|"AI 编程助手与运行时调试"| E["MCP 与轻量 CLI (Playwright MCP / DevTools MCP / Agent Browser)"]
    B -->|"原生桌面客户端与跨端 GUI"| F["Computer-Use 与视觉栈 (UI-TARS / Midscene / UFO / OmniParser)"]
    C --> G["隔离沙箱与会话基建 (Steel Browser / Cua / Patchright / Camoufox)"]
    D --> G
    E --> G
    F --> G
    G --> H{"高敏动作门禁 (登录 / 支付 / 验证码)"}
    H -->|"触发人工接管"| I["HITL 人工授权与确认"]
    H -->|"安全通过"| J["业务结果校验与确定性脚本沉淀"]
    I --> J
```

## 📚 精选索引表（共 22 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**Browser Use**](https://github.com/browser-use/browser-use) | AI 浏览器代理与自适应工作流 | `Framework` | 必看核心 | ⭐ 124.6k<br><sub>2026-12-28</sub> | 面向 AI Agent 的开源浏览器自动化旗舰框架，让大模型通过自然语言自主规划并操控真实浏览器完成多步 Web 任务。<br><sub>💡 v1.0 后重构为基于原始 CDP 的持久化 Python REPL 执行循环（底层结合 Pydantic AI），新增原生 CLI 与 --mcp 模式，支持持久化 user_data_…</sub> | `uv tool install browser-use 或 pip install browser-use` |
| 2 | [**Playwright**](https://github.com/microsoft/playwright) | 确定性浏览器自动化底座 | `Framework` | 必看核心 | ⭐ 103.8k<br><sub>2026-12-29</sub> | 微软开源的跨浏览器端到端测试与自动化核心引擎，原生支持 Chromium、Firefox 与 WebKit。<br><sub>💡 几乎所有现代 Web 自动化与 AI 浏览器代理的事实工业标准底座；内置自动等待、录制生成器（Codegen）、Trace Viewer 全链路回放、跨浏览器引擎支持以及面向 Agent…</sub> | `npm init playwright@latest 或 pip install playwright && playwright ins…` |
| 3 | [**Playwright MCP**](https://github.com/microsoft/playwright-mcp) | 浏览器 MCP 与 Agent 协议 | `MCP Server` | 必看核心 | ⭐ 41.6k<br><sub>2026-12-28</sub> | 微软官方基于 Playwright 打造的 Model Context Protocol（MCP）服务端，让 LLM 通过标准协议安全操控浏览器。<br><sub>💡 默认以结构化无障碍树（Accessibility Tree）而非昂贵截图像素向大模型暴露页面元素，响应快、确定性高且显著降低多模态 Token 消耗，可零代码接入 Claude Deskt…</sub> | `npx @playwright/mcp@latest （在 MCP 客户端配置中直接引用）` |
| 4 | [**UI-TARS Desktop & Agent TARS**](https://github.com/bytedance/UI-TARS-desktop) | 桌面 Computer-Use 与多模态 GUI Agent | `Platform` | 必看核心 | ⭐ 39.6k<br><sub>2026-10-09</sub> | 基于 UI-TARS 与多模态模型的开源桌面级 GUI 智能体应用及 Agent TARS 通用多模态工作流技术栈。<br><sub>💡 包含两大核心形态：面向普通用户的跨平台原生桌面应用 UI-TARS Desktop（支持本地/远程电脑与浏览器精确坐标操控），以及面向开发者的多模态工作流引擎 Agent TARS（深度集…</sub> | `从 GitHub Releases 下载 macOS/Windows 安装包，或使用 npx @agent-tars/cli 启动 Age…` |
| 5 | [**Stagehand**](https://github.com/browserbase/stagehand) | AI 浏览器代理与自适应工作流 | `Framework` | 必看核心 | ⭐ 26.4k<br><sub>2026-12-24</sub> | 由 Browserbase 开源的 AI 原生浏览器自动化 SDK（支持 TypeScript/Python/Go），融合 Playwright 代码控制与自然语言自愈原语。<br><sub>💡 在代码确定性与 AI 泛化力之间取得极佳平衡：既支持标准 Playwright 选择器语法，又提供自愈式 AI 原语（act/extract/observe/agent），并官方配套 @b…</sub> | `npm install @browserbasehq/stagehand zod （官方 MCP：@browserbasehq/mcp）` |
| 6 | [**Microsoft OmniParser V2**](https://github.com/microsoft/OmniParser) | 屏幕视觉解析与坐标定位 | `Tool` | 必看核心 | ⭐ 25.7k<br><sub>2026-11-25</sub> | 微软研究院开源的纯视觉屏幕解析引擎，将任意 UI 截图结构化为带数字编号与功能描述的可交互控件框。<br><sub>💡 精准解决通用大模型“看得懂屏幕却点不准像素坐标”的顽疾：结合微调 YOLO 检测器与 Florence-2 图标语义描述，V2 版本将单帧延迟压降 60%（约 0.6~0.8 秒）并大幅提…</sub> | `克隆仓库下载 Hugging Face OmniParser-v2.0 权重，运行 gradio_demo.py 或启动 OmniTool…` |
| 7 | [**Midscene.js**](https://github.com/web-infra-dev/midscene) | 视觉 UI 自动化与跨端测试 | `Framework` | 必看核心 | ⭐ 16.1k<br><sub>2026-12-29</sub> | 字节跳动 Web Infra 团队开源的纯视觉驱动 UI 自动化与自然语言 E2E 测试框架，以人类视角理解屏幕并执行操作。<br><sub>💡 彻底摆脱脆弱 DOM 选择器与平台控件 ID，跨平台支持 Web（Puppeteer/CDP）、Desktop（macOS/Windows/Linux）、Android（ADB）、iOS（…</sub> | `npm install @midscene/web （另有 @midscene/android、@midscene/ios、Chrome…` |
| 8 | [**PyAutoGUI**](https://github.com/asweigart/pyautogui) | 经典开源 RPA 与键鼠自动化 | `Tool` | 必看核心 | ⭐ 12.8k<br><sub>2024-08-20</sub> | 最经典的跨平台 Python GUI 键鼠自动化标准库，用于以编程方式精确控制鼠标、键盘与屏幕图像匹配。<br><sub>💡 零复杂依赖、跨 Windows/macOS/Linux 提供统一的鼠标移动点击、键盘输入、组合热键、屏幕截图与模板图像定位 API，并内置鼠标甩角紧急中止保护（FAILSAFE）；大量开源…</sub> | `pip install pyautogui` |
| 9 | [**UI-TARS**](https://github.com/bytedance/UI-TARS) | 桌面 Computer-Use 与多模态 GUI Agent | `GitHub Repo` | 必看核心 | ⭐ 11.7k<br><sub>2026-01-27</sub> | 字节跳动开源的原生 GUI Agent 多模态大模型家族，专为跨桌面、浏览器与移动端的端到端图形界面操控而训练。<br><sub>💡 采用端到端视觉感知、推理与动作预测统一架构，结合大规模 GUI 轨迹数据与强化学习训练，在 OSWorld、ScreenSpot 等桌面与移动端基准上处于开源第一梯队，支持本地私有化部署以…</sub> | `从 Hugging Face 拉取 UI-TARS / UI-TARS-1.5 权重并通过 vLLM 部署 OpenAI 兼容视觉推理端点` |
| 10 | [**Open Interpreter**](https://github.com/openinterpreter/openinterpreter) | 本地自然语言代码与系统操控 | `Tool` | 强烈推荐 | ⭐ 69.1k<br><sub>2026-12-28</sub> | 知名开源本地自然语言代码解释器，让大模型直接在用户电脑上编写并运行 Python、Shell 与 JavaScript 完成系统任务。<br><sub>💡 相比纯模拟键鼠点击，通过直接生成并执行本地代码完成文件批处理、系统配置、音视频剪辑与数据分析往往快 10 倍且更稳健；提供交互式终端审批确认机制与 OS Mode，适合作为混合自动化架构中…</sub> | `pip install open-interpreter && interpreter （桌面视觉操控可加 --os 参数）` |
| 11 | [**Chrome DevTools MCP**](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 浏览器 MCP 与 Agent 协议 | `MCP Server` | 强烈推荐 | ⭐ 64.9k<br><sub>2026-12-28</sub> | Google Chrome DevTools 团队官方开源的 MCP 服务端，专注为 AI 编程代理提供运行时深度调试与性能剖析能力。<br><sub>💡 与侧重页面交互的 Playwright MCP 形成互补：直连 Chrome DevTools Protocol（CDP）底层诊断能力，向编程 Agent 实时提供网络请求详情、Conso…</sub> | `npx -y chrome-devtools-mcp@latest （或在 MCP 配置中设置 args: ["-y", "chrome-…` |
| 12 | [**Skyvern**](https://github.com/Skyvern-AI/skyvern) | AI 浏览器代理与自适应工作流 | `Platform` | 强烈推荐 | ⭐ 23.8k<br><sub>2026-12-28</sub> | 结合大语言模型与计算机视觉的开源企业级浏览器 RPA 平台，提供无代码工作流编排与 Playwright 兼容 SDK。<br><sub>💡 内置持久化浏览器会话池以大幅降低冷启动耗时，支持带 JWT 鉴权的实时 CDP 流式调试与可视化 Debugger UI；集成 LiteLLM 兼容百余种模型与成本追踪，并提供 HTTP…</sub> | `pip install skyvern && skyvern quickstart 或通过 Docker Compose 自托管部署` |
| 13 | [**Microsoft UFO (UFO² / UFO³)**](https://github.com/microsoft/UFO) | 桌面 Computer-Use 与多模态 GUI Agent | `Framework` | 强烈推荐 | ⭐ 10.3k<br><sub>2026-10-30</sub> | 微软研究院开源的 Windows 操作系统级多智能体桌面框架，通过 Host Agent 与 App Agent 协同接管跨应用办公流程。<br><sub>💡 由首代双智能体架构演进为 UFO²（Windows Desktop AgentOS）与 UFO³ Galaxy（跨 Windows/Linux 多设备协同编排）；最大工程优势是深度融合 W…</sub> | `git clone https://github.com/microsoft/UFO && pip install -r requirem…` |
| 14 | [**Steel Browser**](https://github.com/steel-dev/steel-browser) | 浏览器沙箱与反检测基建 | `Platform` | 强烈推荐 | ⭐ 8.16k<br><sub>2026-12-22</sub> | 专为 AI Agent 打造的开源容器化浏览器沙箱与会话托管基础设施，提供开箱即用的浏览器 API 运行时。<br><sub>💡 将无头浏览器池化为可按 API 调度的容器化微沙箱，开箱集成会话管理、代理路由、页面状态抓取与隐身配置，无缝对接 Browser Use、Playwright 与 Puppeteer，是从…</sub> | `docker run -p 3000:3000 ghcr.io/steel-dev/steel-browser 或使用仓库 Docker…` |
| 15 | [**Robocorp RPA Framework**](https://github.com/robocorp/rpaframework) | 经典开源 RPA 与键鼠自动化 | `Framework` | 强烈推荐 | ⭐ 1.59k<br><sub>2026-12-21</sub> | 企业级开源 RPA 组件库集合，同时支持 Python 与 Robot Framework，提供完备的办公软件与业务系统自动化能力。<br><sub>💡 覆盖 Excel、PDF、SAP、邮件、桌面 Windows UI、数据库与主流云服务的海量企业级确定性关键字库；随着团队演进至 Sema4.ai，仓库已兼容 rpaframework-s…</sub> | `pip install rpaframework （可直接用于 Python 脚本或 Robot Framework .robot 流程）` |
| 16 | [**Vercel Agent Browser**](https://github.com/vercel-labs/agent-browser) | 浏览器 MCP 与 Agent 协议 | `Tool` | 前沿追踪 | ⭐ 57.0k<br><sub>2026-12-29</sub> | Vercel Labs 专为 AI 编程代理设计的高性能 Rust 浏览器自动化 CLI，以极简上下文占用实现快速稳定的网页交互。<br><sub>💡 直击传统 MCP 动辄倾倒数千行 DOM 导致上下文爆炸的痛点：采用 Rust CLI + 常驻守护进程架构，首创紧凑快照引用（如 @e1）与操作后增量观察（--observe），支持多会…</sub> | `npm install -g agent-browser （通过命令行 open / snapshot / click @e1 驱动）` |
| 17 | [**Cua (Computer-Use Infrastructure)**](https://github.com/trycua/cua) | 桌面 Computer-Use 与多模态 GUI Agent | `Platform` | 前沿追踪 | ⭐ 37.3k<br><sub>2026-12-29</sub> | 面向 Computer-Use 2.0 的开源全栈基础设施，集跨操作系统沙箱、原生执行驱动与评测基准于一体。<br><sub>💡 直面桌面 Agent“难隔离、难并发、难评测”的工程痛点：提供支持 Apple Silicon macOS（基于 Lume 虚拟化）、Linux 与 Windows 的隔离沙箱，配套可通过…</sub> | `参考仓库使用 Cua Python SDK、Cua Driver MCP 及 Lume 本地虚拟机一键拉起隔离桌面沙箱` |
| 18 | [**Nanobrowser**](https://github.com/nanobrowser/nanobrowser) | AI 浏览器代理与自适应工作流 | `Tool` | 前沿追踪 | ⭐ 14.7k<br><sub>2026-12-04</sub> | 开源本地优先的 Chrome 浏览器扩展型 AI 代理，直接在浏览器侧边栏自动化执行多步网页任务。<br><sub>💡 无需搭建云端浏览器或暴露账号密码，直接在 Chrome 侧边栏复用用户已登录会话与自有大模型 API Key，采用多智能体协作完成日常网页信息采集、填表与运营动作，适合个人与轻量化隐私办公。</sub> | `从 Chrome Web Store 安装扩展或克隆仓库 pnpm install && pnpm build 加载本地 unpacked…` |
| 19 | [**Agent-S**](https://github.com/simular-ai/Agent-S) | 桌面 Computer-Use 与多模态 GUI Agent | `Framework` | 前沿追踪 | ⭐ 13.4k<br><sub>2026-12-28</sub> | 由 Simular AI 开源的自主桌面操作智能体框架，旨在让 AI 如人类般规划并执行跨操作系统复杂任务。<br><sub>💡 提出智能体计算机接口（ACI）抽象层，融合分层任务规划、在线知识检索与基于历史轨迹的经验学习机制，在长周期多应用桌面任务与跨平台异常恢复方面具有领先的学术与工程参考价值。</sub> | `pip install gui-agents （配置多模态规划模型与视觉定位模型 API 后运行 CLI）` |
| 20 | [**Camoufox**](https://github.com/daijro/camoucat) | 浏览器沙箱与反检测基建 | `Tool` | 进阶扩展 | ⭐ 15.3k<br><sub>2026-12-29</sub> | 基于 Firefox 深度定制的开源反检测浏览器，在浏览器引擎源码层进行指纹仿真。<br><sub>💡 不同于容易被识破的 JS 注入篡改，Camoufox 在 C++ 浏览器源码层实现设备指纹、字体、WebGL 与导航器属性的一致性仿真，并与 Playwright 接口高度兼容，适合高对抗…</sub> | `pip install -U camoufox[geoip] && python -m camoufox fetch` |
| 21 | [**TagUI**](https://github.com/aisingapore/TagUI) | 经典开源 RPA 与键鼠自动化 | `Tool` | 进阶扩展 | ⭐ 6.36k<br><sub>2026-11-08</sub> | 由 AI Singapore 发起的免费开源命令行数字流程自动化（RPA）工具，支持跨平台网页、桌面与命令行流程编排。<br><sub>💡 支持近自然语言声明式脚本（如 click / type / snap / live 模式）及多语言语法，并集成计算机视觉图像匹配与 OCR，极大降低非程序员编写轻量桌面/网页流程的门槛；目…</sub> | `下载官方打包版本或通过 Python 封装（rpa / tagui）调用命令行执行 .tag 流程脚本` |
| 22 | [**Patchright**](https://github.com/Kaliiiiiiiiii-Vinyzu/patchright) | 浏览器沙箱与反检测基建 | `Tool` | 进阶扩展 | ⭐ 5.56k<br><sub>2026-12-28</sub> | 面向反检测场景打补丁的开源 Playwright 分支，在底层消除常见 CDP 自动化暴露特征。<br><sub>💡 无需重写现有 Playwright 业务代码，在底层直接修补 Runtime.enable 泄漏、navigator.webdriver 标志与隔离上下文特征，显著降低自动化测试与合规数据…</sub> | `pip install patchright && patchright install chromium 或 npm install p…` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] 原生强化学习 GUI 基础模型（如 UI-TARS、Seed-VL、Qwen-VL 后续代际）在长链路跨应用任务中的端到端成功率与推理延迟突破
- [ ] AI 浏览器接入协议标准化演进：Playwright MCP、Chrome DevTools MCP、Agent Skills 与 Snapshot+Ref 极简上下文方案的生态收敛
- [ ] Computer-Use 2.0 混合执行架构成熟度：代码/API、操作系统 UIA/无障碍树与纯视觉定位之间的动态自适应路由
- [ ] 面向高并发 Agent 的轻量级跨 OS 沙箱（macOS / Windows / Linux / 移动端云机）冷启动速度与单会话算力成本优化
- [ ] “探索一次、编译固化”范式演进：AI 代理自动探索业务流程后沉淀为可审计、零 Token 消耗的确定性 Playwright/YAML 脚本
- [ ] 网站侧反机器人策略与 Agent 合规授权协议（受控凭据托管、OAuth 代理与人机接管标准）的行业规范落地
- [ ] 端侧小参数视觉模型结合轻量化屏幕解析器（OmniParser 类工具）在本地离线隐私办公自动化场景的商业化普及

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
