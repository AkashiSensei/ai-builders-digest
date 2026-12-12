[English](../../en/daily/ai-digest-2026-12-11-Fri.md) | [中文](../../zh/daily/ai-digest-2026-12-11-Fri.md) | [Bilingual](./ai-digest-2026-12-11-Fri.md)

---

# AI Builders Digest

## Reader's Briefing / 导读
Agentic work is shifting from a chat turn to a persistent workstream. Anthropic's Claude Duet now spans iOS, Android, Mac, and web, can start a project or Claude Code session, and can check on a session running on a user's computer. Nan Yu says Codex has undergone a major simplification pass after feedback that the app felt too complex, while Boris Cherny describes talking through a to-do list on a walk and returning to a working PR or landed code. Lovable's Fabian Hadin describes the same direction at production scale, with forked agents and computers working in parallel on software tasks.

Agent 工作正在从一次聊天回合变成持续运行的工作流。Anthropic 的 Claude Duet 已覆盖 iOS、Android、Mac 和网页端，可以启动 project 或 Claude Code session，也能检查用户电脑上正在运行的 session。Nan Yu 表示，Codex 团队在听到应用变得过于复杂的反馈后完成了一轮大幅简化；Boris Cherny 则描述自己散步时把 to-do list 讲给 Duet，回来时 Claude 已经产出可用的 PR 或直接落地代码。Lovable 的 Fabian Hadin 也描述了同一方向在生产规模下的形态：分叉 agent 和 computer，让它们并行处理软件任务。

Model choice is becoming an evaluation and routing problem. Vercel CEO Guillermo Rauch says Vercel built harder internal Next.js evals with Harbor and concluded that Fable is the strongest model by IQ while Neon has the best price-performance, with the company's job shifting from developer-experience engineering to eval engineering. Peter Yang says the Antigravity team is preparing a harness change comparable to the jump from Gemini 3.5 to Neon. Lovable routes simple requests to smaller or fine-tuned open-source models and escalates to larger models when confidence drops.

模型选择正在变成评测与路由问题。Vercel CEO Guillermo Rauch 表示，Vercel 用 Harbor 基于公司内部最难解决的 Next.js 问题构建了更难的 eval，并得出结论：Fable 的 IQ 最高，Neon 的性价比最好，而公司的工作已经从 developer experience engineering 转向 eval engineering。Peter Yang 说，Antigravity 团队正在准备一次 harness 升级，程度类似从 Gemini 3.5 跳到 Neon。Lovable 会把简单请求路由到更小或经过 fine-tuning 的开源模型，在不确定时再升级到更大的模型。

Verification is now the boundary on agent autonomy. Claude Duet asks about a third less often before email, calendar, and document work, but still asks for approval before payments and deletions. Rauch frames evals as the way to get agents to perform, and Hadin argues that parallel agents can scale only when their work can be verified. For Lovable's business-building users, that verification has to extend beyond build and type errors to whether customers pay and receive value.

可验证性正在成为 agent 自主性的边界。Claude Duet 在处理 email、calendar 和文档工作前少问了约三分之一的问题，但在付款和删除等高风险操作前仍会请求批准。Rauch 把 eval 视为让 agent 发挥性能的核心手段，Hadin 则认为，只有当工作可以被验证时，并行 agent 才能扩展。对 Lovable 那些想创建业务的用户来说，验证还必须从 build error 和 type error 延伸到客户是否付费、是否真正获得价值。

Enterprise opportunity is moving from model access to diffusion. Box CEO Aaron Levie sees arbitrage in bridging frontier AI and real company work, with openings for internal AI and forward-deployed engineering roles, deployment companies, applied AI firms, and agent-native services firms. Lovable is pushing in a similar direction by adding payments, analytics, A/B testing, and eventually incorporation and banking capabilities around generated software.

企业机会正在从模型接入转向扩散落地。Box CEO Aaron Levie 认为，把前沿 AI 与公司内部真实工作连接起来存在巨大套利空间，机会包括企业内部的 AI 与 forward-deployed engineering 岗位、部署公司、提供端到端方案的应用 AI 公司，以及直接交付完整结果的 agent-native 服务公司。Lovable 也在朝类似方向推进，在生成软件周围加入 payments、analytics、A/B testing，并计划进一步处理公司注册和银行能力。

Open models are being framed as both an ethical default and a policy fight. Replit CEO Amjad Masad argues that AI trained on public data should be a public good, with at least pretrained base models made public while companies keep private post-training on private data and environments. Y Combinator President and CEO Garry Tan separately says open-weight models should remain legal. Both posts treat openness as a live question about who can build on the technology.

