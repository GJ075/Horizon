---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

> 从 31 条内容中筛选出 8 条重要资讯。

---

**科技新闻**
1. [OpenAI 称其 AI 已证明 BSD 猜想更强形式](#item-tech-news-1) ⭐️ 9.0/10
2. [Asahi Linux 7.4 进展报告：Apple Silicon 驱动与逆向工程](#item-tech-news-2) ⭐️ 8.0/10
3. [特朗普拒签但不否决芯片出口管制法案](#item-tech-news-3) ⭐️ 8.0/10
4. [M4 Max MacBook 上 Linux 待机功耗低于 macOS](#item-tech-news-4) ⭐️ 7.0/10
5. [Anthropic 工程师确认 Claude Desktop 含加密二进制](#item-tech-news-5) ⭐️ 7.0/10
6. [SHA-512 缩减轮碰撞攻击推进至 38 步](#item-tech-news-6) ⭐️ 7.0/10
7. [GPU 上解析 JSON 的并行前缀和算法](#item-tech-news-7) ⭐️ 7.0/10
8. [SK 海力士提前量产 HBM4E，八层 32 GB 版本先行](#item-tech-news-8) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenAI 称其 AI 已证明 BSD 猜想更强形式](https://the-decoder.com/openai-says-its-ai-has-now-solved-the-stronger-version-of-a-millennium-prize-problem/) ⭐️ 9.0/10

OpenAI 称其内部 AI 已证明伯奇和斯温纳顿-戴尔猜想（BSD 猜想）的更强形式，该猜想是七大千禧年大奖难题之一。相关证明已发布在 GitHub 上，距其 12 月 19 日提出较弱形式的证明仅隔 6 天。报道称该模型在过程中提出两个新数学理论，其中一个横跨 4 篇配套长文；但两份证明仍需独立审查和验证，目前尚无确认结果。

telegram · zaihuapd · 12月27日 13:53

**「背景」** BSD 猜想是千禧年大奖难题之一，此前 OpenAI 于 12 月 19 日发布了模型生成的预印本及 Lean 形式化文件，声称证明了有理数域上椭圆曲线的秩情形。此次更强形式的证明距该较弱形式仅隔 6 天，但两份证明均尚未经过独立审查。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/openai/math/tree/main/preprints/On-the-Birch-and-Swinnerton-Dyer-Conjecture-for-elliptic-curves-over-Q-December-19-2026">math/preprints/On-the-Birch-and-Swinnerton-Dyer-Conjecture ...</a></li>
<li><a href="https://www.unite.ai/openai-releases-model-generated-proof-of-bsd-rank-conjecture/">OpenAI Releases Model-Generated Proof of BSD Rank Conjecture</a></li>

</ul>
</details>

**标签**: `#AI for mathematics`, `#OpenAI`, `#BSD conjecture`, `#research verification`, `#automated theorem proving`

---

<a id="item-tech-news-2"></a>
### [Asahi Linux 7.4 进展报告：Apple Silicon 驱动与逆向工程](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 8.0/10

Asahi Linux 发布 7.4 进展报告，记录针对 Apple Silicon 硬件的持续逆向工程与驱动开发工作，其中包括对 Apple 触控板及 Taptic Engine 的深入解析。报告称 Taptic Engine 本质上是一个由电磁感应驱动、在盒体内运动的弹簧配重，能够实现极精确且快速的运动，并可通过精确控制振动时序让波前在触控板表面特定位置相长干涉。该报告属于阶段性进展更新，而非新版本发布或已交付的新功能。

hackernews · hjun1052 · 12月27日 10:13 · [社区讨论](https://news.ycombinator.com/item?id=51072336)

**「背景」** Asahi Linux 是面向 Apple Silicon 的 Linux 移植项目，其进展报告通常按 Linux 内核版本周期发布，记录驱动开发、硬件逆向工程和向主线内核提交补丁的工作。Horizon 此前的 7.1 进展报告曾讨论安装器如何应对 Apple 固件数据偏移变化的问题；本次 7.4 报告则继续汇报同一项目在新内核周期中的上游化与硬件支持进展。

**「社区讨论」** 有评论者认为 Asahi Linux 的更新报告信息量很大，对 Apple 触控板的拆解比其此前见过的资料更深入。也有用户表示自己更偏好 Asahi Linux 而非其他 Apple Silicon Linux 方案（如在 M1 Pro 上运行 NixOS），但会等到 Touch ID 获得支持后再安装；另有评论者提到，自己首次访问该项目网站时曾遇到内容被禁止查看的情况，这影响了其对项目的印象。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://asahilinux.org/2026/12/progress-report-7-4/">Progress Report: Linux 7.4 - Asahi Linux</a></li>
<li><a href="https://asahilinux.org/2026/06/progress-report-7-1/">Progress Report: Linux 7.1 - Asahi Linux</a></li>

</ul>
</details>

**标签**: `#Asahi Linux`, `#Apple Silicon`, `#Linux kernel`, `#hardware reverse engineering`, `#open source`

---

<a id="item-tech-news-3"></a>
### [特朗普拒签但不否决芯片出口管制法案](https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d) ⭐️ 8.0/10

美国总统特朗普表示不会签署《2026 年出口管制现代化法案》，称其“没有必要”且损害美中关系，但明确表示不会行使否决权，法案将于 2027 年 1 月 1 日自动生效。该法案把此前依赖商务部行政规则的 AI 芯片性能门槛（如总处理性能 TPP、DRAM 带宽）写入联邦法律，禁止英伟达 Blackwell 级别等顶级 AI 芯片对华出口，并新增芯片位置验证、远程算力租赁许可、代工产能与出货比例限制（同型号受控芯片对华及澳门累计出货量不得超过美国境内交付量的 50%）、盟友设备与维护服务管制，以及针对“模型蒸馏”的条款。法案还将单次违规民事罚款上限从 30 万美元提高到 120 万美元或交易金额的 4 倍，并要求商务部在批准出口许可前提前 15 天向国会提交申请与拟核发许可证副本。上述内容来自二手摘要，且标题所称“1 月 1 日”与正文的 2027 年 1 月 1 日生效日期不一致，具体条款应以 AP 原文为准。

telegram · zaihuapd · 12月28日 01:01

**「背景」** 此前美国对华 AI 芯片出口限制主要依据商务部的行政规则，行政部门在调整性能门槛和放行许可上保留较大裁量空间。该法案将 TPP、DRAM 带宽等具体门槛写入联邦法律，并把管制范围从硬件出口扩展到远程算力租赁、芯片位置追踪、代工产能分配及盟友设备维护，因此放松管制需经国会修法。

**「对相关方的影响」** 若按摘要所述生效，英伟达等厂商对华销售顶级 AI 芯片将面临法定禁令，放松管制需经国会修法；通过第三国转运或向受关注国家实体出租境外算力等路径也将纳入许可管理。晶圆代工厂需逐笔申请许可，且不得将对美客户产能挪用于对华出口；ASML、东京威力科创等设备商的已售设备维护与技术服务同样需要许可。摘要提到韩国三星电子和 SK 海力士在华存储芯片工厂获得豁免，但仍需每年申请特定设备许可；欧盟委员会与荷兰政府已对域外管辖条款表示反对。

**标签**: `#export controls`, `#AI chips`, `#semiconductors`, `#Nvidia`, `#US-China tech policy`

---

<a id="item-tech-news-4"></a>
### [M4 Max MacBook 上 Linux 待机功耗低于 macOS](https://axxzywastaken.github.io/aurora-feed/) ⭐️ 7.0/10

一篇博客文章报告，在 M4 Max MacBook 上运行 Linux 时待机功耗为 2.56W，而 macOS 为 4.78W，作者据此声称待机电池续航最高可达 2.8 倍（约 39 小时对 21 小时）。作者同时说明，测试在低亮度下进行，采样窗口仅 12 秒，因此该倍数受测试条件限制，且目前没有独立复现。

hackernews · cwaffles · 12月28日 00:56 · [社区讨论](https://news.ycombinator.com/item?id=51080048)

**「背景」** Apple Silicon Mac 上的 Linux 支持长期由 Asahi Linux 等项目推进，其早期工作已涉及图形驱动和电池续航改进。此次博客比较的是 M4 Max MacBook 在 Linux 与 macOS 下的空闲功耗，并明确说明测试采用低亮度和 12 秒采样，因此“最高 2.8 倍”的结论受限于这些条件。

**「实际影响」** 对考虑在 Apple Silicon MacBook 上使用 Linux 的开发者而言，这一结果提示待机功耗可能显著低于 macOS，但 2.8 倍这一数字依赖低亮度和短采样条件，实际续航收益需在更接近日常使用的亮度与负载下验证。

**「社区讨论」** 有评论者认为若数据成立，Linux 版 MacBook 会成为更强的开发者笔记本，并批评 Apple 的软件优化不足；也有评论者指出 2.8 倍主要来自极暗屏幕，在窗口化视频场景下功耗从 8.83W 降至 3.16W，节省约 5.67W，但亮度提高后比例会缩小。另有评论者分享了早年 Linux 相比 Windows 在无风扇笔记本上发热更低的经历。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.notebookcheck.net/Asahi-Linux-improves-battery-life-and-graphics-features-on-Apple-Silicon-Macs.793258.0.html">Asahi Linux improves battery life and graphics features on ...</a></li>

</ul>
</details>

**标签**: `#Linux`, `#Apple Silicon`, `#power management`, `#laptops`, `#benchmarking`

---

<a id="item-tech-news-5"></a>
### [Anthropic 工程师确认 Claude Desktop 含加密二进制](https://twitter.com/addyosmani/status/2137276318526148657) ⭐️ 7.0/10

据 Hacker News 讨论，Anthropic 工程师确认 Claude Desktop 中随附了一个 255 KB 的加密二进制文件 resources/umber-finch.bin，本地没有解密密钥。评论称，若服务端开启相应开关，会通过 /device\_check\_token 下发解密密钥，随后该组件向 Anthropic 回传加密报告，使网络流量也无法直接查看内容。目前没有公开证据表明回传数据具有恶意，但该做法引发了关于透明度与信任的质疑。

hackernews · stefan\_ · 12月28日 02:32 · [社区讨论](https://news.ycombinator.com/item?id=51080837)

**「背景」** 据 Hacker News 讨论，Claude Desktop 中曾被发现包含一个约 255 KB 的加密二进制文件 resources/umber-finch.bin，本地没有解密密钥；评论称若服务端开启相应开关，会通过 /device\_check\_token 下发密钥，并将加密报告回传 Anthropic。该说法来自社区转述，标题中的“trojan”定性尚未得到独立验证。

**「影响」** 对使用 Claude Desktop 的用户而言，这意味着应用内存在无法在本地审计、且可由服务端远程启用的代码路径；关注隐私或合规的团队在部署前应评估这一风险，并留意 Anthropic 是否公开说明该组件的用途与数据范围。

**「社区讨论」** 有评论认为，无论回传内容是否恶意，以加密二进制形式随应用分发都是一种糟糕的透明度做法；另有观点指出，任何连接第三方推理服务的编码代理都拥有本机 shell 权限，风险并非 Claude 独有。也有评论提到 Claude Desktop 似乎缺少相关隐私设置。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51080837">Anthropic engineer confirms putting a trojan in Claude Desktop</a></li>

</ul>
</details>

**标签**: `#AI security`, `#Claude Desktop`, `#transparency`, `#supply chain`, `#privacy`

---

<a id="item-tech-news-6"></a>
### [SHA-512 缩减轮碰撞攻击推进至 38 步](https://eprint.iacr.org/2026/3595) ⭐️ 7.0/10

一篇新论文报告了对缩减轮 SHA-512 的改进碰撞攻击，将攻击推进到 38 步，并把寻找 38 步碰撞的代价降至约 2^53.58。完整 SHA-512 使用 80 步，因此该结果并未威胁完整算法，属于密码分析层面的进展。

hackernews · quantumauditlab · 12月27日 11:10 · [社区讨论](https://news.ycombinator.com/item?id=51072633)

**「背景」** SHA-512 是 NIST SHA-2 家族的 64 位成员，完整版本为 80 步；密码学界通常通过缩减步数来评估其剩余安全余量。此前，标准初始值下的实用碰撞只达到 36 步，而 37、38、39 步攻击仍停留在理论阶段，估计代价分别约为 2^75.2、2^99.0 和 2^101 次压缩。

**「实际影响」** 对使用完整 80 步 SHA-512 的系统而言，目前没有需要立即采取行动的兼容性或安全变更；该结果主要影响对缩减轮变体的安全评估。

**「社区讨论」** 评论者强调 38 步远低于 SHA-512 的 80 步，不应被标题误导为完整算法已被攻破；也有人指出从 38 步到 39 步的代价从约 2^53.58 跃升至 2^93.01，显示攻击在 38 步后出现明显断崖。另有评论认为，尽管完整 SHA-512 尚未被攻破，攻击效率的持续提升仍支持在可行时选择更大的安全参数。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://eprint.iacr.org/2026/3595">New Collision Attacks on SHA-512 - eprint.iacr.org</a></li>
<li><a href="https://eprint.iacr.org/2026/2991">A Practical Collision for 36-Step SHA-512 - eprint.iacr.org</a></li>
<li><a href="https://iacr.org/news/item/31295">IACR News item: 25 December 2026</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#SHA-512`, `#collision attacks`, `#security research`, `#hash functions`

---

<a id="item-tech-news-7"></a>
### [GPU 上解析 JSON 的并行前缀和算法](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 7.0/10

作者在博客中介绍了一种在 GPU 上解析 JSON 的算法，核心是把 JSON 状态机映射为单子（monad），再用并行前缀和（prefix sum）在 GPU 上并行推进状态。作者表示，写这一系列文章的目的是分享底层算法，并顺带展示自己开发的 \`pleasant\` 库；他称正在本地优化，目标是让该解析器在原始吞吐量和能效上都超过 simdjson，并用 \`graph.profile\(\)\` 分析计算图各阶段的 GPU 耗时。目前文中没有给出与 simdjson 的对比基准数据，因此这些性能目标仍属作者自述的进行中工作。

hackernews · matthewmatthew · 12月27日 16:51 · [社区讨论](https://news.ycombinator.com/item?id=51075712)

**「背景」** JSON 解析通常依赖 CPU 上的 SIMD 或 SWAR 字符串处理技术，例如 StringZilla 就提供 SIMD 与 SWAR 后端，并在其 v6 候选版本的主分支中加入了面向 NVIDIA、AMD 和 Apple GPU 的后端。本文讨论的 GPU 解析思路则把并行前缀和（prefix sum）用于状态机计算，从而在 GPU 上处理 JSON 结构。

**「适用条件与验证缺口」** 对开发者而言，是否值得把 JSON 解析放到 GPU 上，取决于文档规模、批处理方式以及结果是否需要留在显存中：评论者指出小文档的传输开销可能抵消并行收益，而作者也承认目前尚未给出与 simdjson 的基准对比，因此其吞吐与能效优势仍属待验证的优化目标。

**「社区讨论」** 评论者认为，对小文档而言 GPU 的额外开销很可能抵消收益，真正值得关注的是大文件或批量场景下的阈值，尤其是结果能留在 GPU 上时；也有人指出，若不把数据传输成本计入测量，这仍只是并行扫描的演示。另有评论者提到，StringZilla v6 候选版本已在主分支提供 NVIDIA、AMD、Apple 的 GPU 后端，用于其 UStore 数据库引擎中把行式 JSON 文档暂存到 GPU 内存做分析；还有人分享了用 Apple Metal 实现的 \`gpu\_rg\` 在 256 MiB 合成访问日志上搜索 256 个请求 ID 时比 ripgrep 快 3.4–3.8 倍的实验。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51075712">JSON Huang: an algorithm for parsing JSON on GPUs | Hacker News</a></li>
<li><a href="https://github.com/ashvardanian/StringZilla">GitHub - ashvardanian/ StringZilla : SIMD, SWAR &amp; GPU kernels for...</a></li>

</ul>
</details>

**标签**: `#GPU computing`, `#JSON parsing`, `#parallel algorithms`, `#performance engineering`, `#simdjson`

---

<a id="item-tech-news-8"></a>
### [SK 海力士提前量产 HBM4E，八层 32 GB 版本先行](https://www.bloomberg.com/news/articles/2026-12-27/sk-hynix-starts-mass-output-of-hbm4e-early-amid-samsung-rivalry) ⭐️ 7.0/10

SK 海力士 12 月 27 日宣布完成下一代 AI 用 DRAM“HBM4E”开发，并比原计划提前启动量产，先行投产八层 32 GB 版本，由 8 颗 32 Gb DRAM 裸片垂直堆叠。该产品采用第六代 10 纳米级工艺 DRAM、12 纳米基底芯片和 Advanced MR-MUF 封装，每引脚速度超 16 Gbps，能效较上一代 HBM4 提升逾 20%。SK 海力士 6 月已开始 12 层 48 GB 版本送样，彭博称此举正值与三星电子的竞争加剧。

telegram · zaihuapd · 12月27日 06:06

**「背景」** HBM4E 是 SK 海力士在 HBM4 之后的下一代高带宽内存。据 TrendForce 报道，SK 海力士此前已开始 12 层 48 GB 版本的送样，而此次量产的是八层 32 GB 版本；公司称提前量产八层版本是为了主动应对客户需求的变化。

**「对客户的影响」** 先行量产的是八层 32 GB 堆叠，而 12 层 48 GB 版本此前仅处于送样阶段，因此需要更高容量堆叠的客户短期内仍要等待该版本进入量产。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.trendforce.com/news/2026/12/28/news-sk-hynix-hits-hbm4e-mass-production-milestone-betting-on-8-high-over-12-high-as-nvidia-demand-reportedly-shifts/">[News] SK hynix Hits HBM4E Mass Production Milestone, Betting ...</a></li>

</ul>
</details>

**标签**: `#HBM4E`, `#SK Hynix`, `#AI memory`, `#semiconductor packaging`, `#Samsung`

---