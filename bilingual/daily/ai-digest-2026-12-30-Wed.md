[English](../../en/daily/ai-digest-2026-12-30-Wed.md) | [中文](../../zh/daily/ai-digest-2026-12-30-Wed.md) | [Bilingual](./ai-digest-2026-12-30-Wed.md)

---

# AI Builders Digest

## Reader's Briefing / 导读

Real-time interaction is becoming the organizing question for AI builders. Swyx argues that human-level real-time intelligence is both necessary and sufficient for AGI, calls input-blocking compaction an antipattern that coding tools should eliminate by 2027, and points to SkyDive, Thinky Interaction and Gemini Live as a swing back toward live co-working. The same concern runs through the voice stack: Kwindla Hultman Kramer says the core rule is to never block the voice loop, even while slower reasoning, sub-agents and guardrails run alongside it.

实时交互正在成为 AI builder 关注的核心问题。Swyx 认为，达到人类水平的实时智能既是 AGI 的必要条件，也是充分条件；他批评 input-blocking compaction 是一种反模式，认为 Codex、Claude Code 这类工具应该在 2027 年前彻底改掉，并把 SkyDive、Thinky Interaction 和 Gemini Live 视为重新转向实时协作的信号。同样的判断也贯穿语音栈：Kwindla Hultman Kramer 强调，核心原则是绝不能阻塞语音循环，即使更慢的推理、sub-agent 和 guardrail 必须同时在线。

Vercel CEO Guillermo Rauch thinks personal computing is entering a Gentoo-like era: open-source building blocks stay shared, while coding agents assemble a personalized, verified and secure last mile for each user. He also sees a rich-get-richer effect for experts, noting that the AI feats he admires most consistently come from seasoned engineers who understand performance, security and product usability. In his view, expertise is more valuable, not less, as execution gets cheaper.

Vercel CEO Guillermo Rauch 认为，个人计算正在进入一个类似 Gentoo 的时代：开源基础模块继续共享，而 coding agent 为每个用户组装并验证个性化的最后一公里，让软件更快、更定制化，也更安全。他还观察到专家会获得“富者愈富”的优势：真正让他印象深刻的 AI 成果，几乎都来自长期钻研系统、网络安全、性能与产品可用性的资深工程师。在他看来，执行成本下降后，专业能力反而更值钱。

Y Combinator President and CEO Garry Tan expects AI to expand the number of founders rather than make them obsolete. Because AI lowers the resource and intelligence barriers that once kept problems unsolved, someone who cares enough about a problem can get much closer to fixing it for everyone. Tan also pushed back on an NYT headline he said took a friend's quote out of context, reiterating that AI will create more founders, not fewer.

Y Combinator 总裁兼 CEO Garry Tan 预计，AI 不会让创始人变得多余，反而会催生更多创始人。因为 AI 降低了整合资源和智能的门槛，过去那些让人止步、也让问题长期无解的限制会缩小；一个足够在乎某个问题的人，只要开始行动，就能更快把它修好，并离为其他人解决它更近一步。针对一篇被指断章取义的 NYT 标题，他也再次强调自己的判断：AI 会带来更多创始人，而不是更少。

Taste and concrete workflow gains are where agents enter daily work. Every CEO Dan Shipper argues that taste cannot be treated as a fixed "thing": once it becomes a thing, it is no longer taste. On the practical side, OpenAI Codex team member Nan Yu suggests using Skydive to clear out stale addresses and expired credit cards that Apple keeps autofilling, a small example of an agent taking over a tedious personal-housekeeping task.

审美判断和具体工作流收益，是 agent 进入日常工作的两个切面。Every CEO Dan Shipper 认为，taste 不能被定义成一个固定的“东西”，一旦它变成“东西”，就不再是 taste。更务实的一面来自在 OpenAI 做 Codex、此前任职 Linear 的 Nan Yu：他建议用 Skydive 清理 Apple 自动填充里那些过时地址和过期信用卡，这是一个很具体的小例子，说明 agent 可以接手繁琐的个人数据整理工作。

