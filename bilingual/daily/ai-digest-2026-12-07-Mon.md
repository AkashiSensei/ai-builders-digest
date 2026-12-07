[English](../../en/daily/ai-digest-2026-12-07-Mon.md) | [中文](../../zh/daily/ai-digest-2026-12-07-Mon.md) | [Bilingual](./ai-digest-2026-12-07-Mon.md)

---

# AI Builders Digest

## Reader's Briefing / 导读

The implementation layer is the scarce resource in enterprise AI. Box CEO Aaron Levie argues that most companies still treat AI as a chat tool rather than a system that automates work, and that the gap between those two approaches is enormous. The bottleneck is not model access but the people who can fuse technology and process, which creates room for forward-deployed engineers and firms that can rewire organizations. Because the technology keeps changing, the work is never finished: enterprises have to retry old approaches and reimplement what already works.

企业 AI 最稀缺的是落地实施层。Box CEO Aaron Levie 认为，大多数公司仍把 AI 当成聊天工具，而不是能自动完成工作的系统，这两种做法的差距巨大。瓶颈不是能不能用上模型，而是有没有人能把技术和流程真正融合起来，这给 forward-deployed engineer 和帮助企业重构组织的公司留下了空间。技术还在快速变化，所以这项工作永远没有终点：企业需要反复重试过去失败的方法，也要不断重新实现已经奏效的东西。

AI engineering needs a systems discipline, not a slogan. Swyx pushes back on the year's favorite phrases, from "Software is solved" to "Taste is the bottleneck," calling them "fundamentally unserious" on their own. His case is that AI engineering should build credibility the way ML engineering did, through systems thinking rather than demo-driven hype.

AI engineering 需要系统化纪律，而不是口号。Swyx 反驳了今年流行的说法，从“Software is solved”到“Taste is the bottleneck”，认为这些说法单独拿出来都“fundamentally unserious”。他的观点是，AI engineering 应该像 ML engineering 一样，通过系统化思考建立可信度，而不是靠 demo 驱动的炒作。

Agents will not be local or remote; they will be everywhere. Vercel CEO Guillermo Rauch describes Vercel board as a harness- and model-agnostic way for agents to coordinate work across local, cloud, and hybrid environments, with users bringing their own subscriptions. He also predicts that proliferating superintelligent agents will create "overwhelming abundance" and free up time as work becomes more asynchronous, a claim that is both ambitious and a useful provocation.

Agent 不会只存在于本地或云端，而是无处不在。Vercel CEO Guillermo Rauch 把 Vercel board 描述为一种不绑定 harness 和模型的协调层，让 agent 在本地、云端和混合环境中协同工作，用户还可以自带订阅。他还预测，大量超级智能 agent 会带来“overwhelming abundance”，随着工作变得更加异步，人们的时间会被释放出来。这个判断既大胆，也值得拿来当思考的抓手。

Token spend is becoming a capital-allocation decision. Peter Yang relays an exchange with someone at Spawn who says the company tracks the ROI of every token and knows whether each spend was "regrettable or worth it." The bigger fear is the opportunity cost of underspending: fewer dollars on tokens could mean slower iOS work or missing the first big superhuman AI game. The operating question is how many token dollars can be deployed productively, not how to minimize the bill.

Token 支出正在变成资本配置问题。Peter Yang 转述了 Spawn 一位人士的说法：公司会仔细追踪每个 token 的 ROI，知道每一笔花费是“regrettable or worth it”。他们更担心少花钱带来的机会成本：token 预算太保守，可能意味着 iOS 进展更慢，或者错过第一个大型 superhuman AI 游戏。真正的运营问题不是如何压低账单，而是能把多少 token 预算有效地部署出去。

Product demand is shifting from novelty to practical augmentation. Zara Zhang says she does not need AI to generate video because it looks fake; she wants enhancement that fixes hair, lighting, and backgrounds while keeping her as herself. Nikunj Kothari, a partner at fpvventures, introduced Nock, a local tool that gives founders human-like feedback on decks and memos. Both are examples of AI that augments an existing task instead of replacing the person doing it.

