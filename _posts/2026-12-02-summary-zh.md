---
layout: default
title: "Horizon Summary: 2026-12-02 (ZH)"
date: 2026-12-02
lang: zh
---

> 从 38 条内容中筛选出 16 条重要资讯。

---

**科技新闻**
1. [NSA 建议立即启动向后量子密码迁移](#item-tech-news-1) ⭐️ 8.0/10
2. [Astral 的 Python 类型检查器 ty 发布 1.0](#item-tech-news-2) ⭐️ 8.0/10
3. [OpenAI 公布网络安全模型 GPT-6.2 Cyber](#item-tech-news-3) ⭐️ 8.0/10
4. [英伟达与 SpaceX 据报合作将数据中心送入太空](#item-tech-news-4) ⭐️ 7.0/10
5. [DeepMind 发布 CellGemma，瞄准癌症疗法发现](#item-tech-news-5) ⭐️ 7.0/10
6. [中科院空天院完成 1 Tbps 激光通信下行实验](#item-tech-news-6) ⭐️ 7.0/10
7. [小米发布具身多视角生成与编辑模型 Xiaomi-Robotics-U1](#item-tech-news-7) ⭐️ 7.0/10
8. [OpenAI 模型可经 AWS 在客户自有数据中心运行](#item-tech-news-8) ⭐️ 7.0/10

**财经新闻**
1. [巴菲特去世，享年 96 岁](#item-finance-news-1) ⭐️ 8.0/10
2. [中国对大型人形机器人及相关技术实施出口许可管理](#item-finance-news-2) ⭐️ 7.0/10
3. [腾讯拟将至多一半英伟达芯片预算转向国产芯片](#item-finance-news-3) ⭐️ 7.0/10
4. [微软称 11 月 Outlook 中断近一天，或拖累营收增速](#item-finance-news-4) ⭐️ 7.0/10
5. [美国总人口 2026 年或首次出现年度下降](#item-finance-news-5) ⭐️ 7.0/10

**校招岗位**
1. [商米集团 27 届校招 Agent 平台研发工程师](#item-campus-jobs-1) ⭐️ 9.0/10
2. [华为上海 2027 届本科大模型工程师](#item-campus-jobs-2) ⭐️ 8.0/10
3. [华为 27 届校招 AI 应用工程师（西安，本科）](#item-campus-jobs-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [NSA 建议立即启动向后量子密码迁移](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) ⭐️ 8.0/10

美国国家安全局（NSA）发布新闻稿，建议各组织现在就着手向后量子密码（PQC）迁移。NSA 在文中称，对手已在收集加密信息，待相关能力成熟后再解密，这被视为当前建议的主要依据；评论者指出，新闻稿并未声称现有算法已被攻破。同一份新闻稿还表示，经与相关科技公司磋商，近期“SI”进展并不构成对现有密码的即时、广泛威胁，但业界与政府应尽快升级数字基础设施。由于未提供完整建议文本，具体迁移时间表与强制范围尚不明确。

hackernews · intunderflow · 12月2日 15:52 · [社区讨论](https://news.ycombinator.com/item?id=50730738)

**「背景」** NSA 此次建议针对的是“国家安全系统”（NSS）的所有者、运营者和供应商，而非所有组织。此前，NSA 已于 2026 年 10 月宣布过一批保护 NSS 免受量子计算威胁的举措，本次新闻是在同一政策方向上的进一步催促。评论者还提到，NSA 推广的“商用国家安全算法套件 2”（CNSA 2.0）对 NSS 具有强制性，这为理解该建议的适用范围提供了前提。

**「对迁移时间表的影响」** 对受 NSA 建议约束的国家安全系统运营方而言，这意味着需要按 CNSA 2.0 套件规划算法替换，而非继续依赖现行非 PQC 算法。英国 NCSC 的公开路线图则给出不同节奏：2028 与 2031 年为中期节点，2035 年为最终期限，因此跨国或跨监管环境的组织需同时对齐两套时间表。

**「社区讨论」** 有评论者认为应“见烟即防火”，但 NSA 的措辞是“迁移”和“必须优先实施”，而非“必须立即停止”使用非 PQC 算法，因此不像是宣布 RSA/ECDSA 已被破解。另有评论者引用英国 NCSC 同日声明，称其紧迫性明显更低，要求按 NCSC 时间表在 2031 年 1 月 1 日前完成最高优先级事项。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/">NSA Advises Immediate Transition to Post-Quantum Cryptography ...</a></li>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4615285/nsa-announces-post-quantum-cryptography-measures-to-safeguard-national-security/">NSA Announces Post-Quantum Cryptography Measures to Safeguard ...</a></li>
<li><a href="https://www.ncsc.gov.uk/guidance/pqc-migration-timelines">Timelines for migration to post - quantum cryptography | National ...</a></li>
<li><a href="https://www.servnetuk.com/insights/post-quantum-cryptography-ncsc-roadmap-uk-2026">Post - quantum cryptography : the NCSC 2035 roadmap... | Servnet UK</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#security policy`, `#NSA`, `#cryptography`, `#industry adoption`

---

<a id="item-tech-news-2"></a>
### [Astral 的 Python 类型检查器 ty 发布 1.0](https://simonwillison.net/2026/Dec/1/ty/) ⭐️ 8.0/10

Astral 的快速 Python 类型检查器 ty 已发布 1.0 版本，官方表示现在“推荐用于生产环境”。据 Astral 博客称，ty 已成为 OpenAI 的默认类型检查器，覆盖数百万行关键 Python 代码，内部迁移后中位速度提升 24 倍、峰值内存占用降低 73%。ty 还内置了对 Django 的支持，但需要同时安装 django-types 包。上述性能与采用数据均来自厂商自述，并非独立测量结果。

rss · Simon Willison · 12月1日 21:53

**「背景」** ty 是 Astral 用 Rust 编写的 Python 类型检查器与语言服务器，该公司此前以 Python 包管理器 uv 和 linter/formatter Ruff 闻名。据 Astral 的发布说明，此次 1.0 是 ty 的首个稳定版本，此前项目处于 beta 阶段。

**「影响」** 对使用 Django 的团队而言，采用 ty 需要额外安装 django-types 才能获得内置的 Django 类型支持，这是迁移前需要确认的依赖条件。OpenAI 的采用案例表明该工具已在大规模代码库中部署，但其他组织在切换前仍应自行验证其类型检查覆盖范围是否满足自身需求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://astral.sh/blog/ty-1.0">ty 1.0: an extremely fast Python type checker and language server</a></li>
<li><a href="https://github.com/astral-sh/ty/releases">Releases · astral-sh/ty · GitHub</a></li>

</ul>
</details>

**标签**: `#python`, `#type-checking`, `#developer-tools`, `#astral`, `#django`

---

<a id="item-tech-news-3"></a>
### [OpenAI 公布网络安全模型 GPT-6.2 Cyber](https://x.com/OpenAI/status/2127923202923860274) ⭐️ 8.0/10

12 月 2 日，OpenAI 公布网络安全模型 GPT-6.2 Cyber，称其网络安全能力更强、Token 使用效率更高。符合条件的客户可通过 OpenAI API、Codex 和 Amazon Bedrock 提前使用该模型。作为扩大与 AWS 合作的一部分，OpenAI 将为关键服务行业的网络安全项目提供总额最高 2500 万美元的 AWS 云服务额度。上述能力与效率提升均为 OpenAI 的宣称，来源未给出具体技术细节或独立测试结果。

telegram · zaihuapd · 12月2日 02:10

**「背景」** 据 AWS 文档，GPT-6 Cyber 是 OpenAI GPT-6 Astra 的网络安全专用变体，也是 GPT-5.6 Cyber 的后继型号，面向经授权的安全研究，包括漏洞发现、漏洞利用验证与修复，且仅限符合条件的客户使用。此次 GPT-6.2 Cyber 的提前访问渠道包括 OpenAI API、Codex 和 Amazon Bedrock，属于 OpenAI 与 AWS 扩大合作的一部分。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-openai-gpt-6-cyber.html">Daybreak Red: GPT-6 Cyber - Amazon Bedrock</a></li>
<li><a href="https://www.aboutamazon.com/news/aws/aws-openai-partnership-enterprise-ai">AWS and OpenAI partner to help enterprises scale AI securely</a></li>

</ul>
</details>

**标签**: `#openai`, `#cybersecurity`, `#ai-models`, `#amazon-bedrock`, `#api`

---

<a id="item-tech-news-4"></a>
### [英伟达与 SpaceX 据报合作将数据中心送入太空](https://www.nextplatform.com/compute/2026/12/02/nvidia-partners-with-spacex-to-launch-datacenters-into-space/5313880) ⭐️ 7.0/10

据 Nextplatform 报道，英伟达与 SpaceX 据称计划合作把数据中心送入轨道。该报道未提供具体发射时间、卫星数量、算力规模或资金安排等细节，因此目前只能视为一项被报道的合作意向，而非已交付的能力。Hacker News 上的讨论主要围绕融资方式、可持续性、轨道碎片以及对天文观测的影响展开。

hackernews · jonbaer · 12月2日 15:41 · [社区讨论](https://news.ycombinator.com/item?id=50730556)

**「背景」** 此前有报道称，为 SpaceX 最新 430 亿美元债务融资提供担保的贷款方曾试图阻止马斯克将作为抵押品的 AI 芯片送入太空，用于其轨道数据中心计划。据 TechCrunch 报道，Nvidia 此次公布的太空配置计算系统名为 Kyber Galaxy，由 Nvidia 与 SpaceX 共同设计，取代了此前高调宣传但从未发布的 Vera Rubin Space-1 芯片；雅虎财经则称它是地面 Vera Rubin NVL72 机架的缩小版。

**「潜在影响」** 若该计划推进，相关方需要面对的关键问题包括发射与在轨运维成本、芯片在轨散热与供电方案，以及卫星寿命结束后的再入处理；评论中引用的《金融时报》报道称，贷款方曾试图阻止 SpaceX 将价值 400 亿美元的芯片送入轨道，显示融资结构可能成为该项目的约束条件。

**「社区讨论」** 有评论者猜测，这一合作意味着融资抵押方式发生了变化，并引用《金融时报》关于贷款方试图阻止 SpaceX 将 400 亿美元芯片送入轨道的报道。另有评论者质疑，在陆地上用可再生能源供电并采用闭环冷却的数据中心，为何在太空反而更可持续或更盈利；还有人援引《ACM 通讯》关于太空太阳能发电的文章，指出在轨卫星数量增加会威胁暗夜天空、干扰射电天文，并带来寿命末期再入问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ft.com/content/33b5643c-2957-4d42-9116-5e34a3c54e29?syn-25a6b1a6=1">Lenders aim to bar SpaceX from launching $ 40 bn of chips into orbit</a></li>
<li><a href="https://techcrunch.com/2026/12/01/spacex-is-planning-to-launch-19-billion-of-chips-into-space-every-year/">SpaceX is planning to launch $19 billion of chips into space every year</a></li>
<li><a href="https://finance.yahoo.com/technology/article/nvidia-debuts-space-based-ai-server-for-orbital-data-centers-designed-with-spacex-125723910.html">Nvidia debuts space -based AI server for orbital data centers ...</a></li>

</ul>
</details>

**标签**: `#nvidia`, `#spacex`, `#datacenters`, `#orbital-computing`, `#industry-news`

---

<a id="item-tech-news-5"></a>
### [DeepMind 发布 CellGemma，瞄准癌症疗法发现](https://deepmind.google/models/gemma/cellgemma/) ⭐️ 7.0/10

DeepMind 发布了 CellGemma，这是一个基于 Gemma 衍生、旨在加速新癌症疗法发现的模型。目前可获取的信息仅为模型公告，未提供论文或技术细节，因此其实际能力尚无法独立核实。Hacker News 的讨论集中在基准测试方法上：有评论者称，论文中不少对比模型未能超过均值偏移（mean shift）基线，而 CellGemma 的上下文窗口内已包含不同情境下的平均表达量，因此它只需超过均值基线即可，且部分对比模型并未获得该基线作为输入。

hackernews · estebandalelr · 12月2日 08:41 · [社区讨论](https://news.ycombinator.com/item?id=50726701)

**「背景」** CellGemma 是 Google DeepMind 推出的开放生物基础模型，目标是预测人体细胞对化学、细胞因子、基因和临床等多种扰动的反应，以加速癌症研究。据 Google 介绍，它基于 Gemma 4 E4B 架构构建，定位为轻量级模型，不依赖昂贵的云计算集群处理重负载。

**「对使用者的实际影响」** 据外部报道，CellGemma 在 32 个留出评估设置中报告恢复 48.9% 的可达生物信号，高于均值偏移基线的 32.7%，且可在单块 GPU 上运行；但该结果尚未经 Google 以外独立复现。模型推理时输出相对均值偏移基线的基因排序列表，再由数据集专用的 ExpressionDecoder 转换为连续表达与 log-fold change 向量，因此使用者需按此流程接入才能复现其基准表现。

**「社区讨论」** 评论者 LarsDu88 指出，对比模型中许多未能击败均值偏移基线，并认为 CellGemma 因上下文内提供平均表达量而占据比较优势。另有评论者（如 brunohaid、awongh）质疑在细胞生物学理解仍有限的情况下，高层抽象建模能否奏效；meowface 则对 DeepMind 近期成果表示肯定。这些均为个人观点，不构成对模型性能的验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://deepmind.google/models/gemma/cellgemma/">CellGemma — Google DeepMind</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/">CellGemma : Predicting cell responses to help accelerate cancer ...</a></li>
<li><a href="https://hackernoon.com/deepminds-cellgemma-runs-on-one-gpu-beats-every-baseline-and-cures-nothing-yet">DeepMind&#x27;s CellGemma Runs on One GPU, Beats Every Baseline ...</a></li>
<li><a href="https://casrai.org/news/google-deepmind-cellgemma-cell-response-model-2026">Google releases CellGemma for cell research — CASRAI</a></li>
<li><a href="https://gemma.ai/models/cellgemma/model-card/">CellGemma model card - Gemma Docs</a></li>

</ul>
</details>

**标签**: `#machine-learning`, `#AI-for-science`, `#biomedical`, `#LLMs`, `#model-benchmarking`

---

<a id="item-tech-news-6"></a>
### [中科院空天院完成 1 Tbps 激光通信下行实验](https://www.ithome.com/1/035/627.htm) ⭐️ 7.0/10

中国科学院空天信息创新研究院联合多家单位，在中国遥感卫星地面站密云站完成超高速率激光通信实验，最高实现下行 1 Tbps，并称刷新国内激光通信速率纪录。实验在较强大气湍流条件下进行，实现小时级稳定零误码通信，传输效率稳定在 95% 以上。研究团队表示，该方案可为遥感卫星和 6G 卫星网络提供 Tbps 级高速通信技术方案。上述数据来自团队自述，报道未披露调制方式、链路距离、误码率具体数值等细节，也未见同行评议来源。

telegram · zaihuapd · 12月2日 10:40

**「背景」** 激光通信以激光束代替无线电波在自由空间传输数据，其可用带宽远高于传统射频链路，但光束在穿过大气时受湍流影响会出现强度起伏和相位畸变，导致误码率上升。此次实验在中国遥感卫星地面站密云站进行，属于地面站与空间/空中平台之间的大气信道链路验证，而非光纤或真空环境下的实验室测试。

**「影响与关注点」** 若该结果可复现，Tbps 级下行能力意味着单颗遥感卫星可在更短时间内回传高分辨率观测数据，缓解星地链路的带宽瓶颈。不过这是国内纪录而非国际纪录，且实验条件与在轨运行环境存在差异，实际部署前仍需验证长期稳定性和工程化可行性。

**标签**: `#laser communication`, `#satellite networks`, `#6G`, `#networking`, `#research`

---

<a id="item-tech-news-7"></a>
### [小米发布具身多视角生成与编辑模型 Xiaomi-Robotics-U1](https://card.weibo.com/article/m/show/id/2309405371737000247323) ⭐️ 7.0/10

小米于 12 月 2 日发布具身智能模型 Xiaomi-Robotics-U1，将多视角生成与编辑统一在同一个模型中，支持迁移、替换、添加、移除、移动五类操作。小米称，在自建评测集上，该模型的总分、指令遵循和多视角一致性三项得分最高。小米还称，在每项任务仅有 1—8 小时真实示范数据的情况下，用编辑数据训练 Xiaomi-Robotics-1 后，未见环境中五项任务的平均成功率从 11.1%升至 82.2%。上述评测与成功率均为小米自建基准上的自报结果，尚无独立验证，来源也未披露模型架构与训练数据细节。

telegram · zaihuapd · 12月2日 11:42

**「背景」** 小米此前已推出 Xiaomi-Robotics-0 与 Xiaomi-Robotics-1 等具身智能模型：据小米机器人官网介绍，Xiaomi-Robotics-1 采用大规模无实体（UMI）预训练加少量真机数据后训练的方式。此次发布的 Xiaomi-Robotics-U1 则聚焦多视角生成与编辑，并被用于为 Xiaomi-Robotics-1 生成训练数据。

**「对使用者的影响」** 若小米的自报结果成立，该模型的价值主要在于用少量真实示范配合生成或编辑数据扩充训练集，从而降低机器人策略在未见环境中的泛化门槛。不过，82.2%的成功率仅对应小米自建评测集和五项任务，其他团队在复现前不宜将其视为通用性能指标。

<details><summary>参考链接</summary>
<ul>
<li><a href="http://robotics.xiaomi.com/xiaomi-robotics-1.html">Robotics @ XIAOMI</a></li>

</ul>
</details>

**标签**: `#embodied-ai`, `#robotics`, `#multi-view-generation`, `#model-release`, `#benchmarks`

---

<a id="item-tech-news-8"></a>
### [OpenAI 模型可经 AWS 在客户自有数据中心运行](https://x.com/OpenAI/status/2128193948124619259) ⭐️ 7.0/10

OpenAI 于 12 月 2 日宣布，客户现可借助 AWS AI Factories，通过 Amazon Bedrock 在自有数据中心运行 OpenAI 模型。亚马逊云科技负责搭建和运营专用基础设施，模型推理在客户的安全边界内完成，客户可沿用其在 AWS 区域使用的 Amazon Bedrock API。该消息为简短公告转述，未披露具体模型版本、定价、可用时间或独立验证结果。

telegram · zaihuapd · 12月2日 19:49

**「背景」** AWS AI Factories 是亚马逊云科技为客户搭建并运营专用 AI 基础设施的服务形态，此前主要用于把模型能力引入客户自有环境。据 TechCrunch 报道，同一时期 AWS 也首次让 Anthropic 的 Claude 通过 AI Factories 和 Bedrock 在本地部署，说明这是一条面向多家模型供应商的私有化部署路径，而非 OpenAI 独有安排。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://techcrunch.com/2026/12/02/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/">AWS is making Anthropic Claude available on-premises... | TechCrunch</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#AWS`, `#Amazon Bedrock`, `#enterprise AI`, `#data residency`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [巴菲特去世，享年 96 岁](https://www.cnbc.com/2026/12/01/warren-buffett-dies-at-age-96.html) ⭐️ 8.0/10

伯克希尔·哈撒韦前董事长兼 CEO 沃伦·巴菲特于周二去世，享年 96 岁，公司宣布了这一消息。他留下约 1600 亿美元的个人财富，以及执掌伯克希尔六十年间接近 20%的年化复合回报率，几乎是同期标普 500 指数回报的两倍。

rss · CNBC Finance · 12月2日 01:10

**「背景」** 巴菲特于 2025 年底卸任 CEO，由格雷格·阿贝尔接任；今年 9 月他又卸任董事长，转任名誉董事长并留任董事，其子霍华德接任董事长。伯克希尔在 2024 年 8 月成为首家市值突破 1 万亿美元的非科技公司，周二收盘市值约 1.2 万亿美元。

**「影响」** 巴菲特 2006 年承诺捐出 99%的财富，迄今已捐出超过 600 亿美元；他今年 7 月表示计划加快捐赠，目标是在 2034 年前将全部伯克希尔财富分配给四家与家族相关的基金会，今年感恩节更将年度捐赠提高至 55 亿美元。

**标签**: `#Berkshire Hathaway`, `#Warren Buffett`, `#investing`, `#philanthropy`, `#obituary`

---

<a id="item-finance-news-2"></a>
### [中国对大型人形机器人及相关技术实施出口许可管理](https://www.cnbc.com/2026/12/01/china-humanoid-robot-export-controls.html) ⭐️ 7.0/10

中国商务部与海关总署宣布，自 12 月 29 日起对大型、高性能人形机器人及相关软件和技术实施出口许可管理，理由是国家安全。公告称，带电池重量至少 80 公斤（约 177 磅）、不带电池至少 65 公斤的腿式或轮式机器人，以及可在 131 华氏度（约 55 摄氏度）以上或零下 22 华氏度（约零下 30 摄氏度）及以下环境运行、或移动速度超过规定值的机器人，出口需向商务部申请许可。

rss · CNBC Finance · 12月2日 13:11

**「背景」** 这是中国在 9 月实施技术出口违规人员出境限制后，针对机器人领域推出的具体管制措施；Counterpoint Research 分析师 Shaochen Wang 表示，该规定并非全面禁令，合规的出口许可申请将继续获批。

**「影响」** 消息公布后，Unitree 股价早盘一度下跌逾 8%，UBTech Robotics 跌逾 3%；Wang 预计，中国机器人企业的合规成本将上升，供应链多元化可能加速。

**标签**: `#export controls`, `#humanoid robots`, `#China policy`, `#technology supply chain`, `#national security`

---

<a id="item-finance-news-3"></a>
### [腾讯拟将至多一半英伟达芯片预算转向国产芯片](https://www.reuters.com/business/retail-consumer/tencent-alibaba-bytedance-shift-nvidia-budgets-domestic-chips-after-us-curbs-2026-12-02/) ⭐️ 7.0/10

据报道，因美国收紧高端算力租用限制，腾讯、阿里巴巴和字节跳动正将部分 2027 年英伟达芯片及算力预算转向国产供应商；其中腾讯原计划明年投入至少 300 亿元人民币采购英伟达芯片，现拟将至多一半预算转投国内。

telegram · zaihuapd · 12月2日 05:34

**「背景」** 美国此前收紧了对华高端 AI 芯片出口，并加强了对海外数据中心算力租用的审查，这促使中国企业寻找英伟达之外的替代方案。

**「影响」** 若预算转移落地，华为、寒武纪、燧原科技等国产芯片供应商将获得更多订单，而英伟达在中国大型科技企业中的采购份额可能相应缩小；但报道同时指出，受先进制程代工收紧和国内扩产受限影响，国产产能短期仍难满足需求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/11/30/nvidia-ai-chip-export-controls-jensen-huang.html">Nvidia expands export controls and chip tracking with Huang in DC</a></li>
<li><a href="https://www.nytimes.com/2026/12/01/business/nvidia-china-ai-chips.html">Restricted Nvidia Chips Found at Firms in China Linked to Alice Huang</a></li>
<li><a href="https://finance.yahoo.com/technology/ai/articles/tencent-alibaba-bytedance-shift-nvidia-052402523.html">Tencent , Alibaba , ByteDance shift Nvidia budgets to Chinese chips ...</a></li>

</ul>
</details>

**标签**: `#semiconductors`, `#US export controls`, `#China tech`, `#AI infrastructure`, `#corporate capex`

---

<a id="item-finance-news-4"></a>
### [微软称 11 月 Outlook 中断近一天，或拖累营收增速](https://www.cnbc.com/2026/12/01/microsoft-outlook-outage-revenue-impact.html) ⭐️ 7.0/10

微软商业业务 CEO 阿尔托夫 12 月 1 日表示，11 月 Outlook 服务中断近一天，预计拖累 Microsoft 365 商业云业务营收同比增速 1 至 2 个百分点；CNBC 报道称损失可能近 5 亿美元，微软股价当天下跌 2%。

telegram · zaihuapd · 12月2日 07:30

**「背景」** 阿尔托夫称欧洲和亚洲用户受影响更重，微软将按服务级别协议（即对服务可用性的承诺，未达标时需向客户补偿）承担相应代价。

**「影响」** 近 5 亿美元的损失数字来自 CNBC 的估算而非微软官方，若增速拖累兑现，将直接体现在 Microsoft 365 商业云业务的营收表现上。

**标签**: `#Microsoft`, `#cloud services`, `#outage`, `#revenue impact`, `#technology sector`

---

<a id="item-finance-news-5"></a>
### [美国总人口 2026 年或首次出现年度下降](https://finance.yahoo.com/economy/articles/us-population-poised-historic-decline-110000703.html) ⭐️ 7.0/10

受特朗普政府收紧移民政策影响，美国企业研究所和布鲁金斯学会预计，美国 2026 年全年移民净流出 61.5 万人，超过同期人口自然增量，总人口或出现自 1790 年有统计以来首次年度下降。两家智库估计，与每年净流入约 100 万人的基准相比，移民减少或拉低 2026 年美国 GDP 增速 0.16 至 0.21 个百分点。

telegram · zaihuapd · 12月2日 11:59

**「背景」** 美国人口普查局 2023 年曾预测，美国人口要到 2081 年才会开始下降；上述人口与 GDP 数字均为两家智库的估算，而非官方统计数据。

**标签**: `#immigration policy`, `#US demographics`, `#GDP growth`, `#economic forecasts`, `#population decline`

---

## 校招岗位

<a id="item-campus-jobs-1"></a>
### [商米集团 27 届校招 Agent 平台研发工程师](https://www.nowcoder.com/jobs/detail/470974) ⭐️ 9.0/10

商米集团 2027 届校招 Agent 平台研发工程师，工作城市为杭州，薪资 20-42K·14 薪。岗位明确要求本科及以上学历，面向 2027 届本科及以上应届毕业生，计算机、软件工程、人工智能、统计等相关专业优先。该岗位与软件工程本科生从事 AI Agent 开发高度匹配：要求了解 LLM API、Agent Loop、Tool Use、RAG、评测等概念，方向职责覆盖 Agent Loop、工具调用与执行引擎、上下文工程、记忆系统、多 Agent/Subagent 协作、MCP/Tool 接入、知识库与 RAG 专项评测等 Agent 核心技术；加分项还包括 LangGraph/AutoGen 框架、MCP Server、Agent 评测与可观测性工具等。岗位分全栈、Harness、评测与效果工程三个方向，投递时无需锁定方向，入职后确定一个方向深入。

nowcoder · 商米集团 · 10月16日 09:24

**「投递方式」** 岗位信息发布在牛客网，可通过原链接查看并投递：https://www.nowcoder.com/jobs/detail/470974。招聘对象为 2027 届本科及以上应届毕业生，投递时无需严格锁定方向，入职后结合个人背景与业务需要确定全栈、Harness 或评测与效果工程中的一个方向。

**标签**: `#agent`, `#llm`, `#本科可投`, `#2027届`, `#杭州`

---

<a id="item-campus-jobs-2"></a>
### [华为上海 2027 届本科大模型工程师](https://www.nowcoder.com/jobs/detail/468612) ⭐️ 8.0/10

上海华为技术有限公司招聘大模型工程师，工作城市为深圳，面向 2027 届毕业生，学历要求为本科，薪资 15-30K·12 薪。该岗位明确要求搭建模型优化与算子优化智能 Agent，实现自动调优、算子生成与性能加速，直接涉及 Agent 相关技术；同时负责大模型训练与推理全流程优化、图编译及异构调度优化，并参与升腾芯片亲和算法设计，与 AI Agent 及大模型底层优化高度相关。岗位要求熟悉 C++/Python 并具备扎实算法基础或软件开发经验，对 AI、大模型、软芯协同技术有强烈热情。该岗位为本科可投，适合对 AI Agent 底层优化方向感兴趣的软件工程本科生，但需注意其定位偏向模型与算子优化及软硬协同，而非 Agent 产品工程。

nowcoder · 上海华为技术有限公司 · 9月21日 02:58

**「申请方式」** 可通过牛客网职位详情页（https://www.nowcoder.com/jobs/detail/468612）查看并申请该岗位。来源未提供截止日期或具体招聘流程信息。

**标签**: `#agent`, `#llm`, `#本科可投`, `#2027届`, `#算法优化`

---

<a id="item-campus-jobs-3"></a>
### [华为 27 届校招 AI 应用工程师（西安，本科）](https://www.nowcoder.com/jobs/detail/464195) ⭐️ 7.0/10

华为面向 2027 届毕业生招聘 AI 应用工程师，工作城市为西安，学历要求明确为本科，薪资 25-60K·14 薪。岗位要求人工智能、计算机、软件工程、电子信息、自动化等相关专业，与软件工程本科生专业方向直接对口。职责聚焦大模型与 AI 算法在业务场景中的应用开发、集成与迭代，并涉及需求分析、模型微调、RAG 检索及效果评估，要求熟悉主流大模型应用开发框架、Transformer 架构、向量数据库或 NLP/智能问答/对话系统等领域。该岗位与 AI Agent 方向部分匹配：RAG 检索、对话系统、模型微调是 Agent 应用的常见基础能力，但岗位标题与职责未明确提及 Agent 框架、工具调用、规划、记忆或多智能体等 Agent 核心工程内容，因此属于间接相关而非直接对口。

nowcoder · 华为HUAWEI · 8月29日 07:28

**「投递方式」** 岗位信息发布在牛客网，可通过原链接 https://www.nowcoder.com/jobs/detail/464195 查看并投递；来源未提供截止日期或具体招聘流程说明。

**标签**: `#agent相关`, `#llm`, `#rag`, `#本科可投`, `#2027届`

---