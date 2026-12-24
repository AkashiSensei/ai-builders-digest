[English](../../en/daily/ai-digest-2026-12-24-Thu.md) | [中文](../../zh/daily/ai-digest-2026-12-24-Thu.md) | [Bilingual](./ai-digest-2026-12-24-Thu.md)

---

# AI Builders Digest

## Reader's Briefing / 导读

The regulatory debate moved from abstract concern to concrete architecture. Sam Altman proposed a federal AI agency focused on the handful of frontier developers and systems capable of catastrophic harm, with capability limits, safety-case requirements, inspection, and a national rather than state-by-state framework. Aaron Levie argued that frontier regulation is now inevitable and warned that safety rules must preserve productive deployment, new entrants, and open-source options.

监管讨论已经从抽象担忧转向具体架构。Sam Altman 提议设立联邦 AI 机构，只关注少数开发最先进系统的公司，以及可能造成灾难性伤害的系统，并为它们设定能力上限、safety-case 要求、检查权和全国统一框架。Aaron Levie 认为前沿监管已经不可避免，同时警告安全规则不能压住生产性部署、新进入者和 open-source 选项。

Agentic organizations emerged as the organizing metaphor for 2027. Guillermo Rauch expects massive ensembles of agents to extend human intelligence across company operations and scientific work, while Aditya Agarwal called multi-agent coordination the next frontier, citing TeamCUA's work on open-ended tasks across real teams. Aaron Levie added the enterprise prerequisite: agents need accurate organizational context, and they will consume it at far greater scale than people ever did.

“agentic organization”成为 2027 年的组织隐喻。Guillermo Rauch 预计大规模 agent 集群会把企业运营和科学探索的各个环节运行起来，并扩展人类的智能与杠杆；Aditya Agarwal 则称有效的 multi-agent coordination 是 AI 的下一个前沿，并提到 TeamCUA 在真实团队复杂开放式工作中的探索。Aaron Levie 补上了企业侧的前提：agent 需要准确的组织上下文，而且消耗数据的强度远高于人类。

AI is also changing the build-versus-buy calculation. Madhu Guru challenged the assumption that AI-built custom software will remain static while SaaS products keep improving; he expects small internal teams to iterate quickly and eventually build self-improving tools, though he still sees a role for specialized AI-native products and agents.

AI 也在改写自建与购买的计算。Madhu Guru 反驳了“AI 自建软件会停滞，而 SaaS 会继续迭代”的假设。他认为更小的内部团队可以快速迭代，未来甚至能构建只需极少人类监督的自我改进软件，不过他仍看好专业化的 AI native 产品和 agent。

The model layer is splitting along cost, access, and speed. Swyx argued that many "fast AI" products quietly rely on smaller models and that the real contest will be uncompromising fast inference and hardware. Matt Turck flagged a different access risk: a gated reasoning model available by invitation only, which he says raises the importance of open weights, local AI, managed post-training, small models, and multi-vendor strategies.

模型层正在按成本、访问权和速度分化。Swyx 认为，许多“fast AI”产品其实依赖较小模型，而真正的竞争会落在不作妥协的推理速度和硬件上。Matt Turck 则点出另一种访问风险：仅靠邀请使用的受限推理模型 GPT-Ada。他认为 2027 年需要在 open weights、local AI、managed post-training、小模型和多供应商策略上取得明显进展。

On the product side, the useful changes were concrete. Claude added customizable iPhone and Android widgets, OpenAI's Thibault Sottiaux highlighted sound generation for animation, games, podcasts, and videos, and Thariq suggested using reference audio to steer Codex output. Boris Cherny and Peter Yang focused on how people should use these systems: ask Claude for larger jobs and explanatory artifacts, while also asking harder questions about chain-of-thought visibility and alignment.

产品层面的变化很具体。Claude 推出可定制的 iPhone 和 Android widget；OpenAI 的 Thibault Sottiaux 强调了面向动画、游戏、播客和视频的声音生成能力，Thariq 建议用参考音频控制 Codex 的输出。Boris Cherny 和 Peter Yang 则把注意力放在使用方式上：一方面让 Claude 承担更大任务、生成讲解型 artifact，另一方面也要追问 chain of thought 的可见性和 alignment 问题。

Execution, not capability, was the final theme. Sahil Lavingia described rebuilding the IRS mobile app in three months with Claude and roughly 5 billion tokens, yet the decisive work was mapping approvals and building before pitching. Nikunj Kothari offered the opposite mirror: a satirical 2027 playbook for assembling hype, benchmarks, compute partnerships, and research credentials around an agent company, warning that the formula works unless a founder brings a real mission.

最后一个主题是执行，而不是能力。Sahil Lavingia 讲述了如何用 Claude 和约 50 亿 token，在三个月内重建 IRS 移动应用；真正关键的工作是梳理审批路径，以及先做出东西再谈方案。Nikunj Kothari 则给出了反面镜像：一份讽刺性的 2027 年速成手册，教人围绕 agent 公司组装热度、benchmark、算力合作和研究履历。他提醒，这套公式很可能奏效，但创始人需要有真实使命，而不只是追逐 hype。

## X / Twitter

### Swyx

Swyx argued that much of the "fast AI" discussion hides reliance on smaller models: he noted that Skydive runs on GPT 6.1 Terra and described Jev as a suspected "35BA3B MoE," while arguing that true fast AI must be fast without compromises. He pointed to Etched, Cerebras, MatX, Groq/Nvidia, Taalas, and AMD as players preparing for the 2027 fast-AI battle. He also laid out a media thesis: newsletters are dying, podcasts are not growing, readers want just-in-time information, and trends matter more than individual news items. His proposed response includes a continuously updated curated MCP/LLM, a private crawl and search index curated 100 times more tightly than broad search engines, and a team that maintains trends while news becomes a commodity. ([Post 1](https://x.com/swyx/status/2135818653023256763), [Post 2](https://x.com/swyx/status/2135628539936612407))

Swyx 认为，关于“fast AI”的许多讨论掩盖了对较小模型的依赖：他指出 Skydive 运行在 GPT 6.1 Terra 上，并称 Jev 是外界猜测中的“35BA3B MoE”，同时强调真正的 fast AI 必须在速度上不作妥协。他点名 Etched、Cerebras、MatX、Groq/Nvidia、Taalas 和 AMD，认为这些玩家正在为 2027 年的 fast AI 竞争蓄力。他还提出一套媒体判断：newsletter 正在衰落，播客没有增长，用户更需要 just-in-time 信息，趋势比单条新闻更重要。对应方案包括持续更新的 curated MCP/LLM、比通用搜索引擎精细 100 倍的私有抓取与搜索索引，以及由团队维护趋势、让单条新闻变成商品的模式。([帖子 1](https://x.com/swyx/status/2135818653023256763), [帖子 2](https://x.com/swyx/status/2135628539936612407))

### Boris Cherny

Boris Cherny of Claude at Anthropic urged users to ask Claude for bigger jobs as models improve: instead of fixing one test, fix and keep all tests passing; instead of fixing one bug, monitor the feedback queue and verify each fix; instead of building a fragment, design and build a whole system while keeping people involved in key architectural decisions. He also recommends using Claude to generate interactive artifacts and explanatory videos for understanding unfamiliar codebases and sharing technical designs in code reviews. ([Post 1](https://x.com/bcherny/status/2135821804933611812), [Post 2](https://x.com/bcherny/status/2135821803000156538))

Boris Cherny（Claude，Anthropic）建议用户随着模型能力提升，向 Claude 提出更大的任务：不要只修一个测试，而要修好并守住全部测试；不要只修一个 bug，而要监控反馈队列并逐个修复验证；不要只搭系统的一部分，而要让人参与关键架构决策，由它设计和完成整个系统。他还建议用 Claude 生成交互式 artifact 和讲解视频，用来理解陌生代码库，并在 code review 中与同事讨论技术设计。([帖子 1](https://x.com/bcherny/status/2135821804933611812), [帖子 2](https://x.com/bcherny/status/2135821803000156538))

### Thibault Sottiaux

Thibault Sottiaux, Codex & ChatGPT at OpenAI, highlighted new sound generation for animation work, game development, podcasts, and videos. He said things were "weirdly silent before." ([Post](https://x.com/thsottiaux/status/2135894450614550969))

Thibault Sottiaux（OpenAI，Codex 与 ChatGPT）强调，现在可以为动画、游戏开发、播客和视频生成声音。他说此前“安静得很奇怪”。([帖子](https://x.com/thsottiaux/status/2135894450614550969))

### Peter Yang

Peter Yang, who creates practical AI tutorials and interviews for busy people, questioned how models are trained to expose chain of thought and whether future systems might hide it or communicate at a volume and in forms people cannot follow. He also framed the competition leading toward superintelligence as a prisoner's dilemma and asked why AI safety and alignment have not been explained more clearly, suggesting competitive pressure may be a reason. ([Post 1](https://x.com/petergyang/status/2135678227997950192), [Post 2](https://x.com/petergyang/status/2135673383497109810))

Peter Yang 为忙碌人群制作实用 AI 教程和访谈。他追问模型是如何被训练成展示 chain of thought 的，以及未来是否会隐藏这些内容，或者用人类难以理解的语言和体量交流。他还把通往超级智能的竞争格局形容为“囚徒困境”，并问为什么 AI safety 与 alignment 至今没有更清晰的解释，猜测竞争压力可能是原因。([帖子 1](https://x.com/petergyang/status/2135678227997950192), [帖子 2](https://x.com/petergyang/status/2135673383497109810))

### Madhu Guru

Madhu Guru, Senior Director of AI at Meta and formerly a Google leader on Gemini, Veo, and Nano Banana, pushed back on the assumption that AI-written custom software will stay static while SaaS products keep iterating. He argued that smaller in-house teams can now iterate with focus and velocity on homegrown software, that self-improving software may need only minimal human supervision, and that incumbents' organizational baggage could slow them down. He still expects room for specialized software: weak products may fall away first, followed by AI-native versions of specialized software and agents. ([Post](https://x.com/realmadhuguru/status/2135985067834876224))

Meta AI 高级总监、曾在 Google 领导 Gemini、Veo 和 Nano Banana 的 Madhu Guru 反驳了“AI 自建软件会停滞、而 SaaS 会持续迭代”的判断。他认为，更小的内部团队如今可以带着专注和速度迭代自研软件，自我改进的软件也可能只需要极少的人类监督，而现有厂商的组织包袱会拖慢转型。他仍认为专业软件有空间：较弱的产品会先被淘汰，随后会出现专业软件的 AI native 版本和 agent。([帖子](https://x.com/realmadhuguru/status/2135985067834876224))

### Thariq

Thariq, at OpenAI and formerly of Claude Code at Anthropic, called the sound-generation capability great for making games. He suggested giving Codex a reference recording, even a vocal imitation of a beat or effect, when more control over the sound is needed. ([Post](https://x.com/trq212/status/2135902019483480122))

Thariq（现于 OpenAI，曾任职 Anthropic 的 Claude Code）认为声音生成很适合做游戏。他建议如果想更精细地控制声音，可以给 Codex 一段参考录音，甚至只是自己用嘴模仿出的节拍或音效。([帖子](https://x.com/trq212/status/2135902019483480122))

### Guillermo Rauch

Vercel CEO Guillermo Rauch argued that 2027 will show the rise of agentic organizations, where massive ensembles of agents run aspects of businesses and scientific pursuits and extend human intelligence and leverage. He tied that shift to the coordination foundations Vercel Board is enabling and to Max Weber's 1909 analysis of instrumental rationality and permanent administrative records, calling the prospect both intimidating and exciting. ([Post](https://x.com/rauchg/status/2135878253055508813))

Vercel CEO Guillermo Rauch 认为，2027 年会见证“agentic organization”的崛起：大量 agent 将运行企业运营和科学探索的各个环节，并扩展人类的智能与杠杆。他把这一转变与 Vercel Board 正在提供的协调基础，以及 Max Weber 在 1909 年对工具理性和行政记录的论述联系起来，称这种前景既令人敬畏，也让人兴奋。([帖子](https://x.com/rauchg/status/2135878253055508813))

### Aaron Levie

Box CEO Aaron Levie argued that agents change the value equation for knowledge management. People can ask a colleague for missing context, but agents need accurate context about plans, past decisions, and existing artifacts, and they will use enterprise data 100 to 1,000 times more than people do today. Too much or wrong context makes agents lose track, while too little leaves them ineffective, making context delivery a core part of enterprise agent strategy. Levie also said frontier AI regulation is now inevitable and that agents will be involved in financial decisions, industrial systems, cyber, healthcare, biopharma, and law. He called for shared safety commitments, model evaluations, and protocols while preserving productive use, new entrants, and open-source options. ([Post 1](https://x.com/levie/status/2135889424432922678), [Post 2](https://x.com/levie/status/2135847534958682299))

Box CEO Aaron Levie 认为，agent 改变了知识管理的价值公式。人可以从邻座同事那里补足信息，但 agent 要高效工作，就必须获得计划、过去决策和现有 artifact 等准确上下文；它们使用企业数据的强度会远高于人类。上下文过多或错误会让 agent 迷失，过少又无法奏效，因此上下文供给会成为企业 agent 战略的核心。Levie 还表示，前沿 AI 监管已经不可避免，未来 agent 会参与金融决策、工业系统、网络安全、医疗、生物医药和法律工作。他呼吁行业共享安全承诺、模型评估和安全协议，同时保留生产性应用、新进入者和 open-source 选项的空间。([帖子 1](https://x.com/levie/status/2135889424432922678), [帖子 2](https://x.com/levie/status/2135847534958682299))

### Matt Turck

FirstMark Capital VC and MAD Podcast host Matt Turck added a "velvet rope" risk: GPT-Ada, described as OpenAI's gated reasoning model available by invitation only. He argued that 2027 needs to be a big year for open weights, local AI, managed post-training, small models, and multi-vendor strategies. ([Post](https://x.com/mattturck/status/2135847386505150970))

FirstMark Capital 的 VC、MAD Podcast 主持人 Matt Turck 又提出一层“velvet rope”风险：OpenAI 的受限推理模型 GPT-Ada 只接受邀请使用。他认为，2027 年必须在 open weights、local AI、managed post-training、小模型和多供应商策略上取得明显进展。([帖子](https://x.com/mattturck/status/2135847386505150970))

### Nikunj Kothari

FPV Ventures partner Nikunj Kothari argued that X engagement farming is as simple as posting takes or essays that read like horoscopes: broad enough for everyone to see themselves, and precise enough to trigger a "this" share. He also sketched a satirical playbook for building a $100B product-first company in 2027: market an agent wrapper as "swarms," land trendy logos and enterprises, publish benchmarks, post-train Pareto-efficient models, show compute partnerships, launch a labs division and adjacent verticals, and recruit conspicuous operators and researchers. He warned that capital is likely to reward this formula, and that founders need a genuine mission rather than simply riding the hype. ([Post 1](https://x.com/nikunj/status/2135970421958922681), [Post 2](https://x.com/nikunj/status/2135740963196678213))

FPV Ventures partner Nikunj Kothari 认为，X 上的 engagement farming 很简单：只要发布一些像星座运势的短评或长文，让每个人都能看到一点自己，再让读者产生“这就是我”的转发冲动即可。他还写了一份讽刺性的 2027 年“百亿美元产品优先型公司”速成手册：先把 agent wrapper 包装成 swarms，拿下热门客户和企业，发布 benchmark，再后训练出成本与效率处于 Pareto frontier 的模型，展示算力合作，设立 labs 部门和相邻垂直业务，并招募显眼的运营者与研究者。他提醒，这套公式之所以可能奏效，是因为资本会奖励它；如果做它的人真有改变世界的使命，他也愿意合作。([帖子 1](https://x.com/nikunj/status/2135970421958922681), [帖子 2](https://x.com/nikunj/status/2135740963196678213))

### Aditya Agarwal

SPC General Partner and Bevel Health co-founder Aditya Agarwal called effective multi-agent coordination the next frontier for AI. He praised TeamCUA for capturing learning signals through complex, open-ended work across real teams. ([Post](https://x.com/adityaag/status/2135793728506020007))

SPC General Partner、Bevel Health 联合创始人 Aditya Agarwal 认为，有效的 multi-agent coordination 是 AI 的下一个前沿。他称赞 TeamCUA 的工作通过真实团队中的复杂开放式任务捕捉了学习信号。([帖子](https://x.com/adityaag/status/2135793728506020007))

### Sam Altman

Sam Altman called this an urgent moment for AI because models are now smarter than people in some important ways, and said OpenAI has substantially slowed its capability improvement to focus on safety and security. He proposed a federal agency with a dual mandate: protecting people from serious AI harms and ensuring abundant access to AI's benefits. The agency would focus only on the handful of companies developing the most advanced systems and on systems capable of causing catastrophic harm, set common capability limits with safety-case requirements for going further, inspect regulated developers, eventually limit AI intelligence relative to people as human capability rises, and lead international standards. He also argued for a national framework over state-by-state rules. ([Post](https://x.com/sama/status/2135841878721589325))

Sam Altman 称当前是 AI 的紧急时刻：模型已在一些重要方面比人更聪明，OpenAI 也主动大幅放缓能力提升，把重点放在安全与安保上。他提议设立一个双重使命的联邦机构：既保护人们免受严重 AI 伤害，也确保所有人能广泛获得 AI 带来的收益。该机构应只监管少数开发最先进系统的公司，以及可能造成灾难性伤害的系统；为最强系统设定共同能力上限，并用 safety case 作为继续提升的前提，同时拥有检查权，最终按人类能力设定 AI 智能上限，并在全国框架下工作，最终推动国际安全标准。([帖子](https://x.com/sama/status/2135841878721589325))

### Claude

Claude, the AI assistant built by Anthropic, added customizable widgets on iPhone and Android. Users can ask Claude Opus 5.6 for a style, add matching widgets to the Lock Screen, Control Center, or iPhone Action button, and change settings such as city or temperature unit. ([Post](https://x.com/claudeai/status/2135828725987987575))

Anthropic 打造的 AI 助手 Claude 在 iPhone 和 Android 上推出可定制 widget。用户可以请 Claude Opus 5.6 提供一种风格，生成匹配的 widget，并将其放到 iPhone 的 Lock Screen、Control Center 或 Action button，还可以修改城市、°F/°C 等设置。([帖子](https://x.com/claudeai/status/2135828725987987575))

## Podcast

### How Sahil Lavingia Built an IRS App With Claude

**AI & I by Every**

**The Takeaway:** The hardest part of shipping software inside government is not the code; it is mapping the people, approvals, and context needed to get a working product over the finish line.

Sahil Lavingia, founder of Gumroad and an IT specialist at the IRS, had long wanted to put software to work on public problems, but initially saw no route into government. His path eventually led to the IRS online accounts group, where he worked on taxpayer-facing systems and helped rebuild the IRS mobile app in three months. The project merged about 3,000 pull requests and consumed roughly 5 billion tokens, with Claude doing most of the coding. The app took months rather than the years traditional vendor-led work might require, but Lavingia is careful about what that proves. The harder obstacle is institutional: people are already overloaded, hiring is constrained, and the comment "it's done" can sound impossible when nobody has added headcount.

His operating philosophy is pragmatic. First, assume the people across the organization want the same outcome you do; they want good service for taxpayers, and treating them as obstacles only makes coordination harder. Second, build the thing instead of pitching an idea, so approval becomes a decision about whether to turn something on rather than whether to fund a long project. In his words, "The building is easy. The building is easy." The real work is positioning, sequencing approvals, and learning the hidden order behind them: "What's hard is memorizing the order of the nine people you have to email."

AI changes that equation by making internal systems legible. Lavingia describes using Claude to query thousands of Jira tickets and years of code, produce prototypes grounded in existing systems, and answer historical questions that would otherwise take a new employee weeks to investigate. He also sees limits: the IRS must serve everyone, including blind users, and a public-facing app carries policy questions that no engineer should settle alone. His broader lesson is about ambition. As software becomes easier to build, the scarce skill is finding difficult, high-impact systems and taking responsibility for making them work, rather than merely generating more code. ([Episode](https://www.youtube.com/playlist?list=PLuMcoKK9mKgHtW_o9h5sGO2vXrffKHwJL))

**核心结论：** 在政府内部交付软件，最难的不是写代码；真正困难的是梳理人员、审批和上下文，把可用产品推到上线那一刻。

Gumroad 创始人、IRS 的 IT specialist Sahil Lavingia 一直想把软件用于公共问题，但起初看不到进入政府的路径。后来他加入 IRS 的 online accounts 团队，参与纳税人体验相关系统，并在三个月内帮助重建 IRS 移动应用。这个项目合并了约 3,000 个 pull request，消耗约 50 亿 token，大部分代码由 Claude 完成。应用在几个月内完成，而传统外包路线可能需要数年，但 Lavingia 对这件事能证明什么保持谨慎。更难的障碍在组织内部：人们本来就满负荷工作，招聘受限；当团队没有增加任何编制时，一句“已经做完了”听起来像是天方夜谭。

他的工作方法很务实。第一，先假设组织里的人和你想要同一个结果：大家都想让纳税人获得更好的服务，把对方当成阻碍只会让协作更难。第二，直接做出东西，而不是先做方案，这样审批就从“要不要资助一个长项目”变成“要不要打开已经完成的功能”。用他的话说，“搭建本身很容易。搭建本身很容易。”真正的工作是定位问题、安排审批顺序，并弄清藏在背后的顺序：“真正难的是记住那九个人该按什么顺序发邮件。”

AI 让内部系统变得可读，从而改变这道算式。Lavingia 描述了自己如何用 Claude 查询数千个 Jira ticket 和多年代码，基于现有系统生成原型，并回答那些新员工原本要花几周才能查清的历史问题。他也看到边界：IRS 必须服务所有人，包括盲人用户；面向公众的应用还牵涉政策问题，不该由工程师单独决定。他给出的更大启示关于野心。当写软件越来越容易，稀缺能力是找到困难且高影响的问题，并承担把它做成的责任，而不是生成更多代码。([节目](https://www.youtube.com/playlist?list=PLuMcoKK9mKgHtW_o9h5sGO2vXrffKHwJL))

## Blog

The validated blog feed contained no new qualifying items.

经过验证的博客 feed 中没有新的合格条目。

Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders
