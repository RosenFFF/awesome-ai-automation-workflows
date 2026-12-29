# 09. 企业私有化部署、模型网关与低成本自托管栈

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-automation-workflows/#cat=local-private-deploy) · [📥 待补充留空区](../BACKLOG.md)

> 聚焦企业私有化 AI 落地与中小团队极致降本增效，全面梳理从边缘零信任穿透、自动 HTTPS 反代、低成本自托管 PaaS、开源密钥托管、本地/集群 LLM 推理引擎到多模型统一网关与计费分发的完整开源基础设施栈。

**本专题统计**：收录 **21** 条精选资源 ｜ GitHub 累计 **1,239,633** Stars ｜ 预留追踪槽位 **7** 个

## 🧭 专题深度综述与选型指南

### 架构分层与核心选型对比

企业级私有化部署与低成本自托管栈可分为五层：**边缘穿透与反代层**（Cloudflare Tunnel、Tailscale、Pangolin、Traefik、Caddy）、**容器与 PaaS 编排层**（Coolify、Dokploy、Portainer、Komodo）、**密钥安全层**（Infisical、OpenBao）、**私有化模型推理层**（Ollama、vLLM、SGLang、llama.cpp）及**统一模型网关层**（LiteLLM、New API、One API、Bifrost、OpenRouter）。

选型需按业务体量精准匹配：
- **部署平台**：全托管 Git-push 体验首选 **Coolify**（280+ 模板）或 **Dokploy**（TypeScript 轻量栈 + 原生 Swarm）；纯容器可视化运维选 **Portainer**；多机低内存编排追踪 **Komodo**（Rust）。
- **推理引擎**：个人与边缘节点用 **Ollama / llama.cpp**；团队高并发 GPU 集群用 **vLLM**（PagedAttention），多轮 Agent 与结构化输出场景优先评估 **SGLang**（RadixAttention）。
- **模型网关**：工程团队统一多模型 SDK 与预算控制选 **LiteLLM**；面向客户分销、额度充值与中文生态对接选 **New API**；超低延迟与 MCP 路由追踪 **Bifrost**（Go）；零运维快速验证直接接入 **OpenRouter**。

### 低成本实战打法

中小团队与独立开发者可用“**百元级 VPS + 闲置算力机**”组合替代昂贵云托管：公网廉价 VPS 运行 **Dokploy/Coolify**（内置 Traefik 自动 HTTPS）承载网关与前端门户，公司内网 GPU 机器通过 **Tailscale** 或 **Pangolin** 零开端口安全回连，所有上游 API Key 与数据库凭据统一托管于 **Infisical**，杜绝 `.env` 明文泄露。

### 商业化变现与避坑要点

1. **防算力套利与超支**：对外提供 AI SaaS 或 API 中转时，必须在 **New API / LiteLLM** 层强制开启虚拟 Key 限额、RPM 限流与多渠道自动故障转移（Fallback），避免单一上游宕机或恶意刷量击穿成本。
2. **协议与合规边界**：自托管免费开源核心时注意区分 Open-Core 企业功能门槛（如 Infisical 企业审计、Portainer BE），高敏感合规场景可切换纯 MPL 2.0 协议的 **OpenBao**。
3. **穿透隐私权衡**：**Cloudflare Tunnel** 虽零成本但存在流量解密托管风险，金融与政企私有化交付建议使用 **Pangolin** 或 **Tailscale + Caddy** 保留端到端控制权。

## ⚡ 实操落地路线

1. 步骤 1（底层 PaaS 初始化）：购置 1 台低成本公网 Linux VPS，运行一键脚本安装 Dokploy 或 Coolify，绑定自有域名并启用内置 Traefik 自动签发 Let's Encrypt HTTPS 证书，开启基础防火墙仅放行 80/443 与受控 SSH 端口。
2. 步骤 2（密钥托管基建）：在 PaaS 内一键拉起 Infisical（或高合规场景部署 OpenBao），将所有上游 LLM API Key、数据库密码与 Webhook Secret 统一迁入密钥库，彻底清除仓库与宿主机中的明文 .env 文件。
3. 步骤 3（内网算力零信任互联）：在企业内网 GPU 服务器或本地算力机上部署 Ollama（轻量）或 vLLM/SGLang（高并发），通过 Tailscale 组建加密 Mesh 网络或部署 Pangolin/Cloudflare Tunnel 实现免公网 IP、免开入站端口的安全回连。
4. 步骤 4（统一模型网关上线）：在公网 VPS 部署 LiteLLM（研发治理导向）或 New API（计费分销导向），配置内网私有模型与 OpenRouter/官方商用模型的多路渠道，统一对外暴露标准 OpenAI 协议入口并设定 Fallback 故障转移策略。
5. 步骤 5（门户与自动化业务接入）：通过 Docker Compose 部署 Open WebUI（企业内部 AI 门户）与 n8n（AI 工作流引擎），将所有下游应用的 Base URL 与虚拟 Key 指向统一网关，按部门或客户粒度分配限流（RPM/TPM）与月度预算硬上限。
6. 步骤 6（监控告警与灾备闭环）：利用 Dokploy/Coolify 或 Komodo 配置容器资源告警与数据库定时加密备份至兼容 S3 对象存储，定期复核网关 Token 消耗审计日志并演练单点故障切换。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
    User["用户端 / Agent 应用"] --> Edge["边缘接入层 (Cloudflare Tunnel / Pangolin / Tailscale)"]
    Edge --> Proxy["反向代理与自动 HTTPS (Traefik / Caddy)"]
    Proxy --> PaaS["自托管 PaaS 与运维层 (Coolify / Dokploy / Portainer)"]
    PaaS --> Gateway["模型统一网关层 (LiteLLM / New API / Bifrost)"]
    Secrets["密钥管理中心 (Infisical / OpenBao)"] -.-> Gateway
    Secrets -.-> PaaS
    Gateway --> LocalLLM["私有化 GPU 推理集群 (vLLM / SGLang / Ollama)"]
    Gateway --> CloudAPI["外部聚合与商用模型 (OpenRouter / 上游 API)"]
    PaaS --> UI["私有交互与工作流门户 (Open WebUI / n8n)"]
    UI --> Gateway
```

## 📚 精选索引表（共 21 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**Ollama**](https://github.com/ollama/ollama) | 私有化推理与交互层 | `Tool` | 必看核心 | ⭐ 191.8k<br><sub>2026-12-29</sub> | 本地与单机大模型运行的事实标准工具，以类似 Docker 的命令行体验管理并运行开源 LLM 与多模态模型。<br><sub>💡 单二进制极简封装 GGUF 权重拉取、量化加载与显存管理，跨 macOS (Apple Silicon)、Linux 与 Windows 开箱即用，天然适合本地开发、PoC 验证与单机轻量…</sub> | `安装客户端后执行 ollama run <model> 即可下载并运行模型，默认在 11434 端口暴露 REST 及 OpenAI 兼容…` |
| 2 | [**vLLM**](https://github.com/vllm-project/vllm) | 私有化推理与交互层 | `Framework` | 必看核心 | ⭐ 99.8k<br><sub>2026-12-29</sub> | 企业生产级高吞吐大模型推理与服务引擎，专为团队共享 GPU 服务器与多并发推理集群打造。<br><sub>💡 首创 PagedAttention 高效管理 KV Cache 显存碎片，大幅提升多用户高并发吞吐与 128k+ 长上下文推理效率，直接提供 OpenAI 兼容生产级服务端点。</sub> | `通过 pip install vllm 或官方 CUDA Docker 镜像部署，执行 vllm serve <model> 默认在 80…` |
| 3 | [**Caddy**](https://github.com/caddyserver/caddy) | 反向代理与零信任穿透 | `Tool` | 必看核心 | ⭐ 80.6k<br><sub>2026-12-29</sub> | 以默认自动 HTTPS 与极简配置闻名的现代开源 Web 服务器与反向代理工具，深受低运维成本自托管团队青睐。<br><sub>💡 仅需数行人类可读的 Caddyfile 即可完成反向代理与全自动 HTTPS（内置 ACME/DNS-01 挑战），零 Nginx 繁琐配置负担，单 Go 二进制部署稳定省心，并拥有丰富的…</sub> | `安装单二进制或运行官方 Docker 镜像，编写包含域名与 reverse_proxy 指令的 Caddyfile 即可自动启用 HTTP…` |
| 4 | [**Coolify**](https://github.com/coollabsio/coolify) | 自托管 PaaS 与容器运维 | `Platform` | 必看核心 | ⭐ 68.8k<br><sub>2026-12-28</sub> | 开源自托管 PaaS 领军平台，将任意廉价 VPS 或裸金属服务器变成媲美 Vercel、Heroku、Netlify 的私有云应用托管中心。<br><sub>💡 支持 GitHub/GitLab Push 自动构建部署（Nixpacks/Dockerfile）、280+ 一键应用与数据库模板、Traefik/Caddy 自动签发 Let's Enc…</sub> | `在全新 Linux VPS 上以 root 执行官方一键脚本：curl -fsSL https://cdn.coollabs.io/coo…` |
| 5 | [**LiteLLM**](https://github.com/BerriAI/litellm) | 模型网关与统一路由 | `Framework` | 必看核心 | ⭐ 66.3k<br><sub>2026-12-29</sub> | 开源 Python SDK 与企业级 LLM 代理网关，将 OpenAI、Anthropic、Gemini、AWS Bedrock、Vertex AI 及本地 Ollama/vLLM 统一封装为标准 OpenAI 协议接口。<br><sub>💡 支持 100+ 主流与私有模型供应商的 OpenAI 兼容格式转换；内置虚拟 Key 预算控制、RPM/TPM 限流、多模型 Fallback 故障转移与消费追踪，适合工程研发团队生产级治…</sub> | `pip install 'litellm[proxy]' 或 uv add litellm；亦可通过官方 Docker 镜像启动 Lite…` |
| 6 | [**Traefik**](https://github.com/traefik/traefik) | 反向代理与零信任穿透 | `Tool` | 必看核心 | ⭐ 66.2k<br><sub>2026-12-24</sub> | 云原生动态反向代理与边缘负载均衡器，专为 Docker 容器与微服务架构的自动化路由及 SSL 管理而生。<br><sub>💡 原生监听 Docker 标签（Labels）实现服务零重启自动发现与动态路由，自动申请并续期 Let's Encrypt HTTPS 证书，同时是 Coolify 与 Dokploy 底层…</sub> | `通过 Docker Compose 挂载 /var/run/docker.sock 运行 Traefik 容器，在业务容器上添加路由与 T…` |
| 7 | [**New API**](https://github.com/QuantumNous/new-api) | 模型网关与统一路由 | `GitHub Repo` | 必看核心 | ⭐ 54.4k<br><sub>2026-12-28</sub> | 新一代开源 AI 模型接口聚合与商业分发管理系统，支持将多家大模型供应商 API 统一聚合、二次分发、按 Token 精准计费与额度管控。<br><sub>💡 在 One API 基础上深度演进，强化高并发缓存、精细化倍率计费、兑换码与多渠道聚合调度，是国内与出海团队自建 API 中转站及企业内部多部门配额分发的头号开源方案。</sub> | `通过 Docker 或 Docker Compose 一键部署，挂载 MySQL/SQLite 与 Redis 持久化数据卷后在 Web…` |
| 8 | [**Tailscale**](https://tailscale.com) ([GitHub](https://github.com/tailscale/tailscale)) | 反向代理与零信任穿透 | `Platform` | 必看核心 | ⭐ 41.9k<br><sub>2026-12-28</sub> | 基于 WireGuard 的零配置 Mesh VPN 与零信任组网平台，免公网 IP 安全互联多地服务器、办公内网与私有模型推理节点。<br><sub>💡 基于 WireGuard 打造零配置点对点加密 Mesh 网络，轻松穿透 CGNAT 与多层企业防火墙，打通公网 VPS 与内网 GPU 算力机；搭配 ACL 细粒度鉴权，若需完全去中心化…</sub> | `在公网 VPS 与内网 GPU 服务器安装 Tailscale 客户端后执行 tailscale up 组网，或用 tailscale s…` |
| 9 | [**Dokploy**](https://github.com/Dokploy/dokploy) | 自托管 PaaS 与容器运维 | `Platform` | 必看核心 | ⭐ 39.3k<br><sub>2026-12-28</sub> | 高速崛起的现代轻量级开源 PaaS 与容器编排平台，在极简开发体验与底层 Docker Compose/Swarm 控制力间取得绝佳平衡。<br><sub>💡 基于 TypeScript/Next.js 构建，界面现代响应迅捷；深度兼顾 Git 源码构建、原生 Docker Compose 编排与 Docker Swarm 多机集群，内置 CPU…</sub> | `在 Linux 服务器上执行官方一键安装命令：curl -sSL https://dokploy.com/install.sh \| sh` |
| 10 | [**Infisical**](https://github.com/Infisical/infisical) | 密钥安全与私有 AI 模板 | `Platform` | 必看核心 | ⭐ 34.6k<br><sub>2026-12-28</sub> | 面向开发与运维团队的开源密钥、环境变量与证书集中管理平台，统一守护大模型 API Key 与数据库核心凭据。<br><sub>💡 以现代化 Web 控制台、CLI、SDK 与 K8s Operator 彻底取代散落各处的 .env 明文文件，支持环境隔离、版本回滚及与 GitHub Actions/Docker 流水…</sub> | `通过官方 Docker Compose（依赖 PostgreSQL 与 Redis）自托管部署，应用启动时用 infisical run…` |
| 11 | [**Cloudflare Tunnel (cloudflared)**](https://github.com/cloudflare/cloudflared) | 反向代理与零信任穿透 | `Tool` | 必看核心 | ⭐ 17.1k<br><sub>2026-12-28</sub> | Cloudflare 官方开源内网穿透守护进程，零服务器带宽成本安全暴露家庭实验室与企业内网私有化应用。<br><sub>💡 完全无需公网 IP 或在防火墙开放任何入站端口，仅通过出站加密隧道即可将内网 AI 服务接入 Cloudflare 全球边缘网络，免费叠加 DDoS 防护、WAF 与 Zero Trust…</sub> | `在 Cloudflare Zero Trust 后台创建 Tunnel 后，在内网通过系统服务或 Docker 容器运行 cloudfla…` |
| 12 | [**OpenRouter**](https://openrouter.ai) | 模型网关与统一路由 | `Platform` | 必看核心 | —<br><sub>2023–2026 行业主流托管平台</sub> | 行业主流的托管式大模型统一路由与聚合市场平台，通过单一 OpenAI 兼容端点无缝路由至全球 700+ 商用与开源模型供应商。<br><sub>💡 零基础设施运维，单接口覆盖数百款主流与开源大模型；支持多供应商自动路由、故障转移、按量透传无固定 SaaS 订阅月费，是 MVP 验证与备用兜底渠道的极佳选择。</sub> | `在现有 OpenAI SDK 中将 baseURL 指向 https://openrouter.ai/api/v1 并替换为 OpenRo…` |
| 13 | [**Open WebUI**](https://github.com/open-webui/open-webui) | 私有化推理与交互层 | `GitHub Repo` | 强烈推荐 | ⭐ 162.4k<br><sub>2026-12-29</sub> | 功能完备的自托管 AI 对话与知识库门户前端，让企业非技术成员通过浏览器安全使用私有化部署的大模型能力。<br><sub>💡 提供类 ChatGPT 企业级交互界面，内置多用户 RBAC 权限管理、本地知识库 RAG、联网检索与函数扩展，无缝对接 Ollama、vLLM、SGLang 及 LiteLLM/New…</sub> | `通过 Docker 或 Docker Compose 一键部署，在环境变量中绑定 Ollama 地址或任意 OpenAI 兼容网关 URL…` |
| 14 | [**llama.cpp**](https://github.com/ggml-org/llama.cpp) | 私有化推理与交互层 | `GitHub Repo` | 强烈推荐 | ⭐ 141.1k<br><sub>2026-12-29</sub> | 开源本地与边缘端大模型推理的底层基石库（原 ggerganov/llama.cpp），赋能极端资源受限环境下的高性能模型运行。<br><sub>💡 纯 C/C++ 实现零重度依赖，定义并主导 GGUF 量化标准；内置 llama-server 轻量级 OpenAI 兼容服务端，支持从树莓派、消费级 CPU/GPU 到异构混合卸载的精细…</sub> | `下载预编译 Release 或源码编译后，执行 llama-server -m model.gguf --port 8080 启动轻量推理…` |
| 15 | [**Portainer**](https://github.com/portainer/portainer) | 自托管 PaaS 与容器运维 | `Tool` | 强烈推荐 | ⭐ 39.1k<br><sub>2026-12-23</sub> | 久经考验的企业级轻量容器可视化管理面板，统一纳管单机 Docker、Swarm、Podman 及 Kubernetes 运行时环境。<br><sub>💡 无侵入式直连 Docker Daemon / Swarm / Kubernetes，提供容器日志实时查看、远程终端、卷与网络深度检视及 RBAC 权限管理，适合已有成熟 Compose/C…</sub> | `创建数据卷后直接运行容器：docker run -d -p 9443:9443 --name portainer -v /var/run/…` |
| 16 | [**One API**](https://github.com/songquanpeng/one-api) | 模型网关与统一路由 | `GitHub Repo` | 强烈推荐 | ⭐ 37.6k<br><sub>2026-01-09</sub> | 经典的开源大模型 API 管理与二次分发系统，通过标准 OpenAI 接口统一纳管 OpenAI、Claude、Gemini、DeepSeek 等数十家主流与本地模型渠道。<br><sub>💡 极简轻量、单二进制文件即可运行，开创了开源大模型 API 统一聚合、用户分组、渠道权重轮询与额度分发的经典范式，部署门槛极低。</sub> | `下载官方预编译单二进制可执行文件，或运行 Docker 镜像并挂载 SQLite/MySQL 数据目录快速启动。` |
| 17 | [**SGLang**](https://github.com/sgl-project/sglang) | 私有化推理与交互层 | `Framework` | 前沿追踪 | ⭐ 40.3k<br><sub>2026-12-29</sub> | 面向复杂 Agent 工作流与结构化输出优化的高性能 LLM/VLM 服务框架，深度释放数据中心 GPU 推理吞吐。<br><sub>💡 基于 RadixAttention 自动在多请求间复用共享前缀的 KV Cache 树，在多轮对话 Agent、结构化 JSON 受限解码以及 DeepSeek/Qwen 大规模集群推理中…</sub> | `使用官方 Docker 镜像或 pip 安装后启动推理服务端（默认监听 30000 端口，兼容 OpenAI API 格式）。` |
| 18 | [**Pangolin**](https://github.com/fosrl/pangolin) | 反向代理与零信任穿透 | `GitHub Repo` | 前沿追踪 | ⭐ 24.4k<br><sub>2026-12-29</sub> | 开源、身份感知的隧道反向代理与自托管 VPN 网关，免开本地端口穿透 CGNAT 且保留 100% 流量隐私控制权。<br><sub>💡 被社区广泛视为“开源自托管版 Cloudflare Tunnel”，基于 WireGuard 隧道与身份感知反代架构，将内网应用与私有模型通过自有廉价公网 VPS 安全暴露，彻底消除第三方…</sub> | `在具备公网 IP 的廉价 VPS 部署 Pangolin 控制面，在内网算力节点运行客户端建立加密隧道并配置访问鉴权策略。` |
| 19 | [**Komodo**](https://github.com/moghtech/komodo) | 自托管 PaaS 与容器运维 | `GitHub Repo` | 前沿追踪 | ⭐ 13.3k<br><sub>2026-12-11</sub> | 基于 Rust 构建的高性能多服务器构建与容器生命周期管理平台，面向需要轻量化管理分布式机群的进阶团队。<br><sub>💡 纯 Rust 编写内存占用极低，采用中心 Core 搭配轻量级 Periphery Agent 的分布式架构，擅长跨多台隔离 VPS/边缘机统一管理 Docker Compose、Webh…</sub> | `通过 Docker Compose 部署 Komodo Core 控制端，并在各受管服务器安装轻量 Rust Agent 建立受控连接。` |
| 20 | [**Bifrost**](https://github.com/maximhq/bifrost) | 模型网关与统一路由 | `GitHub Repo` | 前沿追踪 | ⭐ 10.7k<br><sub>2026-12-28</sub> | 面向高吞吐、超低延迟场景打造的新一代 Go 语言开源 AI 网关，集大模型路由、MCP 协议代理、语义缓存与虚拟 Key 管理于一体。<br><sub>💡 采用 Go 语言编写，将网关额外延迟压至亚毫秒级，克服 Python 网关高并发瓶颈；原生同时充当 LLM、MCP 与 Agent 网关，内置自适应负载均衡、语义缓存与可视化 UI。</sub> | `执行 npx @maximhq/bifrost 或使用官方 Docker 镜像一键启动，自带开箱即用的 Web 控制台。` |
| 21 | [**OpenBao**](https://github.com/openbao/openbao) | 密钥安全与私有 AI 模板 | `Tool` | 进阶扩展 | ⭐ 9.89k<br><sub>2026-12-28</sub> | Linux 基金会 OpenSSF 托管的 HashiCorp Vault 完全开源分支，提供无商业授权限制的基础设施级密钥引擎与动态凭据服务。<br><sub>💡 完全采用 MPL 2.0 许可证且无任何商业功能门控；支持动态数据库/云凭据签发、加解密即服务与 PKI 证书管理，单 Go 二进制配合内置 Raft 存储即可构建高可用政企级密钥底座。</sub> | `部署单二进制或 Docker 容器集群，配置 Raft 或 PostgreSQL 后端存储后通过 HTTP API 与 bao CLI 接…` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] AI 网关与 MCP (Model Context Protocol) 统一代理融合：追踪 Bifrost、LiteLLM 等网关对 MCP 工具权限鉴权、审计日志与语义缓存的原生支持演进。
- [ ] 异构算力与 MoE 模型分布式推理优化：持续关注 vLLM 与 SGLang 在多机多卡 PD 分离（Prefill/Decode Disaggregation）、FP8/FP4 量化及 DeepSeek/Qwen 大参数 MoE 推理吞吐上的新特性。
- [ ] 去中心化自托管内网穿透生态：追踪 Pangolin（WireGuard 身份感知反代）、NetBird 与 Headscale 在替代商业 SaaS 隧道（Cloudflare Tunnel / Tailscale 控制面）方面的企业高可用实践。
- [ ] Rust 化与极轻量化自托管运维平台：观察 Komodo、Dokploy 与 Coolify 在多节点集群编排、无停机蓝绿发布及自动 S3 灾难恢复上的性能与资源占用演进。
- [ ] AI 密钥安全与动态凭据注入：跟进 Infisical 与 OpenBao 在 Agent 短期临时令牌（Ephemeral Credentials）签发、防 Prompt 注入泄密及零信任密钥轮换方面的落地能力。
- [ ] 边缘端与消费级硬件本地推理突破：跟踪 llama.cpp（GGUF 量化生态）与 Ollama 对多模态模型、统一内存加速（Apple Silicon / AMD ROCm / NPU）及长上下文显存压缩的支持进展。
- [ ] 开源协议变更与 Open-Core 商用风险监控：持续监测自托管核心组件（网关、PaaS、密钥库）的开源许可证变化及免费版功能边界，提前储备无商业限制的替代栈。

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