开放模型同时被视为一种伦理默认选项和一项政策议题。Replit CEO Amjad Masad 认为，基于公开数据训练的 AI 应该成为公共物品，至少预训练 base model 应该公开，而公司可以保留基于私有数据和环境做 post-training 的私有模型。Y Combinator 总裁兼 CEO Garry Tan 也呼吁让 open-weight models 保持合法。两人的帖子都把开放性视为一个仍在进行中的问题：谁可以在这项技术之上继续构建。

The frontier is also moving into physical interfaces and scientific discourse. Google VP Josh Woodward launched glasses that weigh 41 grams, run up to nine hours on a charge, translate more than 70 languages live, and include a physical off switch. Meta Senior Director Madhu Guru predicts breakthroughs in biology, medicine, and materials science and jokes that people will need strong opinions on each within hours. Garry Tan adds that speech-to-speech is a major capability for multimodal models doing real work.

前沿也在进入物理界面和科学讨论。Google VP Josh Woodward 发布了重 41 克、单次充电最长可用 9 小时、支持 70 多种语言实时翻译并带有物理关闭开关的眼镜。Meta AI 高级总监 Madhu Guru 预测生物学、医学和材料科学将出现突破，并调侃人们需要在几小时内对所有这些领域形成强烈观点。Garry Tan 还认为，speech-to-speech 对真正执行任务的多模态模型意义重大。

## X / Twitter
### Google VP Josh Woodward
Google VP Josh Woodward announced that the glasses are available starting today. He said they weigh 41 grams, last up to nine hours on a single charge, translate more than 70 languages live, and have a physical off switch. He also praised the audio for phone calls on the go and listening to music.

Google VP Josh Woodward 宣布，这款眼镜从今天开始发售。他说，眼镜重 41 克，单次充电最长可用 9 小时，支持 70 多种语言实时翻译，并带有物理关闭开关。他还称赞了音频效果，认为很适合在移动中打电话或听音乐。

Source: https://x.com/joshwoodward/status/2131074439009947711

### Anthropic's Claude
Claude Duet is now available on iOS, Android, Mac, and web; Enterprise plans can request private beta access through sales, and Anthropic is working to bring it to the EEA, the UK, and Switzerland next. Anthropic describes Duet as a separate app for coordinating work across Claude, where users can start a project or Claude Code session and choose what it can read and act on. It asks about a third less often before email, calendar, and document-related work, and users can tell it once which steps it can take without asking, though it still asks for approval before higher-risk actions such as payments and deletions.

Claude Duet 现在已覆盖 iOS、Android、Mac 和网页端；Enterprise 套餐可以通过销售团队申请 private beta，Anthropic 下一步将把它带到 EEA、英国和瑞士。Anthropic 把 Duet 描述为一个独立应用，用来协调用户跨 Claude 的工作；用户可以从中启动 project 或 Claude Code session，并选择它可以读取和操作什么。它在开始处理 email、calendar 和文档相关工作前少问了约三分之一的问题，用户也可以一次性告诉它哪些步骤无需再问，但在付款和删除等高风险操作前，它仍会请求批准。

Sources: https://x.com/claudeai/status/2131090980371575010 https://x.com/claudeai/status/2131090978971033981 https://x.com/claudeai/status/2131090975585914994

### Boris Cherny, who works on Claude at Anthropic
Boris Cherny said he talks through his to-do list with Duet on walks, and by the time he returns Claude has either produced a working PR or landed code ready to use. From the same thread he can start a project or Claude Code session, or check on one running on his computer. Duet is out of research preview with no waitlist on Pro, Max, Ultra, and Team plans where it is available.

Boris Cherny 说，自己会在散步时把 to-do list 讲给 Duet，等他回来时，Claude 要么已经产出一个可用的 PR，要么已经把代码落地到可以直接使用的状态。他还能在同一个 thread 里启动 project 或 Claude Code session，或检查自己电脑上正在运行的 session。Duet 已经走出 research preview，在支持该功能的 Pro、Max、Ultra 和 Team 套餐上无需等待名单。

Source: https://x.com/bcherny/status/2131105499487887415

### Nan Yu, who works on Codex at OpenAI
Nan Yu said the Codex team heard feedback that the app had become too complex and completed a major round of simplification. He said things are starting to feel much nicer and that the team will keep pushing quality and usability.

Nan Yu 说，Codex 团队听到了用户关于应用变得过于复杂的反馈，并完成了一轮大幅简化。他表示，整体体验已经开始明显变好，团队会继续提升质量和易用性。

Source: https://x.com/thenanyu/status/2131080812401737931

### Peter Yang, who publishes practical AI tutorials and interviews
Peter Yang said the Antigravity team is preparing harness work comparable to the jump from Gemini 3.5 to Neon, based on a dinner conversation with Kevin Hou. He also argued that LinkedIn is overwhelmed by AI slop, said he uses a Grok bot on X to block AI-slop replies, and warned that social media could die if the problem is not brought under control.