产品需求正在从新奇感转向实用增强。Zara Zhang 说，她不需要 AI 去“生成”视频，因为看起来太假；她想要的是“enhancement”，让糟糕发型的日子也能有好头发，让普通环境也有好的光线和背景，同时保持她本人，而不是变成 avatar。fpvventures 的 partner Nikunj Kothari 推出了 Nock，一个完全本地运行的工具，给创始人的 deck 和 memo 提供接近真人的反馈。这两个例子都说明，AI 应该增强现有任务，而不是取代做这件事的人。

The research frontier is widening, and builders need better maps. alphaXiv's Top 100 review finds pretraining making a comeback alongside RL, agents writing high-performance kernels, and no silver bullet yet for continual learning. Nikunj Kothari's advice to founders is to keep building through model-release anxiety: a new benchmark can make a product feel obsolete until you use the model and find the shapes it still cannot handle. The winners reassess ambition every few months and keep shipping to the audience that still needs help.

研究前沿正在变宽，builder 需要更好的地图。alphaXiv 的 Top 100 回顾发现，pretraining 正在回归，与 RL 并行；agent 已经能写出高性能 kernel；持续学习仍然没有银弹。Nikunj Kothari 给创始人的建议是，在模型发布带来的焦虑中继续构建：新 benchmark 会让产品看起来过时，直到你真正使用模型，发现它还有哪些做不了的形状。赢家会每隔几个月重新评估自己的 ambition，并持续向仍然需要帮助的受众交付。

## X / Twitter

### Swyx

Swyx, whose bio lists affiliations with smol.ai, Cognition, Temporal, AI Engineer, and Latent Space, argued that AI engineering needs a systems approach, the way ML engineering built real credibility over time. He pushed back on slogans such as "Software is solved," "Taste is the bottleneck," and "Introducing NewModel, our most powerful model yet," calling them "fundamentally unserious" on their own. He said his new talk, "The Case for AI Systems Engineering," was livestreaming at AI Engineer Sydney. [Post](https://x.com/swyx/status/2129719320594812968)

Swyx 的 bio 列出了他与 smol.ai、Cognition、Temporal、AI Engineer 和 Latent Space 的关联。他认为，AI engineering 需要系统化方法，就像 ML engineering 一样，靠时间积累真正的可信度。他反驳了“Software is solved”“Taste is the bottleneck”“Introducing NewModel, our most powerful model yet”这类口号，认为单独拿出来都“fundamentally unserious”。他说新演讲“The Case for AI Systems Engineering”正在 AI Engineer Sydney 直播。[原文](https://x.com/swyx/status/2129719320594812968)

### Peter Yang

Peter Yang, who writes practical AI tutorials and interviews, relayed an exchange with someone at Spawn about token economics. Asked whether Spawn worried about the ROI of spending $3 million a month on tokens, the answer was that Spawn tracks where every token was spent and whether it was "regrettable or worth it," but worries more about the opportunity cost of not spending enough. The goal, in that account, is to figure out how many dollars of tokens can be deployed productively. [Post](https://x.com/petergyang/status/2129742732054921540)

Peter Yang 写实用的 AI 教程和访谈。他转述了与 Spawn 一位人士关于 token 经济的交流。被问到是否担心每月花 300 万美元买 token 的 ROI 时，对方的回答是，Spawn 会追踪每个 token 花在哪里，以及这笔花费是“regrettable or worth it”，但他们更担心花得不够多带来的机会成本。按照这个说法，目标不是省钱，而是搞清楚有多少美元的 token 能被有效地部署出去。[原文](https://x.com/petergyang/status/2129742732054921540)

### Amjad Masad

Replit CEO Amjad Masad welcomed the Anything community to Replit and thanked the Anything team for entrusting Replit with its users. He said he was excited to help the community continue building. [Post](https://x.com/amasad/status/2129772254515143085)

Replit CEO Amjad Masad 欢迎 Anything 社区加入 Replit，并感谢 Anything 团队把用户托付给 Replit。他说很期待帮助这个社区继续构建。[原文](https://x.com/amasad/status/2129772254515143085)

### Guillermo Rauch

Vercel CEO Guillermo Rauch rejected the local-versus-remote agent debate as a false dichotomy: "Everywhere agents." He said Vercel board helps agents coordinate work across local, cloud, and hybrid setups, is harness and model agnostic, and lets users bring their own subscriptions. In a separate post, he predicted that the proliferation of superintelligent agents will create "overwhelming abundance" and free up time as work becomes more asynchronous. [Agent post](https://x.com/rauchg/status/2129681590657888542) [Abundance post](https://x.com/rauchg/status/2129643931940147708)

Vercel CEO Guillermo Rauch 认为，本地 agent 与远程 agent 之争是伪命题：“Everywhere agents。”他说 Vercel board 帮助 agent 在本地、云端和混合环境中协调工作，不绑定 harness 和模型，也允许用户自带订阅。在另一条帖子里，他预测大量超级智能 agent 会创造“overwhelming abundance”，随着工作变得更加异步，人们的时间会被释放出来。[Agent 帖](https://x.com/rauchg/status/2129681590657888542) [丰裕帖](https://x.com/rauchg/status/2129643931940147708)

### Aaron Levie

Box CEO Aaron Levie argued that the biggest opportunity in AI right now is in the implementation layer. Most enterprises still treat AI as a tool to chat with rather than a system that automates work, and the difference in how those two approaches are implemented is massive. He said few companies have people who can drive the fusion of technology and process, creating opportunity for forward-deployed engineers and firms that help enterprises rewire their organizations. Because AI progress is so fast, companies must regularly retry what did not work before and reimplement what already works. [Post](https://x.com/levie/status/2129770794431746428)

Box CEO Aaron Levie 认为，当下 AI 最大的机会在实施层。大多数企业仍把 AI 当成聊天工具，而不是能自动完成工作的系统，这两种实施方式的差别巨大。他说，很少有公司拥有能推动技术与流程融合的人才，这给 forward-deployed engineer 和帮助企业重构组织的公司留下了机会。由于 AI 进步太快，企业必须定期重试过去没成功的方法，并不断重新实现已经奏效的东西。[原文](https://x.com/levie/status/2129770794431746428)

### Zara Zhang

Zara Zhang, a builder, said she does not need AI to "generate" video because it looks fake. What she wants is "enhancement": better hair on bad hair days, and better lighting and backgrounds without a professional environment. She also does not want an avatar; she still wants to be herself. [Post](https://x.com/zarazhangrui/status/2129636669037199598)

Builder Zara Zhang 说，她不需要 AI 去“生成”视频，因为那看起来很假。她想要的是“enhancement”：在状态不好的日子让头发看起来更好，在没有专业环境时也能有好的光线和背景。她也不想要 avatar，她仍然想做自己。[原文](https://x.com/zarazhangrui/status/2129636669037199598)

### Nikunj Kothari

Nikunj Kothari, a partner at fpvventures, introduced Nock, a tool that takes a pitch deck or memo and returns human-like feedback fully locally. He built it with Neon, Astra, and Fable and said early feedback from six founders has been positive, while inviting users to try it and roast it. He also described the model-release anxiety cycle he sees in strong builders: a new model posts huge benchmarks, founders think it is over, then building reveals how many shapes the model still cannot handle, and they keep selling to their audience. His caveat is that ambition and the roadmap must be reassessed every three to six months. [Nock post](https://x.com/nikunj/status/2129725398141542786) [Build-cycle post](https://x.com/nikunj/status/2129637345133732263)

fpvventures 的 partner Nikunj Kothari 推出了 Nock，一个完全本地运行的工具，可以接收 pitch deck 或 memo，并给出接近真人的反馈。他用 Neon、Astra 和 Fable 搭建了这个工具，说六位创始人的早期反馈是正面的，同时邀请大家试用并吐槽。他还描述了优秀 builder 会经历的一轮模型发布焦虑：新模型带着夸张的 benchmark 出现，创始人觉得一切都结束了，真正动手构建后发现模型还有很多做不了的形状，于是继续向自己的受众销售。他的提醒是，ambition 和路线图必须每三到六个月重新评估一次。[Nock 帖](https://x.com/nikunj/status/2129725398141542786) [构建循环帖](https://x.com/nikunj/status/2129637345133732263)

## Podcast

### [Latent Space: NeurIPS 2026 Preview: alphaXiv’s Top 100 Papers of 2026](https://www.youtube.com/watch?v=w-qJVSKI0zk)

**The Takeaway:** The research frontier is broadening faster than anyone can track, and the best way to keep up is to watch where agents are becoming real engineering tools, not just where benchmark scores move.

**核心观点：** 研究前沿正在以任何人都难以追踪的速度变宽，跟上它的最好方式，是关注 agent 在哪里真正成为工程工具，而不是只盯着 benchmark 分数的变化。

In October alone, arXiv saw roughly 40,000 papers, and NeurIPS submissions are up about 16.7x over a decade. alphaXiv co-founders Rehan and Daniel, with Lino in a CTO-level engineering role, built their Top 100 list to give researchers and newcomers a map: they started from readership data, then asked trusted researchers to filter out noise and surface underrated work, including about 30 NeurIPS papers.

今年 10 月，arXiv 一个月就有大约 4 万篇论文，NeurIPS 的投稿量十年间增长了约 16.7 倍。alphaXiv 联合创始人 Rehan 和 Daniel，以及在 CTO 级别负责工程的 Lino，一起做了这份 Top 100 榜单，给研究者和新读者一张地图：他们先从阅读数据出发，再请可信的研究者过滤噪音、挖出被低估的工作，其中包括约 30 篇 NeurIPS 论文。

The biggest correction to the year's narrative is that pretraining is not dead. A recurring theme was "a big comeback on the pre-training side," even as most attention went to reinforcement learning and post-training. Self-distillation became a crowded research theme, but the honest conclusion is that "there's really no silver bullet right now" for continual learning. Models can learn new tasks better, then forget old ones, or learn less and forget less. Distillation can also teach shortcuts that hurt reasoning and generalization. Fine-tuning with sampling, by contrast, works better than many people expect.

今年叙事最大的修正，是 pretraining 并没有死。一个反复出现的判断是“a big comeback on the pre-training side”，尽管大部分注意力都给了 reinforcement learning 和 post-training。Self-distillation 成了一个拥挤的研究主题，但诚实的结论是，持续学习“there's really no silver bullet right now”。模型可以更好地学会新任务，然后忘掉旧任务；也可以学得少一些，忘得少一些。蒸馏还可能教会模型走捷径，损害推理和泛化。相比之下，fine-tuning with sampling 的效果比很多人以为的更好。

The systems layer is where agents are becoming unexpectedly capable. Agents can now write high-performance kernels across different hardware, a sharp change from a year earlier. Diffusion is also finding a practical role as a drafter inside speculative decoding, and custom inference stacks are becoming accessible enough for individual engineers to rebuild and learn from.

系统层是 agent 变得出人意料能干的地方。agent 现在可以针对不同硬件写出高性能 kernel，这和一年前完全不同。Diffusion 也在 speculative decoding 里找到了实际角色，充当 drafter；自定义推理栈已经便宜到普通工程师也能重建和学习。

Architecture is becoming a choice, not a default. Loop transformers can trade raw perplexity for reasoning and memory benefits, while DeepSeek's V4.1 overhaul, MiMo's open RL recipe, and other model papers show labs experimenting aggressively. In interpretability, the Dead Salmon result warns that some sparse-autoencoder findings may be artifacts; "stealing reasoning traces" showed cached context could be decoded across model families. Robotics and world models are heating up: Pi 0.7 suggests that general models may need fewer demonstrations, while FastWAM shows the value of predicting video and actions together.

架构正在从默认选项变成主动选择。Loop transformer 可以用原始 perplexity 换取推理和内存上的收益，而 DeepSeek 的 V4.1 大改、MiMo 的开放 RL 配方以及其他模型论文，说明实验室正在积极试验。可解释性方面，Dead Salmon 结果警告说，一些 sparse autoencoder 的发现可能只是伪影；“stealing reasoning traces”则表明，缓存上下文可以跨模型家族被解码。机器人和 world model 正在升温：Pi 0.7 说明通用模型可能不再需要大量演示，FastWAM 则说明同时预测视频和动作的价值。

The closing message is that research is going exponential, and so is the audience trying to follow it. Better filtering is not a convenience; it is becoming infrastructure.

最后的信息是，研究正在指数级增长，想跟上研究的人也在指数级增长。更好的过滤不只是便利，它正在变成基础设施。

## Blog

The validated blog feed contained no new qualifying items for this run.

本次验证的博客 feed 中没有新的合格内容。

Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders
