---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25
lang: zh
---

> 从 32 条内容中筛选出 8 条重要资讯。

---

**科技新闻**
1. [上游 anacron 自 2025 年 12 月起被植入后门](#item-tech-news-1) ⭐️ 9.0/10
2. [研究人员披露基于 TLS 漏洞的完整零点击 AirDrop 攻击链](#item-tech-news-2) ⭐️ 8.0/10
3. [黄仁勋称英伟达将转型为前沿 AI 模型公司](#item-tech-news-3) ⭐️ 7.0/10
4. [Janus 微珠技术或可一小时检测四种疾病](#item-tech-news-4) ⭐️ 7.0/10
5. [Arm Hackintosh 跑通 AMD RDNA3 的自定义 Metal 驱动](#item-tech-news-5) ⭐️ 7.0/10
6. [荷兰法院命令 Meta 停售智能眼镜](#item-tech-news-6) ⭐️ 7.0/10
7. [腾讯混元开源 Hy4.1 flash：220B 参数、1M 上下文](#item-tech-news-7) ⭐️ 7.0/10
8. [ZeroTier 披露未授权访问，建议用户重建网络](#item-tech-news-8) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [上游 anacron 自 2025 年 12 月起被植入后门](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 9.0/10

谷歌安全团队在审计 Debian 软件包时发现，上游 anacron 自 2025 年 12 月起被植入后门，影响 2.3-46 至 2.3-53 版本，攻击者可借此以 root 权限运行特定的 4 KB 载荷。后门藏在一项错误修复代码中，载荷内容未知，推测用于加载更多代码；团队已在本地验证后门可用，并于 12 月 23 日通报 Debian。

hackernews · amlweems · 12月24日 19:48 · [社区讨论](https://news.ycombinator.com/item?id=51041924)

**「背景」** anacron 是用于在系统未持续运行时补跑定时任务的工具，常见于桌面和笔记本环境。谷歌安全团队在审计 Debian 软件包时发现，上游 anacron 自 2025 年 12 月起被植入后门，影响 2.3-46 至 2.3-53 版本，并已于 12 月 23 日通报 Debian。

**「影响范围」** 据社区评论，Debian 稳定版未受影响（trixie 仅为 2.3-43），但 Ubuntu 26.10 和 Kali Linux 均发布了受影响版本，且 Ubuntu 26.10 桌面版默认安装 anacron。由于载荷从 /tmp 读取，攻击者至少需要具备写入该目录的能力，因此该后门本身表现为本地提权。

**「社区讨论」** 有评论质疑为何这样一个对老旧稳定软件包的大幅改动会被合并，怀疑审核流于形式。另有评论指出，仅按 4096 字节搜索 /tmp 无法发现已执行过的载荷，因为 anacron 会向文件追加邮件头使其增至约 4300 字节，并给出了基于 Message-ID 的 grep 检测方法。

<details><summary>参考链接</summary>
<ul>
<li>oss-security - backdoor in upstream anacron since Dec 2025</li>
<li>Google Security have reported on a backdoor in the anacron package in Debian, which would execute a file as root.</li>

</ul>
</details>

**标签**: `#supply-chain-security`, `#backdoor`, `#open-source`, `#linux-packaging`, `#vulnerability`

---

<a id="item-tech-news-2"></a>
### [研究人员披露基于 TLS 漏洞的完整零点击 AirDrop 攻击链](https://calif.io/research/airdrop) ⭐️ 8.0/10

安全研究人员发布了一份技术报告，描述了一条完整的零点击 AirDrop 攻击链，其起点是一个 TLS 漏洞。报告称，攻击者可以伪造 AirDrop 身份，使文件传输请求看起来来自用户自己的设备或联系人，并结合 iOS PDF 查看器漏洞实现利用。报告还提到，开启 Lockdown Mode 后设备不会自动接收文件，而是先询问用户，但伪造身份仍然有效。

hackernews · tech234a · 12月24日 21:42 · [社区讨论](https://news.ycombinator.com/item?id=51043148)

**「背景」** 该研究将 AirDrop 的 TLS 缺陷与 PDF 查看器漏洞、沙箱逃逸和内核漏洞串联成五阶段利用链：TLS 缺陷使攻击设备能够冒充手机所有者，从而让 AirDrop 接受并打开 PDF。社区讨论指出，主要被利用的缺陷位于开源软件 BoringSSL 中，并质疑 iOS 的 PDF 查看器为何反复成为此类攻击的入口。

**「影响与防护」** 对 iOS 用户而言，这条攻击链的关键风险在于 AirDrop 的自动接收行为与伪造身份相结合，使攻击者无需用户点击即可投递文件；开启 Lockdown Mode 可阻止自动接收，但不能消除身份伪造。报告同时提到研究人员持有三个关键 iOS 漏洞（包括一个沙箱逃逸），但现有材料未说明这些漏洞是否已向 Apple 披露。

**「社区讨论」** 有评论者质疑 iOS 为何反复受到 PDF 查看器类漏洞影响，并认为该查看器或相关库应被放入沙箱；另一名评论者指出这类 PDF 漏洞并非 iOS 独有，但 AirDrop 漏洞与 PDF 漏洞的组合尤其危险。还有评论者关注研究人员持有的三个关键 iOS 漏洞是否已向 Apple 披露，以及是否会等到被国家行为体利用后才公开。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://calif.io/research/airdrop">A full 0 - click AirDrop chain from a TLS bug , plus a second attack...</a></li>
<li><a href="https://news.ycombinator.com/item?id=51043148">A full 0 - click AirDrop chain from a TLS bug | Hacker News</a></li>

</ul>
</details>

**标签**: `#security`, `#vulnerability-research`, `#AirDrop`, `#iOS`, `#TLS`

---

<a id="item-tech-news-3"></a>
### [黄仁勋称英伟达将转型为前沿 AI 模型公司](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda) ⭐️ 7.0/10

据 VectorWire 报道，英伟达 CEO 黄仁勋表示公司将定位为前沿 AI 模型提供商，并释放出从出售芯片转向出租芯片的信号。报道引述其说法称，在存在终端用途疑问的地方，英伟达将保留对技术的所有权，而非直接出售产品。该报道未给出具体模型名称、发布时间或性能数据，因此“前沿 AI 模型公司”的定位目前只是表态，尚无已交付能力佐证。

hackernews · theanonymousone · 12月24日 11:33 · [社区讨论](https://news.ycombinator.com/item?id=51036170)

**「背景」** 黄仁勋在 No Priors 播客中表示，在存在供应链疑问的环节，英伟达将保留芯片所有权并出租硬件，以便在整个生命周期内进行监控。这一表态出现在他复职后的首次采访中，与英伟达长期以销售 GPU 为主的模式形成对比。

**「对客户与生态的影响」** 若英伟达同时做模型并出租算力，它将与 OpenAI、Anthropic 等既有大客户形成直接竞争，这些客户也可能因此加快自研 GPU 和 ASIC。对机器人等场景，评论者指出工厂更倾向本地推理，以满足延迟、安全和断网连续性要求，这可能限制纯云端租赁模式的适用范围。

**「社区讨论」** 有评论者认为，黄仁勋是在借芯片追踪与监管需求，把硬件销售转为订阅式的硬件即服务，并称这是把不利局面转为增长引擎的做法。也有人质疑英伟达能否吸引训练前沿模型所需的人才，认为 OpenAI 和 Anthropic 已聚集了相关研究者，而英伟达的文化未必匹配。

<details><summary>参考链接</summary>
<ul>
<li>Huang: Nvidia Will Now Be a Frontier AI Model Company — Vector Wire</li>
<li>Jensen Huang: Nvidia to Rent AI Chips &amp; Push Frontier Models</li>
<li>Jensen Huang says Nvidia will now be a frontier AI model company | Tech Bytes</li>

</ul>
</details>

**标签**: `#Nvidia`, `#AI industry`, `#hardware-as-a-service`, `#robotics`, `#business strategy`

---

<a id="item-tech-news-4"></a>
### [Janus 微珠技术或可一小时检测四种疾病](https://conductorshare.nd.edu/news/new-technology-can-diagnose-four-deadly-diseases-in-an-hour/) ⭐️ 7.0/10

圣母大学的一篇新闻稿介绍了一种基于 Janus 微珠的胞外体检测技术，称其可从少量血液样本中在大约一小时内诊断四种疾病。据评论者链接的原始研究，该方法利用单侧镀金属的荧光微珠：微珠与胞外体结合后旋转变慢，从而通过布朗运动变化进行检测。目前证据仅为研究阶段结果，尚无临床验证、部署或性能数据，标题中的“四种致命疾病、一小时”属于宣传性表述。

hackernews · giuliomagnifico · 12月24日 10:20 · [社区讨论](https://news.ycombinator.com/item?id=51035653)

**「技术背景」** 该技术基于 Janus 微球：微球一侧镀金属并带荧光，只有金属面背向探测器时才可见。微球与囊泡结合后尺寸增大，布朗旋转引起的闪烁频率随之改变，而较小的蛋白质不产生信号，从而实现无需分离的选择性检测。

**「社区讨论」** 有评论者认为该技术本身是合理的，并指出微珠应能选择性结合目标胞外体；也有人质疑阿尔茨海默病的检测，因为其病因尚未明确。另有评论者将采血量视为次要问题，认为更大的样本量若能提高准确性可以接受，同时有人以“Theranos 2.0”表达对宣传口径的怀疑。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC13595086/">Rapid and sensitive detection of cancer-derived small ...</a></li>

</ul>
</details>

**标签**: `#biosensing`, `#diagnostics`, `#research`, `#hardware`, `#science-communication`

---

<a id="item-tech-news-5"></a>
### [Arm Hackintosh 跑通 AMD RDNA3 的自定义 Metal 驱动](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 7.0/10

Jeff Geerling 记录了自己让一台 Arm 架构 Hackintosh 运行起来的过程，其中使用了为 AMD RDNA3 GPU 编写的自定义 Metal 驱动。由于 Metal 的内部机制并未公开，为 GPU 编写驱动本身就很困难，这一组合因此显得少见。该成果属于爱好者层面的动手项目，而非已发布的产品或经过独立验证的通用方案。

hackernews · trollied · 12月24日 15:42 · [社区讨论](https://news.ycombinator.com/item?id=51039008)

**「背景」** Metal 是 macOS 的图形与计算 API，但苹果并未公开其面向 GPU 驱动作者的完整规范，因此为 AMD 显卡编写原生 Metal 驱动需要大量逆向与试验。Jeff Geerling 此前已尝试在 Arm 平台上运行 macOS，这次借助具备 PCIe 插槽的工作站，为 AMD RDNA3 显卡实现了原生 Arm Metal 驱动。

**「社区讨论」** 有评论者指出 Metal 相当复杂且没有面向 GPU 驱动作者的规范，并建议用其 metal2vulkan 项目中的一致性测试套件来验证该驱动。另有评论者回忆了早年用 Hackintosh 开发 iOS 应用的经历，认为这类项目依赖论坛社区中技术能力很强的贡献者。

<details><summary>参考链接</summary>
<ul>
<li>An Arm Hackintosh with a Metal driver for AMD RDNA3 GPUs - Jeff Geerling</li>

</ul>
</details>

**标签**: `#hackintosh`, `#metal`, `#amd-rdna3`, `#gpu-drivers`, `#arm`

---

<a id="item-tech-news-6"></a>
### [荷兰法院命令 Meta 停售智能眼镜](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 7.0/10

荷兰一家法院已命令 Meta 停止在荷兰销售其智能眼镜。法院在裁决中认为，消费者日常佩戴 Meta 眼镜会使旁观者不得不判断眼前看似普通的眼镜是否实为 Meta 眼镜，并检查能否辨认出 LED 指示灯，以确认自己是否正被拍摄。该命令针对的是销售行为，而非仅限特定使用场景。

hackernews · jacquesm · 12月24日 11:23 · [社区讨论](https://news.ycombinator.com/item?id=51036098)

**「背景」** 荷兰法院此次裁定针对的是 Meta 内置摄像头的智能眼镜，核心争议在于佩戴者拍摄时旁观者难以辨认设备并判断自己是否被录制。荷兰现行刑法已对秘密拍摄他人及未经同意传播影像设有规定，法院的禁令正是在这一既有法律框架下作出的。

**「影响」** 对 Meta 而言，该裁决意味着其智能眼镜在荷兰的销售渠道面临直接限制；对佩戴者和旁观者而言，争议焦点在于可穿戴摄像头是否把识别和同意负担转移给了周围人。

**「社区讨论」** 有评论者援引荷兰刑法条款（Art. 139a–b、441b）称，在公共场所用隐蔽摄像头秘密拍摄陌生人已属违法，未经同意发布相关内容还会带来民事责任。另有评论者质疑，商店等场所本就在拍摄，为何只针对智能眼镜；也有人指出诉讼对象除 Meta 外还包括眼镜品牌 Luxottica，而 Ray-Ban 品牌在讨论中很少被提及。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/24/dutch-court-meta-halt-sales-smart-glasses-netherlands.html">Dutch court orders Meta to halt sales of smart glasses in ...</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/24/netherlands-dutch-court-bans-meta-smart-glasses-sales-privacy-concerns">Dutch court bans sale of Meta smart glasses over personal ...</a></li>
<li><a href="https://www.aljazeera.com/news/2026/12/24/dutch-court-orders-meta-to-halt-sales-of-smart-glasses-over-privacy-fears">Dutch court orders Meta to halt sales of smart glasses over ...</a></li>

</ul>
</details>

**标签**: `#privacy`, `#wearables`, `#regulation`, `#Meta`, `#computer vision`

---

<a id="item-tech-news-7"></a>
### [腾讯混元开源 Hy4.1 flash：220B 参数、1M 上下文](https://mp.weixin.qq.com/s?src=11&amp;amp;timestamp=1798096080&amp;amp;ver=7167) ⭐️ 7.0/10

腾讯 Hy 团队于 12 月 24 日发布并开源 Hy4.1 flash，主打办公、前端开发与电脑操作能力。该模型总参数 2200 亿、每个 token 仅激活 120 亿，支持图文输入和 100 万 token 上下文，定价与 Hy4 flash 持平。官方称其在 OSWorld 2.1 上的任务成功率为 74.9%，较 Hy4 flash 提升 6.8 个百分点；旗舰 Hy4 同步更新，减少过度思考、更省 token，价格不变。上述性能数据来自厂商公告，尚无独立验证或方法说明。

telegram · zaihuapd · 12月24日 07:34

**「背景」** Hy4.1 flash 是腾讯混元 Hy4 flash 的后续版本。公开仓库显示，Hy4 flash 同样采用 220B 总参数（含 64B Engram 参数）、每 token 激活 12B 的混合专家架构，支持图文输入和 100 万 token 上下文；此次 Hy4.1 flash 保持这些规格，并宣称将 OSWorld 2.1 任务成功率提升至 74.9%。

**「对使用者的影响」** 对需要长上下文和电脑操作代理的开发者而言，Hy4.1 flash 以与上一代相同的价格提供 100 万 token 上下文和更高的 OSWorld 2.1 成绩，可作为成本敏感场景的候选；但该成绩未经第三方复现，实际部署前宜自行评测。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/Tencent-Hunyuan/Hy4.1-flash">GitHub - Tencent-Hunyuan/Hy4.1-flash</a></li>
<li><a href="https://github.com/Tencent-Hunyuan/Hy4-flash">GitHub - Tencent-Hunyuan/Hy4-flash</a></li>

</ul>
</details>

**标签**: `#open-source models`, `#LLM release`, `#computer-use agents`, `#model efficiency`, `#benchmarks`

---

<a id="item-tech-news-8"></a>
### [ZeroTier 披露未授权访问，建议用户重建网络](https://status.zerotier.com/posts/details/PEAUZTB) ⭐️ 7.0/10

ZeroTier 称于 2026 年 12 月 21 日发现系统遭未授权访问，初步认定访问发生在 12 月 18 日至 22 日，涉及内部网络、数据库和有限的账单数据，代码仓库也可能受影响。公司表示攻击者可能接触过托管控制器密钥，借此可篡改用户网络配置，但无法确认密钥是否被访问，也没有证据显示发生过篡改。ZeroTier 建议用户新建网络并迁移设备、重置多因素认证，并留意账户异常。

telegram · zaihuapd · 12月25日 04:13

**「背景」** ZeroTier 的托管控制器密钥用于管理用户网络配置，若被获取，攻击者可能修改配置并将未授权设备加入网络。此次披露称攻击者可能接触过这些密钥，但无法确认是否实际访问，也没有证据显示发生过篡改。

**「对用户的影响」** 由于托管控制器密钥可能被接触，依赖 ZeroTier 托管控制器的用户应按建议新建网络并迁移设备，而不是继续沿用现有网络配置；同时应重置多因素认证并检查账户异常。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://forum.mikrotik.com/t/urgent-zerotier-security-incident-dec-18-22-2026-check-your-routeros-zerotier-networks/275278">URGENT! ZeroTier security incident (Dec 18-22, 2026): check ...</a></li>
<li><a href="https://threatcluster.io/cluster/zerotier-discloses-unauthorized-access-to-its-systems-may-ha-5fa32d72">ZeroTier discloses unauthorized access to its systems, may ...</a></li>

</ul>
</details>

**标签**: `#security`, `#ZeroTier`, `#networking`, `#incident-response`, `#open-source`

---