---
layout: default
title: "Horizon Summary: 2026-12-20 (ZH)"
date: 2026-12-20
lang: zh
---

> 从 29 条内容中筛选出 4 条重要资讯。

---

**科技新闻**
1. [Telegram 帖称 OpenAI 证明 BSD 秩猜想并完成 Lean 形式化](#item-tech-news-1) ⭐️ 9.0/10
2. [Opus 5.5 被指拒绝处理“生物学相关”代码](#item-tech-news-2) ⭐️ 7.0/10

**财经新闻**
1. [金融监管总局出台银行保险机构金融消费投诉处理办法](#item-finance-news-1) ⭐️ 7.0/10

**校招岗位**
1. [墨泊可士上海校招 AI 应用开发岗](#item-campus-jobs-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Telegram 帖称 OpenAI 证明 BSD 秩猜想并完成 Lean 形式化](https://www.alphaxiv.org/pdf/2612.birch-and-swinnerton-dyer-rank-conjecture) ⭐️ 9.0/10

一则 Telegram 帖子称，OpenAI 于 12 月 19 日发布论文，证明有理数域 Q 上所有椭圆曲线的 BSD 猜想秩等式，即 E\(Q\) 的秩等于 L\(E,s\) 在 s=1 处的零点阶数，并在 GitHub 公开配套的 Lean 形式化说明。帖子还称同批成果包括数域上阿贝尔簇的 Tate–Shafarevich 群有限、Q 上椭圆曲线 L 函数的黎曼猜想以及全局函数域上的完整 BSD 公式，且 Lean 已覆盖上述内容，但高阶对称幂的推广不在形式化范围内。该说法目前仅见于这一条未获佐证的 Telegram 帖子，尚无其他来源确认，因此应视为未经核实的声明。

telegram · zaihuapd · 12月20日 01:54

**「背景」** BSD 猜想由 Birch 与 Swinnerton-Dyer 提出，其秩等式断言椭圆曲线有理点群的秩等于对应 L 函数在 s=1 处的零点阶数；该猜想长期是数论中的核心未解问题。此次 Telegram 帖称 OpenAI 于 12 月 19 日发布论文并公开 Lean 形式化说明，但该说法目前仅见于单一未核实来源。

**标签**: `#AI research`, `#formal verification`, `#Lean`, `#mathematics`, `#OpenAI`

---

<a id="item-tech-news-2"></a>
### [Opus 5.5 被指拒绝处理“生物学相关”代码](https://news.ycombinator.com/item?id=50968353) ⭐️ 7.0/10

一名从事生物医学研究的博士后报告称，Claude Opus 5.5 近日开始拒绝处理其常规的“机器学习用于生物学”代码，会话被标记为“\[bio\]”并触发安全防护，而此前约两个月使用正常。该用户表示，其工作只是分析健康供体的稳态数据，并称 Fable 5.2 目前仍可使用。相关说法来自个人经历，Anthropic 的具体政策与触发条件未获独立验证。

hackernews · f6v · 12月19日 18:29

**「背景」** 据 Hacker News 讨论，Anthropic 的 Claude Opus 5.5 在生物医学相关代码上触发了“\[bio\]”安全标记，导致原本正常的分析任务被拒绝；发帖者称其团队此前使用 Claude For Science 约两个月，近期才出现这一变化。评论者还提到，类似的不稳定拒绝在生物或化学研究场景中时有发生，并称存在面向认证研究者的豁免机制，但实际效果有限。相关讨论还指向 Anthropic 关于扩大 AI 研究安全防护的公告，以及“MIT + NO CLAUDE License”等并行话题。

**「社区讨论」** 多名评论者报告了类似经历：一位在 R1 高校负责 AI 工具支持的 IT 人员称，Claude 对生物或化学领域用户自 Fable 5 起就时好时坏，并认为“认证研究者”机制实际难以使用；另有科学家称其跨机构团队也遇到 Opus 5.5 的拒绝。也有评论者推测 Anthropic 可能将高价值能力置于企业合同之后，但这属于未经证实的猜测。

<details><summary>参考链接</summary>
<ul>
<li>Tell HN: Opus 5.5 refuses to work on any &quot;biology-adjacent&quot; code | Hacker News</li>
<li>Claude Opus 5.5 Flags Benign Biology Code With &#x27;[bio]&#x27; Safety Error — TechNewsReel</li>
<li>2 months fine, then [bio]: Claude flagged blood-cell code - DEV Community</li>

</ul>
</details>

**标签**: `#AI safety`, `#LLM tooling`, `#biomedical research`, `#developer experience`, `#AI policy`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [金融监管总局出台银行保险机构金融消费投诉处理办法](https://weibo.com/1642634100/RwGmKiR1G) ⭐️ 7.0/10

国家金融监督管理总局 18 日出台《银行保险机构金融消费投诉处理管理办法》，规定事实清楚、争议简单的投诉须在 10 个工作日内处理解决，情况复杂的可延长至 30 天。消费者对处理结果不满意，可在 30 天内向上一级机构申请核查，最高可至总行、总公司；对滋事扰序、缠访闹访、捏造事实或提供虚假材料的，机构可提请公安机关依法处置。

telegram · zaihuapd · 12月19日 10:20

**「背景」** 国家金融监督管理总局此次是修订发布该办法，目的是规范银行保险机构投诉处理、推动金融消费纠纷多元化解；据百度百科条目，办法自 2027 年 4 月 1 日起施行。

**「影响」** 该办法为银行和保险机构的消费者投诉设定了明确的处理时限，并允许消费者在 30 天内逐级申请核查，这将直接影响消费者处理金融消费纠纷的流程和等待时间。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://app.xinhuanet.com/news/article.html?articleId=202612185947b755314e4cfaaf3061fbf7954d0f">国家金融监督管理总局修订发布《银行保险机构金融消费投诉处理管理办...</a></li>
<li><a href="https://finance.cnr.cn/ycbd/20261218/t20261218_527908782.shtml">金融监管总局修订发布《银行保险机构金融消费投诉处理管理办法》</a></li>
<li><a href="https://baike.baidu.com/item/%E9%93%B6%E8%A1%8C%E4%BF%9D%E9%99%A9%E6%9C%BA%E6%9E%84%E9%87%91%E8%9E%8D%E6%B6%88%E8%B4%B9%E6%8A%95%E8%AF%89%E5%A4%84%E7%90%86%E7%AE%A1%E7%90%86%E5%8A%9E%E6%B3%95/67511001">银行保险机构金融消费投诉处理管理办法_百度百科</a></li>

</ul>
</details>

**标签**: `#financial regulation`, `#consumer protection`, `#banking`, `#insurance`, `#China policy`

---

## 校招岗位

<a id="item-campus-jobs-1"></a>
### [墨泊可士上海校招 AI 应用开发岗](https://www.nowcoder.com/jobs/detail/477786) ⭐️ 7.0/10

墨泊可士在上海招聘“AI 应用开发（校招）”，学历要求为本科及以上，毕业届别不限，薪资面议。岗位职责包括参与 AI 大模型与 AI 算法在业务场景中的应用开发、集成与迭代优化，以及需求分析、模型微调、RAG 检索等工作。该岗位明确接受软件工程等专业，要求具备 Python/Java/Golang/C++中至少一门语言的编程基础，与本科软件工程学生的大模型应用方向较为契合。不过，岗位描述未明确提及 Agent 框架、工具调用、规划或多智能体等 Agent 核心内容，因此属于与 AI Agent 相关的 LLM 应用开发岗，而非明确的 Agent 开发岗。

nowcoder · 墨泊可士 · 12月17日 03:52

**「投递方式」** 可通过牛客网岗位页面投递：https://www.nowcoder.com/jobs/detail/477786。来源未提供截止日期、具体流程或额外资格要求。

**标签**: `#llm`, `#rag`, `#本科可投`, `#校招`, `#上海`

---