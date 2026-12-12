[English](../../en/daily/ai-digest-2026-12-11-Fri.md) | [中文](./ai-digest-2026-12-11-Fri.md) | [双语](../../bilingual/daily/ai-digest-2026-12-11-Fri.md)

---

# AI Builders Digest

## 导读
Agent 工作正在从一次聊天回合变成持续运行的工作流。Anthropic 的 Claude Duet 已覆盖 iOS、Android、Mac 和网页端，可以启动 project 或 Claude Code session，也能检查用户电脑上正在运行的 session。Nan Yu 表示，Codex 团队在听到应用变得过于复杂的反馈后完成了一轮大幅简化；Boris Cherny 则描述自己散步时把 to-do list 讲给 Duet，回来时 Claude 已经产出可用的 PR 或直接落地代码。Lovable 的 Fabian Hadin 也描述了同一方向在生产规模下的形态：分叉 agent 和 computer，让它们并行处理软件任务。

模型选择正在变成评测与路由问题。Vercel CEO Guillermo Rauch 表示，Vercel 用 Harbor 基于公司内部最难解决的 Next.js 问题构建了更难的 eval，并得出结论：Fable 的 IQ 最高，Neon 的性价比最好，而公司的工作已经从 developer experience engineering 转向 eval engineering。Peter Yang 说，Antigravity 团队正在准备一次 harness 升级，程度类似从 Gemini 3.5 跳到 Neon。Lovable 会把简单请求路由到更小或经过 fine-tuning 的开源模型，在不确定时再升级到更大的模型。

可验证性正在成为 agent 自主性的边界。Claude Duet 在处理 email、calendar 和文档工作前少问了约三分之一的问题，但在付款和删除等高风险操作前仍会请求批准。Rauch 把 eval 视为让 agent 发挥性能的核心手段，Hadin 则认为，只有当工作可以被验证时，并行 agent 才能扩展。对 Lovable 那些想创建业务的用户来说，验证还必须从 build error 和 type error 延伸到客户是否付费、是否真正获得价值。

企业机会正在从模型接入转向扩散落地。Box CEO Aaron Levie 认为，把前沿 AI 与公司内部真实工作连接起来存在巨大套利空间，机会包括企业内部的 AI 与 forward-deployed engineering 岗位、部署公司、提供端到端方案的应用 AI 公司，以及直接交付完整结果的 agent-native 服务公司。Lovable 也在朝类似方向推进，在生成软件周围加入 payments、analytics、A/B testing，并计划进一步处理公司注册和银行能力。

开放模型同时被视为一种伦理默认选项和一项政策议题。Replit CEO Amjad Masad 认为，基于公开数据训练的 AI 应该成为公共物品，至少预训练 base model 应该公开，而公司可以保留基于私有数据和环境做 post-training 的私有模型。Y Combinator 总裁兼 CEO Garry Tan 也呼吁让 open-weight models 保持合法。两人的帖子都把开放性视为一个仍在进行中的问题：谁可以在这项技术之上继续构建。

前沿也在进入物理界面和科学讨论。Google VP Josh Woodward 发布了重 41 克、单次充电最长可用 9 小时、支持 70 多种语言实时翻译并带有物理关闭开关的眼镜。Meta AI 高级总监 Madhu Guru 预测生物学、医学和材料科学将出现突破，并调侃人们需要在几小时内对所有这些领域形成强烈观点。Garry Tan 还认为，speech-to-speech 对真正执行任务的多模态模型意义重大。

## X / Twitter
### Google VP Josh Woodward
Google VP Josh Woodward 宣布，这款眼镜从今天开始发售。他说，眼镜重 41 克，单次充电最长可用 9 小时，支持 70 多种语言实时翻译，并带有物理关闭开关。他还称赞了音频效果，认为很适合在移动中打电话或听音乐。

Source: https://x.com/joshwoodward/status/2131074439009947711

### Anthropic 的 Claude
Claude Duet 现在已覆盖 iOS、Android、Mac 和网页端；Enterprise 套餐可以通过销售团队申请 private beta，Anthropic 下一步将把它带到 EEA、英国和瑞士。Anthropic 把 Duet 描述为一个独立应用，用来协调用户跨 Claude 的工作；用户可以从中启动 project 或 Claude Code session，并选择它可以读取和操作什么。它在开始处理 email、calendar 和文档相关工作前少问了约三分之一的问题，用户也可以一次性告诉它哪些步骤无需再问，但在付款和删除等高风险操作前，它仍会请求批准。

Sources: https://x.com/claudeai/status/2131090980371575010 https://x.com/claudeai/status/2131090978971033981 https://x.com/claudeai/status/2131090975585914994

### 在 Anthropic 负责 Claude 的 Boris Cherny
Boris Cherny 说，自己会在散步时把 to-do list 讲给 Duet，等他回来时，Claude 要么已经产出一个可用的 PR，要么已经把代码落地到可以直接使用的状态。他还能在同一个 thread 里启动 project 或 Claude Code session，或检查自己电脑上正在运行的 session。Duet 已经走出 research preview，在支持该功能的 Pro、Max、Ultra 和 Team 套餐上无需等待名单。

Source: https://x.com/bcherny/status/2131105499487887415

### 在 OpenAI 负责 Codex 的 Nan Yu
Nan Yu 说，Codex 团队听到了用户关于应用变得过于复杂的反馈，并完成了一轮大幅简化。他表示，整体体验已经开始明显变好，团队会继续提升质量和易用性。

Source: https://x.com/thenanyu/status/2131080812401737931

### 实用 AI 教程与访谈作者 Peter Yang
Peter Yang 说，根据他与 Kevin Hou 的一次晚餐交流，Antigravity 团队正在准备一次 harness 升级，程度类似从 Gemini 3.5 跳到 Neon。他还认为 LinkedIn 已经被 AI slop 淹没，说自己在 X 上使用 Grok bot 屏蔽 AI slop 回复，并警告如果这个问题得不到控制，社交媒体可能会走向死亡。

Sources: https://x.com/petergyang/status/2131183066236465495 https://x.com/petergyang/status/2131199082932977989

### Meta AI 高级总监 Madhu Guru
Madhu Guru 认为模型智能正在指数级增长，并调侃人们的 larp 游戏可能跟不上。他预测生物学、医学和材料科学将出现突破，并表示人们需要在几小时内对所有这些领域形成强烈观点。

Source: https://x.com/realmadhuguru/status/2131193127457403283

### Replit CEO Amjad Masad
Amjad Masad 认为，基于公开数据训练的 AI 应该成为公共物品。他说 Replit 在 2022 年和 2023 年训练过 coding model，而既然训练使用了开源代码，那么模型也应当开源，这在伦理上是显而易见的选择。他提出，至少预训练 base model 应该公开，而公司可以保留基于私有数据和环境做 post-training 的私有模型。他还制作了一件 T 恤，上面印着从 Hugging Face 下载的完整语言模型权重，以此呼应 1990 年代抗议加密限制的 RSA T 恤。

Sources: https://x.com/amasad/status/2131273343470915880 https://x.com/amasad/status/2131109776130252818

### Vercel CEO Guillermo Rauch
Guillermo Rauch 说，Vercel 用 Harbor 基于公司在 Vercel codebase 中解决过的最难内部问题，构建了更难的 stealth Next.js eval。他表示，数据证实 Fable 是 IQ 最高的模型，Neon 是当前性价比最好的模型，同时强调模型仍有很长的路要走。他的结论是，Vercel 的工作已经从 developer experience engineering 转向 eval engineering。

Source: https://x.com/rauchg/status/2131082259918938388

### Box CEO Aaron Levie
Aaron Levie 认为，AI 的变化速度给那些能把前沿技术与公司内部真实工作连接起来的人带来了巨大套利空间。他说，几乎每周都会出现新的 harness 最佳实践、新模型、新能力、新的安全范式或新的 agent 编排方式，企业既要跟上技术，也要跟上流程变化，这会非常困难。他列出了几类机会：企业内部的 AI 与 forward-deployed engineering 岗位、部署公司、销售端到端方案的应用 AI 公司，以及直接交付完整结果的 agent-native 服务公司。

Source: https://x.com/levie/status/2130921538115469704

### Y Combinator 总裁兼 CEO Garry Tan
Garry Tan 说，open-weight models 应该保持合法。他还认为，speech-to-speech 对真正执行任务的多模态模型意义重大。

Sources: https://x.com/garrytan/status/2131265227027312837 https://x.com/garrytan/status/2131100120309694571

### FirstMark Capital 风投、MAD Podcast 主持人 Matt Turck
Matt Turck 认为，数据基础设施市场的重叠正在加剧：Datadog 在 ClickHouse 的地盘上做数据库，ClickHouse 进入 Datadog 的地盘，而 Databricks、Snowflake、ClickHouse 和 Microsoft 彼此竞争又彼此合作。他还重点提到 MatanSF 的观点：每一套软件都需要被持续重写；他的 thread 指出，Factory 的部分业务中已有 70% 的代码由 AI 编写，而 IDE 并未死亡，但并不是未来。

Sources: https://x.com/mattturck/status/2131170165882773775 https://x.com/mattturck/status/2131126601186189373

## Podcast
### Inside Lovable：打造 130 亿美元 vibe coding 机器，Latent Space × Syntax.fm 特辑
**核心结论：** Lovable 的优势不只是生成代码，而是把 agentic coding loop 变成完整的运营栈，而可验证性决定了它能扩展多远。

Fabian Hadin 是 Lovable 的 CTO 和联合创始人。他把公司的出发点描述为 “the last piece of software”：用户描述一个产品，系统就把它构建出来。Lovable 已经达到 130 亿美元估值、6 亿美元年化收入，用户累计构建超过 7000 万个项目，每月访问量超过 10 亿次。产品从简单的 prompt 加 regex 原型，扩展到全栈能力，包括 compute、Postgres 数据库、推理、email、payments、analytics、A/B testing 和 hosting。

技术层面的经验是，可验证性释放了并行能力。Lovable 用整个 fleet 中出现的错误通过 RAG 注入正确知识，随后构建了多 agent 系统，让多个 agent 对话、分叉 computer 并并行运行；Hadin 描述了 100 个 agent 探索同一个问题，再汇合到一个方案的场景。他的原则很直接：“As long as you're able to verify what you're doing, you can start scaling it out.” 对想创建业务的用户来说，验证不仅包括 build error 和 type error，还要看客户是否付费、是否真正获得价值。Hadin 说，80% 的 Lovable 用户是为了给他人创造价值并实现变现。

更有反直觉意味的建议是，为当下具备的能力构建产品，而不是为了想象中的未来模型过度工程化。Hadin 的总结是 “Build for what works today”，因为把当前模型智能应用到一个具体问题上，本身就有巨大价值。Lovable 会把简单请求路由到更小或经过 fine-tuning 的开源模型，把更难的工作交给更强的模型，而目前的主要瓶颈是 DRAM 供应，而不是架构。一名工程师还在一周内用 Rust 重写了 Vite，因为在 Lovable 的规模下，每次运行节省几百 MB 内存都很有意义。

下一个前沿是真实世界的业务运营：公司注册、银行账户，以及分别为用户和 agent 提供信用卡。

Source: https://www.youtube.com/watch?v=BSh9_j5MtOA

## Blog
本次 run 的已验证 feed 中没有新的合格博客文章。

Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders
