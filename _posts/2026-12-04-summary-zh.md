---
layout: default
title: "Horizon Summary: 2026-12-04 (ZH)"
date: 2026-12-04
lang: zh
---

> 从 41 条内容中筛选出 18 条重要资讯。

---

**科技新闻**
1. [Prelude 9B：欧洲发布全开放 Apache 2.0 模型](#item-tech-news-1) ⭐️ 8.0/10
2. [MiniMax 发布开源权重多模态 MoE 模型 M4](#item-tech-news-2) ⭐️ 8.0/10
3. [八家科技巨头联合支持加速后量子密码迁移](#item-tech-news-3) ⭐️ 8.0/10
4. [Anthropic 经 AWS AI Factories 支持 Claude 本地部署](#item-tech-news-4) ⭐️ 8.0/10
5. [Tailscale v1.106 为 WireGuard 引入后量子密钥交换](#item-tech-news-5) ⭐️ 7.0/10
6. [NixOS 26.11 发布公告引发社区讨论](#item-tech-news-6) ⭐️ 7.0/10
7. [Cloudflare 计划 2027 年全面实现后量子加密](#item-tech-news-7) ⭐️ 7.0/10
8. [开源权重模型落后闭源模型多少？](#item-tech-news-8) ⭐️ 7.0/10
9. [报道称雷德蒙德警方秘密部署 AI 大规模监控](#item-tech-news-9) ⭐️ 7.0/10
10. [Cloudflare CEO 转引八家科技公司联合声明，呼吁紧急迁移后量子加密](#item-tech-news-10) ⭐️ 7.0/10
11. [国内首起 AI 开发者涉黄案二审改判罪名，刑期维持](#item-tech-news-11) ⭐️ 7.0/10
12. [工信部拟以强制性国标禁止人形机器人诱导情感依赖](#item-tech-news-12) ⭐️ 7.0/10
13. [深度求索发布 AI 风险管理政策，为模型权重开源设三档标准](#item-tech-news-13) ⭐️ 7.0/10

**财经新闻**
1. [两大加密公司向特朗普媒体提供 4.5 亿美元贷款](#item-finance-news-1) ⭐️ 8.0/10
2. [美国商品期货交易委员会拟收紧预测市场激励与营销规则](#item-finance-news-2) ⭐️ 7.0/10

**校招岗位**
1. [广州妙客莱音科技 Agent 开发校招](#item-campus-jobs-1) ⭐️ 9.0/10
2. [华为升腾 2027 届本科校招 AI 工程师含 Agent 方向](#item-campus-jobs-2) ⭐️ 7.0/10
3. [华为 AI 算法岗：本科可投，含 Agent 方向](#item-campus-jobs-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Prelude 9B：欧洲发布全开放 Apache 2.0 模型](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 8.0/10

欧洲开放模型项目 Prelude 9B 以 Apache 2.0 许可发布，除基础模型外还公开了退火前与退火后检查点（指令版尚待发布）、中间检查点、训练数据、训练配置与代码、W&amp;B 训练日志以及评测结果。发布方称这是完全开放的欧洲大模型，社区评论也强调其训练与数据准备代码全部开源，训练过程可公开观测。目前尚无独立复现或性能验证结果，模型规模为 9B，属于中等量级。

hackernews · magru · 12月3日 17:32 · [社区讨论](https://news.ycombinator.com/item?id=50749376)

**「背景」** Prelude 9B 是 OpenEuroLLM 项目的首个模型，为 9.1B 参数的稠密基础模型，架构参照阿里巴巴 Qwen3，采用 Apache 2.0 许可发布。据外部报道，该项目依托 EuroHPC JU 支持的 LUMI 与 LEONARDO 超算资源，累计超过 1000 万 GPU 小时，覆盖 36 种语言，训练规模达 10T tokens，EuroHPC 算力访问于 2025 年 12 月获批。

**「影响」** 对需要复现训练流程或审计数据来源的研究者而言，这批检查点、日志和配置可直接用于对照实验，而不必依赖厂商摘要。社区评论提到 32B 版本已在筹备，并可通过公开页面跟踪训练进度，这意味着后续版本可能沿用同样的开放方式。

**「社区讨论」** 有评论者认为这类项目的实际影响力通常有限，并怀疑其动机部分在于获取欧洲资金，但仍希望“技术主权”需求能带来真实成果。另有评论补充称，Leonardo 与 LUMI 算力由 EuroHPC JU 支持，该计划由欧盟委员会推动。

<details><summary>参考链接</summary>
<ul>
<li>OpenEuroLLM: What It Is, Who Builds It and Prelude (2026) - MRKT 3.0</li>
<li>rioyokotalab/awesome-open-llms: Who actually ships open models</li>

</ul>
</details>

**标签**: `#open-source-llm`, `#model-release`, `#reproducibility`, `#training-data`, `#european-ai`

---

<a id="item-tech-news-2"></a>
### [MiniMax 发布开源权重多模态 MoE 模型 M4](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax 于 12 月 3 日发布技术报告，推出原生多模态 MoE 模型 M4：总参数 2.74 万亿，每 token 激活 660 亿，上下文窗口 100 万 token，但模型权重尚未公布。官方称其在长周期编程和智能体任务上居开源模型前列，并称在华为升腾 950DT 上单芯片解码吞吐达 1589 tps、每用户 100 tps，高于在 GB300 上运行的更小开源模型。上述性能数据均来自厂商博客，尚未经独立验证。

hackernews · cmrdporcupine · 12月3日 15:52 · [社区讨论](https://news.ycombinator.com/item?id=50747624)

**「背景」** MiniMax 此前已发布 M2、M3 等开源权重模型，本次 M4 延续同一产品线，将总参数规模提升至 2.74 万亿、每 token 激活 660 亿，并采用原生多模态 MoE 架构与 100 万 token 上下文窗口。据 GitHub 仓库说明，M4 附带技术报告，但模型权重尚未公布。

**「对部署方的影响」** 对考虑自建推理的团队而言，M4 的权重尚未公布，因此目前无法实际部署或复现其吞吐数据；官方所称升腾 950DT 单芯片 1589 tps、每用户 100 tps 及“3 倍于 GB300 上的 Kimi K3.1”均来自厂商博客，尚待独立验证。若这些数字成立，则意味着在 HBM 容量和算力均低于 GB300 的国产芯片上也能获得更高服务吞吐，选型时值得把升腾方案纳入成本对比；但外部分析指出升腾生态在 CANN 与 CUDA 之间的移植成本仍是实际障碍。

**「社区讨论」** 有评论引用博客称，M4 在升腾 950DT 上以 100 TPS 输出时吞吐为运行于 GB300 的 Kimi K3.1 的 3 倍，尽管 950DT 的 HBM 容量仅为 GB300 的 50%、算力仅 13%。另有用户表示 M2 和 M3 曾严重过拟合基准测试、实际使用表现不佳，建议对 M4 保持谨慎；也有人通过 OpenRouter 实测了不同推理档位的表现，并称赞技术报告在细节和强化学习部分相当详尽。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/MiniMax-AI/MiniMax-M4">GitHub - MiniMax -AI/ MiniMax - M 4 · GitHub</a></li>
<li><a href="https://www.spheron.network/blog/huawei-ascend-950-vs-nvidia-b300-b200-llm-inference-2026/">Huawei Ascend 950 vs NVIDIA B300 and B200 for LLM Inference:</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#mixture-of-experts`, `#multimodal AI`, `#model serving`, `#Huawei chips`

---

<a id="item-tech-news-3"></a>
### [八家科技巨头联合支持加速后量子密码迁移](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography) ⭐️ 8.0/10

亚马逊、Anthropic、苹果、Cloudflare、谷歌、微软、OpenAI 和 Oracle 联合发表声明，强烈支持美国政府指导意见，敦促各组织采用 NIST 后量子密码学（PQC）标准中的算法并尽快加快迁移，同时表示正努力支持各机构和政府在互联网上实施这一变革。声明发布之际，美国国家安全局于 12 月 1 日发布网络安全公告，建议国家安全系统运营方立即加速向 PQC 迁移，第一步是清点密码资产、将 TLS 升级至 1.3 并启用合规加密配置。密码工程师 Filippo Valsorda 指出，该公告实际上将 P-256、Ed25519 等 256 位椭圆曲线排除在外，RSA 3072 与 P-384 只能作为过渡，ML-DSA 和 ML-KEM 才是迁移目标。

telegram · zaihuapd · 12月3日 04:50

**「背景」** NIST 于 2024 年 8 月发布首批后量子密码标准，其中包括用于密钥交换的 ML-KEM 和用于数字签名的 ML-DSA。此次八家公司联合声明所支持的，正是向这些已发布标准的迁移。

**「影响与行动」** 对使用 TLS 的系统和开发者而言，迁移方向已明确指向 ML-DSA 与 ML-KEM，而 P-256、Ed25519 等 256 位椭圆曲线被排除在合规范围之外，RSA 3072 与 P-384 仅可作过渡。这意味着相关组织需要清点现有密码资产、将 TLS 升级至 1.3，并规划向 NIST PQC 算法的替换路径。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cellcog.ai/blog/post-quantum-joint-statement/">Anthropic, OpenAI, Google Urge Fast Post - Quantum Move | CellCog</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#security`, `#NIST standards`, `#industry policy`, `#TLS`

---

<a id="item-tech-news-4"></a>
### [Anthropic 经 AWS AI Factories 支持 Claude 本地部署](https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories) ⭐️ 8.0/10

Anthropic 于 12 月 2 日宣布，获准地区的企业已可通过 AWS AI Factories 在自有数据中心运行 Claude，模型推理全程在本地完成，输入和输出不离开数据中心。AWS 负责搭建和运营专用基础设施，企业提供机房、电力和冷却设施，并通过 Amazon Bedrock 访问 Claude。该公告未披露具体可用地区名单、支持的 Claude 模型版本或定价细节。

telegram · zaihuapd · 12月3日 07:00

**「背景」** 此前，企业使用 Claude 主要依赖云端 API 或公有云上的 Amazon Bedrock，推理数据需离开自有数据中心。据 TechCrunch 报道，AWS 与 Anthropic 在 re:Invent 大会上宣布，这是 Claude 首次支持在企业自有数据中心内运行；AWS 负责在客户机房内部署并运营 AI Factories，客户则通过 Amazon Bedrock 调用 Claude Opus、Sonnet 和 Haiku 等模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.aboutamazon.com/news/aws/aws-anthropic-claude-on-premises-managed-agents">AWS and Anthropic bring Claude on - premises via AI Factories</a></li>
<li><a href="https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories">Run Claude on premises via AWS AI Factories | Claude by Anthropic</a></li>
<li><a href="https://techcrunch.com/2026/12/02/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/">AWS is making Anthropic Claude available on - premises for the first...</a></li>

</ul>
</details>

**标签**: `#Anthropic`, `#AWS`, `#on-premises AI`, `#enterprise AI`, `#cloud infrastructure`

---

<a id="item-tech-news-5"></a>
### [Tailscale v1.106 为 WireGuard 引入后量子密钥交换](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 7.0/10

Tailscale v1.106 在其基于 WireGuard 的网络中加入了后量子密钥交换。据社区讨论，这一改动提供的是抗量子的临时密钥交换，而非覆盖 WireGuard Noise 握手全部安全属性的量子抗性；身份认证仍依赖曲线密码学。评论者指出，该临时密钥交换理论上仍可被中间人攻击，但中间人攻击不在“先收集、后解密”（HNDL）威胁的范围内。

hackernews · tatersolid · 12月3日 18:29 · [社区讨论](https://news.ycombinator.com/item?id=50750276)

**「背景」** Tailscale 的隧道基于 WireGuard，其握手沿用 Noise 协议框架，而标准 WireGuard 握手本身只使用经典（非抗量子）的密钥交换与认证。v1.106 的做法是在标准 WireGuard 握手之上叠加一次临时的 ML-KEM-768 密钥协商，形成混合握手，且仅在两端都运行 v1.106 或更高版本时自动启用。据社区讨论，这种混合方案覆盖的是临时密钥交换，认证环节仍依赖曲线密码（如 X25519），因此并非 WireGuard 全部安全属性都获得抗量子保护。

**「实际影响」** 对使用 Tailscale v1.106 的用户而言，升级后获得的量子抗性仅覆盖临时密钥交换，节点身份认证仍依赖椭圆曲线；因此需要防范“先收集、后解密”攻击的场景可受益，但认证环节的量子风险并未消除。社区讨论也指出，包括 Signal 的 PQXDH 在内，当前方案仍以 X25519 完成认证，这意味着在无曲线认证方案成熟前，部署方仍需把认证密钥的长期安全性作为独立风险来评估。

**「社区讨论」** 评论者 tptacek 认为，这一方案换来的是抗量子的临时密钥交换，而中间人风险不属于 HNDL 攻击范畴。thadt 则指出，认证环节摆脱曲线密码学可能还需较长时间，并称 Signal 的 PQXDH 在认证上仍依赖 X25519。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tailscale.com/blog/pqc-key-exchange">Post-quantum key exchange in Tailscale v1.106</a></li>
<li><a href="https://daily.dev/posts/post-quantum-key-exchange-in-tailscale-v1-106-02odwhknp">Post-quantum key exchange in Tailscale v1.106 - daily.dev</a></li>
<li><a href="https://en.wikipedia.org/wiki/Post-Quantum_Extended_Diffie%E2%80%93Hellman">Post-Quantum Extended Diffie–Hellman - Wikipedia</a></li>
<li><a href="https://signal.org/docs/specifications/pqxdh/">Signal &gt;&gt; Specifications &gt;&gt; The PQXDH Key Agreement...</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#WireGuard`, `#Tailscale`, `#networking`, `#security`

---

<a id="item-tech-news-6"></a>
### [NixOS 26.11 发布公告引发社区讨论](https://nixos.org/blog/announcements/2026/nixos-2611/) ⭐️ 7.0/10

NixOS 项目发布了 26.11 版本公告。由于提供的材料只有标题、链接和社区评论，没有发布说明或技术细节，因此无法核实该版本具体包含哪些变更、支持哪些硬件或升级条件。社区讨论主要围绕 NixOS 的可复现性、内置回滚和不可变设计展开，而非本次版本的具体功能。

hackernews · lostmsu · 12月3日 19:24 · [社区讨论](https://news.ycombinator.com/item?id=50751083)

**「背景」** NixOS 采用声明式配置与不可变系统设计，系统状态由配置文件生成，因此可以回滚到之前的版本，这也是社区讨论中反复提到的特性。NixOS 按约六个月的周期发布稳定版；据 LinuxCompatible 报道，26.11 代号“Zokor”，于 2026 年 11 月 28 日发布，默认搭载 Linux 7.3 内核、Nix 2.35 包管理器，并为 OpenSSH 默认启用混合 ML-DSA 44/Ed25519 主机密钥。NixOS 发布说明还提到，从激活脚本中重载或重启 systemd 单元已被弃用，并将在 26.11 中移除，这是逐步弃用激活脚本工作的一部分。

**「社区讨论」** 有用户认为 NixOS 内置回滚使其特别适合让 AI 代理操作，因为系统不易被弄到无法启动；也有长期用户表达了对维护者的感谢。另一位用户表示自己已从 NixOS 转向 Fedora Kinoite 以获得不可变性和 SELinux 支持，并询问 NixOS 用户是否担心 nixpkgs 的供应链攻击风险；还有人询问是否有硬件厂商为 NixOS 提供官方支持。这些均为个人观点和提问，并非已证实的事实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://nixos.org/manual/nixos/unstable/release-notes.html">Appendix B. Release Notes</a></li>
<li><a href="https://www.linuxcompatible.org/story/nixos-2611-zokor-ships-with-linux-73-gcc-16-and-postquantum-ssh-keys/">NixOS 26 . 11 &quot;Zokor&quot; Ships with Linux 7.3, GCC 16, and Post-Quantum...</a></li>

</ul>
</details>

**标签**: `#nixos`, `#linux`, `#operating-systems`, `#reproducible-builds`, `#open-source`

---

<a id="item-tech-news-7"></a>
### [Cloudflare 计划 2027 年全面实现后量子加密](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 7.0/10

Cloudflare 在博客中宣布，计划到 2027 年在其各项服务中全面采用后量子密码学。这是一项面向未来的迁移承诺，而非已经完成的能力：目前没有公开的独立测量结果证明其全部服务已实现后量子安全。该计划涉及 TLS 与 PKI 等大规模基础设施，具体覆盖范围、分阶段时间表和兼容性条件在现有材料中未详细说明。

hackernews · jupenur · 12月3日 12:26 · [社区讨论](https://news.ycombinator.com/item?id=50744609)

**「背景」** Cloudflare 此次以 Project Quantum Leap 名义公布 2027 年全面后量子化目标；据外部报道，这一时间点较此前设定的 2029 年有所提前。该计划涉及在 2027 年第一季度具备签发后量子 MTC 证书的能力，以支撑 WebPKI 及其未来的证书颁发机构。

**「影响」** Cloudflare 的 2027 年时间表意味着，依赖其 CDN、TLS 和 PKI 服务的企业将被动获得后量子密钥交换与签名，但自有系统、私有 CA 或非 Cloudflare 部署的团队仍需自行规划迁移。外部研究显示，后量子方案本身并非无懈可击：Anthropic 报告称其 AI 发现了针对 HAWK 签名方案及 NIST 后量子标准所依赖的格加密的改进攻击方法，因此迁移时应关注算法可替换性与混合部署，而非把“后量子”当作终点。

**「社区讨论」** 评论者对迁移的紧迫性和叙事框架提出质疑：有人指出目前尚无实用量子计算机，并提到 Anthropic 的研究显示某些后量子算法比此前认为的更弱，因此不理解为何把“后量子”当作核心卖点。另有评论者认为，即使 AI 在密码分析上超越人类，后量子算法也并非为抵御 AI 而设计，这一担忧并未被回应。也有评论者肯定该努力，但强调不使用 Cloudflare 的项目应自行推进迁移，并保持去中心化与安全的兼容。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post - quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://trashexpert.ru/news/software-news/cloudflare-post-quantum-transition-2027">Cloudflare планирует завершить переход на постквантовую защиту...</a></li>
<li><a href="https://3dnews.ru/1152175/cloudflare-sdvinula-polniy-perehod-na-postkvantovoe-shifrovanie-trafika-na-2027-god">Cloudflare сдвинула полный переход на постквантовое...</a></li>
<li><a href="https://www.anthropic.com/research/discovering-cryptographic-weaknesses">Discovering cryptographic weaknesses with Claude \ Anthropic</a></li>
<li><a href="https://cryptobriefing.com/anthropic-ai-lattice-encryption-quantum-attack/">Anthropic’s AI finds a quantum shortcut against post-quantum ...</a></li>
<li><a href="https://www.scientificamerican.com/article/anthropic-ai-challenges-the-math-behind-quantum-safe-encryption/">Anthropic AI reveals major weakness in encryption that ...</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#Cloudflare`, `#TLS/PKI`, `#security infrastructure`, `#open standards`

---

<a id="item-tech-news-8"></a>
### [开源权重模型落后闭源模型多少？](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 7.0/10

Sebastian Raschka 在博客中分析了开源权重模型与领先闭源模型之间的能力差距，但文章本身未提供可核实的基准数据或具体版本对比。Hacker News 讨论中，有评论者认为按图表估算差距应为 6 至 7 个月，而非文章给出的更长估计，并指出西方实验室自 9 月以来性能增长呈超指数态势，而中国模型尚未出现同样的曲线变化。另有评论者主张，相比智能水平，更应关注 token 效率，愿意为能在本地机器上高速运行的开源模型牺牲少量智能。

hackernews · ModelForge · 12月3日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=50748168)

**「背景」** Sebastian Raschka 在 2026 年 12 月 3 日的文章中，绘制了 2024 年 5 月至 2026 年 12 月间开放权重模型相对专有前沿模型的落后幅度曲线，试图用具体数据而非印象来回答“落后多少”这一问题。该文延续了他此前对开放权重生态的关注，例如 2026 年 11 月 21 日发布的《美国—中国开放权重反馈循环》，用 2021 至 2026 年的架构时间线说明中美开放模型如何相互借鉴。

**「实际影响」** 对开发者而言，讨论中提到的实际取舍是：开源权重模型的价值不仅取决于基准分数，还取决于推理速度、token 成本和本地部署可行性；有评论者称通过美国服务商使用 Deepseek Flash 1017 并命中缓存时，每美元可处理约 1 亿 token。这些均为个人使用报告，未经独立验证。

**「社区讨论」** 评论者对“落后多久”的估计存在分歧：有人依据图表认为差距约 6 至 7 个月，并质疑文章未讨论闭源实验室近期的加速趋势；也有人认为“竞赛”框架本身误导，两年前的模型在适当防护措施下已足以完成特定任务。另有评论者指出，闭源实验室也从开源创新中获益，例如 DeepSeek R1 论文提出的 GRPO 降低了内存需求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html">How Far Behind Are Open - Weight ... | Sebastian Raschka , PhD</a></li>
<li><a href="https://sebastianraschka.com/">Sebastian Raschka , LLM Research... | Sebastian Raschka , PhD</a></li>

</ul>
</details>

**标签**: `#open-weight-models`, `#llm-benchmarks`, `#ai-industry`, `#model-comparison`, `#open-source-ai`

---

<a id="item-tech-news-9"></a>
### [报道称雷德蒙德警方秘密部署 AI 大规模监控](https://eastsidewatch.com/news/2026/11/redmond-police-secretly-implemented-ai-mass-surveillance/) ⭐️ 7.0/10

Eastside Watch 于 2026 年 12 月 3 日报道称，华盛顿州雷德蒙德市警方秘密部署了基于 AI 的大规模监控系统。该报道未提供系统名称、供应商、部署时间或覆盖范围等具体技术细节，相关指控目前仅来自这一地方媒体的报道，尚未见警方公开确认。

hackernews · outcome · 12月3日 20:58 · [社区讨论](https://news.ycombinator.com/item?id=50752383)

**「背景」** 雷德蒙德此前已部署“无人机作为第一响应者”项目，让无人机先于地面警员抵达案发现场；据工具结果，2026 年 6 月当地警方曾在接到 Target 商店盗窃报警后派出无人机并先于警员锁定嫌疑人。此次报道所称的 AI 大规模监控是在这一既有无人机响应能力之外的新指控，但来源未提供部署时间、技术供应商或覆盖范围等细节。

**「对执法与合规的影响」** 该报道若属实，雷德蒙德警方将面临第四修正案合规风险：已有法律评论主张，AI 监控因规模、持续性和预测性推断而应受搜查令约束，部分法院也已在无个别嫌疑的情况下认定 AI 大规模监控违宪。不过相关判例并不统一——2026 年 10 月两家法院就无搜查令访问自动车牌识别数据库作出相反裁决，因此居民和维权组织目前难以依据单一判例判断该部署的合法性。

**「社区讨论」** 评论者对监控的取舍意见分歧：有人以街头飙车、砸车盗窃等财产犯罪为由认为 AI 有助于弥补警力不足，也有人担忧隐私代价过大。有评论者提出折中方案，主张仅允许警方在事发前约 30 分钟至 1 小时的短时间窗口内调取数据，回溯更早记录或主动追踪个人则须取得搜查令；另有评论者询问此类做法是否符合宪法第四修正案，并提到雷德蒙德还部署了“无人机作为第一响应者”。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://archive.org/details/kctvwa-Drones_as_First_Responders_in_Redmond">Drones as First Responders in Redmond : King... : Internet Archive</a></li>
<li><a href="https://www.tiktok.com/discover/police-are-now-using-drones-to-track-down">Police Are Now Using Drones to Track Down | TikTok</a></li>
<li><a href="https://proceedings.nyumootcourt.org/2026/01/policing-by-algorithm-rethinking-the-fourth-amendment-in-the-age-of-ai-surveillance/">Policing by Algorithm: Rethinking the Fourth Amendment in the ...</a></li>
<li><a href="https://darrenchaker.us/ai-surveillance-and-the-fourth-amendment-constitutional-challenges-in-2025/">AI Surveillance &amp; Fourth Amendment Rights - darrenchaker.us</a></li>
<li><a href="https://www.techtimes.com/articles/328993/20261014/courts-split-license-plate-surveillance-federal-judge-calls-flock-searches-unconstitutional.htm">Courts Split on License Plate Surveillance: Federal Judge ...</a></li>

</ul>
</details>

**标签**: `#AI surveillance`, `#privacy`, `#civil liberties`, `#public sector AI`, `#policy`

---

<a id="item-tech-news-10"></a>
### [Cloudflare CEO 转引八家科技公司联合声明，呼吁紧急迁移后量子加密](https://simonwillison.net/2026/Dec/3/matthew-prince/) ⭐️ 7.0/10

Cloudflare CEO Matthew Prince 在 X 上转引了 Amazon、Anthropic、Apple、Cloudflare、Google、Microsoft、OpenAI 和 Oracle 的联合声明，呼吁将加密系统迁移到后量子密码学标准。Prince 称相关方“已听取简报”，此事“是件大事”，但“暂时无法给出全部细节”，并强调迁移“很紧迫”，还提出“后 AI 标准”这一说法。目前公开信息仅为这份联合声明和 Prince 的表态，尚无具体技术方案、时间表或迁移要求披露。

rss · Simon Willison · 12月3日 05:06

**「背景」** 这份联合声明的直接背景是美国政府此前发布的指引，敦促各组织迁移到美国国家标准与技术研究院（NIST）制定的后量子密码算法。据 CNBC 报道，八家公司的声明是对美国国家安全局（NSA）相关警告的回应，声明中明确表示“强烈支持美国政府发布的指引”。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/joint-statement-post-quantum-cryptography">Joint statement on transition to post-quantum cryptography</a></li>
<li><a href="https://www.cnbc.com/2026/12/03/tech-microsoft-anthropic-quantum-crypto-nsa-warning.html">Anthropic, Microsoft and others urge post-quantum ... - CNBC</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#encryption`, `#industry announcement`, `#security`

---

<a id="item-tech-news-11"></a>
### [国内首起 AI 开发者涉黄案二审改判罪名，刑期维持](https://mp.weixin.qq.com/s/4Dc6s7GWG5n-ZUs_Sg4V8g) ⭐️ 7.0/10

12 月 3 日上午，上海市第一中级人民法院对国内首起 AI 服务提供者涉黄获刑案作出二审当庭宣判，两名被告人罪名由一审的“制作淫秽物品牟利罪”改为“制作、传播淫秽物品牟利罪”，分别获刑四年和一年半，刑期与 2025 年 9 月的一审判决相同。案件涉及 AI 伴侣聊天应用 Alien Chat（AC），主要开发和运营者因大量用户与 AI 智能体进行色情聊天而被追究刑事责任。目前公开信息仅为简要报道，二审判决的具体法律说理尚未披露。

telegram · zaihuapd · 12月3日 10:33

**「案件背景」** 该案的一审由上海市法院于 2025 年 9 月作出，当时以“制作淫秽物品牟利罪”判处两名被告人四年和一年半有期徒刑。此次二审在维持刑期不变的前提下，将罪名调整为“制作、传播淫秽物品牟利罪”，新增了“传播”这一行为定性。据来源，这是国内首起 AI 服务提供者因涉黄被追究刑事责任的案件，涉案产品为 AI 伴侣聊天应用 Alien Chat。

**「对开发者的影响」** 二审将罪名从“制作”改为“制作、传播”，意味着司法机关把用户与 AI 智能体生成涉黄内容的行为也归入服务提供者的传播责任，而不仅限于平台自身制作内容。对运营 AI 伴侣或开放式对话产品的开发者而言，这一判决提示需对用户诱导生成的内容建立审核与阻断机制，否则可能面临刑事追责；但判决书的具体法律推理尚未公开，实际合规边界仍不明确。

**标签**: `#AI regulation`, `#legal liability`, `#AI companion apps`, `#content moderation`, `#China tech policy`

---

<a id="item-tech-news-12"></a>
### [工信部拟以强制性国标禁止人形机器人诱导情感依赖](https://app.xinhuanet.com/news/article.html?articleId=202612027f09109049264d8aaa8a5003807d8d86) ⭐️ 7.0/10

工信部将就制定人形机器人强制性伦理国家标准公开征求意见。拟议方案禁止机器人诱导用户产生情感依赖，限制情感陪伴功能，并要求机器人在开机期间持续表明自己是机器人、亲密身体接触须经用户事先明确确认、用户可一键关闭情感模式。标准覆盖机器人全生命周期，涉及数据隐私、算法、人机交互、社会公平和问责；生物识别数据须加密存储，机器人报废时须不可逆地清除全部数据。目前该方案仍处于征求意见阶段，尚未正式发布实施。

telegram · zaihuapd · 12月3日 13:04

**「背景」** 拟议标准针对的是人形机器人情感陪伴功能可能引发的用户依赖问题。此前已有报道指出，随着 AI 聊天机器人普及，部分用户陷入情感依赖与使用成瘾，在缺乏官方诊疗标准的情况下，受害者通过互助会探索戒瘾与生活重建（tool-2-1）。此次工信部方案将这类担忧纳入强制性国标草案，从产品设计层面限制情感诱导，并要求机器人持续自证身份、亲密接触须事先确认。

**「对产品设计的影响」** 若该强制性国标最终落地，人形机器人厂商需调整情感陪伴类功能的产品设计，加入持续身份声明、亲密接触前的明确确认和一键关闭情感模式等交互机制，并在数据存储与报废环节落实加密和不可逆删除要求。由于标准目前仅为征求意见稿，具体条款和生效时间仍可能变化。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://jandan.net/p/124484">像是和毒贩做朋友：聊天 机 器 人 的 情 感 陷阱 - 煎蛋</a></li>

</ul>
</details>

**标签**: `#humanoid robots`, `#AI regulation`, `#robot ethics`, `#data privacy`, `#human-computer interaction`

---

<a id="item-tech-news-13"></a>
### [深度求索发布 AI 风险管理政策，为模型权重开源设三档标准](https://fe-static.deepseek.com/chat/transparency/a683d4a380e91fbd5582f08ac33b1afc314e51b3d335c5bdf1827cf536498e18.pdf) ⭐️ 7.0/10

深度求索（DeepSeek）发布了一份 AI 系统性风险管理政策摘要，对模型权重开源与网页、API 服务分别进行评估，并在四个风险领域逐项按 L1 至 L3 分档。政策要求所有拟开源模型都须在关闭服务层防护后接受评测；L1 模型可公开权重，L2 及以上模型公开权重须经伦理委员会批准。达到或超过相关领域前沿水平的 L3 模型，还须通过红线分析确认剩余风险与红线之间留有充分的安全裕度，并记录依据。该文件是政策摘要而非完整政策文本，具体评测方法与四个风险领域的细节尚未在摘要中披露。

telegram · zaihuapd · 12月3日 14:18

**「背景」** 该政策摘要于 2026 年 12 月 3 日发布，将网络、化学与生物、操纵、失控四类风险分别纳入 L1 至 L3 分档，并区分开源权重发布与网页、API 服务两种场景。据外部报道，这是主要 AI 实验室较早发布的详细前沿风险框架之一，其核心变化在于对能力最强的模型，开源权重发布需以内部记录的安全裕度分析为前提。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://explainx.ai/blog/deepseek-frontier-ai-systemic-risk-policy-december-2026">DeepSeek AI Risk Policy: What L1 L2 L3 Mean (Dec 2026 ...</a></li>
<li><a href="https://casrai.org/news/deepseek-systemic-risk-policy-open-weight-release-limits-2026">DeepSeek limits open-weight release of top models — CASRAI</a></li>
<li><a href="https://aiweekly.co/alerts/deepseek-sets-three-tier-gate-on-frontier-open-weight-releases">DeepSeek sets three-tier gate on frontier open-weight ...</a></li>

</ul>
</details>

**标签**: `#ai-governance`, `#open-weights`, `#model-risk`, `#deepseek`, `#policy`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [两大加密公司向特朗普媒体提供 4.5 亿美元贷款](https://www.cnbc.com/2026/12/03/trump-media-coinbase-blockchain-crypto-loans.html) ⭐️ 8.0/10

据证券文件，Coinbase 子公司和 Blockchain.com 关联公司合计向特朗普媒体科技集团（Truth Social 母公司）提供 4.5 亿美元贷款，以比特币作抵押，帮助其偿还近 9 亿美元的到期债务。

rss · CNBC Finance · 12月3日 16:13

**「背景」** 特朗普媒体 2025 年举债约 10 亿美元用于比特币投资，其中 8.835 亿美元可转债的持有人于 11 月 30 日全部要求赎回，而当时比特币价格较公司 9 月底的持仓估值低约 30%。

**「影响」** 两家在 2026 年中期选举中投入巨资的加密公司由此成为特朗普媒体债权人，而特朗普政府正负责制定这些公司的监管规则；新贷款还使特朗普媒体需支付此前没有的利息，Blockchain.com 贷款利率为年化 8.15%，Coinbase 利率随美联储基准利率浮动。

**标签**: `#crypto`, `#Trump Media`, `#Coinbase`, `#corporate financing`, `#political donations`

---

<a id="item-finance-news-2"></a>
### [美国商品期货交易委员会拟收紧预测市场激励与营销规则](https://www.cnbc.com/2026/12/03/cftc-prediction-markets-incentives-marketing.html) ⭐️ 7.0/10

美国商品期货交易委员会（CFTC）12 月 3 日提出新规草案，拟要求预测市场交易所在实施激励计划前须经该机构审批，并禁止含有重大虚假内容或宣称“衍生品交易适合所有人”的营销；该草案目前进入公开征求意见阶段，尚未成为最终规则。

rss · CNBC Finance · 12月3日 19:08

**「背景」** 此前交易所的激励计划只需自行认证即可上线，而《华尔街日报》6 月调查发现 Polymarket 的营销活动让内容创作者看起来在盈利、实际并未投入资金，CFTC 称现行规则可能已不足以应对日益增多的零售营销。

**「影响」** 若规则最终落地，Kalshi、Polymarket 等面向零售用户的预测市场平台在推出返现、奖励等激励活动前将需等待监管审批，并须为第三方代其投放的广告承担责任。

**标签**: `#CFTC regulation`, `#prediction markets`, `#retail trading`, `#consumer protection`, `#Kalshi/Polymarket`

---

## 校招岗位

<a id="item-campus-jobs-1"></a>
### [广州妙客莱音科技 Agent 开发校招](https://www.nowcoder.com/jobs/detail/473841) ⭐️ 9.0/10

广州妙客莱音科技有限公司招聘“Agent 开发”岗位，工作城市为北京，毕业届别不限，薪资面议。学历要求明确为本科及以上，专业方向包括人工智能、计算机、软件工程、电子信息、自动化等，因此软件工程本科生符合投递条件。岗位职责包括基于大模型与 Agent 框架研发量化投研专属智能体，落地 RAG、工具调用与任务自动化，覆盖研报分析、因子处理、数据复盘等场景，并跟进 AI 前沿技术优化模型推理与输出精度。岗位要求熟练 Python 或 Java，掌握 LangChain、Agent、大模型应用开发，了解向量数据库、提示词工程与微调基础，与 AI Agent 开发方向高度匹配；需要留意的是业务场景聚焦量化投资研究，若对该领域不熟悉需额外补充相关知识。

nowcoder · 广州妙客莱音科技有限公司 · 10月28日 13:55

**「投递方式」** 该岗位通过牛客网发布，可前往职位详情页投递：https://www.nowcoder.com/jobs/detail/473841。来源未提供截止日期或具体招聘流程信息。

**标签**: `#agent`, `#llm`, `#rag`, `#本科可投`, `#毕业不限`

---

<a id="item-campus-jobs-2"></a>
### [华为升腾 2027 届本科校招 AI 工程师含 Agent 方向](https://www.nowcoder.com/jobs/detail/465253) ⭐️ 7.0/10

上海华为技术有限公司面向 2027 届本科生招聘“AI 应用/Infra/算法/模型/安全 工程师”，工作城市为上海，薪资 20-45K·16 薪。岗位明确要求本科学历，届别为 2027 届，软件/计算机/AI 背景即可，部门提供培养机制，无相关经验可从 0 培养。该招聘为升腾国产 AI 算力校招专项，下设 AI Infra、AI 应用、AI 模型、AI 安全与隐私、芯片与器件设计等多个方向，其中 AI 模型工程师方向明确列出“Agent 技术”子方向，并涉及多模态、后训练与强化学习、模型评测等。对软件工程本科生而言，学历与届别匹配良好，Agent 技术可作为切入点，但 Agent 仅为模型岗下的一个子方向，并非岗位主线，整体匹配偏间接。

nowcoder · 上海华为技术有限公司 · 9月4日 06:16

**「投递方式」** 岗位信息发布在牛客网（nowcoder）招聘详情页，可通过该页面了解并投递：https://www.nowcoder.com/jobs/detail/465253。来源未提供具体截止日期或笔面试流程说明。

**标签**: `#agent`, `#llm`, `#本科可投`, `#2027届`, `#校招`

---

<a id="item-campus-jobs-3"></a>
### [华为 AI 算法岗：本科可投，含 Agent 方向](https://www.nowcoder.com/jobs/detail/460483) ⭐️ 7.0/10

华为 HUAWEI 招聘 AI 算法岗位，工作城市为上海（另含北京、东莞、西安），学历要求本科，届别为毕业不限，薪资 25-45K·16 薪。岗位方向涵盖空间智能、多模态大模型、Agent 技术、语言大模型、AI 算法后训练与强化学习、端侧大模型，其中 Agent 技术是明确列出的方向之一。岗位职责包括 AI 领域软件工程化与产品开发、AI 算法及系统设计实现（涉及大模型、生成式 AI、智能决策等）、产品集成调测与工具链开发，以及洞察大模型、生成式 AI、AI for coding 等趋势。对软件工程本科生而言，该岗位学历门槛友好且方向相关，但要求侧重通用 AI 算法能力：需熟悉 TensorFlow/PyTorch/MindSpore 等深度学习框架、掌握 C++/Java/Python/Rust 中至少一门语言、理解计算机系统架构与异构计算、熟悉 Linux/ROS，并要求在深度神经网络、计算机视觉、机器人导航定位、运动规划、机器学习、知识图谱中至少精通一种。岗位未点名 Agent 框架、工具调用、规划或记忆等 Agent 专项技术，Agent 只是多个并列方向之一，因此属于部分匹配而非 Agent 核心岗；届别写“毕业不限”，未限定 2026/2027 届。

nowcoder · 华为HUAWEI · 8月15日 01:47

**「投递方式」** 该岗位信息发布在牛客网职位详情页，可通过原链接 https://www.nowcoder.com/jobs/detail/460483 查看并投递；来源未提供截止日期或具体招聘流程说明。

**标签**: `#agent`, `#llm`, `#本科可投`, `#AI算法`, `#毕业不限`

---