---
layout: default
title: "Horizon Summary: 2026-12-24 (ZH)"
date: 2026-12-24
lang: zh
---

> 从 37 条内容中筛选出 7 条重要资讯。

---

**科技新闻**
1. [Shellvetica：用字体实现的响应式交互 Shell](#item-tech-news-1) ⭐️ 7.0/10
2. [Paged Out 第 10 期发布：一页一篇的硬核计算文章合集](#item-tech-news-2) ⭐️ 7.0/10
3. [普通 Rust 能否击败优化 CUDA 引发争议](#item-tech-news-3) ⭐️ 7.0/10
4. [逆向解析 1980 年代圣诞曲调芯片的移位寄存器设计](#item-tech-news-4) ⭐️ 7.0/10
5. [苹果修复 iOS/macOS 证书验证漏洞，可致流量被截获](#item-tech-news-5) ⭐️ 7.0/10

**财经新闻**
1. [国家发改委就虚拟货币“挖矿”释义公开征求意见](#item-finance-news-1) ⭐️ 7.0/10
2. [美国称中美贸易休战协议再延长六个月至 2027 年 7 月 10 日](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Shellvetica：用字体实现的响应式交互 Shell](https://eieio.games/shellvetica/) ⭐️ 7.0/10

Shellvetica 是一个基于字体的交互式 Shell 项目，它将命令建模为函数式数据流，并让输出随输入变化而响应式更新。项目在 TrueType 字体中实现了类似 Shell 的环境，且未使用 HarfBuzz 或 WebAssembly。根据社区讨论，用户可以在单行命令中写入文件并立即看到后续命令的输出更新，但交互式浏览器演示不支持普通换行，需要改用单行写法。

hackernews · samwho · 12月23日 17:13 · [社区讨论](https://news.ycombinator.com/item?id=51025885)

**「背景」** TrueType 字体长期支持用于字形微调（hinting）的脚本，因此字体文件本身可以携带可执行逻辑。Shellvetica 将这一能力用于构建交互式 shell，其字形取自 Wei Huang 的 Fragment Mono，用户安装字体后在文本编辑器中选择该字体即可使用。

**「使用限制」** 交互式浏览器演示中，普通换行会导致文件写入与读取不一致，例如 \`echo hi &gt; example.txt\` 后 \`cat example.txt\` 报文件不存在；改用单行命令（如 \`echo hi &gt; art/example.txt; cd art; cat example.txt\`）可正常工作。

**「社区讨论」** 有评论者认为这是一个“疯狂的项目”，并指出其功能式、响应式的数据模型伪装成 Shell 的设计很酷；也有人对如何在 TrueType 字体中实现脚本感到好奇。另有评论者提到 llama.ttf 作为在字体中运行 WebAssembly 和 LLM 的类似尝试。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://eieio.games/shellvetica/">The Shellvetica Font Operating System</a></li>
<li><a href="https://news.ycombinator.com/item?id=51025885">Shellvetica | Hacker News</a></li>

</ul>
</details>

**标签**: `#fonts`, `#shell`, `#reactive-programming`, `#creative-coding`, `#web`

---

<a id="item-tech-news-2"></a>
### [Paged Out 第 10 期发布：一页一篇的硬核计算文章合集](https://pagedout.institute/download/PagedOut_010.pdf) ⭐️ 7.0/10

Paged Out 第 10 期已发布，仍是一本以“一页一篇”形式收录短小但技术密度高的计算类文章的社区杂志。本期文章涉及 Windows 命名空间与路径的怪异行为、世嘉 Genesis 游戏《Monopoly》中损坏的伪随机数生成器，以及环面椭圆曲线等主题。该期在 Hacker News 上引发了热烈且具体的讨论，读者称其中几篇一页文章带来的收获超过过去一个月在 HN 上读到的内容。

hackernews · todsacerdoti · 12月23日 20:57 · [社区讨论](https://news.ycombinator.com/item?id=51028780)

**「背景」** Paged Out 是一本由社区投稿、每篇文章控制在一页篇幅内的计算技术杂志，内容偏向系统编程、密码学、复古计算等细分领域。有读者提到自己在该杂志创刊时就曾投稿，说明本期是这一长期项目的延续。

**「读者关注点」** 对 Windows 开发者而言，本期关于命名空间的文章提醒了一个具体兼容性问题：\`\\\\?\\\` 扩展长度前缀可用于大多数 Windows 文件 API，但并非全部，例如 Win32 的 MoveFile 可以移动带该前缀的 DLL，而 LoadLibrary 在映射模块时可能无法处理。

**「社区讨论」** 有读者指出，关于世嘉 Genesis 版《Monopoly》损坏 PRNG 的文章中，虽然无法掷出 \(2, 2\) 和 \(3, 3\)，但掷出对子（doubles）的比例仍符合预期，因此进出监狱的概率不受影响。另有读者询问是否有人购买过通过 lulu.com 提供的印刷版，并表示自己从未在该平台购买过。

**标签**: `#computing`, `#systems-programming`, `#cryptography`, `#retro-computing`, `#community-zine`

---

<a id="item-tech-news-3"></a>
### [普通 Rust 能否击败优化 CUDA 引发争议](https://www.vectorware.com/blog/beating-cuda-with-ordinary-rust/) ⭐️ 7.0/10

Vectorware 的博客文章主张，用普通 Rust 编写的代码可以击败经过优化的 CUDA 实现，并把 GPU warp 类比为 CPU 向量单元。由于原文未提供源码，这一结论的基线是否公平受到质疑：有评论者称在 2–3 小时内将 CUDASW++ 基准性能提升约 30%，追平并超过文章所称的 Rust 优势；另有评论者将实现移植到 C++26 std::simd，得到相同校验和与相近耗时（C++ 约 5.0–5.2 秒，Rust 约 5.2–5.8 秒）。

hackernews · solaarphunk · 12月23日 16:29 · [社区讨论](https://news.ycombinator.com/item?id=51025260)

**「背景」** VectorWare 的博客称，仅使用 Rust 标准库中的 \`std::thread\` 和 \`std::simd\` 的代码在五个 NVIDIA GPU 型号上都快于手写 CUDA 库 CUDASW++ 4.0，例如在 GB10（DGX Spark）上从 1,629 提升到 1,925 GCUPS，快 18%。这一对比是当前讨论的焦点：有评论者称其用工具进一步优化 CUDASW++ 后性能提升约 30%，从而追平并超过 Rust 版本，因此 CUDA 基线的优化程度仍存疑。

**「社区讨论」** 评论者 JonChesterfield 认为，把 GPU warp 视为 CPU 向量单元比 CUDA 的“线程即 SIMT lane”模型更便于理解编程。shihab 报告称，对 CUDASW++ 的进一步优化（例如复制累加器数组以缓解共享内存 bank 冲突）可带来 5–6% 的稳定提升，从而削弱了原文章的对比结论；npalli 则指出 Rust 的 portable\_simd 仍需 nightly 特性开关，而 std::simd 已进入 C++26 标准。

<details><summary>参考链接</summary>
<ul>
<li>Beating optimized CUDA with ordinary Rust · AI前沿</li>
<li>VectorWare Claims Safe Rust Beats Optimized CUDA Library by 18% | LDS</li>

</ul>
</details>

**标签**: `#rust`, `#cuda`, `#simd`, `#gpu-computing`, `#performance-optimization`

---

<a id="item-tech-news-4"></a>
### [逆向解析 1980 年代圣诞曲调芯片的移位寄存器设计](http://www.righto.com/2021/12/reverse-engineering-tiny-1980s-chip.html) ⭐️ 7.0/10

一篇 Ken Shirriff 风格的拆解文章对一颗 1980 年代的小型圣诞曲调芯片进行了逆向工程，揭示了其基于移位寄存器的电路设计以及芯片上的测试结构。文章通过裸片分析和电路级解读，说明了这颗音乐 IC 在晶体管数量与功能之间的设计取舍。

hackernews · hasheddan · 12月23日 20:02 · [社区讨论](https://news.ycombinator.com/item?id=51028154)

**「背景」** 这类音乐 IC 常见于会播放旋律的贺卡等低成本消费电子产品，通常以极少的晶体管实现固定曲目的发声。由于年代久远且缺乏公开资料，其内部逻辑往往只能通过裸片显微观察和电路追踪来还原。

**「社区讨论」** 有评论者从软件背景出发，对这类小芯片中为节省晶体管而采用移位寄存器、同时保留测试连接点的隐藏复杂度感到惊讶，并好奇当年手工版图设计需要多少工程师参与。另有评论提到这类贺卡音频芯片常被改用于控制电子茶蜡的闪烁频率，也有人回忆童年时用同类芯片制作音乐门铃。

**标签**: `#reverse-engineering`, `#hardware`, `#integrated-circuits`, `#embedded-systems`, `#retro-computing`

---

<a id="item-tech-news-5"></a>
### [苹果修复 iOS/macOS 证书验证漏洞，可致流量被截获](https://support.apple.com/en-mide/150287) ⭐️ 7.0/10

苹果于 12 月 21 日发布多个设备全系列系统更新，修复证书验证漏洞 CVE-2026-114015。苹果表示，处于特权网络位置的攻击者可能借此截获网络流量，新版本已通过改进证书验证机制予以修复。次日，有 GitHub 用户向开源代理工具 mitmproxy 提交 \#8731 号拉取请求，拟加入对该漏洞的支持，相关内容称攻击者可借此对 27.3.1 之前版本的 iOS 和 macOS 实施中间人攻击。鉴于已出现针对该漏洞的工具化利用尝试，建议受影响版本的苹果用户将系统升级至最新安全版本。

telegram · zaihuapd · 12月23日 15:58

**「背景」** 苹果在 12 月 21 日发布的 iOS 27.3.1 和 iPadOS 27.3.1 安全更新中修复了 CVE-2026-114015，该漏洞被归类为证书验证不当，可让处于特权网络位置的攻击者实施中间人攻击。次日，有 GitHub 用户向 mitmproxy 提交 \#8731 号拉取请求，拟加入对该漏洞的支持，显示已出现针对该漏洞的工具化利用尝试。

**「升级与兼容性影响」** 运行 27.3.1 之前版本 iOS 或 macOS 的用户应尽快升级，因为处于特权网络位置的攻击者可能利用该证书验证缺陷截获流量。已有 GitHub 项目尝试复现该漏洞，mitmproxy 也提交了拟支持该漏洞的拉取请求，说明相关工具化利用正在出现；修复后，畸形叶证书的 TLS 握手会失败。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://support.apple.com/en-us/150281">About the security content of iOS 27.3.1 and iPadOS 27.3.1 ...</a></li>
<li><a href="https://app.opencve.io/cve/CVE-2026-114015">CVE-2026-114015 - Vulnerability Details - OpenCVE</a></li>
<li><a href="https://www.rapid7.com/db/vulnerabilities/cve-2026-114015/">CVE-2026-114015: Improper Certificate Validation - Rapid7</a></li>
<li><a href="https://github.com/acheong08/CVE-2026-114015">GitHub - acheong08/ CVE - 2026 - 114015 : IOS MITM exploit.</a></li>
<li><a href="https://github.com/missuo/MitmCat">GitHub - missuo/MitmCat: A minimal iOS Network Extension app with...</a></li>

</ul>
</details>

**标签**: `#security`, `#apple`, `#vulnerability`, `#mitmproxy`, `#network-security`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [国家发改委就虚拟货币“挖矿”释义公开征求意见](https://finance.sina.com.cn/jjxw/2026-12-23/doc-inkfcaxh4239217.shtml) ⭐️ 7.0/10

国家发展改革委会同有关部门起草通知，拟明确虚拟货币“挖矿”活动的释义，并于 2026 年 12 月 22 日至 2027 年 1 月 21 日公开征求意见。征求意见稿拟将“矿机”进口、生产、销售、使用、维修，“矿池”搭建、运营，以及“挖矿”程序运行等纳入范围。

telegram · zaihuapd · 12月23日 11:20

**「背景」** 该释义对应《产业结构调整指导目录（2024 年本）》相关条款，旨在防范和处置虚拟货币风险；目前仍为征求意见稿，尚未成为正式规定。

**标签**: `#China policy`, `#cryptocurrency`, `#mining regulation`, `#NDRC`, `#public consultation`

---

<a id="item-finance-news-2"></a>
### [美国称中美贸易休战协议再延长六个月至 2027 年 7 月 10 日](https://www.zaobao.com.sg/news/world/story20261224-10199781) ⭐️ 7.0/10

美国财政部长贝森特 12 月 23 日宣布，中美已同意将 2025 年 10 月达成的釜山贸易协议再延长六个月，至 2027 年 7 月 10 日；中方暂未证实。该协议维持较低关税并放宽稀土等出口限制，今年 9 月曾延期至 2027 年 1 月。

telegram · zaihuapd · 12月24日 01:32

**「背景」** 该协议最初于 2025 年 10 月在韩国釜山达成，双方同意维持较低关税并放宽稀土等出口限制；今年 9 月曾延期至 2027 年 1 月。

**「影响」** 若中方确认延期，依赖中美贸易的企业可暂时避免关税与稀土出口限制在 2027 年 1 月到期后回升；但美国国会已通过的对华芯片出口限制法案仍待特朗普签署，中方称若签署将采取坚决措施，相关科技供应链企业面临政策不确定性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theguardian.com/us-news/2026/dec/23/us-china-extend-trade-truce">US and China agree to extend trade truce for another... | The Guardian</a></li>
<li><a href="https://www.nytimes.com/2026/12/21/us/politics/ai-chips-exports-bill.html">Congress Passes New Export Restrictions on A.I. Chips</a></li>
<li><a href="https://rollcall.com/2026/12/21/chips-export-package-cleared-for-trumps-signature">Chips export package cleared for Trump&#x27;s signature - Roll Call</a></li>
<li><a href="https://thehill.com/homenews/administration/6298447-trump-chip-export-bill-china/">Trump&#x27;s China balancing act faces major test in chips export bill</a></li>

</ul>
</details>

**标签**: `#US-China trade`, `#tariffs`, `#trade policy`, `#rare earths`, `#export controls`

---