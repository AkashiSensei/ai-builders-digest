[English](../../en/weekly/ai-digest-2026-11-30-Mon.md) | [中文](../../zh/weekly/ai-digest-2026-11-30-Mon.md) | [Bilingual](./ai-digest-2026-11-30-Mon.md)

---

# AI Builders Digest

Coverage: 2026-11-23 00:00 to 2026-11-30 00:00 Asia/Shanghai
覆盖范围：2026-11-23 00:00 至 2026-11-30 00:00（Asia/Shanghai）
Known feed coverage gaps (UTC): X/Twitter 2026-11-29T06:28:12.954Z to 2026-11-29T06:40:33.384Z (0.21h).
已知 feed 覆盖缺口（UTC）：X/Twitter 2026-11-29T06:28:12.954Z 至 2026-11-29T06:40:33.384Z（0.21 小时）。

## Reader's Briefing / 导读

The week's clearest signal was that AI work is moving from a single answer to an orchestrated system. Aaron Levie described agents that share task state, coordinate with people, and stay inside access controls; Amjad Masad showed decentralized swarms scaling better than centralized ones; Guillermo Rauch pushed orchestration into a compact harness. Thariq and Boris Cherny made the same point in product terms: the model matters, but the workflow around it determines what ships.

本周最清晰的信号，是 AI 工作正从单次回答转向被编排的系统。Aaron Levie 描述了能共享任务状态、与人类协作并受访问控制约束的 agent；Amjad Masad 展示了去中心化 swarm 比中心化编排扩展得更好；Guillermo Rauch 把编排压进一个紧凑的 harness。Thariq 和 Boris Cherny 用产品语言说明了同一件事：模型很重要，但围绕模型的工作流决定最终能交付什么。

Verification and human taste became scarce resources. Noam Brown traced reasoning to the lesson that models must think before acting, with reinforcement learning making longer thought useful. Thariq brought the human feedback loop back instead of chasing dark factories; Jeff Barg saw evals fail at enterprise scale; Aaron Levie noted that non-verifiable work will keep people in the loop.

验证和人的品味成为稀缺资源。Noam Brown 把 reasoning 追溯到一条简单的经验：模型必须先想再行动，而 reinforcement learning 让更长的思考变得有用。Thariq 主张把人的反馈回路放回来，而不是一味追求 dark factory；Jeff Barg 看到 eval 在企业规模下失效；Aaron Levie 则指出，无法验证的工作会让人类在回路中停留更久。

Capability announcements came with harder trust questions. Sam Altman proposed shared evaluations, red-team norms, and measurable development limits; Anthropic added zero data retention with automated misuse detection; Guillermo Rauch warned that free stealth-model inference can become data exfiltration. Thibault Sottiaux's billing correction showed that account mechanics matter too.

能力发布同时带来了更难的信任问题。Sam Altman 提议共享评估、red-team 规范和可衡量的开发上限；Anthropic 推出零数据保留和自动滥用检测；Guillermo Rauch 警告免费 stealth model 推理可能变成数据外泄。Thibault Sottiaux 的计费更正则说明，账户机制同样影响体验。

Product surfaces are being rebuilt around agents rather than chat boxes. Claude Ship turns pull requests into an agent workflow, while plugins merge connectors and skills. Peter Yang ran 42 agents at once and found the harder problem was keeping a human in sync. Ryo Lu and Zara Zhang focused on slowing down, product clarity, and retention.

产品界面正在围绕 agent 重建，而不是围绕聊天框重建。Claude Ship 把 pull request 变成 agent 工作流，plugins 则把 connectors 和 skills 合在一起。Peter Yang 一次运行了 42 个 agent，发现更难的问题是让人跟上它们。Ryo Lu 和 Zara Zhang 则分别强调慢下来、产品定位清晰和留存。

The AI stack's economics are becoming more visible. Aaron Levie sees an order-of-magnitude gap between teams that redesign processes and those that add AI to old ones. Madhu Guru warned that coding velocity creates little business impact when evaluation and go-to-market systems stay unchanged. Nikunj Kothari called out compute resale dressed up as recurring revenue.

AI 栈的经济账越来越清楚。Aaron Levie 看到，重新设计流程的团队和只给旧流程加 AI 的团队之间会出现数量级差距。Madhu Guru 警告，如果评估和 GTM 系统不变，coding velocity 很难转化成业务影响。Nikunj Kothari 点名把 compute 转售包装成 recurring revenue 的做法。

Open weights and geopolitics converged. Amjad Masad argued that allied governments want sovereign AI and will adopt Chinese models if American open models cannot meet demand. Altman's safety proposals and Anthropic's privacy work show the other side: a winning stack must be capable, deployable, and trusted.

开放权重与地缘政治汇合到同一个问题。Amjad Masad 认为，盟友政府想要 sovereign AI，如果美国开放模型无法满足需求，它们就会采用中国模型。Altman 的安全提议和 Anthropic 的隐私工作展示了另一面：能赢的栈必须有能力、可部署，也值得信任。

## X / Twitter

### Aaron Levie

Box CEO Aaron Levie argued that the next agent bottleneck is coordination, not raw model quality. Long-running projects and agent swarms need shared knowledge, task state, and resource access that is wide enough to work but narrow enough to be safe. He expects services firms to gain a 10x delivery multiplier by pairing domain experts with agents and sees an order-of-magnitude gap between teams that redesign workflows and those that merely add AI to old ones. Coding is his leading indicator for knowledge work, though non-verifiable tasks keep humans in the loop longer.

Box CEO Aaron Levie 认为，下一代 agent 的瓶颈是协调，而不是模型本身的能力。长周期项目和 agent swarm 需要共享知识、任务状态，以及足够宽但又不至于失控的资源访问。他预计服务型公司通过把领域专家和 agent 配对，能获得 10 倍的交付杠杆；重新设计工作流的团队和只给旧流程加 AI 的团队之间，会出现数量级差距。他把 coding 视为知识工作的领先指标，不过无法验证的任务会让人类在回路中停留更久。

Sources / 来源：https://x.com/levie/status/2124658150771188157, https://x.com/levie/status/2125442246543814686, https://x.com/levie/status/2125837181398950233, https://x.com/levie/status/2125983542475894821

### Amjad Masad

Replit CEO Amjad Masad published research on scaling laws for agent swarms: with a fixed two-hour window, Opus 5.5 improved from a 3.7x speedup with one agent to 18.9x with 32, while GPT-6.2 Astra showed negative scaling beyond eight. Decentralized swarms outperformed centralized coordination, and individual model intelligence poorly predicted collective results. He also argued that token demand grows in step functions with each harness innovation, and that American open models are essential to keeping allied governments on the US stack. Replit open-sourced Optimization-Bench for swarm research.

Replit CEO Amjad Masad 发布了 agent swarm scaling law 研究：在固定两小时窗口内，Opus 5.5 从单 agent 的 3.7 倍加速提升到 32 个 agent 的 18.9 倍，而 GPT-6.2 Astra 在超过 8 个 agent 后出现负 scaling。去中心化 swarm 优于中心化协调，单个模型的智能并不能很好预测集体结果。他还认为，token 需求会随着每次 harness 创新呈阶梯式增长，美国开放模型对让盟友继续留在美国栈上至关重要。Replit 开源了 Optimization-Bench，供进一步研究 swarm。

Sources / 来源：https://x.com/amasad/status/2124969305674748175, https://x.com/amasad/status/2125287538911072753, https://x.com/amasad/status/2125353849057853876

### Andrej Karpathy

Andrej Karpathy used Claude Code with Opus 5.5 to turn 31 public data sources into a Civilization-style map of the United States. The project reconciled Census, BEA, BLS, EIA, NOAA, USGS, and other data onto a 25 km hex grid, with real industries, workforces, and 524 metro views across more than 3,100 counties. Seven hours produced 45,000 lines of code, a concrete demonstration of long-horizon tool use rather than a demo prompt.

Andrej Karpathy 用 Claude Code 和 Opus 5.5 把 31 个公共数据源做成了一张 Civilization 风格的美国地图。项目把 Census、BEA、BLS、EIA、NOAA、USGS 等数据统一到 25 公里六边形网格上，包含真实产业、劳动力，以及 524 个都市区和 3,100 多个县的视图。七个小时生成了 45,000 行代码，这不是 demo prompt，而是长周期工具使用的具体展示。

Sources / 来源：https://x.com/karpathy/status/2125779541952246039

### Boris Cherny

Claude's Boris Cherny launched Claude Ship in beta for Team and Enterprise, extending the model from writing code to shipping pull requests. Code Review looks for bugs, PR Steward handles fixes and failing checks, and Claude Approvals can act within team policy; he recommends starting with one repository and running approvals in observe mode. He also said MCP servers can now ship with their own skills, so Claude Code knows how to use them out of the box.

Claude 的 Boris Cherny 为 Team 和 Enterprise 推出 Claude Ship beta，把模型从写代码推进到提交 pull request。Code Review 找 bug，PR Steward 处理修复和失败检查，Claude Approvals 可以在团队策略范围内行动；他建议先从一个 repo 开始，并让 approvals 以 observe 模式运行。他还说 MCP server 现在可以自带 skills，Claude Code 开箱就知道怎么用。

Sources / 来源：https://x.com/bcherny/status/2124961485801836573, https://x.com/bcherny/status/2124961488691740941, https://x.com/bcherny/status/2125292098165612585

### Claude

Anthropic's Claude account announced a public beta for zero data retention with Enterprise Frontier Safeguards, designed to detect misuse across many requests without storing the underlying data. It also merged connectors and skills into plugins, creating one way to connect tools and teach Claude new workflows. The account said more than 10,000 plugins are available across Free, Pro, Max, and Ultra plans.

Anthropic 的 Claude 账号宣布 zero data retention 与 Enterprise Frontier Safeguards 进入 public beta，目标是在不存储底层数据的情况下，跨大量请求检测滥用。它还把 connectors 和 skills 合并成 plugins，用一种方式连接工具并教会 Claude 新工作流。该账号称 Free、Pro、Max 和 Ultra 用户可以使用 10,000 多个 plugins。

Sources / 来源：https://x.com/claudeai/status/2124929944530587712, https://x.com/claudeai/status/2124929946925793294, https://x.com/claudeai/status/2124970294523945328

### Garry Tan

Y Combinator President and CEO Garry Tan suggested startups self-prompt with one blunt question: "are we dying?" If the question surfaces the thing that could kill the company, it can be averted. He also argued that model capability has run ahead of what many customers need, while agency and taste still have room for a step change, and that social absorption now limits how fast business processes can change.

Y Combinator 总裁兼 CEO Garry Tan 建议创业公司用一个直白的问题自我提示：“are we dying?” 如果这个问题能找出可能杀死公司的东西，就有机会避开它。他还认为，模型能力已经超过许多客户的实际需求，但 agency 和 taste 仍有阶跃空间，而社会吸收能力正在限制业务流程改变的速度。

Sources / 来源：https://x.com/garrytan/status/2124905972296560973, https://x.com/garrytan/status/2125247943540142577, https://x.com/garrytan/status/2125247972158193792

### Guillermo Rauch

Vercel CEO Guillermo Rauch warned that free "stealth models" offered as zero-data-retention inference can become industrial-scale data exfiltration, and said Vercel AI Gateway avoided that shortcut. He used Fable to study his own coding sessions as a personal eval and found Gemini Neon stronger than Opus for his work. He also described fx as a thin wrapper around libfx, a 6 MB coding-agent kernel with swarms, skills, sessions, and durability, and said Vercel workflows became 10x faster between agent turns.

Vercel CEO Guillermo Rauch 警告，打着 zero data retention 旗号免费提供的 stealth model 推理，可能变成工业规模的数据外泄，并表示 Vercel AI Gateway 没有走这条捷径。他用 Fable 研究自己的 coding session，当作 personal eval，发现 Gemini Neon 在他的工作中比 Opus 更强。他还把 fx 描述为 libfx 的薄封装，一个 6 MB 的 coding agent kernel，包含 swarm、skills、session 和 durability，并说 Vercel workflow 在 agent 轮次之间的延迟又快了 10 倍。

Sources / 来源：https://x.com/rauchg/status/2124595496849445079, https://x.com/rauchg/status/2124880074168242369, https://x.com/rauchg/status/2125650675665432995, https://x.com/rauchg/status/2125685667833520237

### Madhu Guru

Madhu Guru, senior director of AI at Meta, argued that the word "data" undersells what model development actually consumes. High-value data encodes knowledge, taste, and expertise that did not previously exist in structured form, making it a core building block of intelligence rather than an inert commodity. His organizational warning was equally sharp: coding velocity can rise while shipped products and business impact stay flat if experimentation, evaluation, launch, and go-to-market systems remain unchanged.

Meta AI 高级总监 Madhu Guru 认为，“data” 这个词严重低估了模型开发真正消耗的东西。高价值数据编码了此前并不存在的知识、品味和专业能力，因此它是智能的核心构件，而不是一种惰性的商品。他的组织提醒同样尖锐：如果实验、评估、发布和 GTM 系统不变，coding velocity 上升也不会带来已交付产品和业务影响。

Sources / 来源：https://x.com/realmadhuguru/status/2125102190196859156, https://x.com/realmadhuguru/status/2125630707640783322

### Nikunj Kothari

FPV Ventures partner Nikunj Kothari called out startups that resell compute and count it as annual recurring revenue, after earlier waves of GMV-like revenue and negative-margin inference. He expects naive investors to keep marking up the story, but says it cannot end well. His taxonomy assigned every layer of the AI stack its own claim to control the universe, from workflows to energy, while his job-title joke turned future operators into swarm overlords and choreographers.

FPV Ventures 合伙人 Nikunj Kothari 点名一些创业公司转售 compute，却把它算成 annual recurring revenue；此前还出现过类似 GMV 的收入和负毛利推理。他认为天真的投资人会继续给这个故事抬估值，但这件事不可能有好结局。他的分类把 AI 栈每一层都说成在争夺宇宙控制权，从 workflow 到 energy，而他的职位玩笑则把未来 operator 变成 swarm overlord 和 choreographer。

Sources / 来源：https://x.com/nikunj/status/2125033540287131901, https://x.com/nikunj/status/2125376105024758112, https://x.com/nikunj/status/2126326428522442812

### Peter Steinberger

OpenClaw's Peter Steinberger said the project found a niche in prosumer and enterprise adoption, with a multiplayer team feature he considers best in class. He was candid that shipping reliable free open source is hard and waking up to user complaints is an emotional challenge, so the team is focusing on speed, reliability, security, a new memory system, and OpenClaw ID. He also criticized Google for building an MCP while restricting command-line clients unless users pay more.

OpenClaw 的 Peter Steinberger 说，项目在 prosumer 和企业采用中找到了细分市场，多人团队功能在他看来是同类最佳。他很坦率：发布可靠且免费的开源软件很难，每天醒来面对大量用户抱怨也是情绪挑战，所以团队正在专注速度、可靠性、安全、新的 memory 系统和 OpenClaw ID。他还批评 Google 一边做 MCP，一边限制命令行客户端，除非用户付更多钱。

Sources / 来源：https://x.com/steipete/status/2125422797304549672, https://x.com/steipete/status/2125654555262431248

### Peter Yang

Peter Yang tested Gemini 4 Neon with Antigravity and built a free course around the combination. He highlighted Orchestrator and /swarm for multi-agent planning, /grill-me for clarifying questions, and remote control that keeps every thread active; at one point he had 42 agents running. He also argued that one of the hardest product problems is helping humans keep up with agents and found GPT 6.2 "still lazy and doesn't follow through" compared with GPT 6.1.

Peter Yang 测试了 Gemini 4 Neon 和 Antigravity，并围绕这个组合做了一门免费课程。他强调 Orchestrator 和 /swarm 适合多 agent 规划，/grill-me 会逼模型先问清问题，remote control 则让每个 thread 默认保持活跃；他一度同时运行 42 个 agent。他还认为，AI 产品最难的问题之一是让人跟上 agent，并发现 GPT 6.2 相比 GPT 6.1 “still lazy and doesn't follow through”。

Sources / 来源：https://x.com/petergyang/status/2125246815884984398, https://x.com/petergyang/status/2125750286539272695, https://x.com/petergyang/status/2126748772466298885

### Ryo Lu

Designer Ryo Lu, who has worked on Cursor, Notion, and Stripe, argued that the race toward recursive self-improvement is not inevitable. His concern is a chain of reasonable decisions that leaves nobody driving while power and risk concentrate among a few labs. Drawing on Zhuangzi, he made the case for slowing down at the hardest knot, protecting unplanned human experience, and keeping what we build answerable to people who will never be in the room.

设计过 Cursor、Notion 和 Stripe 的设计师 Ryo Lu 认为，通往 recursive self-improvement 的竞赛并非必然。他担心的不是突然出现的反派，而是一连串看似合理的决定让最终没有人掌舵，同时权力和风险集中在少数实验室手中。借庄子，他主张在最难的节点慢下来，保护未经规划的人类体验，并让我们所建之物对永远不会进入那个房间的人负责。

Sources / 来源：https://x.com/ryolu_/status/2126382660780167304

### Sam Altman

Sam Altman proposed that frontier developers jointly establish shared evaluation and red-team norms, plus common limits measured by perplexity and other trackable metrics, before crossing capability thresholds. He linked that proposal to safety commitments discussed under the White House Accords. OpenAI also began testing Private Inference with stronger privacy protections, including zero data retention with Private Safety Processing so automated reviews do not give staff access to underlying content.

Sam Altman 提议，前沿模型开发者应共同建立共享评估和 red-team 规范，并用 perplexity 等可追踪指标设定共同开发上限，在跨过能力门槛前达成约定。他把这项提议与 White House Accords 下的安全承诺联系起来。OpenAI 还开始测试带更强隐私保护的 Private Inference，包括 zero data retention 与 Private Safety Processing，使自动安全审查不必让员工访问底层内容。

Sources / 来源：https://x.com/sama/status/2124551883130114403, https://x.com/sama/status/2124558713646428663, https://x.com/sama/status/2125638790593274259

### Swyx

Swyx argued that perplexity may be a better shared self-regulation metric than FLOPS because it tracks compression and can be compared across labs. He warned that cost-per-task charts can hide severe reliability problems, since the scarce resource is human attention rather than tokens. He called agentic payments one of the most divisive but important themes to get right by 2028, and found image-generation models unexpectedly useful for iterating on existing interfaces, which is most normal app work.

Swyx 认为，perplexity 可能比 FLOPS 更适合作为行业自我监管的共享指标，因为它衡量压缩，而且可以跨实验室比较。他警告，cost-per-task 图表会掩盖严重的可靠性问题，因为稀缺资源是人的注意力，而不是 token。他还说 agentic payments 是到 2028 年最分裂但也最重要的主题之一，并发现 image generation 模型在迭代现有界面时意外地有用，而这正是大多数正常 app 工作。

Sources / 来源：https://x.com/swyx/status/2124583459356373052, https://x.com/swyx/status/2125627281230205435, https://x.com/swyx/status/2126106139582677088, https://x.com/swyx/status/2126892227586863557

### Thariq

Thariq announced that he joined OpenAI after working on Claude Code at Anthropic, framing the move as part of Silicon Valley's flow of ideas and people. He argued that models should be scored more like RPG stat sheets than a single leaderboard, because creativity, endurance, wisdom, and alignment trade off differently by task. His sharpest point was about expectations: the margin of error given to AI is roughly 100x smaller than for humans, so agents must be far better than people before users trust them with broad outcomes.

Thariq 宣布加入 OpenAI，此前他在 Anthropic 参与 Claude Code 相关工作，并把这次变动看作硅谷思想和人才流动的一部分。他认为模型不应只用一张 leaderboard 打分，而应更像 RPG 属性表，因为创造力、耐力、智慧和 alignment 在不同任务上各有取舍。他最尖锐的一点关于预期：人们给 AI 的容错空间大约比人类小 100 倍，所以 agent 必须比人好得多，用户才会把广泛结果托付给它。

Sources / 来源：https://x.com/trq212/status/2125675533761671405, https://x.com/trq212/status/2126386932989210714, https://x.com/trq212/status/2126714525894533192

### Thibault Sottiaux

OpenAI's Thibault Sottiaux said internal dots are becoming the primary way work gets done at OpenAI, with dots building the dots system. He promised a significant quality jump as the app gets simpler, faster, and merges chat with work. He also disclosed a GPT-6.2 billing mistake: corrected usage accounting means users will hit limits 40 percent faster on Astra and 25 percent faster on Sol, with a banked reset for affected plans and no charge for past usage.

OpenAI 的 Thibault Sottiaux 说，内部 dots 正在成为 OpenAI 完成工作的主要方式，dots 甚至在建 dots 系统。他承诺随着 app 更简单、更快、并把 chat 与 work 合并，回答质量会显著提升。他还披露了 GPT-6.2 的计费错误：修正后的用量计算意味着用户在 Astra 上会快 40% 触达上限，在 Sol 上快 25%，受影响套餐会获得一次 banked reset，过去用量不会补收费。

Sources / 来源：https://x.com/thsottiaux/status/2124923055072043052, https://x.com/thsottiaux/status/2124998553856844186, https://x.com/thsottiaux/status/2125784147889393806

### Zara Zhang

Builder Zara Zhang argued that posting publicly every day and remaining private are not contradictory, because sharing less than 1 percent of your life is enough. Her product rule was compact: positioning clarity is inversely proportional to the number of words needed to explain the product plainly. She also observed that self-built tools often lose their appeal after a couple of weeks, making retention a craft even when the builder is the user, and turned her experience growing an audience into 12 practical tips for moving from LinkedIn to X.

Builder Zara Zhang 认为，每天公开发布和保持隐私并不矛盾，因为只分享不到 1% 的生活就已经足够。她的产品规则很简洁：产品定位的清晰度，与用平实语言解释它所需的字数成反比。她还观察到，自己做的工具往往用几周就失去吸引力，所以即使 builder 就是用户，留存仍然是一门手艺；她也把增长受众的经验总结成 12 条从 LinkedIn 转向 X 的实用建议。

Sources / 来源：https://x.com/zarazhangrui/status/2124905740095885414, https://x.com/zarazhangrui/status/2125256097925865639, https://x.com/zarazhangrui/status/2125478799387275571, https://x.com/zarazhangrui/status/2126055939749118294

## Podcast

### OpenAI’s Noam Brown: Why Game Theory Didn’t Lead to General Intelligence (Live at No Limit Finals)

The Takeaway: Noam Brown's route from poker to OpenAI shows that general reasoning came from teaching models to think before acting, not from game theory alone.

核心结论：Noam Brown 从扑克走到 OpenAI 的路径说明，通用 reasoning 来自教模型先想再行动，而不是单独依靠 game theory。

Brown began with poker bots, spent years on game theory and diplomacy, and eventually concluded that those approaches were not the path to general intelligence. At OpenAI, the missing ingredient for language models was training the thinking behavior with reinforcement learning, not merely prompting them to reason step by step. Longer thinking then improved results and turned test-time compute into a general lever. His view of work is centaur-like: the best results come from a person and a model working hand in hand. "We needed these AIs to think before acting," he says. Brown still expects compute and the long tail of tasks that require humans to constrain progress, but he sees capability accelerating fast enough that his deliberately provocative advice is for strong students to consider dropping out and joining labs now.

Brown 从扑克 bot 起步，多年研究 game theory 和 diplomacy，最终判断这些方法并不是通往通用智能的路径。到了 OpenAI，语言模型缺少的关键，是用 reinforcement learning 训练思考行为，而不仅仅是 prompt 模型一步步推理。更长的思考随后提升了结果，也让 test-time compute 成为通用杠杆。他对工作的看法是 centaur 式：人和模型配合最好。“We needed these AIs to think before acting,” 他说。Brown 仍认为 compute 和必须由人处理的长尾任务会限制进展，但他看到能力加速足够快，因此他故意提出的争议建议是：优秀学生可以考虑退学，现在就加入实验室。

Sources / 来源：https://www.youtube.com/watch?v=tRaFbDFBl_A

### The Revolution vs The Renaissance — Thariq Shihipar, OpenAI

The Takeaway: The next phase of AI software is less about building the perfect dark factory and more about restoring human feedback, taste, and experimentation to the loop.

核心结论：AI 软件的下一阶段，不是造出完美的 dark factory，而是把人的反馈、品味和实验重新放回回路。

Thariq Shihipar, formerly of Claude Code at Anthropic and now at OpenAI, frames AI as both an industrial revolution and a renaissance. The factory side makes software cheaper, more reliable, and easier to produce at scale, but it also produces plenty of slop. The renaissance side makes personal software affordable and raises the ceiling on craft. The mistake is treating autonomy as the only goal. He describes a /human skill: a separate folder and scripting language with high-density comments, no single-character variable names, and linting rules that force the model to leave behind something a person can understand and change. The deeper lesson came from tools that were technically perfect but unused. Building without dogfooding teaches you what the model can produce, not what you actually want. His prescription is to make ephemeral tools cheap, try them, and keep the feedback loop close. "I think the experience of working with AI can change a lot," he says. Decision models and weights-based programming are part of that design space, not just new model releases. The point is to protect human judgment while the machinery gets stronger.

Thariq Shihipar 此前在 Anthropic 做 Claude Code，现在加入 OpenAI。他把 AI 同时看作工业革命和文艺复兴。工厂这一侧让软件更便宜、更可靠、更容易规模化生产，但也制造大量 slop；文艺复兴这一侧让个人软件变得可负担，并抬高 craft 的上限。错误在于把自主性当成唯一目标。他描述了一个 /human skill：单独的文件夹和 scripting language，高密度注释，不使用单字符变量名，并用 lint 规则逼模型留下人能理解、能修改的东西。更深的教训来自那些技术上完美却没人使用的工具。不 dogfood，就只能知道模型能造什么，不知道自己真正想要什么。他的处方是让临时工具足够便宜，马上试用，并保持反馈回路足够近。“I think the experience of working with AI can change a lot,” 他说。Decision model 和 weights-based programming 是设计空间的一部分，不只是新模型发布。重点是机器变强时，仍保护人的判断。

Sources / 来源：https://www.youtube.com/watch?v=Qe9d9dWyED0

### How Clay Builds GTM Agents — Jeff Barg, Head of AI

The Takeaway: Clay treats agents as one interface inside a broader data workflow, not as a replacement for user judgment or a reason to expose every model choice.

核心结论：Clay 把 agent 当作更大数据工作流中的一个界面，而不是用户判断的替代品，也不是暴露所有模型选择的理由。

Jeff Barg, Clay's head of AI, describes a system built around a data set of 40 million companies and a table-native workflow. A question such as whether a company is a good fit can be run across every company in that set for roughly $1,500, and an agent recently found how many YC companies use Clay in about 60 seconds. The speed is real. The product lesson is that users do not want to manage the machinery behind it. "Our users hate our model selector," Barg says. He adds that Clay explicitly does not want its agent to be markedly better than using Clay with Claude Code. The platform should work for any agent, including external ones, while Sculptor orchestrates Claygents that fill the table. The harder lessons came from traces and evals. Models still repeat CLI commands with the same inputs without correcting themselves. Clay built evals for Sculptor but measured the wrong things, and enterprise tables with millions of records broke assumptions that worked for smaller customers. A ChatGPT app launch also consumed about 25 percent of engineering for a month before being postponed indefinitely. Agent products fail at the seams between workflow, scale, and platform timing.

Clay 的 AI 负责人 Jeff Barg 描述了一个围绕 4,000 万家公司数据集和 table-native 工作流构建的系统。像某家公司是否适合产品这样的问题，可以在整个数据集上运行，成本大约 1,500 美元；最近一个 agent 用大约 60 秒找出了有多少 YC 公司使用 Clay。速度是真实的，产品教训则是用户不想管理背后的机器。“Our users hate our model selector,” Barg 说。他补充说，Clay 明确不希望自己的 agent 明显强于 Clay 加 Claude Code；平台应该服务任何 agent，包括外部 agent，而 Sculptor 负责编排填充表格的 Claygent。更难的教训来自 trace 和 eval。模型仍会用同样输入反复运行 CLI 命令，却不会纠正自己。Clay 为 Sculptor 建了 eval，但测错了东西；拥有数百万记录的企业表格打破了面向小客户的假设。一次 ChatGPT app 发布还占用了约 25% 的工程团队一个月，最后却被无限期推迟。Agent 产品往往死在 workflow、规模和平台时机之间的接缝处。

Sources / 来源：https://www.youtube.com/watch?v=qjPcaZf_plo

### Also published / 其他已发布

- [Ep 98: China Expert on Jensen’s Return](https://www.youtube.com/watch?v=gkd5eOQGASU)
- [Inside the AI Training Data Market &mdash; Gabe Greenberg, G2i](https://www.youtube.com/@LatentSpacePod)

## Blog

The validated weekly feed contained no qualifying blog posts.

已验证的周度 feed 中没有符合条件的博客文章。

Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders
