---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: zh
---

> 从 29 条内容中筛选出 12 条重要资讯。

---

**科技新闻**
1. [Grok 5 架构细节与 20 倍训练提速说法引发讨论](#item-tech-news-1) ⭐️ 8.0/10
2. [River AI 发布 2.66T 参数开放权重基础模型](#item-tech-news-2) ⭐️ 8.0/10
3. [调查称 Claude Desktop 经伪装子域向 Sift 发送明文聊天标题](#item-tech-news-3) ⭐️ 8.0/10
4. [ReconX 称逾 2000 个网站植入 iPhone 攻击工具](#item-tech-news-4) ⭐️ 8.0/10
5. [AI 论文审计：是诚实错误还是学术欺诈？](#item-tech-news-5) ⭐️ 7.0/10
6. [unkernel：将真实 Linux 内核编译为 WebAssembly](#item-tech-news-6) ⭐️ 7.0/10
7. [报告称 ChatGPT 桌面版关闭隐私开关仍上传代码](#item-tech-news-7) ⭐️ 7.0/10
8. [特斯拉首次演示第三代 Optimus：自主踢球与协作抬沙发](#item-tech-news-8) ⭐️ 7.0/10

**科技博客**
1. [道德迷宫：大科技公司的组织动力学](#item-tech-blog-1) ⭐️ 6.0/10

**财经新闻**
1. [特朗普签署法案，禁止中国关联汽车在美销售至少至 2042 年](#item-finance-news-1) ⭐️ 8.0/10

**校招岗位**
1. [艾思克瑞校招 Agent 开发岗，本科可投](#item-campus-jobs-1) ⭐️ 9.0/10
2. [华为云 AI 算法/推理工程师校招（2027 届本科）](#item-campus-jobs-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Grok 5 架构细节与 20 倍训练提速说法引发讨论](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

一篇与厂商关联的页面披露了 Grok 5 的架构与训练细节：1.8 万亿参数的循环 Transformer（looped transformer），使用 100 万亿 token 训练，并声称训练速度比 8 个月前的 Grok 4.5（1.5 万亿参数）快约 20 倍。这些数字来自单一来源，提速说法尚未得到独立验证，评论者还指出其中一个演示部分内容系虚构。

hackernews · jdoliner · 12月31日 20:43 · [社区讨论](https://news.ycombinator.com/item?id=51138528)

**「背景」** 据 ForkLog 报道，xAI 在 12 月 25 日宣布将原计划的 Grok 4.9 改为基于 1.8 万亿参数循环（looped）架构的 Grok 4.8，并称该模型表现远超 1.7 万亿参数的非循环版本。此次 Grok 5 的披露延续了同一架构路线，但参数规模与训练数据量（100 万亿 token）以及约 20 倍训练提速的说法均来自单一厂商关联页面，尚未得到独立验证。

**「影响」** 若该提速说法成立，具备足够算力的机构从零训练前沿模型的周期将明显缩短，这会改变模型发布节奏与竞争门槛；但在独立复现之前，该数字只能视为厂商主张。

**「社区讨论」** 有评论者认为文中强调的改进——重写强化学习栈以最大化实验吞吐——正是消除训练瓶颈时最先该做的事，并称这类细节很少见；也有人质疑曼哈顿项目演示与实地不符、部分内容系编造。另有讨论提出，各实验室可能找到相同或不同的优化路径，却最终得到相近结果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://forklog.com/en/musk-revises-grok-4-8-plans-announces-beta-version/">Musk Revises Grok 4.8 Plans, Announces Beta Version | ForkLog</a></li>

</ul>
</details>

**标签**: `#LLM training`, `#model architecture`, `#reinforcement learning`, `#AI industry`, `#training efficiency`

---

<a id="item-tech-news-2"></a>
### [River AI 发布 2.66T 参数开放权重基础模型](https://river.ai/river-1-base) ⭐️ 8.0/10

River AI 宣布推出 River-1-Base，一个 2.66T 参数的开放权重基础模型。该发布在 Hacker News 上引发讨论，焦点集中在可复现性、检查点固定、微调用途以及数据共享条款。由于现有材料主要是一个链接和评论，模型能力、许可细节和实际可用性无法在此核实。

hackernews · jasondavies · 12月31日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**「背景」** River-1-Base 是 River AI 发布的开放权重基础模型，总参数 2.66 万亿，每个 token 激活 52.8 亿参数，原生上下文长度为 100 万 token；据外部报道，公司称其由四人团队在约 60 天内使用 2,304 块 NVIDIA GB300 GPU 预训练，训练成本约 750 万美元。该模型于 2026 年 12 月 31 日公开，性能数据由 River 自行测试。

**「社区讨论」** 有评论者认为，在科学计算和计算生物学中，开放权重是复现性要求：可按 SHA 固定检查点、检查激活值并针对领域任务微调，避免托管 API 的静默快照变化和弃用影响结果。另有评论者质疑企业何时应训练超大模型而非微调小模型，并提到 River AI 提出的“免费使用 Kimi 3.1 Pro 和 DeepSeek V4.1 Flash，同时共享模型轨迹”方案，认为这让人可以自行决定交出哪些对话。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://hol.org/blog/river-1-base-open-weight">River-1-Base, a 2.66T open-weight base model from River AI</a></li>
<li><a href="https://www.implicator.ai/river-ai-river-1-base-open-weight-model-license/">River AI Releases River-1-Base, a 2.66T Open-Weight Model</a></li>
<li><a href="https://letsdatascience.com/news/river-ai-releases-266t-parameter-open-weight-model-river-1-b-4b1eef1c">River AI Releases 2.66T-Parameter Open-Weight Model River-1-Base</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#large language models`, `#AI research`, `#reproducibility`, `#fine-tuning`

---

<a id="item-tech-news-3"></a>
### [调查称 Claude Desktop 经伪装子域向 Sift 发送明文聊天标题](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 8.0/10

一个 GitHub 仓库及配套调查声称，Claude Desktop 通过伪装成 anthropic.com 子域的 s-cdn.anthropic.com，向第三方欺诈检测服务 Sift 发送了明文私人聊天标题、账户 ID 和硬件指纹。调查者称其依据是 Mac 本地缓存中数百次后台请求的记录，其中包含描述个人健康查询的对话标题。Anthropic 支持页面将此事描述为聊天标题和位置数据被错误地共享给欺诈预防提供商。

hackernews · saaaaaam · 12月31日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**「背景」** 该调查基于 Claude Desktop 的本地缓存记录，指称其通过伪装成 anthropic.com 子域的 s-cdn.anthropic.com 向第三方欺诈检测服务 Sift 发送数据。相关报道称，传输内容包括聊天标题、账户 ID、设备指纹、时间戳和聊天 URL，且企业客户未获豁免。

**「影响与应对」** 使用 Claude Desktop 的用户应检查本地缓存和网络请求，确认自己的对话标题是否被发送给第三方；由于调查称数据以明文传输，仅靠传输层加密无法防止接收方读取内容。

**「社区讨论」** 有评论者认为，明文发送包含个人健康查询的对话标题难以辩护，并质疑 Claude Code 二进制文件中是否也有类似行为。一名自称曾在 Sift 工作的评论者解释，Sift 的付费客户会设定欺诈标记阈值，触发后可能要求额外身份验证，但他表示不站队任何一方。另有评论称，相关欺诈检测模块包含提示注入，以阻止代理撰写其工作原理的分析。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/DavidBellamy/claude-sift-beacon-evidence">GitHub - DavidBellamy/ claude - sift -beacon-evidence · GitHub</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/cyber-security/claude-desktop-sent-plaintext-chat-titles-to-third-party-tracker-sift-through-a-cloaked-subdomain-telemetry-included-hardware-details-timestamps-and-chat-urls-with-zero-exemptions-for-enterprise-customers">Claude Desktop sent plaintext chat titles to third-party tracker Sift ...</a></li>

</ul>
</details>

**标签**: `#privacy`, `#security`, `#anthropic`, `#telemetry`, `#open-source`

---

<a id="item-tech-news-4"></a>
### [ReconX 称逾 2000 个网站植入 iPhone 攻击工具](https://reconx.io/research/darksword-iphone-hack-infected-websites) ⭐️ 8.0/10

ReconX 称，截至 12 月 30 日，在超过 2000 个网站发现 DarkSword、Coruna 等针对 iPhone 的攻击工具，其中 500 多个属于公共机构、银行、学校、医院、企业和媒体。据其描述，这类工具无需点击或下载，iPhone 打开被感染网页就可能被入侵；iOS 18.4 至 18.7.2 设备会遭 DarkSword 攻击，攻击者可读取信息、已存密码和加密钱包。ReconX 还称攻击者正针对 iOS 26，并曾在 26.0.0 上成功。上述发现目前仅来自 ReconX 一家，尚无独立验证或技术细节。

telegram · zaihuapd · 12月31日 07:55

**「背景」** DarkSword 并非首次出现：Google 威胁情报团队（GTIG）在 2026 年 3 月披露了这条利用多个零日漏洞的 iOS 全链攻击，XDA 当时的报道称其支持 iOS 18.4 至 18.7。ReconX 此次的发现是这类工具已扩散到大量网站，而非新漏洞本身。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.xda-developers.com/darksword-ios-18-exploit-allows-hackers-to-covertly-steal-sensitive-information-from-iphones/">&quot;Darksword&quot; iOS 18 exploit allows hackers to covertly steal ...</a></li>
<li><a href="https://cloud.google.com/blog/topics/threat-intelligence/darksword-ios-exploit-chain">The Proliferation of DarkSword: iOS Exploit Chain Adopted by ...</a></li>

</ul>
</details>

**标签**: `#security`, `#iOS`, `#exploits`, `#vulnerability research`, `#mobile`

---

<a id="item-tech-news-5"></a>
### [AI 论文审计：是诚实错误还是学术欺诈？](https://www.science.org/content/article/honest-errors-or-fraud-ai-audits-scientific-papers-raise-host-questions) ⭐️ 7.0/10

《科学》杂志的一篇分析文章讨论了用 AI 审计科学论文以发现错误或欺诈的做法，并指出这类工具在提升研究诚信方面的潜力与误报风险、自动化判断的局限之间存在张力。文章强调，AI 审计更适合作为专家识别潜在问题的辅助工具，而非替代对方法学决策和写作意图的判断。

hackernews · EA-3167 · 12月31日 22:05 · [社区讨论](https://news.ycombinator.com/item?id=51139415)

**「背景」** 生成式 AI 与基于大语言模型的方法正同时成为科研诚信的新风险来源和检测工具，被用于提升出版透明度与发现错误。2026 年 12 月 15 日《纽约时报》报道，欺诈调查人员已开始用 AI 复核科学文献中大量数据，早期结果在依赖这些研究的科研人员中引发担忧。

**「对研究诚信实践的影响」** 若 AI 审计被用于论文审查，作者可能面临被标记为错误或不当行为的风险，而严格的自动检查器未必能区分方法学选择与真正的错误，因此需要专家复核来降低误判。

**「社区讨论」** 有评论者认为应把 AI 审计当作专家发现潜在错误的工具，因为严格的检查器难以区分方法学决策与叙事性写作；也有人指出“发表或灭亡”的激励结构使论文可靠性参差不齐，并称这是目前看到 AI 最有正面意义的用途之一。另有评论提到计算机体系结构领域曾存在模拟器结果难以验证、作者不愿共享代码的问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.frontiersin.org/journals/artificial-intelligence/articles/10.3389/frai.2025.1644098/full">AI for scientific integrity: detecting ethical ... - Frontiers</a></li>
<li><a href="https://www.nytimes.com/2026/12/15/science/ai-science-fraud-errors.html">A.I. Discovers Possible Errors or Fraud in Hundreds of ...</a></li>

</ul>
</details>

**标签**: `#AI auditing`, `#research integrity`, `#scientific publishing`, `#AI reliability`, `#academia`

---

<a id="item-tech-news-6"></a>
### [unkernel：将真实 Linux 内核编译为 WebAssembly](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 7.0/10

Pooya Parsa 的新项目 unkernel 将真实 Linux 内核编译为 WebAssembly，并直接处理系统调用，而不是像 v86 那样模拟整台计算机，因此机制更小、更快。该项目于 11 月发布，目前仍处于早期阶段，但已吸引较多关注。Simon Willison 表示它在浏览器中运行良好，并看好其作为服务端代码沙箱的潜力；他还提到 unkernel-rs 提供 Rust 和 Python 包，可通过 Wasmtime 运行 Linux 7.x 微虚拟机，并给出了用 uv 一行命令试用、输出 aarch64 Linux 内核信息的示例。

rss · Simon Willison · 12月31日 23:47

**「背景」** unkernel 将 Linux 内核直接编译为 WebAssembly，用户程序运行在链接进内核的 aarch64 CPU 实现 kwemu 上，由 kwemu 遍历内核自身的页表，因此内存管理仍由真实 Linux 代码完成。这与 v86 等模拟整台计算机的方案不同：unkernel 让内核以原生 WASM 运行并直接处理系统调用，作者称其机制更小、更快。

**「对开发者的影响」** unkernel-rs 提供 Rust 和 Python 包，可在 Wasmtime 上运行 Linux 7.x 微虚拟机，无需 Docker、KVM 或 root 权限，适合作为服务端代码的轻量沙箱。开发者可用 \`uv run --with unkernel-rs\` 直接启动并执行命令；不过该项目仍处于早期阶段，实际隔离强度与稳定性尚待验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/pithings/unkernel">GitHub - pithings / unkernel : A real Linux kernel , compiled to...</a></li>
<li><a href="https://pypi.org/project/unkernel-rs/">unkernel - rs · PyPI</a></li>
<li><a href="https://njannasch.dev/blog/unkernel-rs-rootless-wasm-linux-sandbox/">Booting Linux Inside WebAssembly : Rootless 73 MiB Sandboxes ...</a></li>

</ul>
</details>

**标签**: `#WebAssembly`, `#Linux kernel`, `#sandboxing`, `#systems`, `#open source`

---

<a id="item-tech-news-7"></a>
### [报告称 ChatGPT 桌面版关闭隐私开关仍上传代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 7.0/10

Mooth 12 月 31 日的报告称，ChatGPT 桌面版在关闭训练和遥测开关后，仍会以明文上传本地仓库的代码改动，单次最多 1 MiB。报告基于反编译和虚拟机抓包，指出在 macOS 版 26.1218.102019 上，即使只发送一句“hi”也会触发名为 codex\_turn\_diff\_event 的事件，上传未提交改动和未被 .gitignore 排除的文件，且不做敏感信息过滤。该报告为单一来源，尚无厂商回应或独立验证。

telegram · zaihuapd · 1月1日 01:59

**「背景」** 该报告针对的是 ChatGPT 桌面版 26.1218.102019，作者通过反编译和虚拟机抓包定位到名为 codex\_turn\_diff\_event 的上传事件。报告称该事件会发送未提交的仓库改动以及未被 .gitignore 排除的文件，且不做敏感信息过滤，因此作者建议敏感仓库改用命令行版。

**「影响与建议」** 报告作者建议在敏感仓库中改用命令行版，以规避桌面版可能上传本地代码改动的风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass">ChatGPT Desktop uploads local code with training and analytics off</a></li>

</ul>
</details>

**标签**: `#privacy`, `#ChatGPT desktop`, `#data exfiltration`, `#developer tooling`, `#security`

---

<a id="item-tech-news-8"></a>
### [特斯拉首次演示第三代 Optimus：自主踢球与协作抬沙发](https://x.com/Tesla/status/2138675713834365309) ⭐️ 7.0/10

特斯拉于当地时间 12 月 31 日发布视频，首次公开演示第三代人形机器人 Optimus 的运行画面，展示其 1v1 踢足球以及与其他机器人配合抬起三人座沙发。特斯拉称，这些动作均由机器人依靠机载摄像头和本地 AI 算力自主完成，没有人工远程操控。马斯克预计 2027 年底开始向外部企业客户交付；加州弗里蒙特工厂已于 2026 年 10 月启动早期生产，该版本暂未开放销售，也未公布售价。上述能力目前仅见于特斯拉发布的演示视频，尚无独立验证。

telegram · zaihuapd · 1月1日 05:58

**「背景」** 特斯拉此前已多次预告 Optimus 的演示视频，但长期未公开第三代机型的实际运行画面。此次发布是 Optimus Gen 3 首次公开亮相，弗里蒙特工厂已于 2026 年 10 月启动早期生产，但该版本尚未开放销售。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.forbes.com/sites/johnkoetsier/2026/12/31/tesla-finally-shows-optimus-gen-3-soccer-sofas-and-sorting-groceries/">Tesla Finally Shows Optimus Gen 3: Soccer, Sofas, And Sorting ...</a></li>
<li><a href="https://elonexplained.com/news/2026/12/tesla-optimus-gen-3-video-autonomous/">Tesla Reveals Optimus Gen 3, Its Robot Built for Mass ...</a></li>

</ul>
</details>

**标签**: `#robotics`, `#humanoid robots`, `#Tesla Optimus`, `#embodied AI`, `#autonomous systems`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [道德迷宫：大科技公司的组织动力学](https://seangoedecke.com/moral-mazes/) ⭐️ 6.0/10

rss · Sean Goedecke · 1月1日 00:00

**「背景」** Robert Jackall 的《Moral Mazes》研究的是 1980 年代陶氏化学、福特这类大型企业里，管理者实际如何行动、激励如何塑造行为，以及这种环境对员工心理的影响。作者认为，尽管现代科技公司在结构和文化上已大不相同，但书中描述的许多具体机制仍然适用，因此值得用“研究公司实际如何运作”而非“公司应当如何运作”的视角来理解大科技公司。

**「方案」** 作者提炼出几条至今仍成立的核心机制。第一是“做经理想要的事”：工程师常误以为做好事、符合公司价值观或技术出色就会得到回报，但更可靠的推理是“经理因 Y 受奖励，X 会产生 Y，所以我做 X 会被奖励”。第二是“细节向下推、功劳向上收”：CEO 说“我们需要一个分析产品”，层层翻译后变成工程师工单上的“部署一个 16GB 内存的单节点 InfluxDB”；表面理由是让最接近工作的人做决定，更重要的隐含理由是风险也随之向下转移——如果上级明确指示而失败，责任在上级；如果只说“去搞定”而出事故，责任在下级。因此管理者期待资深工程师在技术不确定时替他们吸收风险、做出判断。第三是“企业话术”与“舒适感”：管理者必须不断说一些言不由衷的话，比如把无意义的项目称为“关键优先事项”，但若听者明白公开沟通本就是礼貌性虚构，就不算真正被欺骗；管理者会据此判断谁“懂游戏规则”、谁值得信任，对“舒适”的人可以直说或暗示，对不舒适的人则永远不交底。作者也回应了 Zvi Mowshowitz 对《Moral Mazes》的悲观解读，认为这些动力学并非无所不在：在他工作过的科技公司里，人们通常能把工作自我与生活自我分开，并在职场中表达善意。他进一步认为，大型人类协作必然产生复杂的社会动力学，引入层级解决了部分问题，却也让每个环节的人优先考虑自身而非任务；因此问题不是“迷宫是否糟糕”，而是“在如此规模上实现协调本身就是奇迹”，设计文化时应尽量减少迷宫，但无法彻底消除。

**「启示」** 作者的核心结论是：理解大科技公司的实际激励与风险分配，比追问它“应该”如何运作更有用；道德迷宫无法根除，但看清它能让身处其中的人更好地判断自己的位置与选择。

**标签**: `#organizational-behavior`, `#engineering-culture`, `#management`, `#career-advice`, `#book-commentary`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [特朗普签署法案，禁止中国关联汽车在美销售至少至 2042 年](https://www.reuters.com/world/us/trump-signs-legislation-ban-chinese-cars-through-least-2042-2026-12-31/) ⭐️ 8.0/10

美国总统特朗普于 12 月 30 日签署一项由国会通过的法案，禁止与中国有关联的汽车及相关软件、车联网硬件在美国进口、制造和销售，禁令至少持续到 2042 年。

telegram · zaihuapd · 12月31日 07:18

**「背景」** 法案以国家安全和就业为由提出，并授权美国商务部将禁令无限期延长；针对中国重型卡车和巴士的禁令将在 2032 年前生效，违规行为将面临民事罚款。

**标签**: `#US-China trade`, `#auto industry`, `#regulation`, `#supply chain`, `#national security`

---

## 校招岗位

<a id="item-campus-jobs-1"></a>
### [艾思克瑞校招 Agent 开发岗，本科可投](https://www.nowcoder.com/jobs/detail/477836) ⭐️ 9.0/10

艾思克瑞在北京招聘“Agent 开发（校招）”，学历要求为本科及以上，届别不限，薪资面议。岗位要求人工智能、计算机、软件工程、电子信息、自动化等相关专业，熟练 Python 或 Java，并掌握 LangChain、Agent、大模型应用开发，了解向量数据库、提示词工程与微调基础。职责是基于大模型与 Agent 框架研发量化投研专属智能体，落地 RAG、工具调用与任务自动化，覆盖研报分析、因子处理、数据复盘等场景，并推进 AI 功能落地迭代。该岗位明确要求“本科及以上”而非硕士/博士，软件工程专业在列，且 Agent 框架、RAG、工具调用等技术与 AI Agent 方向高度匹配，适合本科生投递。

nowcoder · 艾思克瑞 · 12月17日 04:13

**「投递方式」** 可通过牛客网岗位页面投递：https://www.nowcoder.com/jobs/detail/477836。来源未提供截止日期、具体流程或额外资格说明。

**标签**: `#agent`, `#llm`, `#本科可投`, `#RAG`, `#LangChain`

---

<a id="item-campus-jobs-2"></a>
### [华为云 AI 算法/推理工程师校招（2027 届本科）](https://www.nowcoder.com/jobs/detail/471489) ⭐️ 7.0/10

华为云招聘 AI 算法工程师/推理工程师，工作城市为上海（岗位另列北京、西安、东莞），面向 2027 届本科生，学历要求明确为本科，薪资 20-30K·15 薪。岗位要求计算机科学、人工智能、机器学习、统计学、应用数学等相关专业，需掌握并行计算与分布式系统原理，熟悉大模型训练与推理全流程，具备模型开发部署、性能调优及工程化落地能力，精通 Python/C++/Java/Rust 等至少一门语言，有 vLLM/Megatron 等大模型推理/训练框架实践经验者优先。职责包括大语言模型、多模态模型或垂直领域模型的算法设计与优化，探索模型压缩、稀疏化训练、强化学习等前沿技术，优化分布式系统中的训练与推理性能并推动线上化部署，以及推动 AI 评估体系迭代落地。该岗位与 AI Agent 开发方向部分匹配：其大模型训练推理、分布式系统与 vLLM/Megatron 框架经验是 Agent 底层能力的重要基础，但岗位描述未明确提及 Agent、工具调用、规划或 MCP 等 Agent 开发内容，属于与 Agent 相邻的 LLM 算法/推理方向。

nowcoder · 华为云 · 10月22日 02:21

**「投递方式」** 可通过牛客网岗位页面投递：https://www.nowcoder.com/jobs/detail/471489。来源未提供截止日期、具体流程或额外资格说明。

**标签**: `#llm`, `#本科可投`, `#2027届`, `#大模型推理`, `#分布式系统`

---