Voice agents are moving from demos to enterprise infrastructure. Kwindla Hultman Kramer, CEO of Daily and Pipecat and now head of open source at Deepgram, says voice demand has surged in customer support, and that Pipecat will remain open source and vendor-neutral under Deepgram, with an independent foundation and a technical steering committee that includes competitors. His Real-Time Context Standard aims to coordinate context across models in a fast voice loop and asynchronous reasoning loops.

语音 agent 正在从演示走向企业基础设施。Daily 和 Pipecat CEO、现 Deepgram 开源负责人的 Kwindla Hultman Kramer 表示，语音在客户支持场景的需求已经爆发式增长；在 Deepgram 收购后，Pipecat 会继续保持开源和厂商中立，并成立独立基金会，让包括 Deepgram 竞争对手在内的生态参与者加入技术指导委员会。正在制定中的 Real-Time Context Standard 则试图解决一个核心工程问题：如何在快速语音循环和异步推理循环之间共享上下文。

For now, Kramer argues, engineered multi-model pipelines beat end-to-end speech-to-speech models on latency, tool-calling accuracy, cost and observability, so his team is post-training open-weight models such as Nemotron 3 and Gemma to fill gaps frontier labs leave while they focus on coding agents. He also warns that general public benchmarks do more harm than good, favors custom point evals, and sees small audio models as accessible research territory: a couple of billion parameters, a consumer GPU or an RTX 6000 in the cloud, and help from Claude or Codex.

到目前为止，Kramer 认为，工程化的多模型 pipeline 在延迟、工具调用准确率、成本和可观测性上仍优于端到端 speech-to-speech 模型；因此他的团队正在对 Nemotron 3、Gemma 等开放权重模型做 post-training，填补前沿实验室专注 coding agent 所留下的空白。他还直言，面向所有 AI 模态的通用公开 benchmark 弊大于利，真正有用的是针对具体系统的自定义 point eval；而音频模型只有几十亿参数，借助消费级 GPU 或云端 RTX 6000，再加上 Claude 或 Codex，研究者已经可以较低门槛地开展音频模型训练。

## X / Twitter

### Swyx

Swyx argues that human-level real-time intelligence is both necessary and sufficient for AGI. He calls input-blocking compaction an antipattern that should die in 2027, noting that Codex, Claude Code and similar tools still rely on it, and says slow AGI may be artificial intelligence without being artificial life. He sees chain-of-thought and looping reasoning as increasingly efficient but a dead end for the general population and for deeply focused synchronous live co-working, pointing to SkyDive, Thinky Interaction and Gemini Live as a major swing back toward real-time interaction. He adds that bot, dot and duet patterns already solve blocking compaction, though nobody has committed to making them primary.

Swyx 认为，达到人类水平的实时智能既是 AGI 的必要条件，也是充分条件。他批评 input-blocking compaction 是一种应该在 2027 年消失的反模式，并指出 Codex、Claude Code 等工具至今仍依赖它；在他看来，慢速的 AGI 也许算人工智能，却不算人工生命。他还认为，chain-of-thought 与循环推理每一代都在变高效，但对普通大众以及需要高度专注的同步实时协作来说仍是死路，而 SkyDive、Thinky Interaction 和 Gemini Live 是本轮重新转向实时交互的重要尝试。他补充说，bot、dot、duet 等模式已经解决了阻塞式 compaction 的问题，只是还没有人把它作为主方案。

[Source / 来源](https://x.com/swyx/status/2138042198377803999)

### Vercel CEO Guillermo Rauch

Vercel CEO Guillermo Rauch compares today's coding-agent era to his switch to Gentoo more than 20 years ago: compiling everything from source produced architecture-optimized software and a hardcore feeling, but the time cost kept Gentoo niche, and he returned to Debian. He thinks personal computing is now entering a Gentoo-like era in which foundational pieces come from open source while coding agents build, verify and secure a personalized last mile, making machines faster, more custom and more secure than trusting opaque third-party binaries. Separately, Rauch says the AI feats that impress him most come from expert, seasoned engineers, creating a rich-get-richer effect for expertise in systems engineering, cybersecurity, performance and product usability.

Vercel CEO Guillermo Rauch 把今天的 coding agent 时代比作自己 20 多年前转向 Gentoo 的经历：一切从源码编译能换来针对架构优化的软件，也让人觉得自己很硬核，但编译整个操作系统和全部应用的时间成本让 Gentoo 始终停留在小众圈子，他后来回到了 Debian。他认为，个人计算正在进入一个类似 Gentoo 的新阶段：基础模块来自开源，最后一公里则由 coding agent 负责组装、验证和安全加固，让电脑比依赖不透明第三方二进制文件时更快、更定制化，也更值得信任。另一条推文里，Rauch 说真正让他佩服的 AI 成果几乎都出自经验丰富的资深工程师之手，这会让系统、网络安全、性能和产品可用性方面的专业能力出现“富者愈富”的效果。

[Source 1 / 来源 1](https://x.com/rauchg/status/2138091180613398757) | [Source 2 / 来源 2](https://x.com/rauchg/status/2138007487752372594)

### Y Combinator President and CEO Garry Tan

Y Combinator President and CEO Garry Tan argues that AI will do more of the work of building a company, which is precisely why there will be more founders. The scarcity of resources and intelligence that stopped people and kept problems unsolved will shrink, so caring enough about a problem to start brings someone much closer to fixing it for others. He also disputes the claim that AI makes founders obsolete, saying AI will create far more of them, and says an NYT headline took a friend's quote out of context because it omitted that the speaker included himself.

Y Combinator 总裁兼 CEO Garry Tan 认为，AI 会承担越来越多创办公司所需的工作，而这恰恰意味着会出现更多创始人。过去阻止多数人创业、也让许多问题长期无解的，是整合资源和智能的稀缺；只要一个人足够在乎某个问题并开始行动，他离把它修好就更近一步，而离为其他人解决它也只有一步之遥，这就是一家创业公司的起点。他还反驳“AI 会让创始人变得多余”的说法，坚信 AI 会造就更多创始人；针对一位朋友的言论被 NYT 标题断章取义，他也指出标题漏掉了说话者把自己也算进去的语境。

[Source 1 / 来源 1](https://x.com/garrytan/status/2138039505995419876) | [Source 2 / 来源 2](https://x.com/garrytan/status/2138036358736392320)

### Nan Yu

Nan Yu, who works on Codex at OpenAI and previously at Linear, suggests a practical use for Skydive when you have nothing else to do: have it remove old addresses and expired credit cards that Apple keeps trying to autofill. It is a narrow but concrete example of handing a repetitive personal-data cleanup task to an agent.

在 OpenAI 做 Codex、此前任职 Linear 的 Nan Yu 建议，如果现在想不出还要做什么，可以让 Skydive 清理掉 Apple 一直试图自动填充的旧地址和过期信用卡。这是一个很窄但很具体的例子：把重复又烦人的个人数据清理工作交给 agent。

[Source / 来源](https://x.com/thenanyu/status/2138059920809632148)

### Every CEO Dan Shipper

Every CEO Dan Shipper argues that taste is not a fixed "thing": once it becomes a thing, it is no longer taste. He frames that distinction as an important idea to grok in the current era.

Every CEO Dan Shipper 认为，taste 不是一个固定的“东西”：一旦它变成“东西”，就不再是 taste。他把这个区分称为当下这个时代必须理解的关键点。

[Source / 来源](https://x.com/danshipper/status/2137837529751494941)

## Podcast

### Latent Space: The Future of Computing Is a Conversation — Kwindla Hultman Kramer, Deepgram

**The Takeaway:** The next computing interface is real-time conversation, and building it well depends on fast non-blocking voice loops and composable models rather than waiting for one end-to-end model.

**核心要点：** 下一代计算界面是实时对话，而把它做好，关键不在等待一个端到端模型，而在于打造快速、不阻塞的语音循环，并把不同模型组合起来。

Kwindla Hultman Kramer, CEO of Daily and Pipecat and now head of open source at Deepgram, has spent years building low-latency infrastructure and developer tooling for real-time AI. After Deepgram acquired Daily, Pipecat remains vendor-neutral and open source, and Kramer is setting up an independent Pipecat Foundation with a technical steering committee that includes Deepgram competitors. He frames the problem around three requirements: latency, accuracy and reliability over long multi-turn conversations, and naturalness, including interruption handling and whether people actually want to keep talking to the system. "You never wanna block that voice loop," Kramer says, whether it is powered by speech-to-speech or a pipeline of transcription, an LLM and voice generation.

Kwindla Hultman Kramer 是 Daily 和 Pipecat 的 CEO，如今也是 Deepgram 的开源负责人。他多年从事低延迟基础设施和实时 AI 开发者工具。Deepgram 收购 Daily 后，Pipecat 继续保持厂商中立和开源；Kramer 正在筹建独立的 Pipecat Foundation，并设立技术指导委员会，成员包括 Deepgram 的竞争对手。他把问题归结为三项要求：延迟，长多轮对话中的准确性与可靠性，以及自然度，其中包含打断处理和用户是否真的愿意继续和系统说话。Kramer 说：“绝不能阻塞语音循环。”无论底层是 speech-to-speech，还是由语音转写、LLM 和语音生成组成的 pipeline，这一点都不能变。

Kramer argues that today's end-to-end speech-to-speech models still trail engineered multi-model pipelines on instruction following, tool calling, latency, cost, observability and flexibility, so few production voice agents rely on them. "There are very few production voice agents that use a speech-to-speech, end-to-end speech-to-speech model. That will change," he says, but the near-term hard problem is sharing context across many models with different roles, including a fast voice loop and asynchronous reasoning, sub-agents and guardrail classifiers. Pipecat is developing a Real-Time Context Standard to address that exchange.

Kramer 认为，今天的端到端 speech-to-speech 模型在指令遵循、工具调用、延迟、成本、可观测性和灵活性上仍落后于工程化的多模型 pipeline，因此真正投产的语音 agent 很少依赖它们。他说：“真正投产、采用端到端 speech-to-speech 模型的语音 agent 非常少。这种情况会改变。”但近期的硬问题是，如何让承担不同角色的模型共享上下文，包括快速语音循环、异步推理、sub-agent 和 guardrail 分类器。Pipecat 正在制定 Real-Time Context Standard，来解决这类上下文交换问题。

He also sees a training gap: frontier labs are focused on coding agents and long-horizon reasoning, leaving long multi-turn voice interactions under-served. Kramer's team is turning to open-weight models such as Nemotron 3 and Gemma, post-training them for fast production loops. At the local-computing edge, Kramer has been scheduling inference on a unified-memory DGX Spark, running voice generation on CPU and prioritizing the first sentence's prefill so time-to-first-audio stays low. He argues small audio models are unusually accessible to researchers: they have only a couple billion parameters, and adding encoders or decoders to open models transfers well. His five-part map for the future of software includes voice everywhere, sub-agents, very long context, continual learning and generative UI. His blunt warning on measurement: "all public benchmarks for all AI modalities are doing more harm than good."

他还看到一个训练缺口：前沿实验室把注意力集中在 coding agent 和长周期推理上，长多轮语音交互因此被忽视。Kramer 的团队开始转向 Nemotron 3、Gemma 等开放权重模型，并对它们做 post-training，以满足快速生产循环的需求。在本地计算这一端，Kramer 正在一台统一内存架构的 DGX Spark 上调度推理：把语音生成放到 CPU，并优先处理第一句话的 prefill，以压低首段音频延迟。他认为小型音频模型对研究者格外友好：参数规模只有几十亿，在开源模型上外接编码器或解码器也很容易迁移。他给出的未来软件五件套包括：语音无处不在、sub-agent、超长上下文、持续学习和生成式 UI。对于评测，他的警告很直接：“面向所有 AI 模态的公开 benchmark 都在弊大于利。”

[Episode link / 节目链接](https://www.youtube.com/@LatentSpacePod)

## Blog

The validated blog feed contained no new qualifying items for this digest.

经过验证的博客 feed 中没有新的符合收录条件的条目。

Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders
