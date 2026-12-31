---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: zh
---

> 从 33 条内容中筛选出 5 条重要资讯。

---

**科技新闻**
1. [Ladybird 独立浏览器引擎发布 Windows Alpha 版](#item-tech-news-1) ⭐️ 7.0/10
2. [NIST 更新后量子密码迁移时间表](#item-tech-news-2) ⭐️ 7.0/10
3. [CCC 演讲：终端模拟器如何通过转义序列泄露指纹](#item-tech-news-3) ⭐️ 7.0/10

**财经新闻**
1. [美联储会议纪要：官员预计将继续加息，部分人支持更大幅度行动](#item-finance-news-1) ⭐️ 9.0/10
2. [市场监管总局发布外卖补贴规范十条](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Ladybird 独立浏览器引擎发布 Windows Alpha 版](https://ladybird.org/posts/windows-alpha/) ⭐️ 7.0/10

Ladybird 是一个从零编写的独立浏览器引擎，现已发布 Windows 平台的 Alpha 版本。该版本面向希望尝试非 Chromium 内核的 Windows 用户和开发者，但仍是早期平台移植，而非成熟稳定版。

hackernews · frabjoused · 12月30日 16:50 · [社区讨论](https://news.ycombinator.com/item?id=51120999)

**「背景」** Ladybird 是一个从零开发的独立开源浏览器引擎，此前已在 macOS 和 Linux 上提供构建版本。此次发布的 Windows alpha 使用同一引擎，并针对 Windows 提供原生构建，采用 Direct3D 绘制页面、GPU 视频解码和沙箱运行网页内容，同时集成拼写检查、媒体控制等系统服务。

**「嵌入与兼容性影响」** 对开发者而言，Ladybird 被视为 Chromium 之外可用于嵌入网页内容的引擎选项，评论者提到其运行时较小、API 和许可证适合嵌入场景，并预期可能出现基于它的 Electron/Tauri 类方案。不过现有体验仍显示部分高强度 Canvas 和 WebAssembly 场景比 Chrome 慢，兼容性与性能尚需实际验证。

**「社区讨论」** 有评论者担心再增加一个浏览器会进一步分散非企业控制浏览器市场，认为 Firefox 仍是 Chromium 之外的主要竞争者；另一些人则看重 Ladybird 在嵌入场景中的潜力。实测反馈称其启动和内存回收较快，但部分 Canvas 与 WebAssembly 负载存在延迟，且已有用户找到可用的 uBlock Origin 扩展。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ladybird.org/posts/windows-alpha/">Ladybird is now available for Windows - Ladybird</a></li>
<li><a href="https://xerj.org/science/ladybird-2026-53-0-windows-browser-alpha">Ladybird 2026.53.0: Windows x64 Web Browser Alpha - xerj.org</a></li>

</ul>
</details>

**标签**: `#browser engines`, `#open source`, `#Windows`, `#embedding`, `#web platform`

---

<a id="item-tech-news-2"></a>
### [NIST 更新后量子密码迁移时间表](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 7.0/10

美国国家标准与技术研究院（NIST）更新了密码算法迁移指南：小于 384 位的椭圆曲线算法现已弃用，2027 年 12 月 31 日后禁用；RSA 等算法 2028 年底后弃用，2032 年底后拟全面禁用。同日，美国国家安全局等五家机构发布联合声明，呼吁加速迁往后量子密码，并将 DSA、已弃用的 Diffie-Hellman 组和配对密码列为最脆弱、需立即缓解的类别。该页面是标准与迁移指导，而非新研究成果。

hackernews · jacobedawson · 12月30日 22:47 · [社区讨论](https://news.ycombinator.com/item?id=51125724)

**「背景」** NIST 的密码算法迁移项目页汇总了后量子迁移的弃用与禁用时间表：小于 384 位的椭圆曲线算法（如 P-256、Ed25519）现已弃用，2027 年 12 月 31 日后禁用，仅保留验证既有签名和重算密钥的遗留用途；RSA 及 P-384 及以上椭圆曲线等量子易受攻击的公钥算法则在 2028 年底后弃用。该页面同时提供 JSON 版本，便于持续跟踪时间表变化。

**「对工程实践的影响」** 使用 P-256、Ed25519 等小于 384 位椭圆曲线的系统需在 2027 年底前完成替换，RSA 等算法则需在 2028 年底前开始迁移，长期运行的加密基础设施应据此规划密钥与协议升级。

**「社区讨论」** 有评论者认为，对 RSA 和 P-384 及以上曲线给出到 2028 年底的弃用期限，在风险变化如此之快的当下显得过于宽松；也有人推测 1 月中旬会有更具体的公告，并指出目前信息与上月相比变化不大。另有评论者推荐关注页面底部的 JSON 链接，作为跟踪指南变更的检查点。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://csrc.nist.gov/projects/crypto-transitions">Cryptographic Algorithm Transitions | CSRC</a></li>
<li><a href="https://csrc.nist.gov/News/2026/accelerating-cryptographic-algorithm-transition">Cryptographic Algorithm Transition Timelines | CSRC</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#post-quantum`, `#NIST`, `#standards`, `#security`

---

<a id="item-tech-news-3"></a>
### [CCC 演讲：终端模拟器如何通过转义序列泄露指纹](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

在 40C3 大会上，一场演讲探讨了终端模拟器在接收数 KB 精心构造的转义序列时会泄露多少信息，涉及字体检测和文件系统信息泄露等问题。演讲者指出，即使终端不主动自我标识，也可通过独特的 Unicode 宽度测量结果或光标位置报告（CPR）的响应延迟来识别终端软件。该演讲属于技术深度较高的会议分享，目前尚无公开的指纹识别代码可供获取。

hackernews · ryan-c · 12月30日 13:37 · [社区讨论](https://news.ycombinator.com/item?id=51118740)

**「背景」** 终端模拟器通过 ANSI 转义序列与应用程序交互，这些序列可触发光标位置报告、字符宽度查询等自动响应。由于不同终端软件对这些序列的实现存在差异，攻击者或服务端可借此推断用户所使用的终端类型，而无需终端主动声明身份。

**「实际影响」** 对于依赖终端进行远程交互的用户，这类指纹识别可能被用于追踪或区分终端环境；演讲中提到的 kitty 文件系统泄露演示表明，部分终端在响应特定序列时可能暴露超出预期的信息。开发者若需自动检测终端能力，应权衡启发式探测带来的隐私风险。

**「社区讨论」** 有评论者分享了多年积累的终端识别方法，包括利用 Unicode 宽度测量和 CPR 响应延迟来区分终端软件，并提供了相关开源工具链接。另有评论者认为，通过不可靠的启发式方法自动检测 256 色或 24 位色支持本身就是一种隐私侵犯，建议直接询问用户或展示输出让用户确认。还有用户提到字体检测在 ASCII 艺术编辑器（Durdraw）中有实际用途，可据此更准确地导出 PNG 或 GIF。

**标签**: `#terminal-emulators`, `#fingerprinting`, `#security`, `#escape-sequences`, `#privacy`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美联储会议纪要：官员预计将继续加息，部分人支持更大幅度行动](https://www.cnbc.com/2026/12/30/fed-officials-see-more-rate-hikes-ahead-with-some-open-to-bigger-moves-minutes-show.html) ⭐️ 9.0/10

美联储 12 月 8 日至 9 日会议纪要显示，几乎所有与会官员都认为，在其基准情景下，进一步上调联邦基金利率目标区间可能是合适的；少数官员表示，如果通胀未能令人信服地朝 2%目标取得进展，50 个基点的加息幅度可能变得合适。该次会议已一致决定加息 25 个基点，将利率目标区间上调至 4%-4.25%。

rss · CNBC Finance · 12月30日 19:43

**「背景」** 会议纪要还显示，官员们将中性利率（既不刺激也不抑制经济增长的利率水平）的集体估计上调至 3.4%，比 9 月预测高 0.2 个百分点，比一年前高 0.4 个百分点；多数官员认为通胀向目标推进的进展“已经停滞”，并将通胀持续归因于数据中心建设带来的投入需求、能源价格高企以及关税传导成本。

**「影响」** 若美联储按纪要所示继续加息，家庭和企业的借贷成本可能进一步上升；市场目前预计 1 月 26 日至 27 日会议再加息 25 个基点的概率较高，并认为 2027 年晚些时候可能还有一次加息。

**标签**: `#Federal Reserve`, `#monetary policy`, `#interest rates`, `#inflation`, `#FOMC minutes`

---

<a id="item-finance-news-2"></a>
### [市场监管总局发布外卖补贴规范十条](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=7818677859660477132&amp;amp;channelId=1215) ⭐️ 7.0/10

市场监管总局 12 月 30 日发布《外卖平台补贴行为规范十条》，规定平台不得强制或变相强制商家参加补贴活动，也不得要求商家、外卖骑手承担补贴成本；平台开展补贴须至少提前 7 日公开补贴金额、类型和起止时间等交易规则。

telegram · zaihuapd · 12月30日 12:53

**「背景」** 市场监管总局称，平台“拼补贴、拼价格、控流量”损害经营者、骑手和消费者利益，加剧非理性竞争，因此出台该规范，并要求平台不得以长期、大额补贴排除、限制竞争，不得利用资本优势实施垄断或不正当竞争。

**标签**: `#China regulation`, `#food delivery platforms`, `#subsidies`, `#antitrust and competition`, `#gig workers`

---