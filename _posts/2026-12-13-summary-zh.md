---
layout: default
title: "Horizon Summary: 2026-12-13 (ZH)"
date: 2026-12-13
lang: zh
---

> 从 28 条内容中筛选出 8 条重要资讯。

---

**科技新闻**
1. [OpenAI 发布模型生成的 abc 猜想等数学文稿，称已用 Lean 形式化](#item-tech-news-1) ⭐️ 9.0/10
2. [博客用 GPU 流水线检出阿尔茨海默病论文重复图像](#item-tech-news-2) ⭐️ 8.0/10
3. [联发科 Wi-Fi 驱动曝多项漏洞：可绕过 WPA2/WPA3 认证](#item-tech-news-3) ⭐️ 8.0/10
4. [为 C 和 C++ 提供编译期检查的内存安全方案](#item-tech-news-4) ⭐️ 7.0/10
5. [Home Assistant 2026.12.2 修复严重安全漏洞](#item-tech-news-5) ⭐️ 7.0/10
6. [日本 CA SECOM 因序列号种子缺陷影响 101 万张证书](#item-tech-news-6) ⭐️ 7.0/10

**科技博客**
1. [软件缺陷是社会建构的：程序与人的关系](#item-tech-blog-1) ⭐️ 7.0/10

**校招岗位**
1. [快手快 Star 大模型后训练工程师校招](#item-campus-jobs-1) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenAI 发布模型生成的 abc 猜想等数学文稿，称已用 Lean 形式化](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 9.0/10

12 月 12 日，OpenAI 在其公开数学仓库中新增 12 篇由内部模型生成的数学文稿，声称证明了 abc 猜想、沙纽尔猜想，以及涵盖经典黎曼假设的扩展黎曼假设，并称已用 Lean 给出这三项命题的形式化证明。据转述，麻省理工学院和滑铁卢大学的研究人员已公布独立核验结果，三项猜想的核心形式化证明均通过检查，但部分扩展结论及完整代码库仍有待进一步核验。上述证明与核验结论目前均来自 OpenAI 的声明和二手转述，尚不能视为已被数学界普遍确认。

hackernews · asdfologist · 12月12日 18:11 · [社区讨论](https://news.ycombinator.com/item?id=50867875)

**「背景」** abc 猜想是数论中长期未解的公开问题，讨论整数加法与质因数乘法之间的关系；此前已有研究者尝试借助 AI 与 Lean 形式化工具推进相关证明。据社区评论引述的仓库记录，2026 年 12 月 7 日 Levent Alpöge 曾宣布与同事用 Claude 在若干问题上取得结果，而本次 OpenAI 文稿称其方法独立于该工作。

**「对验证与复现的影响」** 若这些形式化证明通过完整核验，研究者将能以机器可检查的 Lean 代码作为复现和审查的基础，而不必依赖人工审阅长篇文稿；但当前仅有部分核心证明通过独立检查，扩展结论与完整代码库仍待核验，因此引用或基于这些结果开展工作时需区分已检查部分与未检查部分。

**「社区讨论」** 有评论者指出，这批文稿中的扩展黎曼假设证明据称独立于 Levent Alpöge 此前发布的 GRH 证明，意味着三周内出现了两个不同的黎曼假设证明；也有人质疑 Alpöge 为何预先宣布结果却迟迟未公开。另有评论者根据仓库内容估算，完整 Lean 证明约 10 万行，其中 abc 部分约 2.7 万行、超越性部分约 7 万行，不含 mathlib。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/List_of_mathematical_discoveries_made_with_artificial_intelligence">List of mathematical discoveries made with artificial... - Wikipedia</a></li>

</ul>
</details>

**标签**: `#abc-conjecture`, `#formal-verification`, `#Lean`, `#AI-for-mathematics`, `#number-theory`

---

<a id="item-tech-news-2"></a>
### [博客用 GPU 流水线检出阿尔茨海默病论文重复图像](https://science.caseyhandmer.com/alzheimers/) ⭐️ 8.0/10

一篇博客文章称，作者用基于 GPU 的图像匹配流水线，将同一研究者不同论文中的图像区域两两比对，在容忍裁剪、缩放、旋转、镜像、重新着色和对比度反转的情况下寻找相同像素，从而在阿尔茨海默病研究论文中发现重复使用的图像。文章称该流程成本低于 100 美元、在单块 GPU 上耗时数天。这是博客层面的调查，并非同行评审研究，其检出结果尚未经独立核实。

hackernews · momentmaker · 12月12日 21:44 · [社区讨论](https://news.ycombinator.com/item?id=50870018)

**「背景」** 该调查由博主 Casey Handmer 发布，属于个人博客上的非同行评审工作，而非期刊或机构发布的正式调查报告。其方法是用 GPU 将同一研究者论文中的每个图像区域与其他图像区域逐一比对，并允许裁剪、缩放、旋转、镜像、重新着色和对比度反转等变换，以找出跨论文重复使用的像素。社区评论还提到，被撤稿论文往往缺失图件文件，部分 NIH 作者手稿也从未附带图件，这会影响此类自动化检查可覆盖的范围。

**「影响与限制」** 评论者指出，若单人在周末即可完成此类筛查，期刊为何不在每篇投稿上运行类似检查；但该流程依赖可获取的图件文件，而撤稿论文往往丢失图件，许多 NIH 作者手稿也从未包含图件，这限制了全库筛查的可行性。

**「社区讨论」** 有评论者质疑能否将比对扩展到所有图像而非仅限同一作者，并指出图件缺失是主要障碍；也有人批评文章疑似借助 AI 写作、可读性差，另有评论者认为文中“照顾老人正在消耗年轻人的未来”一句比所记录的学术不端更令人不安。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://science.caseyhandmer.com/alzheimers/">I found dozens of re - used images in Alzheimer &#x27; s papers</a></li>
<li><a href="https://www.caseyhandmer.com/">Casey Handmer</a></li>

</ul>
</details>

**标签**: `#research-integrity`, `#image-analysis`, `#scientific-publishing`, `#GPU-computing`, `#machine-learning`

---

<a id="item-tech-news-3"></a>
### [联发科 Wi-Fi 驱动曝多项漏洞：可绕过 WPA2/WPA3 认证](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 8.0/10

安全研究人员 Mohammed al-Ramadany 于 12 月 12 日称，他在 GL.iNet GL-MT6000 路由器上测试发现，利用联发科 mt\_wifi 驱动的漏洞，无需密码即可接入 WPA2 或 WPA3 网络。他还称攻击者可恢复 WPA3 会话密钥，或在认证前触发路由器重启。他表示自己检查过的固件均未修复上述漏洞，相关细节发布在 oss-security 邮件列表。

hackernews · throwaway887228 · 12月12日 17:42 · [社区讨论](https://news.ycombinator.com/item?id=50867581)

**「背景」** 联发科的 mt\_wifi 驱动与开源 mt76 驱动不同：它把认证、四次握手、SAE 和 WPS 都放在内核中处理，而不依赖用户态的 hostapd。正因如此，这些协议实现中的缺陷会直接影响使用该驱动的路由器与 AP。研究人员是在 GL.iNet GL-MT6000（固件 4.11.4，mt\_wifi 7.6.7.1）上通过无线方式复现上述问题的。

**「影响与应对」** 由于联发科 Wi-Fi SoC 广泛用于路由器和 AP，受影响设备范围可能很大；在厂商发布修复固件前，用户应关注所用路由器型号的固件更新，并避免将管理接口暴露在公网。

**「社区讨论」** 有评论者指出，博通家用路由器 Wi-Fi 协议栈此前也出现过类似漏洞，且因博通认为无需分配而未获 CVE 编号；另有评论者提到，多年前的 WPS 认证绕过漏洞在 WPS 被“禁用”时依然可利用。还有用户报告其 GL.iNet MT-6000 的 SSH 默认绑定所有接口且防火墙默认放行，并启用了密码认证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/12/5">oss-security - MediaTek mt _ wifi AP driver ...</a></li>
<li><a href="https://shiftdelete.net/en/mediatek-wi-fi-driver-flaw-wpa3-password-bypass">MediaTek Wi - Fi Driver Flaw Lets Attackers Join WPA 3 Networks</a></li>

</ul>
</details>

**标签**: `#security`, `#wifi`, `#mediatek`, `#embedded-systems`, `#vulnerability-disclosure`

---

<a id="item-tech-news-4"></a>
### [为 C 和 C++ 提供编译期检查的内存安全方案](https://safe-c-project.github.io/) ⭐️ 7.0/10

一个名为 safe-c-project 的项目页面提出，可在编译期对 C 和 C++ 代码进行内存安全检查。该项目强调能与未检查的遗留代码混合使用，从而避免为安全代码单独维护第二套工具链。目前公开信息仅来自项目页面和 Hacker News 讨论，尚无独立测量或正式发布版本可供验证。

hackernews · rurban · 12月13日 05:21 · [社区讨论](https://news.ycombinator.com/item?id=50873078)

**「背景」** C 和 C++ 长期缺乏默认的内存安全保证，因此出现了多种在语言层面或工具链层面补足安全性的尝试。评论者 uecker 指出，GCC 早已提供 \`access\` 属性等可用于边界检查的既有特性，但实际使用率不高，这使改进和扩展这些特性难以获得充分理由；Apple 近期的边界检查工作则获得了更多关注。该项目页面主张在编译期对 C 和 C++ 进行内存安全检查，但所给材料未提供具体实现细节或独立验证结果。

**「影响」** 对已有大量 C/C++ 遗留代码的项目而言，该方案的主要吸引力在于无需迁移到 Rust 等新语言或维护两套工具链即可逐步引入检查代码；但讨论指出它不支持 COM 风格的引用计数对象，因此依赖引用计数自动释放的对象模型无法直接套用。

**「社区讨论」** 有评论者认为此类努力众多且该项目建立在既有工作之上，并指出 C 世界推进安全性的长期障碍是现有安全特性使用率低，例如 GCC 的 access 属性早已存在却少有人用。另有评论者肯定其便于混合遗留代码与受检查代码的价值，同时有人质疑在 Rust、Zig 等方案已成熟的情况下是否为时已晚。

**标签**: `#memory-safety`, `#c`, `#c++`, `#compilers`, `#systems-programming`

---

<a id="item-tech-news-5"></a>
### [Home Assistant 2026.12.2 修复严重安全漏洞](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/) ⭐️ 7.0/10

Home Assistant 发布 2026.12.2 版本，修复一个影响 2026.12.01 及更早版本的严重漏洞。官方博客将此次更新定性为关键安全更新，并链接了 Trail of Bits 与 LWN 的技术分析，社区讨论则指向底层的 orjson 缺陷。目前公开信息未说明漏洞的具体利用条件或受影响范围，用户应升级至 2026.12.2 以消除该问题。

hackernews · coryalthoff · 12月12日 17:04 · [社区讨论](https://news.ycombinator.com/item?id=50867211)

**「背景」** 此次更新针对的是 orjson 这一快速 Python JSON 库中的漏洞。Trail of Bits 于 2026 年 12 月 10 日公开披露了五个未修补的 orjson 漏洞，并演示了可利用它们实现代码执行和 JSON 缓存投毒；该机构称，在公开前已进行超过四个月、涉及 Python 软件基金会和 CERT/CC 的未获回应沟通。Home Assistant 2026.12.2 正是为受影响版本提供修复的补丁版本。

**「影响」** 仍运行 2026.12.01 或更早版本的用户需要升级到 2026.12.2；有评论者提醒，从 2026.9 等旧版本跨版本升级（Docker、外部配置目录）后曾出现设备名称丢失，因此升级前应确认备份并留意命名迁移说明。

**「社区讨论」** 有评论者指出标题表述有误：受影响的是 2026.12.01 及更早版本，2026.12.2 才是修复版本。另有用户称 Home Assistant 的升级流程（设置中一键升级、自动备份）体验顺畅，但也有人报告跨版本升级后设备名称丢失。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/">Unpatched critical vulnerabilities in orjson - The Trail of Bits Blog</a></li>
<li><a href="https://nrb.bg/en/trail-of-bits-and-openai-expose-five-unpatched-python-flaws/">Trail of Bits and OpenAI expose five unpatched Python flaws — NRB</a></li>
<li><a href="https://blog.authon.dev/orjson-vulnerability-5-cves-no-patch-check-your-stack">orjson Has 5 Unpatched CVEs: How to Check If You&#x27;re... | Authon Blog</a></li>

</ul>
</details>

**标签**: `#security`, `#home-assistant`, `#open-source`, `#vulnerability`, `#orjson`

---

<a id="item-tech-news-6"></a>
### [日本 CA SECOM 因序列号种子缺陷影响 101 万张证书](https://bugzilla.mozilla.org/show_bug.cgi?id=2096366) ⭐️ 7.0/10

Mozilla 在 Bugzilla 通报，日本 CA 运营商 SECOM Trust Systems 的部分签发环境以系统启动时间作为随机数生成器种子来生成证书序列号，导致序列号可预测、可复现，约 101 万张证书受影响。问题由第三方研究者发现，Mozilla 于 2026 年 10 月 30 日通报；SECOM 于 11 月 5 日更换生成器并移除时间依赖种子，此后签发的证书不受影响。截至 11 月 30 日，仍有 143,179 张受影响证书处于有效状态。

telegram · zaihuapd · 12月12日 13:39

**「背景」** 证书序列号本应是唯一且难以预测的标识符，通常由证书颁发机构（CA）用密码学安全的随机数生成器产生；若序列号可被复现，攻击者便可能借此预测或关联证书，削弱依赖序列号唯一性的审计与吊销机制。此次问题由第三方研究者发现，Mozilla 于 2026 年 10 月 30 日在 Bugzilla 上通报，SECOM 随后于 11 月 5 日更换生成器并移除时间依赖种子。

**「影响与处置」** 对依赖 SECOM 签发证书的站点运营者而言，关键问题是确认自己持有的证书是否属于受影响批次，并关注 SECOM 与 Mozilla 后续公布的吊销或替换安排；在 11 月 30 日仍有约 14.3 万张受影响证书有效，说明替换尚未完成。

**标签**: `#certificate-authorities`, `#security`, `#randomness`, `#mozilla`, `#pki`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [软件缺陷是社会建构的：程序与人的关系](https://seangoedecke.com/software-bugs-are-socially-constructed/) ⭐️ 7.0/10

rss · Sean Goedecke · 12月13日 00:00

**「背景」** 作者提出一个反直觉的框架：程序的速度是独立于人类判断的客观事实，但“是否有 bug”并非程序本身的属性，而是程序与使用、维护它的人之间关系的属性。这一区分之所以重要，是因为开发者常把 bug 当作纯技术事实，从而在用户、老板与自己的判断不一致时陷入困惑。

**「方案」** 作者用亲身经历说明“功能即 bug”：他曾花数天把引导流程做得“智能”，隐藏用户无权操作的设置项，结果用户报告“间歇性视觉 bug，看不到同事能看到的设置 Y”，最终只能回滚——展示用户不能设置什么，和展示能设置什么同样重要。由此他给出一个分类：小项目里，bug 是程序与开发者意图之间的差距；项目变大后，bug 是程序与用户期望之间的差距，开发者说“这不是 bug 是特性”几乎不会让用户信服；在大公司里，bug 则取决于所有者，免费用户与企业客户冲突时，后者往往胜出。作者也承认“明显 bug”的存在（崩溃、500 错误、编译器拒绝合法代码），但认为这恰是社会建构概念的极端一端：它们明显，是因为所有人都同意它们是 bug，而不是反过来。他还指出“用户”并非铁板一块，不同用户群的需求可能冲突，取舍之难堪比“打造一家成功的公司”。结论是无人能写出无 bug 的代码：无 bug 程序要求开发者、老板和用户对程序应该做什么完全一致，而这本质上是让人群达成完美共识的不可约困难。减少“明显 bug”仍值得做，但 bug 永远不会消失。

**「启示」** 作者的核心论点是：bug 是程序与相关人群之间的社会关系，而非程序的内在事实，因此“无 bug 代码”在概念上不可实现。理解这一点，既能让人在写出 bug 时不至于过度自责，也能对 AI 代理改变软件世界的能力保持合理预期。

**标签**: `#software-engineering`, `#bug-definitions`, `#product-requirements`, `#engineering-culture`, `#conceptual-framing`

---

## 校招岗位

<a id="item-campus-jobs-1"></a>
### [快手快 Star 大模型后训练工程师校招](https://www.nowcoder.com/jobs/detail/460546) ⭐️ 6.0/10

快手招聘「【快 Star】大模型后训练研发工程师」，工作城市为北京，面向 2027 届毕业生，薪资面议。岗位要求明确写有「本科及以上学历」，计算机、人工智能、软件工程、数学、统计学等相关专业均可投递，因此本科生符合学历门槛，但需具备大模型后训练、微调对齐相关工作或项目经验。岗位核心是 SFT、DPO、KTO、RLHF 等后训练对齐算法研发，涉及 LLaMA、Qwen、ChatGLM 等开源模型，LoRA、QLoRA、全量微调，以及 Hugging Face、Transformers、PEFT、TRL、DeepSpeed、Megatron-LM 等工具框架，并包含数据构建、评测体系搭建与分布式训练落地。对想做 AI Agent 的软件工程本科生而言，这属于间接相关：岗位未提及 Agent 框架、工具调用、规划、记忆、MCP 或多智能体系统，但后训练与对齐能力是 Agent 底层模型能力的重要基础，且工程落地与评测经验可迁移。

nowcoder · 快手 · 8月17日 02:56

**「投递方式」** 该岗位信息发布在牛客网，可通过职位页面 https://www.nowcoder.com/jobs/detail/460546 查看并投递；来源未提供截止日期或具体招聘流程说明。

**标签**: `#llm`, `#post-training`, `#本科可投`, `#2027届`, `#北京`

---