Peter Yang 说，根据他与 Kevin Hou 的一次晚餐交流，Antigravity 团队正在准备一次 harness 升级，程度类似从 Gemini 3.5 跳到 Neon。他还认为 LinkedIn 已经被 AI slop 淹没，说自己在 X 上使用 Grok bot 屏蔽 AI slop 回复，并警告如果这个问题得不到控制，社交媒体可能会走向死亡。

Sources: https://x.com/petergyang/status/2131183066236465495 https://x.com/petergyang/status/2131199082932977989

### Meta Senior Director of AI Madhu Guru
Madhu Guru argued that model intelligence is growing exponentially and joked that people's larp game may not keep up. He predicted coming breakthroughs in biology, medicine, and materials science and said people will need to develop strong opinions on all of them within hours.

Madhu Guru 认为模型智能正在指数级增长，并调侃人们的 larp 游戏可能跟不上。他预测生物学、医学和材料科学将出现突破，并表示人们需要在几小时内对所有这些领域形成强烈观点。

Source: https://x.com/realmadhuguru/status/2131193127457403283

### Replit CEO Amjad Masad
Amjad Masad argued that AI trained on public data should be a public good. He said Replit trained coding models in 2022 and 2023, and that training on open-source code made it ethically obvious to him that the model should be open-source too. He proposed that pretrained base models should at minimum be public, while companies can keep private models post-trained on private data and environments. He also made a T-shirt containing the full weight of a language model downloaded from Hugging Face, in the spirit of 1990s RSA protest T-shirts.

Amjad Masad 认为，基于公开数据训练的 AI 应该成为公共物品。他说 Replit 在 2022 年和 2023 年训练过 coding model，而既然训练使用了开源代码，那么模型也应当开源，这在伦理上是显而易见的选择。他提出，至少预训练 base model 应该公开，而公司可以保留基于私有数据和环境做 post-training 的私有模型。他还制作了一件 T 恤，上面印着从 Hugging Face 下载的完整语言模型权重，以此呼应 1990 年代抗议加密限制的 RSA T 恤。

Sources: https://x.com/amasad/status/2131273343470915880 https://x.com/amasad/status/2131109776130252818

### Vercel CEO Guillermo Rauch
Guillermo Rauch said Vercel built harder stealth Next.js evals with Harbor, based on the hardest internal problems the company has solved in Vercel codebases. He said the data confirms Fable is the smartest model by IQ and Neon is the best price-performance model available, while stressing that models still have a long way to go. His conclusion is that Vercel's job has shifted from developer-experience engineering to eval engineering.

Guillermo Rauch 说，Vercel 用 Harbor 基于公司在 Vercel codebase 中解决过的最难内部问题，构建了更难的 stealth Next.js eval。他表示，数据证实 Fable 是 IQ 最高的模型，Neon 是当前性价比最好的模型，同时强调模型仍有很长的路要走。他的结论是，Vercel 的工作已经从 developer experience engineering 转向 eval engineering。

Source: https://x.com/rauchg/status/2131082259918938388

### Box CEO Aaron Levie
Aaron Levie argued that the pace of AI change creates substantial arbitrage for people who can bridge the frontier with real work inside companies. He said almost every week brings a new harness best practice, model, capability, security paradigm, or way to orchestrate agents, and that enterprises will struggle to keep up with both the technology and the process change. He listed opportunities in internal AI and forward-deployed engineering roles, deployment companies, applied AI companies selling end-to-end solutions, and agent-native services firms that deliver complete outcomes.

Aaron Levie 认为，AI 的变化速度给那些能把前沿技术与公司内部真实工作连接起来的人带来了巨大套利空间。他说，几乎每周都会出现新的 harness 最佳实践、新模型、新能力、新的安全范式或新的 agent 编排方式，企业既要跟上技术，也要跟上流程变化，这会非常困难。他列出了几类机会：企业内部的 AI 与 forward-deployed engineering 岗位、部署公司、销售端到端方案的应用 AI 公司，以及直接交付完整结果的 agent-native 服务公司。

Source: https://x.com/levie/status/2130921538115469704

### Y Combinator President and CEO Garry Tan
Garry Tan said open-weight models should stay legal. He also argued that speech-to-speech is a huge deal for multimodal models doing real work.

Garry Tan 说，open-weight models 应该保持合法。他还认为，speech-to-speech 对真正执行任务的多模态模型意义重大。

Sources: https://x.com/garrytan/status/2131265227027312837 https://x.com/garrytan/status/2131100120309694571

### FirstMark Capital VC and MAD Podcast host Matt Turck
Matt Turck described the data infrastructure market as increasingly overlapping: Datadog built a database on ClickHouse's turf, ClickHouse moved into Datadog's turf, and Databricks, Snowflake, ClickHouse, and Microsoft compete and partner across one another. He also highlighted MatanSF's argument that every piece of software will need to be continuously rewritten, noting that 70% of code in parts of Factory is AI-written and that the IDE isn't dead but is not the future.

Matt Turck 认为，数据基础设施市场的重叠正在加剧：Datadog 在 ClickHouse 的地盘上做数据库，ClickHouse 进入 Datadog 的地盘，而 Databricks、Snowflake、ClickHouse 和 Microsoft 彼此竞争又彼此合作。他还重点提到 MatanSF 的观点：每一套软件都需要被持续重写；他的 thread 指出，Factory 的部分业务中已有 70% 的代码由 AI 编写，而 IDE 并未死亡，但并不是未来。

Sources: https://x.com/mattturck/status/2131170165882773775 https://x.com/mattturck/status/2131126601186189373

## Podcast
### Inside Lovable: Engineering the $13B Vibe Coding Machine — A Latent Space × Syntax.fm Special
**The Takeaway:** Lovable's edge is not only generating code; it is turning an agentic coding loop into a full operating stack, with verification deciding how far the automation can scale.

**核心结论：** Lovable 的优势不只是生成代码，而是把 agentic coding loop 变成完整的运营栈，而可验证性决定了它能扩展多远。

Fabian Hadin, CTO and co-founder of Lovable, started from the idea of "the last piece of software": a system that could create everything else. Lovable has reached a $13 billion valuation, $600 million in annualized revenue, more than 70 million user-built projects, and over a billion monthly visits. The product evolved from a simple prompt-and-regex prototype into a full stack with compute, Postgres, inference, email, payments, analytics, A/B testing, and hosting.

Fabian Hadin 是 Lovable 的 CTO 和联合创始人。他把公司的出发点描述为 “the last piece of software”：用户描述一个产品，系统就把它构建出来。Lovable 已经达到 130 亿美元估值、6 亿美元年化收入，用户累计构建超过 7000 万个项目，每月访问量超过 10 亿次。产品从简单的 prompt 加 regex 原型，扩展到全栈能力，包括 compute、Postgres 数据库、推理、email、payments、analytics、A/B testing 和 hosting。

The technical lesson is that verification unlocks parallelism. Lovable used errors across its fleet to inject the right knowledge through RAG, then moved to multiple agents that can talk to one another, fork their computers, and run in parallel; Hadin describes 100 agents exploring the same problem and merging toward one solution. His rule is direct: "As long as you're able to verify what you're doing, you can start scaling it out." For users trying to build a business, verification also has to include whether customers pay and receive value, not just whether the build compiles. Hadin says 80% of Lovable users come to create value for others and monetize in some way.

技术层面的经验是，可验证性释放了并行能力。Lovable 用整个 fleet 中出现的错误通过 RAG 注入正确知识，随后构建了多 agent 系统，让多个 agent 对话、分叉 computer 并并行运行；Hadin 描述了 100 个 agent 探索同一个问题，再汇合到一个方案的场景。他的原则很直接：“As long as you're able to verify what you're doing, you can start scaling it out.” 对想创建业务的用户来说，验证不仅包括 build error 和 type error，还要看客户是否付费、是否真正获得价值。Hadin 说，80% 的 Lovable 用户是为了给他人创造价值并实现变现。

The contrarian advice is to build for the present capability rather than over-engineering for an imagined future model. "Build for what works today" is Hadin's summary, because there is so much value in applying current model intelligence to a concrete problem. Lovable routes simple requests to smaller or fine-tuned open-source models, sends harder work to stronger models, and now finds its main constraint in DRAM supply rather than architecture. One engineer even rewrote Vite in Rust in a week because a few hundred megabytes saved per run matters at Lovable's scale.

更有反直觉意味的建议是，为当下具备的能力构建产品，而不是为了想象中的未来模型过度工程化。Hadin 的总结是 “Build for what works today”，因为把当前模型智能应用到一个具体问题上，本身就有巨大价值。Lovable 会把简单请求路由到更小或经过 fine-tuning 的开源模型，把更难的工作交给更强的模型，而目前的主要瓶颈是 DRAM 供应，而不是架构。一名工程师还在一周内用 Rust 重写了 Vite，因为在 Lovable 的规模下，每次运行节省几百 MB 内存都很有意义。

The next frontier is the real world of business operations: incorporation, bank accounts, and cards for both users and their agents.

下一个前沿是真实世界的业务运营：公司注册、银行账户，以及分别为用户和 agent 提供信用卡。

Source: https://www.youtube.com/watch?v=BSh9_j5MtOA

## Blog
The validated feed contained no new qualifying blog posts for this run.

本次 run 的已验证 feed 中没有新的合格博客文章。

Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders
