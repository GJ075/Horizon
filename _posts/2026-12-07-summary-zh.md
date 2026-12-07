---
layout: default
title: "Horizon Summary: 2026-12-07 (ZH)"
date: 2026-12-07
lang: zh
---

> 从 40 条内容中筛选出 15 条重要资讯。

---

**科技新闻**
1. [匿名 Lean 证明声称解决奇点消解问题](#item-tech-news-1) ⭐️ 9.0/10
2. [腾讯开源模型 Hy4 解出 140 道公开数学题中的 65 道](#item-tech-news-2) ⭐️ 8.0/10
3. [DeepMind 开源 Formal Papers：约 2.8 万篇论文的 Lean 4 形式化语料](#item-tech-news-3) ⭐️ 8.0/10
4. [NSA 拟限制 AI 密码学研究，三家 AI 公司暂停相关工作](#item-tech-news-4) ⭐️ 8.0/10
5. [pnpm 12.10.0 之前版本存在满分路径遍历漏洞](#item-tech-news-5) ⭐️ 8.0/10
6. [椭圆曲线离散对数挑战站引发破解成本讨论](#item-tech-news-6) ⭐️ 7.0/10
7. [LLM 生成界面的常见“UI 异味”与规避方法](#item-tech-news-7) ⭐️ 7.0/10
8. [开发者发布 MT7601U USB WiFi 网卡开源固件](#item-tech-news-8) ⭐️ 7.0/10
9. [NSA 考虑限制 AI 辅助密码学研究](#item-tech-news-9) ⭐️ 7.0/10

**财经新闻**
1. [奔驰与劳方初步协议：保留德国全部工厂，员工每周无偿多干 2.5 小时](#item-finance-news-1) ⭐️ 8.0/10
2. [纳斯达克启动每周五天、每天 23 小时交易模式](#item-finance-news-2) ⭐️ 7.0/10

**校招岗位**
1. [华为深圳 AI 模型工程师-Agent 技术岗（2027 届本科）](#item-campus-jobs-1) ⭐️ 10.0/10
2. [华为 27 届校招 AI 应用工程师（上海，本科可投）](#item-campus-jobs-2) ⭐️ 7.0/10
3. [华为 27 届 AI 应用工程师校招：本科可投](#item-campus-jobs-3) ⭐️ 7.0/10
4. [华为 2027 届算法工程师校招：大模型与空间智能方向](#item-campus-jobs-4) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [匿名 Lean 证明声称解决奇点消解问题](https://www.math.ias.edu/~bhatt/resolutions/index.html) ⭐️ 9.0/10

一份匿名发布的 Lean 形式化证明声称解决了代数几何中长期悬而未决的奇点消解问题，相关页面托管在数学家 Bhargav Bhatt 的 IAS 个人站点目录下。该问题已开放约 60 年，Hironaka 曾因证明其受限情形获得菲尔兹奖，因此这一声明若被验证将意义重大。目前该证明尚未经过独立验证，其作者身份、正确性以及定理陈述是否准确对应原问题均不明确。

hackernews · fireflysentinel · 12月7日 01:58 · [社区讨论](https://news.ycombinator.com/item?id=50790089)

**「背景」** 奇点消解问题要求证明任意代数簇都能通过双有理变换化为无奇点的形式。据维基百科资料，Heisuke Hironaka 于 1964 年证明了特征零域上代数簇的奇点可消解，并因此获得 1970 年菲尔兹奖；但正特征情形及一般情形长期未获完整解决。此次匿名 Lean 证明声称解决这一悬置约 60 年的问题，其可信度取决于定理陈述是否准确对应原问题，以及 Lean 内核能否通过验证。

**「对验证者的影响」** 对关注此事的数学家和形式化验证者而言，当前最实际的后果是验证负担落在定理陈述而非代码规模上：评论者 normcu 指出，关键在于 Lean 中的定理陈述是否准确刻画了待证问题，若陈述无误且无漏洞，Lean 内核的检查本身即可确认证明。在匿名来源、尚未经独立验证的情况下，任何据此宣称该问题已被解决的说法都应视为待核实。

**「社区讨论」** 有评论者指出，Hironaka 因证明该问题的受限版本获得菲尔兹奖，而完整问题已悬置约 60 年，因此这可能是代数几何领域的重大结果。另有评论者认为，验证重点不在代码规模，而在于定理陈述是否准确刻画了待证问题、是否存在漏洞；若陈述无误，Lean 内核的检查本身是可靠的。还有人注意到发布者似乎并非知名实验室，并好奇这样一份可能耗费大量推理算力的成果由谁匿名完成。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Heisuke_Hironaka">Heisuke Hironaka - Wikipedia</a></li>
<li><a href="https://archania.org/p/individuals/mathematicians/heisuke-hironaka">Heisuke Hironaka</a></li>

</ul>
</details>

**标签**: `#formal-verification`, `#Lean`, `#mathematics`, `#algebraic-geometry`, `#AI-for-math`

---

<a id="item-tech-news-2"></a>
### [腾讯开源模型 Hy4 解出 140 道公开数学题中的 65 道](https://hy.tencent.ai/research/hymath?langVersion=en) ⭐️ 8.0/10

腾讯研究团队报告称，其开源 Hy4 模型（总参数 800B、激活参数 50B）在 140 道公开数学基准题中直接解出 52 道；与多智能体定理证明系统 HyProver 配合后，又额外解出 13 道，合计 65 道。该结果来自厂商自述的基准测试，并非独立复现，且目前没有提供可核验的第三方评测数据。

hackernews · iamjs · 12月6日 16:04 · [社区讨论](https://news.ycombinator.com/item?id=50784883)

**「背景」** 腾讯的 Hy4 是一个总参数 800B、激活参数 50B 的开源模型，其数学能力通过直接作答与多智能体定理证明系统 HyProver 两种方式评估。Lean 是一种交互式定理证明器，可作为形式化验证与试错反馈的环节，社区评论中提到的 AutoFormBench 正是基于 Lean 的形式化基准。

**「对使用者的影响」** 对希望复现或采用该方案的研究者而言，关键限制在于这些结果来自腾讯自报的基准测试，且完整能力依赖 HyProver 多智能体系统与 Lean 反馈循环，而非单次模型推理。社区评论指出，Hy4-Flash 在第三方 Lean 形式化基准 AutoFormBench 的 74 题子集上得分约 32%，明显低于 Astra 6.2 的 74%，说明其在形式化任务上的表现与数学解题成绩并不一致，选型时需按具体任务分别验证。

**「社区讨论」** 有评论者指出，Hy4 在 Artificial Analysis 智能指数上仅得 35 分，而对比对象中不乏参数量约为其三倍的模型，因此认为这一成绩值得关注，并推测配合合适工具链的本地 Qwen 模型也可能取得类似结果。另一位评论者则强调，这类系统依赖 Lean 作为试错反馈回路反复迭代，真正关键的是 Lean 与可投入的 token 预算，而非模型本身的“智能”。还有用户报告在 AutoFormBench 的 74 题子集上，Hy4-Flash 的 Lean 形式化得分为 32%，低于 Astra 6.2 的 74% 和 6.0 的 63%，但高于 GPT-5.6 Sol 与 Inkling 2 Mini 的 15%。

**标签**: `#open-source-models`, `#theorem-proving`, `#Lean`, `#benchmarks`, `#AI-research`

---

<a id="item-tech-news-3"></a>
### [DeepMind 开源 Formal Papers：约 2.8 万篇论文的 Lean 4 形式化语料](https://github.com/google-deepmind/formal-papers) ⭐️ 8.0/10

谷歌 DeepMind 在 GitHub 开源了 Formal Papers，收录由 AI 自主生成、并经 Lean 4 内核检查的数学与计算机科学论文形式化版本，分布在 43 个仓库中。初始版本覆盖近 2.8 万篇论文，其中 1,109 篇被标注为“关键结论被证伪”。DeepMind 表示这些标注预计存在错误，定理表述可能偏离原论文，因此该标记并非对原论文结论的最终判定。

telegram · zaihuapd · 12月7日 00:19

**「背景」** Formal Papers 建立在 PaperLib 之上，后者是 DeepMind 提供的共享 Lean 4 库，用于存放可复用的定义、结构和定理，使各篇论文的形式化代码能够相互引用而非各自独立。此前 DeepMind 已在 GitHub 发布过 formal-conjectures 等 Lean 项目，但 Formal Papers 的规模与“AI 自主生成、内核检查”的定位是新的。

**「使用注意」** 对形式化方法与 AI 数学研究者而言，这批语料可直接用于检索和复用 Lean 4 形式化代码，但“关键结论被证伪”的标签需要人工复核，不能直接当作原论文有误的证据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/google-deepmind/formal-papers">GitHub - google- deepmind / formal - papers : Open collection of...</a></li>
<li><a href="https://repos.ecosyste.ms/hosts/GitHub/repositories/google-deepmind/formal-conjectures">google- deepmind / formal -conjectures | GitHub | Ecosyste.ms: Repos</a></li>

</ul>
</details>

**标签**: `#formal-verification`, `#Lean 4`, `#DeepMind`, `#open-source`, `#AI-for-math`

---

<a id="item-tech-news-4"></a>
### [NSA 拟限制 AI 密码学研究，三家 AI 公司暂停相关工作](https://www.reuters.com/world/us-nsa-weighing-restrictions-ai-powered-cryptography-work-2026-12-06/) ⭐️ 8.0/10

路透社援引两名知情人士称，美国国家安全局（NSA）正考虑限制 AI 公司的密码学研究，措施可能包括要求研究人员持有安全许可，并让 NSA 优先查看 AI 破解密码方面的重大发现。谷歌、OpenAI 和 Anthropic 已应 NSA 要求暂停此类研究。若安全许可要求落地，这将是 1990 年代以来美国最严格的密码技术限制。OpenAI 和 Anthropic 周六表示，放缓正当研究无法阻止对手取得类似发现。上述内容基于匿名消息源，尚属考虑中的方案，并非已生效政策。

telegram · zaihuapd · 12月7日 01:24

**「背景」** 美国国家安全局（NSA）是隶属美国国防部、负责信号情报与信息安全的情报机构。路透社报道称，若 NSA 要求 AI 密码学研究人员持有安全许可，将是自 1990 年代以来美国最严格的密码技术限制。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.m.wikipedia.org/wiki/National_Security_Agency">National Security Agency - Wikipedia</a></li>

</ul>
</details>

**标签**: `#AI policy`, `#cryptography`, `#security`, `#AI research regulation`, `#industry news`

---

<a id="item-tech-news-5"></a>
### [pnpm 12.10.0 之前版本存在满分路径遍历漏洞](https://www.rapid7.com/db/vulnerabilities/cve-2026-145650/) ⭐️ 8.0/10

Rapid7 漏洞库于 12 月 6 日收录 CVE-2026-145650，称 pnpm 12.0.0 至 12.10.0 之前的版本存在路径遍历漏洞，CVSS 评分为满分 10 分。漏洞在启用 enable-global-virtual-store 时触发：恶意依赖可通过构造的版本字符串将文件写到存储目录之外，并覆盖 git hooks 以执行代码。上述信息来自一条简短的二手摘要，CVE 编号与日期未能独立核实。

telegram · zaihuapd · 12月7日 06:48

**「背景」** CVE 是由 MITRE 维护的公共漏洞编号体系，为已公开的网络安全漏洞和暴露提供统一的引用标识。pnpm 的全局虚拟存储（global virtual store）是其依赖管理机制的一部分，本次漏洞仅在启用 enable-global-virtual-store 时触发。

**「影响与应对」** 使用受影响版本并启用全局虚拟存储的用户和 CI 环境，在安装含恶意版本字符串的依赖时可能被写入存储目录之外的文件，进而通过被覆盖的 git hooks 执行代码。在官方修复说明发布前，可考虑升级到 12.10.0 或更高版本，或暂时关闭 enable-global-virtual-store。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.m.wikipedia.org/wiki/Common_Vulnerabilities_and_Exposures">Common Vulnerabilities and Exposures - Wikipedia</a></li>
<li><a href="https://www.cve.org/">CVE : Common Vulnerabilities and Exposures</a></li>

</ul>
</details>

**标签**: `#security`, `#pnpm`, `#supply-chain`, `#vulnerability`, `#javascript`

---

<a id="item-tech-news-6"></a>
### [椭圆曲线离散对数挑战站引发破解成本讨论](https://ecdlp.live/) ⭐️ 7.0/10

Hacker News 上出现了一个名为 ecdlp.live 的交互式椭圆曲线离散对数挑战网站，但所给材料未包含站点本身的内容。评论者 tptacek 推测，该站由 Nick Sullivan 推出，意在用 Python 代码在模型曲线上演示一种新攻击，并展示不同曲线安全等级的破解成本梯度；他估计对约 80 位安全强度的 P-256 进行实际破解仍需八位数成本，借助 AI 或可降至七位数。这些均为评论者的推测与估算，并非已证实的攻击结果。

hackernews · grittygrease · 12月6日 17:44 · [社区讨论](https://news.ycombinator.com/item?id=50785772)

**「背景」** 椭圆曲线离散对数问题（ECDLP）是椭圆曲线 Diffie–Hellman 密钥交换和椭圆曲线签名等密码系统安全性的基础。该站点自称是一个每日“速通”排行榜与实时金丝雀，追踪从 36 位浏览器求解器到 TLS、比特币、以太坊和 BLS12-381 等曲线被实际攻破的速度。讨论中提到的 BN254 是 Tornado Cash 等 SNARK 系统所依赖的曲线；据 Ethereum Foundation 于 2026 年 12 月 6 日发布的警告，该曲线应被视为不安全，包括面对经典（非量子）攻击者。

**「对依赖 BN254 的系统的影响」** 若以太坊基金会关于 BN254 的警告属实，依赖该曲线的 SNARK 系统（如 Tornado Cash）应被视为不再安全，相关用户被建议提取资金；而以太坊主网和普通钱包不受影响。开发者需要评估现有零知识证明电路和聚合签名实现是否仍以 BN254 为安全基础，并考虑迁移或加强防护。

**「社区讨论」** NelsonMinar 指出 BN254 已在生产中使用、工作因子约为 2^100，并援引一条据称来自以太坊基金会的安全警告链接，但该链接在本次材料中未经验证。int32\_64 则提出，拥有 80 位安全强度的旧 DSA-1024 PGP 密钥至今未被破解，并设想资金充足的机构或 AI 实验室可能出于经济动机去破解它；这属于假设性讨论，而非已发生的事件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ecdlp.live/">ecdlp . live — Daily Elliptic Curve Speedrun Leaderboard &amp; Canary</a></li>
<li><a href="https://www.emergentmind.com/topics/elliptic-curve-discrete-logarithm-problem-ecdlp">Elliptic Curve Discrete Logarithm Problem ( ECDLP ) [wiki edition]</a></li>
<li><a href="https://blog.ethereum.org/2026/12/06/bn254-security-warning">A security warning about the BN 254 curve | Ethereum Foundation ...</a></li>
<li><a href="https://blog.ethereum.org/2026/12/06/bn254-security-warning">A security warning about the BN254 curve | Ethereum Foundation...</a></li>
<li><a href="https://www.cryptotimes.io/2026/12/06/tornado-cash-at-risk-ethereum-foundation-calls-bn254-insecure-urges-user-withdrawals/">Tornado Cash at Risk: Ethereum Foundation Calls BN254 Insecure,...</a></li>
<li><a href="https://github.com/sedaprotocol/bn254/">GitHub - sedaprotocol/ bn254</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#elliptic-curves`, `#security`, `#discrete-log`, `#hacker-news`

---

<a id="item-tech-news-7"></a>
### [LLM 生成界面的常见“UI 异味”与规避方法](https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb) ⭐️ 7.0/10

一份发布在 GitHub Gist 上的短文列举了 AI 生成界面中反复出现的“UI 异味”，并给出规避建议，主要面向需要把这类清单直接丢给编码代理的开发者。作者在 Hacker News 评论中说明，这份 Gist 并非为公开发布而写，也从未投稿到 HN，其用途只是当代理产出“slop UI”时拿来指正。文中关于电影摄影的比喻源自作者在电影学院时对教授说法的回忆，作者强调不应把它当作正式文章来解读。

hackernews · supermatt · 12月6日 13:36 · [社区讨论](https://news.ycombinator.com/item?id=50783703)

**「背景」** 随着编码代理被用于生成前端界面，输出往往趋于“平均化”的通用设计，这一现象在开发者社区中引发讨论。该 Gist 正是针对这种场景整理的检查清单，而非系统性研究或正式规范。

**「实际影响」** 对使用代理生成前端的开发者而言，这份清单可直接作为提示词附件，在代理产出通用化界面后指出具体问题并要求修改；但作者明确表示它只是随手写的 Gist，读者不应将其视为权威设计指南。

**「社区讨论」** 有评论者（sunrunner）认为 AI 并非这类设计问题的唯一成因，苹果等公司在人类主导下也长期如此，并质疑现代 UX 对“给用户一切”的理解。bonplan23 则用嵌入向量的比喻说明，提示代理“做得专业好看”只会得到聚类中心的最平均结果，需要创作者通过迭代把方向推向边缘才能既好看又独特。flufluflufluffy 指出文中电影运镜的类比并不严谨，摇镜不跟随运动物体也有合理的叙事与戏剧用途。

**标签**: `#LLM-generated UI`, `#UX design`, `#AI coding agents`, `#prompting`, `#software engineering`

---

<a id="item-tech-news-8"></a>
### [开发者发布 MT7601U USB WiFi 网卡开源固件](https://github.com/matu6968/open-mt7601u-fw) ⭐️ 7.0/10

开发者 matu6968 在 GitHub 上发布了针对 MediaTek MT7601U USB WiFi 网卡的开源固件项目 open-mt7601u-fw。该芯片常见于廉价 USB 无线网卡，此前依赖厂商提供的闭源固件。目前公开信息仅有仓库链接和社区讨论，尚无独立验证的功能范围、性能数据或兼容性说明。

hackernews · mateusz6768 · 12月6日 21:33 · [社区讨论](https://news.ycombinator.com/item?id=50788025)

**「背景」** MT7601U 是联发科的一款 USB Wi-Fi 芯片，在 Linux 上通常依赖内核驱动加载厂商提供的闭源固件才能工作。此次项目提供的是该芯片的开放源代码固件替代品，而非驱动本身；评论中提到的“替换安装 Linux 时所需专有固件”正是指这一环节。

**「实际影响」** 对 Linux 用户和嵌入式开发者而言，开源固件意味着可以在驱动与固件交界处直接调试，而不必面对黑盒二进制。有评论者指出，这还可能支持在主机休眠时由网卡独立处理唤醒逻辑，例如只对经过 HMAC 认证的唤醒请求作出响应。不过，新硬件若采用熔丝烧录的签名校验，同类替换可能无法进行。

**「社区讨论」** 讨论集中在两点：一是认为 AI 辅助逆向工程会加速固件开源化，未来闭源固件可能只保留在需要签名保护的硬件上；二是更看重调试便利性而非硬件解锁本身。也有读者询问该方法能否用于更新芯片，以及能否替换部分笔记本安装 Linux 时所需的专有固件，目前尚无明确答复。

**标签**: `#open-source-firmware`, `#reverse-engineering`, `#wifi-hardware`, `#embedded-systems`, `#linux-drivers`

---

<a id="item-tech-news-9"></a>
### [NSA 考虑限制 AI 辅助密码学研究](https://www.reuters.com/world/us-nsa-weighing-restrictions-ai-powered-cryptography-work-2026-12-06/) ⭐️ 7.0/10

路透社报道称，美国国家安全局（NSA）正在考虑对 AI 辅助的密码学工作施加限制。报道未披露拟议限制的具体范围、适用对象、生效时间或法律依据，因此目前只能视为一项正在权衡中的政策动向，而非已落地的规则。

hackernews · m-hodges · 12月6日 20:29 · [社区讨论](https://news.ycombinator.com/item?id=50787397)

**「背景」** 美国国家安全局（NSA）是美国国防部下属的情报机构，负责全球信号情报的监控、收集与处理，并保护国家安全系统与信息。据路透社报道，该机构正在权衡对 AI 辅助的密码学研究施加限制，但报道未提供具体限制范围或法律依据的细节。

**「社区讨论」** 有评论者推测，NSA 此举可能意味着其认为主流密码方案存在尚未公开的经典密码分析弱点，或是对近期 AI 实验室研究进展感到担忧；也有人将其类比为 1990 年代的加密出口管制。另有评论者质疑 NSA 依据何种权限限制此类研究，并担心这会演变为由政府挑选技术赢家的局面。这些均为社区推测和观点，未获报道证实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.m.wikipedia.org/wiki/National_Security_Agency">National Security Agency - Wikipedia</a></li>
<li><a href="https://www.usa.gov/agencies/national-security-agency">National Security Agency ( NSA ) | USAGov</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#AI policy`, `#national security`, `#research regulation`, `#encryption`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [奔驰与劳方初步协议：保留德国全部工厂，员工每周无偿多干 2.5 小时](https://media.mercedes-benz.com/en/article/60bb540f-35c5-4ce1-9e84-b194aa1b812f) ⭐️ 8.0/10

梅赛德斯-奔驰与劳方代表达成初步协议，将保留德国全部工厂，员工放弃每周 35 小时工作制，每周多工作 2.5 小时且不加薪；双方联合声明称，奔驰将向德国整车组装和零部件工厂投资超过 70 亿欧元（约 76 亿美元）。

telegram · zaihuapd · 12月6日 13:46

**「背景」** 此前，奔驰管理层曾提出关闭两家德国本土工厂，并在 2026 年 11 月冻结德国新增投资，劳资双方围绕本土生产前景陷入僵局。德国车企长期依赖本土高成本制造、全球溢价销售的模式，但面临中国销量利润下滑与本土高人力成本的双重压力。

**「影响」** 若协议最终落实，奔驰德国工厂员工将以更长工时换取岗位和工厂留存，而此前管理层曾把关闭两家德国工厂摆上桌面。

**标签**: `#Mercedes-Benz`, `#labor agreement`, `#German auto industry`, `#manufacturing investment`, `#restructuring`

---

<a id="item-finance-news-2"></a>
### [纳斯达克启动每周五天、每天 23 小时交易模式](https://www.nasdaq.com/newsroom/nasdaq-explains-what-is-23-5-trading?hl=zh-CN) ⭐️ 7.0/10

纳斯达克于当地时间 2026 年 12 月 6 日（北京时间 12 月 7 日 10:00）正式启动每周 5 天、每天 23 小时的交易模式，每日 09:00 至 10:00（北京时间）暂停维护。

telegram · zaihuapd · 12月7日 02:41

**「背景」** 纳斯达克是全球市值最大的证券交易所，也是首个完全电子化的股票市场。此前美股交易集中在常规时段，此次延长至每周 5 天、每天 23 小时，意味着交易窗口大幅扩展。

**「影响」** 交易时段延长后，A 股与纳斯达克出现数小时重叠交易时间，两地投资者可在同一时段对彼此市场的消息作出反应，跨市场联动更直接。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.m.wikipedia.org/wiki/NASDAQ">Nasdaq - Wikipedia</a></li>

</ul>
</details>

**标签**: `#Nasdaq`, `#market structure`, `#trading hours`, `#US equities`, `#A-shares`

---

## 校招岗位

<a id="item-campus-jobs-1"></a>
### [华为深圳 AI 模型工程师-Agent 技术岗（2027 届本科）](https://www.nowcoder.com/jobs/detail/464143) ⭐️ 10.0/10

华为 HUAWEI 在深圳招聘 AI 模型工程师-Agent 技术，面向 2027 届，学历要求为本科，薪资 20-25K·14 薪。岗位职责聚焦记忆管理、自主决策、代码生成，提升 Agent 上下文管理、规划推理和工具调用能力，并支撑信息获取、应用生成、代码生成、办公文档、GUI 操控智能体的构建；同时涉及预训练/后训练阶段的复杂任务规划、Repo 级长程轨迹交互、多步工具编排数据管线，以及强化学习与 Agent 深度融合。岗位要求深入理解大语言模型原理、Agent 架构设计、强化学习、认知推理与决策规划，熟悉主流 AI 框架与分布式训练系统；有 Agent 系统研发经验（自主规划、工具学习、多智能体协作、环境交互、长程任务执行）者优先。该岗位明确“本科”可投，未要求硕士或博士，与本科软件工程学生从事 AI Agent 开发的方向高度契合。

nowcoder · 华为HUAWEI · 8月29日 01:03

**「投递方式」** 可通过牛客网岗位详情页投递：https://www.nowcoder.com/jobs/detail/464143。来源未提供截止日期或具体流程说明。

**标签**: `#agent`, `#llm`, `#本科可投`, `#2027届`, `#强化学习`

---

<a id="item-campus-jobs-2"></a>
### [华为 27 届校招 AI 应用工程师（上海，本科可投）](https://www.nowcoder.com/jobs/detail/464192) ⭐️ 7.0/10

华为 HUAWEI 面向 2027 届毕业生招聘 AI 应用工程师，工作城市为上海，学历要求明确为本科，薪资 25-60K·14 薪。岗位要求人工智能、计算机、软件工程、电子信息、自动化等相关专业，软件工程专业直接对口。职责聚焦大模型与 AI 算法在业务场景中的应用开发、集成与迭代，并涉及需求分析、模型微调、RAG 检索以及效果评估与持续优化。对有志于 AI Agent 方向的软件工程本科生而言，该岗位与 Agent 高度相关：RAG 检索、模型微调、对话系统、智能问答等正是 Agent 常用的 LLM 应用能力，但岗位标题与职责未明确提及 Agent 框架、工具调用、规划、记忆或多智能体等 Agent 核心内容，因此属于紧密相关的 LLM 应用岗，方向略间接。

nowcoder · 华为HUAWEI · 8月29日 07:28

**「投递方式」** 该岗位信息发布在牛客网，可通过职位详情页投递：https://www.nowcoder.com/jobs/detail/464192。来源未提供截止日期或具体招聘流程说明。

**标签**: `#agent相关`, `#llm`, `#rag`, `#本科可投`, `#2027届`

---

<a id="item-campus-jobs-3"></a>
### [华为 27 届 AI 应用工程师校招：本科可投](https://www.nowcoder.com/jobs/detail/464194) ⭐️ 7.0/10

华为 HUAWEI 面向 2027 届毕业生招聘 AI 应用工程师，工作城市为成都，学历要求明确为本科，薪资 25-60K·14 薪。岗位要求人工智能、计算机、软件工程、电子信息、自动化等相关专业，软件工程专业符合条件。职责聚焦大模型与 AI 算法在业务场景中的应用开发、集成与迭代，并涉及需求分析、模型微调、RAG 检索以及效果评估与持续优化；要求中提及主流大模型应用开发框架、Transformer 架构、向量数据库、NLP/知识图谱/智能问答/对话系统等方向。对有志于 AI Agent 开发的软件工程本科生而言，该岗位与 LLM 应用、RAG、对话系统等 Agent 底层能力高度相关，但岗位名称与职责未直接点名 Agent 框架、工具调用、规划或多智能体等 Agent 核心内容，属于 LLM 应用方向而非明确的 Agent 开发岗。

nowcoder · 华为HUAWEI · 8月29日 07:28

**「投递方式」** 该岗位信息发布在牛客网校招页面，可通过原链接查看并投递：https://www.nowcoder.com/jobs/detail/464194。来源未提供截止日期或具体招聘流程说明。

**标签**: `#agent相关`, `#llm`, `#本科可投`, `#2027届`, `#RAG`

---

<a id="item-campus-jobs-4"></a>
### [华为 2027 届算法工程师校招：大模型与空间智能方向](https://www.nowcoder.com/jobs/detail/469981) ⭐️ 6.0/10

上海华为技术有限公司招聘算法工程师，工作城市包括上海、深圳、东莞、西安、南京、北京、成都、长沙，面向 2027 届校招，学历要求为本科及以上，薪资 25-50K·15 薪。岗位聚焦语言大模型、多模态大模型、世界模型与空间智能，要求掌握 Python 及 PyTorch/TensorFlow，熟悉大模型预训练、SFT、RL 等技术。对软件工程本科生而言，该岗位与 AI Agent 开发仅部分匹配：加分项中的“智能体世界建模”涉及 Agent 相关概念，但核心职责是算法研究与模型训练，并非专门的 Agent 开发工程岗。学历要求明确为“本科及以上”，未限定硕士或博士。

nowcoder · 上海华为技术有限公司 · 9月30日 09:40

**「投递方式」** 可通过牛客网职位详情页投递，链接为 https://www.nowcoder.com/jobs/detail/469981 。来源未提供截止日期或具体流程说明。

**标签**: `#本科可投`, `#2027届`, `#llm`, `#算法工程师`, `#agent相关`

---