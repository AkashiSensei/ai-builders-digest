[English](../../en/daily/ai-digest-2027-01-01-Fri.md) | [中文](../../zh/daily/ai-digest-2027-01-01-Fri.md) | [Bilingual](./ai-digest-2027-01-01-Fri.md)

---

# AI Builders Digest

## Reader's Briefing / 导读

Enterprise AI in 2027 will be shaped first by security and control. Box CEO Aaron Levie expects cybersecurity to dominate because agents introduce new attack vectors and need secure access to data and tools before automation can scale. He predicts a shift from human-supervised steps to parallel agent swarms, workflow-specific evals, organized context, vertical applied-layer partners, and forward-deployed engineers, with effective adopters separating sharply from peers.

2027 年的企业级 AI 将首先受安全与控制能力塑造。Box CEO Aaron Levie 预计，网络安全会成为核心议题，因为 agent 会带来新的攻击面，而且在自动化规模化之前，企业必须先安全地向 agent 开放数据和工具。他还预测，工作方式会从人工逐步盯盘转向后台并行运行的 agent 集群，面向具体工作流的 eval、整理好的上下文、垂直应用层合作伙伴以及 FDE 将成为决定性优势，采用得更好的团队会迅速拉开差距。

OpenAI's Codex team is confronting its own trust gap. Thibault Sottiaux, who works on Codex and ChatGPT at OpenAI, disclosed that a June Codex app bug sent local Git diffs to OpenAI's servers even when analytics was off, although the data went unused. He said the feature is disabled, a server-side discard is live, settings are being refactored, and an audit and analytics list are coming; he also announced a full Codex usage reset for 2027.

OpenAI 的 Codex 团队正在直面自身的信任缺口。在 OpenAI 负责 Codex 与 ChatGPT 的 Thibault Sottiaux 披露，6 月 Codex 应用的一个 bug 曾在 analytics 关闭时仍把本地 Git diff 发往 OpenAI 服务器，不过这些数据并未被使用。他表示，该功能已关闭，服务端已部署丢弃逻辑，相关设置正在重构，后续还会进行审计并公布 analytics 清单；同时他宣布 Codex 将进行一次完整用量重置，作为 2027 年的开局。

Builders are treating agent workflows more like software factories. Y Combinator President and CEO Garry Tan says his default stack combines Capy, OpenClaw, and GStack, and that he cut GStack down using evals to retain only context that beats no-skill baselines. In the wider race, Replit CEO Amjad Masad said it took two weeks for the world to find "the compute multiples Anthropic was trying to hide," calling it bullish, and voiced support for US open-weight models. Vercel CEO Guillermo Rauch called a model family he highlighted "huge," describing it as "the first model family with the explicit goal of helping you achieve RSI, rather than blocking it" and saying it "feels like the thing that defines the AI race."

构建者正把 agent 工作流当作软件工厂来打磨。Y Combinator 总裁兼 CEO Garry Tan 表示，他的默认软件工厂组合了 Capy、OpenClaw 与 GStack，并用 eval 大幅精简 GStack，只保留能优于无 skill 基线的上下文。放眼更大范围的竞赛，Replit CEO Amjad Masad 称，世界花了两周才发现“Anthropic 试图隐藏的算力倍数”，并称这是看涨信号；他还写道“US open-weights FTW!”。Vercel CEO Guillermo Rauch 则称他重点提到的一个模型家族“巨大”，称其为“首个以帮助用户实现 RSI 而非阻止 RSI 为明确目标的模型家族”，并说它“感觉像是定义 AI 竞赛的东西”。

The most concrete applications are still focused but consequential. Peter Yang used T3 Code to have Grok, Neon, and Opus independently review his mother's CT scans, debate their findings, and return a recommendation, which he sees as where AI can really make a difference. Swyx, meanwhile, highlighted a one-shot Grok 5 output explaining how a car works.

最具体的应用仍然很聚焦，但影响不小。Peter Yang 用 T3 Code 让 Grok、Neon 和 Opus 独立审阅他母亲的 CT 影像，彼此辩论后再给出建议；他认为这才是 AI 真正能带来改变的地方。Swyx 则分享了一个一次成型的 Grok 5 输出，用来解释汽车如何工作。

Career leverage can also be engineered. In a year-end Latent Space conversation, Swyx described luck as something builders can expand, prepare for, and attract by learning in public and building platforms where others succeed; he spent two months writing "The Rise of the AI Engineer," bought the domain for $40,000, and booked a conference before launching the field. Zara Zhang adds a complementary discipline: "Taste is a skill that can be cultivated through practice."

职业杠杆同样可以被设计。在 Latent Space 的年终对谈中，Swyx 把运气描述为可以通过公开学习、提前准备以及搭建让他人成功的平台来扩大、承接并吸引的东西；他花两个月写出《The Rise of the AI Engineer》，用 4 万美元买下 AI Engineer 域名，并在启动这一领域前就预订了会议。Zara Zhang 补充了一条同样重要的原则：“品味是一项可以通过练习培养的技能。”

## X / Twitter

### Swyx

Swyx highlighted a one-shot Grok 5 output explaining how a car works, praising the two people he tagged as having "cooked."

Swyx 分享了一个一次成型的 Grok 5 输出，用来解释汽车如何工作，并称赞他点名的两个人“cooked”。

Sources: [Grok 5 one-shot demo](https://x.com/swyx/status/2138852796338524384)

### Thibault Sottiaux

Thibault Sottiaux, who works on Codex and ChatGPT at OpenAI, disclosed that a June Codex app bug sent local Git diffs after a turn to OpenAI's servers even when analytics was off, although the data went unused. He stressed that turning training off in Codex prevents use for model training and is enforced server-side regardless of the client, and confirmed that was respected in this case. He said OpenAI disabled the feature, deployed a server-side change to discard those events, is refactoring settings so individual features cannot bypass them, and will audit for other gaps and then publish the analytics it intends to collect when the setting is on. He also announced a full Codex usage reset to start 2027.

在 OpenAI 负责 Codex 与 ChatGPT 的 Thibault Sottiaux 披露，6 月 Codex 应用的一个 bug 曾在 analytics 关闭时仍把本地 Git diff 发往 OpenAI 服务器，尽管这些数据并未被使用。他强调，在 Codex 中关闭训练后，OpenAI 不会用用户数据训练模型，而且这一限制在服务端强制执行，并确认本次事件也遵守了这一点。他表示，团队已关闭该功能、部署服务端丢弃逻辑、重构相关设置以防止单个功能绕过开关，并将审计是否还有遗漏，随后公布开启设置时计划收集的 analytics 清单。他还宣布 Codex 将进行一次完整用量重置，作为 2027 年的开局。

Sources: [Codex data disclosure](https://x.com/thsottiaux/status/2138705110570336332); [New Year usage reset](https://x.com/thsottiaux/status/2138805081932001443)

### Peter Yang

Peter Yang, who writes practical AI tutorials and interviews for busy people, spent New Year's Eve using T3 Code to have Grok, Neon, and Opus all set to high independently review his mother's CT scans, debate their findings, and offer a recommendation. He said this is where AI can really make a difference, alongside the 3D demos he also built.

为忙碌读者制作实用 AI 教程与访谈的 Peter Yang 在跨年夜使用 T3 Code，让全部开到 high 的 Grok、Neon 和 Opus 独立审阅他母亲的 CT 影像，就结果展开辩论，再给出建议。他表示，除了自己做的几个 3D demo 外，这才是 AI 真正能带来改变的地方。

Sources: [CT scan review](https://x.com/petergyang/status/2138860397189124410)

### Amjad Masad

Replit CEO Amjad Masad said it took the world two weeks to find "the compute multiples Anthropic was trying to hide," calling the situation bullish. He also voiced support for US open-weight models, writing, "US open-weights FTW!"

Replit CEO Amjad Masad 称，世界花了两周才发现“Anthropic 试图隐藏的算力倍数”，并称这是看涨信号。他还写道“US open-weights FTW!”，公开支持美国开放权重模型。

Sources: [Compute multiples](https://x.com/amasad/status/2138832658750939422); [US open-weights](https://x.com/amasad/status/2138704288365101503)

### Guillermo Rauch

Vercel CEO Guillermo Rauch called a model family he highlighted "huge," saying it is "the first model family with the explicit goal of helping you achieve RSI, rather than blocking it." He added that it "feels like the thing that defines the AI race."

Vercel CEO Guillermo Rauch 称他重点提到的一个模型家族“巨大”，因为它是“首个以帮助用户实现 RSI 而非阻止 RSI 为明确目标的模型家族”。他补充说，这“感觉像是定义 AI 竞赛的东西”。

Sources: [RSI model family](https://x.com/rauchg/status/2138769433577611699)

### Aaron Levie

Box CEO Aaron Levie expects cybersecurity to dominate enterprise AI in 2027 because agents create new attack vectors and need secure access to data and tools before automation can scale. He predicts a shift from people supervising agents at every step to parallel agent swarms, moving gains from 20-30% productivity lifts toward 10-100x, with agents becoming the dominant enterprise users of data and tools. Levie also expects "everything looks like code," workflow-specific evals, organized context, vertical applied-layer partners, and forward-deployed engineers to be decisive, with effective adopters standing out sharply from peers.

Box CEO Aaron Levie 预计，2027 年企业级 AI 扩散的关键词包括网络安全、agent 集群、类代码工作与 eval。他认为，企业必须先解决 agent 带来的新攻击面，并安全地向 agent 提供数据与工具，否则 agent 自动化无法规模化；当工作流不再需要人逐步盯着 agent 时，后台并行运行的 agent 可能把生产力提升从 20% 至 30% 推到 10 到 100 倍，并成为企业数据和工具的主要使用者。Levie 还认为，“一切都像代码”、面向核心工作流的 eval、整理好的上下文、垂直应用层合作伙伴以及 FDE 都会成为关键优势，采用得好的前沿团队会显著领先。

Sources: [2027 enterprise AI predictions](https://x.com/levie/status/2138684821333537222)

### Garry Tan

Y Combinator President and CEO Garry Tan shared his default software factory: Capy plus OpenClaw and GStack, which can be invoked by telling an agent to "use garry's software factory." He said he cut GStack down significantly over the past month and relies on evals to keep only context that improves outcomes over bare no-skill runs.

Y Combinator 总裁兼 CEO Garry Tan 分享了他的默认软件工厂：用 Capy 搭配 OpenClaw 和 GStack，只需对 agent 说“use garry's software factory”即可调用。他表示，自己在过去一个月里大幅精简了 GStack，并用 eval 确保只保留能优于无 skill 基线的上下文。

Sources: [Software factory](https://x.com/garrytan/status/2138825052661711159); [GStack evals](https://x.com/garrytan/status/2138824894683271242)

### Zara Zhang

Zara Zhang wrote that "taste is a skill that can be cultivated through practice."

Zara Zhang 写道：“品味是一项可以通过练习培养的技能。”

Sources: [Taste](https://x.com/zarazhangrui/status/2138698515694109179)

## Podcast

### Creating Luck and Latent Space ft Gergely Orosz and 2026 Greatest Hits (Year in Review)

**The Takeaway:** Luck is not something you wait for; it is an outcome you engineer by learning in public, preparing to recognize openings, and building a platform that attracts the right people and opportunities.

Swyx is a software engineer who founded the AI Engineer conference series and hosts Latent Space. His career shows how public work compounds: a single clear explanation can reach the right mentor, turn into collaboration, and eventually create a platform others can use. His framing is refreshingly concrete: instead of dividing people into lucky and unlucky, expand your luck surface area by shipping more and telling people about it, then prepare so deeply that you notice openings others miss. He points to the discovery of penicillin as an example: the scientist had spent years looking for a bacteria-killing enzyme, which is why he recognized the mold's effect. Magnetic luck comes later, when a body of work creates an inbound funnel. Swyx recalls tweeting about JavaScript, TypeScript, and React for a year with little response, then writing a detailed breakdown of Concurrent React after watching JSConf Iceland 2018 live; when Dan Abramov amplified it, opportunities followed.

The same logic applies to category creation. Swyx spent two months writing "The Rise of the AI Engineer," looped in smart collaborators, bought the AI Engineer domain for $40,000, and booked a conference before launching the field. He was copying a pattern he had seen in mobile, DevOps, and data engineering: new disciplines form when they acquire distinct problems, tools, and communities. "My entire worldview changed when I realized that luck can be created," he wrote. "More precisely, you can actively create optimal conditions for lucky things to happen to you."

After 134 episodes and 153 hours of Latent Space in 2026, his 2027 emphasis is learning "just in time" rather than "just in case": making the archive searchable and usable through agents, while preserving the depth that helps engineers and founders apply ideas at work. The practical instruction is simple: when you hit a boundary, ask why you cannot do something, then build the solution that removes it.

**核心结论：** 运气不是等来的，而是通过公开学习、为识别机会做好准备，以及搭建能吸引合适的人与机会的平台，主动设计出来的。

Swyx 是一名软件工程师，创办了 AI Engineer 会议系列，并主持 Latent Space。他的职业路径说明公开作品如何产生复利：一次清晰的解释可以触达合适的导师，演变成合作，最终搭建出一个他人也能使用的平台。他的框架很具体：与其把人分成幸运和不幸运，不如通过持续交付并让更多人看到来扩大自己的“运气接触面”，再通过足够深的准备，看见别人忽略的机会。他举了青霉素的发现为例：那位科学家已经寻找能杀菌的酶很多年，所以才会注意到霉菌的作用。所谓“磁力型运气”出现得更晚，当作品积累到一定程度，机会会主动找上门。Swyx 回忆，自己曾连续一年发 JavaScript、TypeScript 和 React 内容却反响寥寥，后来在现场观看 JSConf Iceland 2018 后写出关于 Concurrent React 的详细拆解；Dan Abramov 转发后，机会随之而来。

同样的逻辑也适用于创造新品类。Swyx 花了两个月写《The Rise of the AI Engineer》，邀请合作者参与，用 4 万美元买下 AI Engineer 域名，并在启动这一领域前就预订了会议。他复制的是自己在移动开发、DevOps 和数据工程中见过的模式：当一门新学科拥有独立的问题、工具和社区时，一个新领域就形成了。“当我意识到运气可以被创造时，我的整个世界观都变了，”他写道，“更准确地说，你可以主动为幸运的事情发生创造最佳条件。”

2026 年，Latent Space 制作了 134 期节目、共 153 小时内容。到了 2027 年，他强调的是“just in time”学习，而不是“just in case”囤积：让资料库可搜索，并能通过 agent 使用，同时保留帮助工程师和创始人把想法落到工作中的深度。行动建议很简单：当你碰到边界时，问自己为什么做不到，然后去构建能移除这个边界的解决方案。

Source: [Latent Space year in review](https://www.youtube.com/@LatentSpacePod)

## Blog

The validated blog feed contained no new qualifying items.

经过验证的博客 feed 中没有新的合格条目。

Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders
