---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

> 从 35 条内容中筛选出 9 条重要资讯。

---

**科技新闻**
1. [Anthropic 移除 Claude Desktop 中的欺诈预防测试](#item-tech-news-1) ⭐️ 8.0/10
2. [Ansible Galaxy 官方仓库遭入侵，需核查 12 月 7 日后下载的集合](#item-tech-news-2) ⭐️ 8.0/10
3. [Linux man-pages 项目因缺乏资金停止维护](#item-tech-news-3) ⭐️ 8.0/10
4. [中国首部人工智能法草案提请人大初次审议](#item-tech-news-4) ⭐️ 8.0/10
5. [Cacti 严重漏洞：特定 nginx 配置下可免登录创建管理员](#item-tech-news-5) ⭐️ 7.0/10
6. [OpenAI 称 Codex Cloud 可在 iPhone 上构建并预览 iOS 应用](#item-tech-news-6) ⭐️ 7.0/10

**科技博客**
1. [vLLM-Omni 首日支持 482B MoE 扩散模型 MAGI-2](#item-tech-blog-1) ⭐️ 7.0/10
2. [vime v0.4.0：跨硬件平台的强化学习训练优化](#item-tech-blog-2) ⭐️ 7.0/10

**财经新闻**
1. [2026 年市场回顾：AI 热潮、油价冲击与美联储转向](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Anthropic 移除 Claude Desktop 中的欺诈预防测试](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) ⭐️ 8.0/10

Anthropic 正在移除 Claude Desktop 中的一项欺诈预防测试。该测试在 12 月 15 日至 27 日期间运行于不到 10% 的 Free、Pro、Max 和 Ultra 账户，收集了经过哈希处理的设备标识符，包括机器 ID、硬件序列号和计算机安全芯片（TPM）的公钥，并称正在删除测试期间收集的数据。支持文章对收集范围的表述为“因设备而异，但包括”上述项目，未说明这是否为完整清单，也未包含道歉或对不当行为的承认。

hackernews · matthieu\_bl · 12月29日 01:18 · [社区讨论](https://news.ycombinator.com/item?id=51097445)

**「背景」** Anthropic 在支持文章中说明，这项测试于 2026 年 12 月针对不到 10% 的 Free、Pro、Max 和 Ultra 账户运行，目的是识别相关活动背后的账户并保护账户安全；公司现已更新 Claude Desktop 将其移除。社区讨论提到，此前已有关于 Claude Desktop 隐藏设备检查的讨论，并称该模块在 Windows 离线测试中执行了 153 次系统查询、生成包含 136 个字段的报告。

**「对用户的影响」** 使用 Claude Desktop 的账户无法从该公告中确认自己是否属于被测试的不到 10% 范围，因为文章没有提供查询方式；社区讨论中已出现自行检查本机是否运行过该设备检查的线索。

**「社区讨论」** 评论者批评公告以自问自答形式提出“我的账户是否被包含”却未给出个人层面的答案，并指出“包括”这一措辞未说明收集范围是否完整。另有评论认为移除动作是在被发现后才发生，且公告缺少道歉，并提到相关讨论串中有人称 Anthropic 工程师确认在 Claude Desktop 中植入了木马。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude">Removing a fraud prevention test from Claude | Claude Help Center</a></li>
<li><a href="https://www.searchenginejournal.com/anthropic-confirms-claude-desktop-spying-was-a-test/603119/">Anthropic Faces Backlash After Confirming Claude Desktop Spying</a></li>

</ul>
</details>

**标签**: `#AI privacy`, `#Claude Desktop`, `#Anthropic`, `#data collection`, `#trust and safety`

---

<a id="item-tech-news-2"></a>
### [Ansible Galaxy 官方仓库遭入侵，需核查 12 月 7 日后下载的集合](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

Ansible 官方内容仓库 Ansible Galaxy 遭到入侵，攻击发生在 12 月 7 日。根据报道，自该日起直接从 Galaxy 或经由镜像、缓存下载过集合（collections）的组织，应验证这些内容的完整性。目前公开信息未说明被篡改内容的具体范围或攻击者身份。

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**「背景」** Ansible Galaxy 是 Ansible 官方内容仓库，组织通过它下载 collection 和 role。据 Lava 的披露，攻击者利用一个零日漏洞于 2026 年 12 月 7 日入侵 Galaxy 生产基础设施，Lava 在 12 月 26 日发现并同日向 Red Hat 报告，Galaxy 此后一直离线。

**「影响与应对」** 使用 Ansible 集合的团队需要盘点 12 月 7 日以来安装的集合及其来源，包括通过镜像或缓存获取的副本，并核对其完整性；仅依赖仓库本身的可信度已不足以排除风险。

**「社区讨论」** 有评论者认为，生成式 AI 让攻击者更容易绕过既有防护，并预计此类事件会增多；也有人表示，原本为方便共享而暴露在公网的自托管服务，可能需要改为仅通过 VPN 访问。另有评论者指出包管理器仓库目前风险最高，并有人询问在仓库被入侵的情况下，开发者如何判断下载的包是否安全。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible’s Official Registry | LAVA</a></li>
<li><a href="https://hol.org/blog/ansible-galaxy-compromise">Ansible Galaxy compromise on 7 December 2026, collections to ...</a></li>

</ul>
</details>

**标签**: `#supply-chain-security`, `#ansible`, `#open-source`, `#security-incident`, `#devops`

---

<a id="item-tech-news-3"></a>
### [Linux man-pages 项目因缺乏资金停止维护](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 8.0/10

据 LWN 邮件列表转发的消息，Linux man-pages 项目因缺乏资金而不再维护。该项目长期为 Linux 系统调用、库函数和配置文件提供手册页，是开发者查阅接口行为的重要参考。目前尚无关于后续接手方或替代维护安排的公开信息。

hackernews · LawnGnome · 12月28日 20:16 · [社区讨论](https://news.ycombinator.com/item?id=51093501)

**「背景」** man page 是 Unix 及类 Unix 系统中常见的软件文档形式，Linux man-pages 项目则提供 Linux 系统调用、库函数等手册页。社区讨论提到，该项目曾由 Michael Kerrisk 在 2004 至 2021 年间维护，此后已转交他人；此次报道称项目因缺乏资金而不再维护。

**「影响」** 依赖手册页确认系统调用和库函数行为的开发者，今后可能需要自行核对内核与 glibc 源码或发行版文档，因为手册页内容将不再随接口变化得到系统性更新。

**「社区讨论」** 有评论者指出，文档工程岗位受 AI 冲击最重，许多同行已被裁员并难以再就业，因此担心营利性公司削减文档投入后，开源文档的维护由谁承担。另有评论者回顾该项目曾由 Michael Kerrisk 在 2004 至 2021 年间维护，认为他交接后继任者也停止维护是重大损失；还有人表示自己虽大量使用模型写代码，但坚持不让人工阅读的设计文档由模型撰写。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Man_page">man page - Wikipedia</a></li>
<li><a href="https://news.ycombinator.com/item?id=51093501">Linux man - pages are no longer maintained due to lack of funding</a></li>

</ul>
</details>

**标签**: `#linux`, `#open-source`, `#documentation`, `#funding`, `#technical-writing`

---

<a id="item-tech-news-4"></a>
### [中国首部人工智能法草案提请人大初次审议](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

《中华人民共和国人工智能法（草案）》于 12 月 28 日提请十四届全国人大常委会第二十六次会议初次审议，这是中国首部人工智能法草案。草案共 6 章 81 条，从人工智能发展、治理和国际合作等方面作出规定，并为各行业应用发展预留制度空间。草案要求建立人工智能协调机制、覆盖全生命周期的安全风险防治体系，以及分级分类治理机制和动态适应的监管体系，并对不履行安全义务、导致安全风险或严重后果等行为明确法律责任。目前草案仍处于初次审议阶段，尚无最终文本和生效时间。

telegram · zaihuapd · 12月28日 08:18

**「背景」** 此前中国对人工智能的规范主要依托部门规章、标准与专项治理文件，缺少一部覆盖发展、治理与国际合作的国家层面法律。此次草案将统筹发展和安全写入立法目的，并把分级分类治理与全生命周期风险防治作为制度框架，意味着相关规则将从分散的行政规范上升为法律层面的安排。

**「影响」** 对在中国开发或部署人工智能的企业而言，草案提出的分级分类治理、全生命周期安全风险防治和明确的法律责任，意味着安全义务与合规责任可能被写入法律，需要按风险等级和生命周期环节准备相应的治理与记录机制。由于草案尚在初次审议、最终条款和生效时间未定，具体义务范围仍需等待后续审议文本确认。

**标签**: `#AI regulation`, `#China`, `#AI governance`, `#policy`, `#risk management`

---

<a id="item-tech-news-5"></a>
### [Cacti 严重漏洞：特定 nginx 配置下可免登录创建管理员](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 7.0/10

Cacti 网络监控工具被曝存在严重漏洞（GHSA-qpc4-4j9q-wc9g，评分 9.8）：当 nginx 未先检查文件是否存在就把请求交给 PHP-FPM 时，攻击者无需登录即可创建永久管理员账户。公告列出 1.2.0 至 1.2.31 受影响，目前尚无修复版本，概念验证代码已公开。研究人员在实验室复现了该问题，并指出三种配置可阻止攻击；目前没有确认的攻击事件，也尚未分配 CVE 编号。

telegram · zaihuapd · 12月28日 13:57

**「背景」** 该漏洞的触发条件与 nginx 向 PHP-FPM 转发请求的方式直接相关：当 nginx 未先确认请求的 PHP 文件是否存在就将其交给 PHP-FPM 时，攻击者可绕过登录创建永久管理员账户。公告以 GHSA-qpc4-4j9q-wc9g 跟踪，尚无 CVE 编号和修复版本；研究人员在实验室复现了问题，并指出三种配置可阻止攻击，目前没有确认的实际攻击。

**「影响与处置」** 受影响的是采用上述 nginx/PHP-FPM 配置的 Cacti 部署，建议限制访问、为 PHP 位置添加文件存在检查或设置 cgi.fix\_pathinfo=0，并审查现有账户与 SNMP 字符串。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html">Critical Cacti Flaw Lets Attackers Create Admin Accounts Without...</a></li>
<li><a href="https://www.linkedin.com/posts/thehackernews_no-login-full-admin-access-no-patch-activity-7543191259834859520-6qJb">No login. Full admin access. No patch yet. A critical Cacti ...</a></li>
<li><a href="https://1275.ru/vulnerability/oshibka-cacti-za-nginx-dayot-sozdat-administratora-bez-vhoda_66702">Ошибка Cacti за nginx даёт создать администратора без входа</a></li>

</ul>
</details>

**标签**: `#security vulnerability`, `#Cacti`, `#nginx`, `#PHP-FPM`, `#network monitoring`

---

<a id="item-tech-news-6"></a>
### [OpenAI 称 Codex Cloud 可在 iPhone 上构建并预览 iOS 应用](https://x.com/OpenAIDevs/status/2137619257206976604) ⭐️ 7.0/10

OpenAI Developers 12 月 28 日称，用户现可在 iPhone 上通过 Codex Cloud 构建并预览 iOS 应用，无需配置 Xcode。用户在桌面端或移动端描述想做的 iOS 应用，即可在对话旁看到实时预览并随时迭代。演示中，输入“给 iOS 游戏加上后空翻”后，模型修改了 Tricks.swift 并新增 Flip 按钮，可在半空中点按。该消息来自一条社交媒体转述，未提供可用范围、版本或独立验证信息。

telegram · zaihuapd · 12月29日 02:35

**「背景」** 此前，开发者可在 Xcode 中使用 OpenAI Codex 生成代码、运行测试并排查错误，但仍需本地 Xcode 环境。此次 Codex Cloud 将构建与实时预览移到云端，使 iPhone 用户无需安装 Xcode 或配置本地开发工具即可迭代 iOS 应用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.macobserver.com/news/openai-codex-lets-you-build-iphone-apps-without-setting-up-xcode/">OpenAI Codex Lets You Build iPhone Apps Without Setting Up Xcode</a></li>
<li><a href="https://9to5mac.com/2026/12/28/codex-cloud-iphone-ipad-app-previews/">Codex Cloud lets you preview iPhone apps without a Mac</a></li>

</ul>
</details>

**标签**: `#AI coding agents`, `#iOS development`, `#OpenAI Codex`, `#mobile development`, `#developer tooling`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM-Omni 首日支持 482B MoE 扩散模型 MAGI-2](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 7.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** MAGI-2 是 Sand.ai 的 482B 参数扩散 Transformer，可同时生成视频与立体声音频；其 36 个 MoE 层共含 463.86B 路由专家参数，单次前向仍激活 26.72B 参数。vLLM-Omni 团队在八张 B300 上以同一段十秒咖啡馆提示词测试了多种路由专家配置，试图在显存、延迟与输出质量之间找到可部署的平衡。

**「方案」** 核心做法是按路由头切分专家：每个 MoE 层有 16 个路由头，每头从 256 个专家中选 8 个；八路 Ulysses 下每个 worker 独占两个头及其 512 个专家，先做一次 all-to-all 把完整序列送到头所属 worker，本地完成路由与加权求和，再经第二次 all-to-all 返回，通信载荷始终是每 token 每头一个 512 维向量。FlashInfer 将同一专家的 token 行分组批处理，BF16 下 36 层路由权重共 864 GiB、每 GPU 108 GiB；改用 MXFP8 和 NVFP4 后，峰值显存从 173.42 GiB 降至 114.73 GiB 和 89.41 GiB，NVFP4 相对 BF16 降 48.4%，但三次 FlashInfer 运行耗时都在 111.58–114.15 秒之间，作者明确表示单次计时不足以确认 1.78 秒的加速，且 NVFP4 的 RGB 平均绝对误差升至 7.23（BF16 为 1.44），音频与口型未评分。注意力侧，Sol-Attn 以 64 token 块为单位，对低于自适应阈值的块用均值键和值求和近似，但含音频、文本或参考 token 的块保持双向稠密；在 93,795 token 的合成输入上，RTX PRO 6000 与 RTX 5090 分别获得 3.55× 和 3.31× 加速，不过 B300 视频基准仍全部使用稠密注意力。卸载方面，H100 上八层常驻、每步流式加载 32 层时，Sol-Attn 使四秒片段的服务器时间从 62.16 秒降至 39.81 秒，但 4,096 次预取中有 256 次未按时完成；B200 上把常驻层从 8 增至 22 虽使每步权重流量减少 43.6%，40 层计算仅快 16.9 ms，初始拷贝却多花 608.7 ms。端到端离线测试中，八张 B300 的中位延迟从 131.12 秒降至 120.57 秒，四张从 306.87 秒降至 246.03 秒，但 GPU 数量与布局同时变化，无法单独归因。

**「启示」** 作者的核心结论是：对 MAGI-2 这类超大 MoE 扩散模型，按路由头切分专家并配合量化、稀疏注意力和分层卸载，能显著压低显存与部分场景延迟，但收益高度依赖序列长度、硬件与配置组合，且量化与近似注意力会改变输出，必须逐项验证而非直接外推。

**标签**: `#mixture-of-experts`, `#diffusion-models`, `#inference-optimization`, `#quantization`, `#distributed-systems`

---

<a id="item-tech-blog-2"></a>
### [vime v0.4.0：跨硬件平台的强化学习训练优化](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 7.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** 强化学习训练中，rollout 生成与策略更新需要并行推进，但推理集群扩大后，单 worker 调度请求、处理结果和同步权重都可能成为瓶颈；同时，训练与推理之间的权重不一致、长任务中断后的恢复，也会影响训练效率与可靠性。

**「方案」** vime v0.4.0 围绕训练循环、rollout 加速和可靠性做了多项改进。分布式全异步 rollout 将请求调度、评分和样本过滤分散到多个 Ray 节点，由全局调度器从各节点收集的样本组中动态组装训练批次；配合 PipelineRL 在权重同步时暂停解码并保留请求状态与 KV cache，避免长序列恢复时重算前缀。作者报告，在 2×16 NPU、GRPO、全局 batch size 256 和 16K 响应上限下，Qwen3.5-35B-A3B 的单步 rollout 时间从 451.65 秒降至 383.24 秒（−15.15%），端到端吞吐从 5,576 提升到 6,648 有效响应 token/s（+19.22%）。权重更新方面，vime 接入 vLLM 原生 Weight Transfer 框架，将更新协调与张量传输解耦；稀疏 delta 同步在首次同步后保存本地权重分片快照，后续逐位比较并只发送变化值及其索引。作者称在 Qwen3-30B-A3B 上，平均每次更新载荷从 56.87 GiB 降至 0.38 GiB（−99.33%，含索引），在两种方法均关闭 packing 时，平均同步时间从 31.63 秒降至 12.58 秒（−60.2%），且稀疏同步与完整 checkpoint 产生相同 token 序列、逐 token 对数概率和结束原因；不过当前仍使用未打包传输，打包多个稀疏更新可能进一步降低开销。在线投机解码支持在 CUDA 和 Ascend NPU 上在线训练 DSpark 与 EAGLE3 draft 模型，并直接向运行中的 vLLM 引擎发布更新后的 draft 权重。作者报告，在 Qwen3-30B-A3B、8×GPU、30 轮 GRPO、k=3 的设置下，DSpark 将平均 rollout 时间从 93.1 秒降至 46.0 秒（2.02×），端到端步时从 178.3 秒降至 147.0 秒（1.21×）；EAGLE3 分别为 51.0 秒（1.83×）和 157.8 秒（1.13×）。可靠性方面，Weight Checker 通过清零目标权重并比较参数校验和来验证首次同步，Trace Replay 固定输入输出序列以定位首个概率分歧，Score Centering 则利用 rollout 记录的候选 token 概率减轻训练-rollout 不一致带来的策略梯度漂移；此外还提供请求级中止与恢复、rollout 引擎隔离重启、训练恢复与 checkpoint 回滚。硬件层面，更新后的 Accelerator 接口统一了 NVIDIA CUDA、Ascend NPU 和 AMD ROCm 上的训练、rollout 与权重更新流程，并新增 Ascend NPU 原生支持及 ROCm 7.15 镜像构建与 CI。

**「启示」** vime v0.4.0 表明，强化学习训练的效率提升不仅来自更快的生成，也来自减少权重同步、避免重复计算和让训练与 rollout 保持一致；其稀疏 delta 同步与一致性诊断工具具有可迁移价值，但文中基准主要来自项目方自测，独立验证仍有限。

**标签**: `#reinforcement-learning`, `#distributed-training`, `#speculative-decoding`, `#weight-synchronization`, `#vllm`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [2026 年市场回顾：AI 热潮、油价冲击与美联储转向](https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html) ⭐️ 7.0/10

2026 年美股先涨后跌：标普 500 指数从 3 月低点上涨逾 20%，于 10 月 6 日创下 7,818.93 点的收盘纪录，随后在 11 月进入回调；美联储在 9 月和 12 月两次加息，将基准利率上调至 4.00%–4.25%区间。

rss · CNBC Finance · 12月28日 17:31

**「背景」** 2 月底爆发的伊朗战争扰乱了全球能源运输，CNBC 分析显示霍尔木兹海峡航运量从战争开始到 12 月 20 日下降近 96%，美国汽油价格 3 月底升至每加仑 3.98 美元，高于 2 月底的 2.98 美元。

**「影响」** 油价上涨重新引发通胀担忧，而通胀持续高于美联储 2%的目标，成为其转向加息的原因之一；投资者正关注 AI 带来的生产率提升能否在不推高通胀的情况下支撑增长。

**标签**: `#US equities`, `#AI capital spending`, `#Federal Reserve`, `#oil supply disruption`, `#bitcoin`

---