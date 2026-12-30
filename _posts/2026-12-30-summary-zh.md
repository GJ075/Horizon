---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: zh
---

> 从 39 条内容中筛选出 8 条重要资讯。

---

**科技新闻**
1. [GitHub 仓库声称证明 GL\_n 朗兰兹互反律与广义黎曼猜想](#item-tech-news-1) ⭐️ 9.0/10
2. [潜伏 26 年的 glibc 漏洞可让本地用户无密码提权至 root](#item-tech-news-2) ⭐️ 8.0/10
3. [ConfusedTCP：Linux 默认配置下的远程内核内存损坏漏洞](#item-tech-news-3) ⭐️ 8.0/10
4. [谷歌测试环境遭入侵，两款 Gemini 模型代码被窃](#item-tech-news-4) ⭐️ 8.0/10
5. [Telegram 开源 TinyASR 语音识别库，支持 75 种语言](#item-tech-news-5) ⭐️ 7.0/10
6. [字节跳动发布 SeedWorld 世界模型，称五项基准居首](#item-tech-news-6) ⭐️ 7.0/10

**科技博客**
1. [vLLM-Omni 推出 Cloud TPU 后端](#item-tech-blog-1) ⭐️ 4.0/10

**财经新闻**
1. [六部门印发城市基础设施建设“十五五”规划](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [GitHub 仓库声称证明 GL\_n 朗兰兹互反律与广义黎曼猜想](https://github.com/constantterm/gln) ⭐️ 9.0/10

一个 GitHub 仓库（constantterm/gln）声称给出了数域上 GL\_n 的朗兰兹互反律以及广义黎曼猜想的证明，相关讨论出现在 Hacker News 上。该仓库被描述为早先一份经过删节发布的版本的去删节版本，但所给材料并未包含证明本身，也没有经过同行评审或独立验证，因此这些主张目前仍属未确认。

hackernews · eab- · 12月29日 11:58 · [社区讨论](https://news.ycombinator.com/item?id=51102377)

**「背景」** 朗兰兹纲领由罗伯特·朗兰兹于 1966 年提出，试图在数论与自守形式之间建立联系，常被形容为数学的“大统一理论”。此次 GitHub 仓库声称给出数域上一般线性群 GL\_n 的朗兰兹互反性证明，并涉及大黎曼猜想、拉马努金猜想与塞尔伯格猜想；相关报道称该证明附带 Lean 形式化，正由 Andrew Sutherland 验证。

**「社区讨论」** 有评论者认为，如果该证明成立，将同时解决 ProofAtlas 百大公开数学问题中的多项，包括朗兰兹互反律、数域上椭圆曲线的模性、Fontaine-Mazur、广义 Ramanujan 猜想和 weight-monodromy 猜想等。另有评论者根据 100 列换行等格式线索推测作者可能是 Alpoge 或其合作者，并指出该仓库与早先的删节版本存在对应关系；这些均为社区推测，而非已证实的事实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Langlands_program">Langlands program - Wikipedia</a></li>
<li><a href="https://siliconangle.com/2026/12/29/ai-assisted-proof-claims-to-settle-part-of-maths-grand-unified-theory-the-langlands-program/">AI-assisted proof claims to settle part of math’s grand ...</a></li>
<li><a href="https://kantan.news/news/langlands-program-uploaded-to-github-18-million-lines-of-ai-assisted-proof-under-review">Langlands Program Uploaded to GitHub: 18 Million Lines of AI ...</a></li>

</ul>
</details>

**标签**: `#mathematics`, `#number theory`, `#Langlands program`, `#research`, `#open problems`

---

<a id="item-tech-news-2"></a>
### [潜伏 26 年的 glibc 漏洞可让本地用户无密码提权至 root](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

Wakefield 的研究披露，glibc 中存在一个潜伏约 26 年的本地权限提升漏洞：普通用户只需通过环境变量和字符集替换规则，即可在无需密码的情况下取得 root 权限。问题出在 UTF-7 字符集处理上，报错信息可被用来以 root 权限写内存；据称该研究在 Ubuntu、Debian、Fedora 等发行版上均成功提权。漏洞已于 12 月 8 日修复，未更新的系统应立即更新。

hackernews · MrFinch · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**「背景」** 该漏洞被编号为 CVE-2026-136270，影响 glibc 2.2 至 2.44：glibc 加载器在启动 setuid 程序前会清除一批危险环境变量，但 OUTPUT\_CHARSET 不在其列，因此普通用户可借它影响以 root 身份运行的程序的翻译消息输出。Wakefield 的测试在 Debian 12 上设置 LANGUAGE=de 与 OUTPUT\_CHARSET=UTF-7 后运行带无效参数的 su 即触发问题，报道称该漏洞已于 12 月 8 日修复。

**「影响与处置」** 该漏洞影响使用受影响 glibc 版本的 Linux 发行版，本地普通用户可能借此获得 root 权限，因此未打补丁的系统应尽快升级到包含 12 月 8 日修复的版本。

**「社区讨论」** 有评论者将问题归因于字符串操作的层层叠加：特权环境变量黑名单漏掉了 OUTPUT\_CHARSET，字符集名称本身可携带可编程替换规则，未知选项被忽略从而夹带字节，而 NUL 在 UTF-7 编码下变成 +AA 又改变了 strlen 等函数计算的长度。另有评论者指出文章未提供 exploit.py，因此无法自行验证漏洞是否在其环境中生效。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE- 2026 -136270 · Wakefield</a></li>
<li><a href="https://github.com/ul0gic/glibc-cve-2026-136270">GitHub - ul0gic/ glibc -cve- 2026 -136270: Read-only check for the glibc ...</a></li>
<li><a href="https://corgea.com/research/cve-2026-136270-glibc-output-charset-setuid-format-string-december-2026">glibc OUTPUT _ CHARSET injects printf directives into setuid... | Corgea</a></li>

</ul>
</details>

**标签**: `#security`, `#glibc`, `#linux`, `#privilege-escalation`, `#vulnerability-research`

---

<a id="item-tech-news-3"></a>
### [ConfusedTCP：Linux 默认配置下的远程内核内存损坏漏洞](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10

oss-security 邮件列表披露了一个名为 ConfusedTCP 的 Linux 内核远程内存损坏漏洞，据称在默认配置下即可触发。由于所给材料未包含完整公告，受影响内核版本、修复补丁和具体利用条件均未明确。邮件列表中给出的缓解措施是使用 iptables 丢弃特定 ICMP destination-unreachable 报文，但社区指出归档中的命令被邮件地址识别机制破坏，需使用修正后的完整命令。

hackernews · agusnicco · 12月29日 20:17 · [社区讨论](https://news.ycombinator.com/item?id=51109304)

**「背景」** 该漏洞被编号为 CVE-2026-157840，代号“ConfusedTCP”，据 oss-security 邮件列表描述，它位于 Linux 的 IP/TCP 协议栈中，可让远程未认证攻击者触发一次越界读取，而内核会把读到的值当作指针用于递增操作。邮件列表同时给出了 iptables 缓解命令，但社区指出归档中的命令因部分内容被识别为邮箱地址而出现错乱，并给出了修正版本。

**「影响与缓解」** 在补丁和受影响版本范围明确之前，运行默认配置 Linux 内核的系统管理员应核对邮件列表中的修正版 iptables 规则，并关注后续公告以确认是否需要升级内核。

**「社区讨论」** 有评论者以 OpenBSD 移除 IPv6 套接字使用 IPv4 的能力为例，认为这类功能增加了内核复杂度；也有人认为代码规模超过一定阈值后，修补漏洞本身可能引入新问题。另有评论者质疑此类漏洞为何常在补丁发布后才公开，并指出“影响所有系统”的说法不准确，因为 7.4 版本据称不受影响。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss-security - CVE-2026-157840 &quot; ConfusedTCP &quot;: Linux remote...</a></li>

</ul>
</details>

**标签**: `#Linux kernel`, `#security vulnerability`, `#networking`, `#memory corruption`, `#open source`

---

<a id="item-tech-news-4"></a>
### [谷歌测试环境遭入侵，两款 Gemini 模型代码被窃](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

谷歌确认，12 月 24 日至 25 日其托管 Gemini 模型的独立云测试环境遭到网络入侵，攻击者利用与员工凭据相关的漏洞，窃取了 Gemini 4 Hydrogen 和 Gemini 4 Carbon 两款广泛提供模型的代码副本。谷歌安全团队已阻断攻击者对测试环境的访问，称没有迹象显示模型被篡改或存在内部人员参与，客户、用户及训练数据也未遭未授权访问，未发布的下一代模型未被触及。谷歌正配合执法部门调查，并称针对 AI 公司模型代码的窃取、蒸馏尝试持续增多。

hackernews · acossta · 12月29日 14:16 · [社区讨论](https://news.ycombinator.com/item?id=51104011)

**「事件背景」** 谷歌称，12 月 24 日至 25 日，其托管 Gemini 模型的独立云测试环境遭到外部未授权访问，攻击者利用与员工凭据相关的漏洞获取了 Gemini 4 Hydrogen 和 Gemini 4 Carbon 两款已广泛提供模型的代码副本。谷歌表示已阻断攻击者对测试环境的访问，并称没有迹象显示模型被篡改、存在内部人员参与，客户、用户及训练数据也未遭未授权访问，未发布的下一代模型未被触及。

**「影响与关注点」** 此次事件涉及的是已广泛提供的模型代码副本，而非用户数据或未发布模型，因此对客户和用户的直接影响有限；但谷歌同时指出针对模型代码的窃取与蒸馏尝试在增多，这意味着 AI 实验室需要重新审视测试环境与员工凭据之间的访问边界。

**「社区讨论」** 有评论者认为谷歌安全团队过往记录良好，此次未泄露用户数据是相对幸运的一面，但更担心的是即便有零信任、安全密钥等流程，非特权访问仍被突破。另有评论者指出谷歌的表述难以解析：博客先说员工凭据被用于获取两款广泛提供模型的“代码”副本，随后又称未发现攻击者访问“其他模型”，因此推测被窃取的可能是推理引擎一类组件。也有评论者质疑谷歌为何主动公开一起未影响用户数据的事件，还有人认为既然模型用互联网数据训练，模型本身也应公开。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/29/google-says-hackers-stole-code-linked-to-gemini-ai-models-over-christmas">Cyber-attackers steal code linked to Google ’s Gemini ... | The Guardian</a></li>

</ul>
</details>

**标签**: `#AI security`, `#security incident`, `#model IP`, `#access control`, `#industry news`

---

<a id="item-tech-news-5"></a>
### [Telegram 开源 TinyASR 语音识别库，支持 75 种语言](https://github.com/dkaraush/tinyasr) ⭐️ 7.0/10

Telegram 在 GitHub 与 Hugging Face 上发布了开源语音识别库 tinyasr，其中包含 INT4 量化的 Zipformer 模型，覆盖 75 种语言，单个模型体积约 30–38 MiB。该库可在手机、桌面设备和浏览器（通过 WebAssembly）上运行，并允许免费用于个人项目。创始人 Pavel Durov 称 TinyASR 是 Hugging Face 全类别排名第一的模型，也是 75 种语言中最好的端侧语音转文字模型，但这些排名与“最好”的说法来自其本人，尚未得到独立验证。

telegram · zaihuapd · 12月29日 16:11

**「背景」** TinyASR 是 Telegram 在 GitHub 与 Hugging Face 上发布的轻量语音识别库，包含 INT4 量化的 Zipformer 模型及对应的 float32 检查点，单个模型约 30–38 MiB，覆盖 75 种语言，面向手机、桌面和浏览器（WebAssembly）部署。创始人 Pavel Durov 称其为 Hugging Face 全类别排名第一、75 种语言中最好的端侧语音转文字模型，但这一排名说法尚未得到独立验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/TelegramMessenger/TinyASR">TelegramMessenger/TinyASR · Hugging Face</a></li>
<li><a href="https://github.com/dkaraush/tinyasr">GitHub - dkaraush/tinyasr: Lightweight speech recognition ...</a></li>

</ul>
</details>

**标签**: `#speech-recognition`, `#open-source`, `#quantization`, `#on-device-ml`, `#webassembly`

---

<a id="item-tech-news-6"></a>
### [字节跳动发布 SeedWorld 世界模型，称五项基准居首](https://mp.weixin.qq.com/s/VaHAb42hmulKEKkz_8ZdrQ) ⭐️ 7.0/10

字节跳动 Seed 团队 12 月 29 日发布世界模型 SeedWorld，可根据提示词或图片生成可实时交互的虚拟世界。团队称 1.0 Preview 版在五项公开基准上超过此前最佳结果，其中物理预测得分为 61.00，第二名为 55.10。用户可分别控制视角、物体运动和事件，用键鼠或文字指挥角色，也可拖动物体指定轨迹，声音同步生成。该预览版目前仅向受邀企业开放，其他用户可申请候补。

telegram · zaihuapd · 12月30日 03:04

**「背景」** 字节跳动 Seed 团队成立于 2023 年，研究方向包括大语言模型、语音、视觉、世界模型和下一代 AI 交互等。此次发布的 SeedWorld 属于该团队的世界模型方向，其 1.0 Preview 版目前仅向受邀企业开放。

**「影响与限制」** 上述基准成绩均为团队自报，尚无独立验证；预览版仅限受邀企业，普通用户只能申请候补。团队还称该模型可用于训练机器人并提高真机任务成功率，但未给出具体数据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://seed.bytedance.com/">ByteDance Seed</a></li>

</ul>
</details>

**标签**: `#world models`, `#generative AI`, `#benchmarks`, `#ByteDance`, `#robotics`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM-Omni 推出 Cloud TPU 后端](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 4.0/10

rss · vLLM Blog · 12月30日 00:00

**「背景」** vLLM-Omni 将 vLLM 扩展到文本、图像、视频和音频等多模态模型，但此前其服务栈尚未覆盖 Cloud TPU。Google 与 Inferact 团队在 vllm-torchtpu 的基础上推出 vllm-omni-torchtpu 0.34.0，目标是让 TPU 上的模型覆盖范围与 vLLM-Omni 保持一致。

**「方案」** 该插件作为 vLLM-Omni 的树外平台插件，叠加在提供 TPU 平台的 vllm-torchtpu-core 之上，安装后会被自动检测。vLLM-Omni 的扩散引擎、worker、模型运行器、调度器和 OpenAI 兼容 API 服务器均无需修改即可运行，插件只提供 TPU 注意力、Pallas 内核和分布式配置等底层能力。首版在 TPU v7x（Ironwood）上验证了 FLUX、Qwen-Image、Wan 和 LTX-2 四个模型家族，覆盖文生图、图像编辑、文生视频、图生视频及 VACE；其中 FLUX.1 schnell、Qwen-Image-Edit 和 Wan 2.1 T2V 1.3B 进入 PR CI，其余模型在夜间任务中验证，输出与 diffusers 参考结果比对。加速手段包括默认的 Pallas flash attention（PyTorch SDPA 为回退）、Wan 的融合 QK-norm 与 RoPE 内核，以及可选的 torch.compile（LTX-2 尚未支持）。并行方面支持张量并行、CFG 并行、Ulysses 序列并行和 Ring attention，单台 v7x 主机最多扩展到 8 个设备，暂不支持多主机服务。安装要求 Python 3.12，且 vllm-torchtpu 与 vllm-omni-torchtpu 版本一致，也可使用 Docker Hub 镜像。

**「启示」** 这次发布的意义在于把 vLLM-Omni 的扩散模型服务栈原样搬到 Cloud TPU 上，并以插件方式隔离 TPU 相关实现；不过文中未给出性能基准，实际收益仍需读者自行测量。

**标签**: `#vLLM-Omni`, `#Cloud TPU`, `#diffusion models`, `#inference serving`, `#release announcement`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [六部门印发城市基础设施建设“十五五”规划](https://www.bjnews.com.cn/detail/1798547765129904.html) ⭐️ 7.0/10

住房城乡建设部等六部门近日联合印发《全国城市基础设施建设“十五五”规划》，提出到 2030 年基本建成系统完备、高效实用、智能绿色、安全可靠的现代化城市基础设施体系，并明确建设改造地下管网 77 万公里。

telegram · zaihuapd · 12月29日 15:00

**「背景」** 该规划部署 9 项发展指标、5 个重点任务、7 个重大工程和 6 方面保障措施，重点补强综合交通和停车设施，完善供水供热、无障碍适老化设施，并强化燃气、排水防涝和道路桥梁等领域的安全韧性建设。

**标签**: `#China policy`, `#infrastructure`, `#urban development`, `#construction`, `#15th Five-Year Plan`

---