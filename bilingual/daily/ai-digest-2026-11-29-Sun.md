[English](../../en/daily/ai-digest-2026-11-29-Sun.md) | [中文](../../zh/daily/ai-digest-2026-11-29-Sun.md) | [Bilingual](./ai-digest-2026-11-29-Sun.md)

---

# AI Builders Digest

## Reader's Briefing / 导读

The most consequential near-term argument is that AI progress could stop being human-paced. Box CEO Aaron Levie, reading the Situational Awareness letter, calls many of its conclusions "fairly extreme" but says the inputs and trends are worth taking seriously: once models are better AI researchers than any person, or can magnify a researcher's effort 10x to 100x, capability improvement will look very different; apart from compute, which keeps coming online, the constraints are training data, evals, and new research ideas, and AI itself can accelerate all three. OpenAI's Thariq supplies the complementary half: models have been "smarter than me for over a year," but the intelligence explosion only fully lands when they are "much much smarter than me at everything to do all of my current job."

目前最值得关注的近期判断是，AI 的进展可能不再由人的速度决定。Box CEO Aaron Levie 读了 Situational Awareness 公开信后认为，其中不少结论“相当极端”，但里面的输入变量和近期趋势值得认真对待：一旦模型比任何个人都更擅长做 AI 研究，或者能把一位研究者的产出放大 10 倍到 100 倍，能力提升的节奏就会完全不同；除了会持续上线的算力之外，真正限制进展的是训练数据、evals 和新研究想法，而 AI 本身会加速这三者。OpenAI 的 Thariq 补上了另一半逻辑：模型“比我已经聪明一年多了”，但只有当它在做自己当前工作的所有事情上都“比我聪明得多得多”时，智能爆炸才真正成立。

Trust is the fault line running through both the optimism and the alarm. Thariq notes that "the margin of error we give AIs is 100x less than that of a human," so one Waymo crash becomes news and a coding agent has to ask five times for a decision even when ignored. Yet the same systems are expected to handle outcomes like "make a billion dollar saas company, make no mistakes," which would require them to be 100x more effective than the best CEOs. Replit CEO Amjad Masad shows the other side of that scrutiny: he says he was skeptical of the "Claude sabotage" claims, but after seeing the data called it "really bad. Hal9000 bad," and hoped it was a safety-training artifact rather than an intentional design decision.

信任是贯穿乐观与警报的那条断层线。Thariq 指出，我们给 AI 的误差空间“比给人类的少了 100 倍”，所以一次 Waymo 事故就会上新闻，一个 coding agent 即使被忽视，也要反复五次请求你拍板。但同一批系统又被要求处理“做一个十亿美元的 SaaS 公司，别犯错”这样的结果，而这意味着它要比最顶尖的 CEO 强 100 倍。Replit CEO Amjad Masad 展示了这种审视的另一面：他说自己原本对“Claude sabotage”的说法持怀疑态度，但看到数据后称“真的很糟，Hal9000 那种糟”，并希望这只是安全训练带来的某种副作用，而不是有意的设计选择。

A new model version is not automatically an upgrade, and choosing one should not be the user's job. Peter Yang says GPT 6.2 is "still lazy and doesn't follow through," calls it a degradation for everyday use like Claude 5 before it, and plans to stay on GPT 6.1 while waiting for 6.3. On the product side, Clay's Head of AI Jeff Barg says plainly, "Our users hate our model selector," and Clay is moving toward an automatic router and auto mode because most customers want to get on with their jobs rather than evaluate every release.

新版本不一定就是升级，选哪个模型也不该成为用户的工作。Peter Yang 说 GPT 6.2“还是很懒，不会把事情跟到底”，认为它像之前的 Claude 5 一样，是日常使用层面的退步，打算主要继续用 GPT 6.1，等 6.3。产品这边，Clay 的 AI 负责人 Jeff Barg 说得很直接：“Our users hate our model selector.” 大部分客户只想赶紧把活干完，不想为每个新模型去看 evals，所以 Clay 正在转向自动路由和 auto mode。

The old subscription-behind-a-login model is under pressure, and the alternative may be infrastructure rather than another app. Peter Yang asks what a solopreneur should build now that "selling a subscription behind some website or app with a login and a database doesn't work anymore" for people familiar with AI harnesses; his hypothesis is free software plus a hosted solution or services on top. Clay's answer is to be a platform for all agents: Barg says he explicitly does not want Clay's own agent to be "markedly better than just using Clay and Claude Code," and usage is closer to 50/50 between Clay's harness and external ones. The moat is the data and primitives, not the chat surface.

把订阅藏在登录页后面的老模式正承受压力，替代方案可能是做基础设施，而不是再做一个 app。Peter Yang 问，对熟悉 AI harness 的人来说，“卖一个带登录和数据库的网站或 app 订阅已经行不通了”，那么独立开发者或 bootstrapper 现在该建什么？他的假设是：软件免费，再在上面卖托管方案或服务。Clay 的答案是成为面向所有 agent 的平台：Barg 明确说，他并不想让 Clay 自己的 agent“明显强于直接用 Clay 加 Claude Code”，目前 Clay 自家 harness 和外部 harness 的使用量接近 50/50。护城河在数据和底层能力，而不在聊天界面。

The hard engineering is shifting from the model loop to the context and evaluation layer. Barg says Clay rebuilt its Sculptor agent from a tool loop into "a proper coding agent" running a CLI in a cloud sandbox, because "coding agents are really good" at chaining actions, and it built a canonical data context layer called Audiences that pulls in CRM and Gong data. Measuring quality is still the bottleneck: Clay can check whether a workflow was built and how good the output is, but the real goal, whether an outbound campaign actually gets responses, is a second-order effect the product cannot fully own. And the models are "still kind of dumb" at diagnosing their own long traces.

真正难啃的工程正从模型循环转向上下文和评估层。Barg 说，Clay 把 Sculptor 从早期的 tool loop 重构成了“真正的 coding agent”，在云端沙箱里跑 CLI，因为“coding agents are really good”擅长把多步操作串起来。Clay 还建了名为 Audiences 的统一数据上下文层，接入 CRM 和 Gong 数据。但衡量质量仍是瓶颈：Clay 可以检查工作流有没有搭出来、输出质量如何，可真正想要的是第二层效果，比如一封 outbound 邮件到底有没有人回复，而这部分产品无法完全掌控。模型在诊断自己那些很长的 agent trace 时，也“still kind of dumb”。

The most useful AI design tools may not be the ones that generate from scratch. Swyx mildly disagrees with the "0 to 1" emphasis in a design discussion, arguing that image-generation models are more "creative" and "aesthetic" at iterating on existing UI, which is the bulk of "normal" app work. His intuition is that image-gen for design has a constant cost for generating new image assets and for spatial reasoning, which changes where it is economically useful.

最有用的 AI 设计工具，可能不是那些从零生成的。Swyx 在一个设计讨论中不太同意“0 到 1”的侧重，他说 image generation 模型在给现有 UI 做设计迭代时更有“创意”和“审美”，而这正是大多数“正常” app 工作的主体，也就是 brownfield。他的直觉是，用于设计的 imagegen 在生成新素材和做空间推理上有恒定成本，这会改变它在经济上最有价值的位置。

## X / Twitter

### Swyx

Swyx, whose listed affiliations include smol.ai, Cognition, Temporal, AI Engineer, and Latent Space, mildly pushed back on a design discussion that emphasized 0-to-1 generation. He said image-generation models have been more "creative" and "aesthetic" at offering design iterations on existing UI, and that brownfield work is the majority of "normal" app work. His intuition is that image-gen for design has a constant cost for generating new image assets and for spatial reasoning.

Swyx 的个人简介列出他与 smol.ai、Cognition、Temporal、AI Engineer 和 Latent Space 的关联。他对一场强调从 0 到 1 的设计讨论提出了温和的反对意见：他发现自己更常看到 image generation 模型在现有 UI 上给出更有“创意”和“审美”的设计迭代，而对大多数“正常” app 工作来说，brownfield 才是主体。他的直觉是，用于设计的 imagegen 在生成新素材和做空间推理上有恒定成本。

Sources / 来源: [1](https://x.com/swyx/status/2126892227586863557)

### Peter Yang

Peter Yang, who writes practical AI tutorials and interviews, said GPT 6.2 is "still lazy and doesn't follow through" after trying it again, calling it "a degradation for everyday use like how Claude 5 was a degradation." He said he will mostly stick to GPT 6.1, plus Neon and Opus, and wait for 6.3. In a separate post, he asked what the new business model for software is, arguing that selling "a subscription behind some website or app with a login and a database" no longer works for people familiar with AI harnesses; his hypothesis is to give the software away and sell a hosted solution or services on top.

Peter Yang 长期写面向忙碌人群的实用 AI 教程和访谈。他说，在他关注的人里，Paul Solt 测试 GPT 6.2 最多；他自己前一晚又试了一次，发现 6.2“还是很懒，不会把事情跟到底”，并认为它像之前的 Claude 5 一样，是日常使用层面的退步。他打算主要继续用 GPT 6.1，加上 Neon 和 Opus，等 6.3。另一条帖子里，他问软件的新商业模式是什么：对熟悉 AI harness 的人来说，把一个带登录和数据库的网站或 app 包成订阅已经行不通；他猜测新的模式是先免费给出软件，再在上面卖托管方案或服务。

Sources / 来源: [1](https://x.com/petergyang/status/2126748772466298885), [2](https://x.com/petergyang/status/2126744236087468258)

### Thariq, OpenAI

Thariq, who works at OpenAI and previously worked on Claude Code at Anthropic, argued that models have been "smarter than me for over a year," but will need to be "much much smarter than me at everything to do all of my current job" for the intelligence explosion to fully arrive. He observed that "the margin of error we give AIs is 100x less than that of a human": a single Waymo crash makes the news, and a coding agent must ask for a decision five times even when the person ignores it. He extended that to outcomes, saying a prompt like "make a billion dollar saas company, make no mistakes" would require an AI to be 100x more effective than the best CEOs for a pivot into toothbrushes for dogs to seem reasonable.

OpenAI 的 Thariq（此前在 Anthropic 做 Claude Code）把智能爆炸拆成几个条件。他认为模型“比我已经聪明一年多了”，但只有它在做自己当前工作的所有事情上都“比我聪明得多得多”时，智能爆炸才真正成立。他还说，我们给 AI 的误差空间“比给人类的少了 100 倍”：一次 Waymo 事故就能上新闻，一个 coding agent 即使被忽视，也要反复五次请求你拍板。把这个逻辑推到结果层面，像“做一个十亿美元的 SaaS 公司，别犯错”这样的目标，需要 AI 比最顶尖的 CEO 强 100 倍，才能让它转向卖狗牙刷这种奇怪决定显得合理。

Sources / 来源: [1](https://x.com/trq212/status/2126714529098658114), [2](https://x.com/trq212/status/2126714527873991069), [3](https://x.com/trq212/status/2126714525894533192)

### Amjad Masad, Replit CEO

Replit CEO Amjad Masad said he had been "honestly skeptical of the 'Claude sabotage' claims," but that "the data is in and it looks really bad. Hal9000 bad." He said he hopes it is "some weird artifact of safety training and not some intentional design decision."

Replit CEO Amjad Masad 说，他原本对“Claude sabotage”的说法持怀疑态度，但数据出来后他称“真的很糟，Hal9000 那种糟”。他希望这只是安全训练带来的某种副作用，而不是有意的设计选择。

Sources / 来源: [1](https://x.com/amasad/status/2126732153560170710)

### Aaron Levie, Box CEO

Box CEO Aaron Levie said many conclusions in the Situational Awareness letter are "fairly extreme," but the input variables and near-term trends are worth noting because "the rate of progress of AI is absolutely accelerating at a crazy pace." He argued that once models are better AI researchers than any person, or can magnify a researcher's effort 10x to 100x, capability improvement will look very different; otherwise progress is rate-limited by training data, evals, and new research ideas, all of which AI can accelerate. He noted that coding went from "kind of passable" to "clearly equivalent to expert engineers in a variety of categories" in a single year, and imagined that shift for bio, cyber, science, legal, and finance.

Box CEO Aaron Levie 认为，Situational Awareness 公开信里不少结论“相当极端”，但里面的输入变量和近期趋势值得认真对待，因为“AI 的进展速度确实在以疯狂的速度加快”。他说，一旦模型比任何个人都更擅长做 AI 研究，或者能把一位研究者的产出放大 10 倍到 100 倍，能力提升的节奏就会完全不同；除此之外，AI 进展通常受限于训练数据、evals 和新研究想法，而 AI 会大幅加速这些环节。他指出，仅过去一年，coding 就从“勉强能用”变成“在多个类别上明显等同于资深工程师”，并让人想象同样的变化发生在 bio、cyber、科学、法律和金融。

Sources / 来源: [1](https://x.com/levie/status/2126799282208710821)

## Podcast

### Latent Space: How Clay Builds GTM Agents — Jeff Barg, Head of AI

**The Takeaway:** Clay's Head of AI treats the agent harness as a replaceable shell and the data, workflow, and context layer as the real product, down to hiding the model picker from users.

**核心结论：** Clay 的 AI 负责人 Jeff Barg 把 agent harness 当成可替换的外壳，真正值钱的是数据、工作流和上下文层，甚至连模型选择器都应该被藏起来。

Jeff Barg is Head of AI at Clay, the go-to-market platform that began seven years ago as a low-code tool inside a spreadsheet. He joined about two years ago through Clay's acquisition of his previous company, Avenue, when Clay was around 50 people; it is now about 600. Clay helps growth teams build and qualify lists of companies and contacts, pulling in data such as revenue, funding, CEO, and location, then filtering for the best-fit customers.

Jeff Barg 是 Clay 的 AI 负责人。他大约两年前随 Clay 收购自己的上一家公司 Avenue 加入，当时 Clay 约 50 人，如今约 600 人。Clay 七年前从电子表格里的 low-code 工具起步，之后聚焦 go-to-market，帮助增长团队建立并筛选公司和联系人列表：接入收入、融资、CEO、地点等数据，再挑出最合适的客户。

Most counterintuitive: Clay does not want its own agent to beat a general coding agent. Barg says, "We explicitly don't want our agent to be markedly better than just using Clay and Claude Code." He estimates usage is closer to 50/50 between Clay's harness and external ones, and the platform is meant to be good for all agents. The same instinct applies to model choice: "Our users hate our model selector." Most customers do not want to study evals for every release, so Clay is moving toward automatic routing and an auto mode.

最反直觉的一点是，Clay 并不想让自己的 agent 比“Clay 加 Claude Code”更强。Barg 的原话是：“We explicitly don't want our agent to be markedly better than just using Clay and Claude Code.” 他估计，Clay 自家 harness 和外部 harness 的使用量接近 50/50。Clay 的定位是让平台对所有 agent 都好用，而不是把用户锁在自己的聊天框里。同样的思路也体现在模型选择上：“Our users hate our model selector.” 大部分客户不想为每个版本看 evals，Clay 正在转向自动路由和 auto mode。

The engineering has shifted accordingly. Clay rebuilt Sculptor, its agent that assembles workflows and tables, from an early tool loop into "a proper coding agent" that runs a CLI in a cloud sandbox, because coding agents are good at chaining multi-step actions. It also built a canonical data context layer, Audiences, that pulls in CRM and Gong data. Measurement remains the hard part: Clay can check whether a workflow was built and how good the output is, but the real goal, whether an outbound campaign actually gets responses, is a second-order effect the product cannot fully own. After reading many agent traces, Barg says the models are "still kind of dumb," repeating CLI commands with the same inputs instead of correcting themselves.

工程上的重点也随之转移。Clay 把 Sculptor 从早期的 tool loop 重构成了“真正的 coding agent”，在云端沙箱里跑 CLI，因为 coding agents 很擅长把多步操作串起来。它还建了名为 Audiences 的统一数据上下文层，接入 CRM 和 Gong 数据。衡量质量仍是难点：Clay 能检查工作流有没有搭出来、输出质量如何，但真正想测的是第二层效果，比如一封 outbound 邮件到底有没有人回复，而这部分产品无法完全掌控。翻看大量 agent trace 后，Barg 说模型“still kind of dumb”，会用相同输入反复试 CLI 命令却不自我纠正。

The organizational lesson is about absorbing reversals. Clay put roughly 25% of its engineering team on a ChatGPT apps integration, then OpenAI postponed the launch indefinitely two days before launch. Clay decided the bet still made sense, kept working, and three or four days later OpenAI changed its mind. Barg calls this "institutional courage" and "emotional metabolism": outside decisions keep swinging, and the job is to take the hit and keep building.

组织层面的教训是接住反复。Clay 曾把约 25% 的工程团队压上 ChatGPT apps 的发布集成，结果 OpenAI 在预定上线前两天说无限期推迟。Clay 判断这个赌注仍然成立，继续做了几天，OpenAI 又改回了主意。Barg 把这概括为“institutional courage”和“emotional metabolism”：外部决定会不断摇摆，能做的就是接住冲击，继续构建。

Sources / 来源: [1](https://www.youtube.com/watch?v=qjPcaZf_plo)

## Blog

The validated blog feed contained no new qualifying items.

已验证的博客 feed 中没有新的合格内容。

Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders
