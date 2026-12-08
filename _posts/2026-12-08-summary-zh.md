---
layout: default
title: "Horizon Summary: 2026-12-08 (ZH)"
date: 2026-12-08
lang: zh
---

> 从 41 条内容中筛选出 15 条重要资讯。

---

**科技新闻**
1. [21 年历史的 Linux 内核缺陷可借 IPv6 分片绕过防火墙](#item-tech-news-1) ⭐️ 8.0/10
2. [TeamViewer 修复 CVSS 10.0 客户端远程代码执行漏洞链](#item-tech-news-2) ⭐️ 8.0/10
3. [研究者披露 Zoom 自定义视频编解码器零日 RCE 漏洞](#item-tech-news-3) ⭐️ 8.0/10
4. [英伟达、微软、OpenAI 与 Notion 组建智能体互操作联盟](#item-tech-news-4) ⭐️ 8.0/10
5. [Linux 内核 4.11 起存在 TCP 端口劫持漏洞](#item-tech-news-5) ⭐️ 7.0/10
6. [Cohere 发布开源权重语音识别模型 Transcribe 2](#item-tech-news-6) ⭐️ 7.0/10
7. [无网络也能通信：用 LoRa 为离网高山小屋搭建连接](#item-tech-news-7) ⭐️ 7.0/10
8. [Alpöge 声称证明 ABC、Vojta 等数论猜想](#item-tech-news-8) ⭐️ 7.0/10
9. [GitHub 向所有 Copilot 套餐开放 Fusion 模型路由](#item-tech-news-9) ⭐️ 7.0/10
10. [阿里巴巴发布视频生成模型 HappyWan，单次最长 45 秒](#item-tech-news-10) ⭐️ 7.0/10
11. [Anthropic 试验：社科研究者用 Claude Code 后新项目多 14%，论文产出未明显增加](#item-tech-news-11) ⭐️ 7.0/10
12. [微软基于千问 3.5 发布 Sico-GUI 本地安卓操作模型](#item-tech-news-12) ⭐️ 7.0/10

**财经新闻**
1. [美联储加息在即，后续决策更难](#item-finance-news-1) ⭐️ 8.0/10
2. [教育部要求扩大 2027 届硕士招生规模](#item-finance-news-2) ⭐️ 7.0/10

**校招岗位**
1. [小米汽车南京 AI Agent 开发工程师本科可投](#item-campus-jobs-1) ⭐️ 9.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [21 年历史的 Linux 内核缺陷可借 IPv6 分片绕过防火墙](https://orca.security/resources/blog/21-year-old-linux-kernel-flaw-enables-firewall-bypass-via-crafted-ipv6-packets/) ⭐️ 8.0/10

安全厂商 Orca Security 披露，Linux 内核 Netfilter 的 IPv6 分片重组代码中存在一个已存在约 21 年的缺陷，攻击者可构造特制 IPv6 分片数据包绕过防火墙的连接跟踪。该问题影响依赖 Netfilter conntrack 进行 IPv6 流量过滤的 Linux 防火墙与路由器。目前披露内容未给出具体受影响内核版本范围、修复补丁或缓解措施，因此实际暴露面与修复状态仍需以厂商和内核维护者的后续说明为准。

hackernews · talboren · 12月7日 21:20 · [社区讨论](https://news.ycombinator.com/item?id=50800830)

**「背景」** 该漏洞编号为 CVE-2026-139281，位于 Linux 内核 Netfilter 连接跟踪（conntrack）子系统中：远程攻击者发送带有超长扩展头的特制 IPv6 分片，可使内部字节偏移计算溢出并被截断，从而绕过有状态防火墙规则（tool-2-1、tool-2-3）。据安全媒体报道，这一缺陷可追溯至约 21 年前的内核代码，属于长期未被发现的遗留问题（tool-2-2）。

**「影响与应对」** 运行 Linux 防火墙或路由器、且对 IPv6 流量依赖 Netfilter 连接跟踪的设备可能受此缺陷影响，管理接口若通过 IPv6 暴露则风险更直接。在补丁和缓解方案明确前，管理员应关注内核更新，并考虑对 IPv6 管理面访问加以限制。

**「社区讨论」** 评论者普遍认为 IP 分片是网络栈中反复出错的根源，有人提到在嵌入式网络设备上 IPv4 和 IPv6 分片曾引发“死亡数据包”类故障。另有评论者指出 IPv6 仅在发送主机而非路由器上支持分片，并质疑保留该机制的必要性；也有人担忧大量运行旧内核的路由器管理接口经 IPv6 暴露。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://access.redhat.com/security/cve/cve-2026-139281">CVE-2026-139281 - Red Hat Customer Portal</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/critical-21-year-old-linux-flaw-lets-hackers-bypass-firewall-rules/">Critical 21-year-old Linux flaw lets hackers bypass IPv6 ...</a></li>
<li><a href="https://thehackernews.com/2026/12/critical-21-year-old-linux-kernel-flaw.html">Critical 21-Year-Old Linux Kernel Flaw Lets Attackers Bypass ...</a></li>

</ul>
</details>

**标签**: `#linux-kernel`, `#security`, `#networking`, `#ipv6`, `#firewall`

---

<a id="item-tech-news-2"></a>
### [TeamViewer 修复 CVSS 10.0 客户端远程代码执行漏洞链](https://www.teamviewer.com/en/resources/trust-center/security-bulletins/tv-2026-1017/) ⭐️ 8.0/10

TeamViewer 于 12 月 7 日发布安全公告，称已修复客户端中一条可经网络远程执行代码的漏洞链，CVSS 3.1 评分为满分 10.0，桌面版修复版本为 15.84.7。公司表示目前没有迹象显示该漏洞已被利用，技术细节暂不公布。作为额外防护，TeamViewer 已在服务器端加设限制：运行受影响版本的设备只接受此前成功连接过的伙伴发起连接，新伙伴连接须待设备更新后才能建立；公司强调该措施不能替代安全更新，并建议无法立即更新的用户先停止相关应用和服务。

hackernews · gaybees · 12月7日 11:35 · [社区讨论](https://news.ycombinator.com/item?id=50793983)

**「背景」** 该漏洞链由 TeamViewer 的漏洞赏金计划报告，编号为 CVE-2026-125690，公司于 2026 年 12 月 7 日发布安全公告 TV-2026-1017 予以披露。公告称，攻击者可未经身份验证通过网络在受影响设备上执行代码，但尚无迹象表明漏洞已被利用。

**「影响与处置」** 所有受支持平台均已提供修复版本，TeamViewer 强烈建议用户立即更新；未更新设备在服务器端限制下将无法接受新的入站连接，可能影响依赖新伙伴远程接入的支持场景。

**「社区讨论」** 有评论者表示自己一贯推荐使用浏览器版而非安装客户端，认为虽非万无一失但风险更低；另一名用户则希望商业远程桌面软件能像 SSH 区分客户端与服务端那样，提供“只能对外提供支持、不能被他人接入”的纯客户端安装选项。还有人注意到 TeamViewer 股价在法兰克福交易所当日反而上涨 1.45%，猜测负面消息已被市场消化。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.teamviewer.com/en/resources/trust-center/security-bulletins/tv-2026-1017/">TV-2026-1017 - TeamViewer</a></li>
<li><a href="https://cyberstack.org/n/teamviewer-tv-2026-1017-cve-2026-125690-critical-rce-chain-15-84-7-20261207">TeamViewer TV-2026-1017: critical vulnerability chain in ...</a></li>
<li><a href="https://computingforgeeks.com/teamviewer-cve-2026-125690/">TeamViewer CVE-2026-125690: Check and Update on Linux and ...</a></li>

</ul>
</details>

**标签**: `#security`, `#vulnerability`, `#remote-access`, `#TeamViewer`, `#patching`

---

<a id="item-tech-news-3"></a>
### [研究者披露 Zoom 自定义视频编解码器零日 RCE 漏洞](https://mrbruh.com/zoom/) ⭐️ 8.0/10

一名安全研究者发布第一手技术文章，称其在 Zoom 的自定义视频编解码器中发现了零日远程代码执行（RCE）漏洞，并记录了逆向分析与漏洞挖掘过程。该文于 2026 年 12 月 8 日出现在 Hacker News 上，但现有材料未提供漏洞编号、受影响版本、利用条件或 Zoom 的修复与披露状态，因此尚不能确认该漏洞是否已被修复或公开披露。

hackernews · mtlynch · 12月8日 01:32 · [社区讨论](https://news.ycombinator.com/item?id=50803168)

**「背景」** Zoom 长期在本地安装客户端，并曾因安装本地 Web 服务器以绕过操作系统安全提示而受到批评；社区评论提到，2019 年就有用户因此取消订阅。另有用户报告，Zoom 安装的每小时更新计划任务会在其他账户登录时运行，并曾干扰在线监考软件。这些既有做法构成了理解本次自定义视频编解码器漏洞研究的前提。

**「影响与关注点」** 若该漏洞属实，使用 Zoom 客户端处理视频流的用户可能面临远程代码执行风险，具体受影响版本和触发条件需以研究者的技术细节及厂商公告为准。在官方修复信息明确前，用户可关注 Zoom 的安全公告，并评估是否改用浏览器版以缩小本地攻击面。

**「社区讨论」** 评论者 jwr 表示，2019 年因 Zoom 在本地安装 Web 服务器以绕过系统安全提示而取消订阅，此后只在浏览器中使用视频会议以减小攻击面。另一位评论者 albert\_e 称，非管理员用户参加一次 Zoom 通话后，Zoom 安装了每小时运行的更新计划任务，导致另一账户在在线监考考试中因检测到未授权程序而被中断。这些均为个人经历陈述，未经独立核实。

**标签**: `#security`, `#vulnerability-research`, `#zoom`, `#video-codecs`, `#reverse-engineering`

---

<a id="item-tech-news-4"></a>
### [英伟达、微软、OpenAI 与 Notion 组建智能体互操作联盟](https://www.bloomberg.com/news/articles/2026-12-07/nvidia-openai-microsoft-unite-to-make-ai-agents-more-useful) ⭐️ 8.0/10

12 月 7 日，英伟达、微软、OpenAI 与 Notion 宣布组建行业联盟，目标是让不同 AI 智能体跨平台共享数据与上下文。联盟由 Notion 发起并联系微软，英伟达和 OpenAI 随后加入，针对的是企业多步骤智能体工具彼此割裂、切换时需重复上传文档和指令的问题。联合公开信称，联盟将以 MCP、AGENTS.md、Agent Skills 及 Agent Plugins 等现有规范为起点，扩展并填补标准空白，并邀请其他厂商加入或通过标准 API 实现兼容。公开信同时明确，用户的对话历史、长期记忆及偏好等内部状态仍留在原平台，不作强制共享。

telegram · zaihuapd · 12月8日 02:11

**「背景」** 该联盟以 MCP、AGENTS.md、Agent Skills 和 Agent Plugins 等已有规范为起点，这些规范此前分别用于连接智能体与外部工具、描述项目级指令以及封装可复用的技能与插件。联盟的公开承诺名为“Interoperable Context”，目标是让用户在不同产品间迁移知识库、插件、技能、指令和生成产物，而不必重新训练新智能体。

**「影响与待观察」** 对使用多步骤智能体流程的企业而言，这一联盟若落地，可能减少在不同工具间迁移时重复提供文档和指令的工作；但当前信息仅来自联合公开信，具体标准草案、兼容实现和时间表尚未公布。厂商需关注后续是否会以标准 API 形式提供兼容路径，以及现有 MCP 等规范将被如何扩展。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://explainx.ai/blog/interoperable-context-openai-nvidia-microsoft-notion-portable-agent-skills-memory-december-2026">Interoperable Context: OpenAI, Nvidia, Microsoft, Notion ...</a></li>
<li><a href="https://aimagazine.com/artificial-intelligence-ai/articles/microsoft-nvidia-openai-interoperable-ai-agents">Microsoft, NVIDIA &amp; OpenAI: Interoperable AI Agents</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#interoperability standards`, `#MCP`, `#industry alliance`, `#enterprise AI`

---

<a id="item-tech-news-5"></a>
### [Linux 内核 4.11 起存在 TCP 端口劫持漏洞](https://www.openwall.com/lists/oss-security/2026/12/07/3) ⭐️ 7.0/10

安全研究人员公开了一个 Linux 内核套接字绑定缺陷，允许非特权用户劫持其他服务正在监听的 TCP 端口，影响自 4.11 起的内核版本。攻击方式分两步：先绑定一个与受害者不冲突的套接字（例如在服务监听 0.0.0.0 的同一端口上绑定仅 IPv6 套接字），让内核记录该绑定；再绑定一个本应冲突的套接字，内核因前一次绑定而放行，攻击者由此在受害者的地址和端口上监听。该漏洞已有修复内核，但更新日志对此描述非常简略。

hackernews · acossta · 12月7日 21:06 · [社区讨论](https://news.ycombinator.com/item?id=50800677)

**「背景」** Linux 内核在程序绑定 TCP 端口时，会将新套接字与已占用该端口的每个套接字逐一比对，若判定冲突则拒绝绑定。CVE-2026-143532 的公开说明指出，该漏洞正是利用这一冲突检查的缺陷，使非特权用户能够接管其他用户监听在 0.0.0.0 上的 TCP 服务并读取其客户端数据。

**「影响与缓解」** 评论者指出实际利用存在前提：若合法服务支持 IPv6，或攻击者因端口已被占用以外的原因（如低于 1024 端口的权限检查）无法绑定，则不受影响。共享系统（如堡垒机、跳板机）在攻击者已获得 shell 后风险更明显，可用 auditd 规则监控此类绑定行为；运维人员应确认内核已包含修复。

**「社区讨论」** 有评论者认为这是“低垂的果实”，质疑此类缺陷为何长期未被发现；也有人指出反向场景同样成立——受害者仅监听 IPv6 的 \[::\]:port 时，攻击者可先用 AF\_INET 0.0.0.0:port 播种，再绑定双栈 \[::\]:port 实施劫持。另有用户表示已在不了解该漏洞的情况下升级到修复内核，并认为它不太可能成为初始攻击向量。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/07/3">oss-security - CVE - 2026 -143532: Linux TCP port hijack by...</a></li>

</ul>
</details>

**标签**: `#linux-kernel`, `#security-vulnerability`, `#networking`, `#tcp`, `#open-source`

---

<a id="item-tech-news-6"></a>
### [Cohere 发布开源权重语音识别模型 Transcribe 2](https://cohere.com/blog/transcribe-2) ⭐️ 7.0/10

Cohere 发布了 Transcribe 2 系列语音转文字模型，包含完整版和“Nano”两个版本，均采用 Apache 2.0 许可证。据 Simon Willison 的博文，完整版模型体积为 4.32GB，Nano 版为 933MB，两者在 Hugging Face OpenASR 排行榜上得分良好，Cohere 还提供了在线演示。模型本身不直接支持实时转写，Willison 借助 Claude Opus 5.5 构建了一个本地 Web 应用，通过检测音频中的短暂停顿、并持续重新处理最长 20 秒的片段来实现实时转写。

hackernews · handfuloflight · 12月7日 19:49 · [社区讨论](https://news.ycombinator.com/item?id=50799662)

**「背景」** Cohere 此前已通过 Audio Transcriptions 端点提供语音转写能力，而此次发布的 Transcribe 2 系列将模型权重以 Apache 2.0 许可开放，并同时提供完整版与 Nano 两个规格。据 Cohere 官方介绍，权重已上传至 Hugging Face，并强调发布首日即具备较广的生态兼容性。

**「实际影响」** 对需要本地部署或二次开发的团队而言，Transcribe 2 以 Apache 2.0 许可发布，完整模型约 4.32GB、Nano 约 933MB，可直接在自有硬件上运行并支持词级时间戳。但社区实测显示其优势并非普遍成立：一位用户用自行标注的警用/消防无线电录音测试，词错误率约为 Whisper large v3 的两倍，说明在特定音频域上选型前应先用自己的数据验证。

**「社区讨论」** 有用户称日常用 Cohere Transcribe 做听写，即使在快速低声说技术术语时准确率依然很高；另一位用户则警告这类模型可能“为榜单优化”，实际使用中会出现严重幻觉，仍不如四年前的 Whisper large v3。还有用户用自己手工标注的警用和消防无线电录音做测试，发现该模型的词错误率约为 Whisper large v3 的两倍，而后者本身约 10%。

<details><summary>参考链接</summary>
<ul>
<li>Cohere Transcribe 2: Open-Weight Speech Recognition | Cohere</li>
<li>Cohere Transcribe Speech Recognition Models | Cohere</li>
<li><a href="https://cohere.com/blog/transcribe-2">Cohere Transcribe 2 : Open -Weight Speech Recognition | Cohere</a></li>
<li><a href="https://huggingface.co/CohereLabs/cohere-transcribe-2.0">CohereLabs/ cohere - transcribe - 2 .0 · Hugging Face</a></li>
<li><a href="https://audiotale.net/articles/cohere-transcribe-2-open-apache-2-0-speech-model-4-39-english-wer-runs-on-vllm">Cohere Transcribe 2 : open Apache 2 .0 speech model, 4.39% English...</a></li>

</ul>
</details>

**标签**: `#speech-recognition`, `#open-weight-models`, `#asr`, `#cohere`, `#benchmarking`

---

<a id="item-tech-news-7"></a>
### [无网络也能通信：用 LoRa 为离网高山小屋搭建连接](https://www.jakobmaier.at/posts/off-grid-lora-in-the-alps/) ⭐️ 7.0/10

一篇技术实践文章记录了作者在离网高山小屋中使用 LoRa 提供通信连接的方案：将 LoRa 与 ESP32-C3 Super Mini 及一块小型 OLED 显示屏组合，实现数公里范围内的通信，并把数据发送到 MQTT broker 供仪表盘使用。文章发布在 Hacker News 后获得约 560 分和 187 条评论，讨论集中在 LoRaWAN、蜂窝覆盖和卫星替代方案上。需要说明的是，这是个人项目的经验分享，并非厂商发布或经过独立测量的产品能力。

hackernews · quintussss · 12月7日 10:46 · [社区讨论](https://news.ycombinator.com/item?id=50793627)

**「背景」** LoRa 是一种基于啁啾扩频（CSS）的远距离、低功耗无线调制技术，常被用于物联网设备传输小数据包，在乡村环境下通信距离可达约 15 公里，城市中约 2 至 5 公里。LoRaWAN 则是在 LoRa 物理层之上构建的网络协议，采用网关集中接收众多终端节点消息的星型架构，与点对点或网状组网方式不同。

**「对实践者的影响」** 对于考虑在无网络覆盖地区部署 LoRa 的实践者，社区讨论提供了两条可操作的替代或补充路径：一是使用 The Things Network 的 LoRaWAN 网关，依靠他人网关转发消息，有评论者称在慕尼黑周边曾收到仅由远处网关转发的消息；二是卫星方案，Lacuna Space 提供可由 LoRa 节点低功耗通信的卫星星座，有评论者称其开发套件能以每年数百美元的成本从全球任意地点发送数据。这些均为社区经验与厂商宣传，并非独立验证的覆盖或价格保证，实际部署前需自行核实覆盖范围与费用。

**「社区讨论」** 有评论者分享在慕尼黑周边使用 The Things Network 做 LoRaWAN 的经验，称在人口稠密地区仍会收到只经由远处网关转发的消息，并强调自己用的是 LoRaWAN 而非 mesh。另有人质疑：如果小屋与山下城镇有直视路径，蜂窝信号是否也可能覆盖，并回忆曾在偏远山区获得满格信号；也有人推荐 Lacuna Space 的低功耗卫星方案，称其开发套件可从全球任意地点发送数据，年费约数百美元。还有评论者对廉价 OLED 显示屏的可靠性表达了失望。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.semtech.com/lora/what-is-lora">LoRa PHY | Semtech - What Is Lora | Semtech</a></li>
<li><a href="https://www.youtube.com/watch?v=6WMzRrmMjQU">LoRa / LoRaWAN tutorial 2: What is LoRa and LoRaWAN - YouTube</a></li>
<li><a href="https://blog.paessler.com/what-is-lora-a-beginners-guide-part-1">What Is LoRa ? The Complete Beginner&#x27;s Guide to Long - Range IoT...</a></li>
<li><a href="https://lacuna-space.com/">Lacuna Space | Global Satellite IoT Connectivity</a></li>
<li><a href="https://www.eoportal.org/satellite-missions/lacuna-constellation">Lacuna Constellation - eoPortal Semtech Expands LoRaWAN Coverage to Satellite Connectivity ... Lacuna Space puts another IoT Gateway in space IoT Constellation Comparison, for UNISEC-Global #56 A Practical Guide to Using Lacuna Space - Grinn Global A Practical Guide to Using Lacuna Space - Part 2</a></li>
<li><a href="https://www.semtech.com/company/press/lacuna-and-semtech-expand-lorawan-coverage-through-iot-to-satellite-connectivity">Semtech Expands LoRaWAN Coverage to Satellite Connectivity ...</a></li>

</ul>
</details>

**标签**: `#LoRa`, `#off-grid networking`, `#wireless communication`, `#IoT`, `#LoRaWAN`

---

<a id="item-tech-news-8"></a>
### [Alpöge 声称证明 ABC、Vojta 等数论猜想](https://twitter.com/__alpoge__/status/2130080183470411888) ⭐️ 7.0/10

有人在社交媒体上声称，Alpöge 已证明 ABC 猜想、Vojta 猜想以及其他若干重大数论猜想。该说法目前仅来自一条推文，没有提供论文、预印本或同行评审信息，因此无法核实证明是否成立。Hacker News 上的讨论主要围绕 AI 辅助数学研究展开，而非对证明本身的技术审查。

hackernews · magoghm · 12月7日 23:34 · [社区讨论](https://news.ycombinator.com/item?id=50802204)

**「背景」** 据 alphaXiv 的公告摘要，Levent Alpöge 与一位未具名合作者报告了 abc 猜想、Vojta 与 Bombieri–Lang 结果以及有效 Roth 和 Mordell 结果，并称在过程中大量使用了 Claude。此前，据 thehype.news 报道，Alpöge 已于 2026 年 11 月 20 日声称借助 Claude 证明了黎曼猜想；维基百科条目则称其原始证明约含 1700 万行代码，Anthropic 研究员 Luke Sernau 于 2026 年 11 月 25 日发布了约 30 万行的精简版本。这些均为公告或报道层面的说法，尚不构成经同行评审确认的证明。

**「影响」** 目前尚无独立验证，因此对研究者的直接后果是：在同行评审或 Lean 形式化检查确认之前，不应把 ABC、Vojta 等猜想视为已解决，也不宜据此调整依赖这些猜想的研究路线。外部资料显示，Alpöge 此前关于黎曼猜想的证明同样以 Anthropic 内部版 Claude 辅助完成，而相关报道强调“声称”与“在 Lean 中验证”之间存在关键差距。

**「社区讨论」** 有评论者认为，Anthropic 现有模型在数学能力上出现了明显跃升，并推测再经过几代模型，许多重要问题都可能被证明；也有人指出，个别数学家因能使用比公众领先数月的模型而获得远超同行的产出效率。另有评论者强调，Vojta 猜想若被证明将非常令人震惊，因为它是能推出众多著名猜想的“数论猜想之巅”之一。这些均为个人观点，不构成对证明真实性的验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Alp%C3%B6ge&#x27;s_proof_of_the_Riemann_hypothesis">Alpöge &#x27;s proof of the Riemann hypothesis - Wikipedia</a></li>
<li><a href="https://www.alphaxiv.org/abs/2612.abc-vojta-announced-results">abc and Vojta conjectures : announced results and Lean... | alphaXiv</a></li>
<li><a href="https://thehype.news/riemann-hypothesis-proof-claude/">Riemann Hypothesis Proof Claimed With Claude: What We Know</a></li>
<li><a href="https://en.wikipedia.org/wiki/Alp%C3%B6ge&#x27;s_proof_of_the_Riemann_hypothesis">Alpöge&#x27;s proof of the Riemann hypothesis - Wikipedia</a></li>
<li><a href="https://www.promptzone.com/mauricio_hassan/levent-alpoges-abc-conjecture-claim-claude-lean-and-the-verified-proof-gap-3n29">Levent Alpöge&#x27;s abc Conjecture Claim: Claude, Lean, and the ...</a></li>

</ul>
</details>

**标签**: `#mathematics`, `#number-theory`, `#AI-assisted-research`, `#LLMs`, `#research-claims`

---

<a id="item-tech-news-9"></a>
### [GitHub 向所有 Copilot 套餐开放 Fusion 模型路由](https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/) ⭐️ 7.0/10

GitHub 宣布 Copilot Fusion 向所有 Copilot 套餐正式开放，该功能会按每轮任务自动选择模型，并提供三档强度。GitHub 称 Fusion Max 在 Artificial Analysis 编程智能体指数中排名第一，单任务成本约为 Claude Code 搭配 Opus 5.5 的三分之一。费用按所用模型的标准费率计算，付费套餐在 2026 年底前享受七折优惠。上述排名与成本对比均为 GitHub 的声明，来源内容未提供独立验证或具体技术细节。

telegram · zaihuapd · 12月8日 00:23

**「背景」** GitHub 此前已在 2026 年 10 月 28 日发布 Copilot Fusion，让开发者不再为每项任务手动挑选模型，而是由 Copilot 自动路由和编排所用模型，同期还以实验预览形式支持本地模型的智能路由。此次变化在于 Fusion 从可选功能扩展为向所有 Copilot 套餐正式开放，并划分三档强度。

**「对开发者的影响」** 对使用 Copilot 的开发者而言，Fusion 按每轮任务自动选模型并分三档强度，意味着无需手动切换模型即可在成本与能力间取舍；付费套餐在 2026 年底前按所用模型标准费率打七折，实际支出取决于路由选中的模型。GitHub 所称的排名第一与“约为 Claude Code 搭配 Opus 5.5 三分之一”的单任务成本均为厂商自报，尚无独立验证，团队在据此调整预算或工具选型前应自行实测。

<details><summary>参考链接</summary>
<ul>
<li>GitHub Copilot Fusion now supports selection of local models - GitHub Changelog</li>
<li>Route and orchestrate models with GitHub Copilot Fusion - GitHub Changelog</li>

</ul>
</details>

**标签**: `#GitHub Copilot`, `#模型路由`, `#AI 编程智能体`, `#开发者工具`

---

<a id="item-tech-news-10"></a>
### [阿里巴巴发布视频生成模型 HappyWan，单次最长 45 秒](https://www.happywan.cn/) ⭐️ 7.0/10

阿里巴巴发布新一代视频生成模型 HappyWan，接入方称其单次最长可生成 45 秒连续视频，并最多支持 70 个参考输入，包括 50 张图片、10 段视频和 10 段音频。视频输出支持 480P、720P 和 1080P 三档分辨率。上述能力目前仅来自接入方的说法，来源未提供技术细节、基准测试结果、模型开放方式或独立验证。

telegram · zaihuapd · 12月8日 01:11

**「背景」** HappyWan 是阿里巴巴推出的参考视频生成模型，支持文生视频、图生视频（首帧/尾帧/首尾帧）、参考生视频和视频续写等多种模式，输出分辨率覆盖 480P、720P 和 1080P，单次最长可生成 45 秒视频。据第三方介绍，该模型由 HappyHorse 与 Wan 团队合作开发。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.alibabacloud.com/help/en/model-studio/happywan">Alibaba Cloud Model Studio:happywan</a></li>
<li><a href="https://help.aliyun.com/en/model-studio/happywan">happywan model information-Alibaba Cloud Model Studio (Model ...</a></li>
<li><a href="https://happy-wan.ai/">HappyWan AI: Alibaba&#x27;s New Video Model, API &amp; Release Date</a></li>

</ul>
</details>

**标签**: `#video generation`, `#generative AI`, `#Alibaba`, `#multimodal models`, `#model release`

---

<a id="item-tech-news-11"></a>
### [Anthropic 试验：社科研究者用 Claude Code 后新项目多 14%，论文产出未明显增加](https://www.anthropic.com/research/social-science-rct) ⭐️ 7.0/10

Anthropic 于 12 月 7 日公布一项随机对照试验：自今年 3 月起，向 400 名此前未使用过编程智能体的社会科学研究者免费提供两个月 Claude Code。六个月后，实验组新启动的实证项目比对照组多 14%，但提交或公开的论文数量没有显著增加，论文质量评分与对照组相当。免费期结束后，31% 的实验组参与者付费订阅 Claude Max，对照组为 14%。研究者指出，数据可得性和写作才是主要瓶颈。

telegram · zaihuapd · 12月8日 05:07

**「背景」** 这项试验针对的是此前从未使用过编程智能体的社会科学研究者，Anthropic 于 2026 年 3 月起向他们免费提供两个月的 Claude Code，并在六个月后与对照组比较项目启动和论文产出。其设计前提是：编程智能体可能加快实证研究中的数据处理与代码编写环节，但研究产出还受数据可得性和写作等环节制约。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/research/social-science-rct">Can coding agents accelerate social science ? \ Anthropic</a></li>
<li><a href="https://www.haiai123.com/en/hot/12397">Anthropic trial : Claude Code led researchers to start more projects ...</a></li>

</ul>
</details>

**标签**: `#AI coding agents`, `#Claude Code`, `#empirical study`, `#AI adoption`, `#research productivity`

---

<a id="item-tech-news-12"></a>
### [微软基于千问 3.5 发布 Sico-GUI 本地安卓操作模型](https://www.ithome.com/1/038/385.htm) ⭐️ 7.0/10

微软于当地时间 12 月 5 日发布本地 AI 模型系列 Sico-GUI，可截屏识别安卓界面并按指令点击、滑动或输入，替用户操作安卓应用。该系列提供 8 亿至 90 亿参数四种规格，基于阿里千问 3.5 开发，而非微软自家 Phi 系列。在 AndroidWorld 的 116 项任务测试中，最大模型完成 61.5%，最小模型仅 29%。四款模型以 MIT 协议在 Hugging Face 免费开放下载，但需额外配置才能在真机运行。

telegram · zaihuapd · 12月8日 06:05

**「背景」** AndroidWorld 是一个包含 116 项任务的安卓智能体基准测试，用于衡量模型在真实应用界面中完成点击、滑动、输入等操作的能力。据基准榜单页面显示，微软此次发布的四个规格模型均是在千问 3.5 基础上微调，并在全部四个尺寸上超过了各自的原始千问 3.5 模型；测试采用与 MobileWorld 相同的 General-E2E 设置，每个检查点平均运行 3 次。Hugging Face 上的模型说明还指出，要在安卓真机或模拟器上端到端运行，需借助 Sico-GUI harness 完成 ADB 配置、动作执行和逐步循环。

**「影响与限制」** 对开发者而言，MIT 协议和 Hugging Face 开放权重意味着可直接下载并集成这些 GUI 代理模型，但真机部署仍需额外配置，并非开箱即用。61.5%的 AndroidWorld 成绩来自单一报告，实际应用中的稳定性尚待独立验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://benchlm.ai/benchmarks/androidworld">AndroidWorld Leaderboard &amp; Scores — December 2026</a></li>
<li><a href="https://huggingface.co/microsoft/Sico-GUI-0.8B/blob/main/README.md">README.md · microsoft/Sico-GUI-0.8B at main - Hugging Face</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#on-device models`, `#open source`, `#Android`, `#Qwen`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美联储加息在即，后续决策更难](https://www.cnbc.com/2026/12/07/fed-rate-hike-december-2026-outlook.html) ⭐️ 8.0/10

据 CNBC 报道，市场已完全消化美联储本周加息 25 个基点的预期，基准利率将升至 4%至 4.25%区间；但 11 月非农就业减少 6000 人、9 月和 10 月数据合计下修 7.8 万人，使后续是否继续加息出现分歧。

rss · CNBC Finance · 12月7日 20:42

**「背景」** 美联储的通胀目标是 2%，而其偏好的通胀指标 10 月仍为 3.8%；同时 11 月失业率降至 4%，部分原因是劳动力减少 17.8 万人，就业与通胀信号相互矛盾。

**「影响」** 若美联储继续收紧政策，房贷等与基准利率挂钩的借贷成本可能进一步上升，而就业走弱会让依赖工资收入的家庭承受更大压力。

**标签**: `#Federal Reserve`, `#monetary policy`, `#interest rates`, `#labor market`, `#inflation`

---

<a id="item-finance-news-2"></a>
### [教育部要求扩大 2027 届硕士招生规模](https://m.bjnews.com.cn/detail/1796627789168006.html) ⭐️ 7.0/10

教育部印发《关于做好 2027 届全国普通高校毕业生就业工作的通知》，要求扩大硕士研究生招生规模，并做好专升本和第二学士学位招录工作。通知还要求加大人工智能“微专业”和职业能力培训课程布点，并评估人工智能对不同行业及学科专业毕业生就业的影响。

telegram · zaihuapd · 12月7日 14:08

**「背景」** 该通知为 2027 届高校毕业生就业工作设定了时间节点：硕士研究生笔试成绩 1 月底前发布，专升本考试 4 月底前完成，第二学士学位招录 7 月底前完成。

**「影响」** 扩大硕士招生意味着更多 2027 届本科毕业生可继续升学，从而推迟进入就业市场；具体扩招人数尚未在通知中披露。

**标签**: `#education policy`, `#graduate employment`, `#China`, `#higher education enrollment`, `#AI labor impact`

---

## 校招岗位

<a id="item-campus-jobs-1"></a>
### [小米汽车南京 AI Agent 开发工程师本科可投](https://www.nowcoder.com/jobs/detail/459528) ⭐️ 9.0/10

小米集团在南京招聘「AI Agent 开发工程师-汽车」，学历要求标注为学历不限，岗位要求中写明本科以上学历，届别为毕业不限，薪资面议。该岗位与本科软件工程学生冲击 AI Agent 方向高度匹配：职责直接涵盖工具/插件（Tooling）能力、函数调用与工作流编排、Agent 评测与可观测（自动化 Case/Eval、日志追踪、调用成本与质量监控）等核心 Agent 工程内容。要求方面，需掌握 Python 或 TypeScript/Node.js 并能用 FastAPI/Express 落地服务，具备前端（React/Next.js/Vue）或后端（API 设计、鉴权、日志、监控）Web 能力之一，并了解 Prompt 设计、函数调用/工具使用、上下文管理、流式响应等 LLM 基础能力。此外还涉及大模型训练框架（Megatron-LM/Deepspeed）与训练推理加速、模型量化、端侧落地，训练经验为优先项而非硬性门槛。

nowcoder · 小米集团 · 8月12日 06:34

**「投递方式」** 可通过牛客网岗位页面投递：https://www.nowcoder.com/jobs/detail/459528。来源未提供截止日期与具体招聘流程信息。

**标签**: `#agent`, `#llm`, `#本科可投`, `#学历不限`, `#工具调用`, `#工作流编排`

---