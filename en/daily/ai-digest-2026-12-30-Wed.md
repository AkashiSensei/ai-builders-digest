[English](./ai-digest-2026-12-30-Wed.md) | [中文](../../zh/daily/ai-digest-2026-12-30-Wed.md) | [Bilingual](../../bilingual/daily/ai-digest-2026-12-30-Wed.md)

---

# AI Builders Digest

## Reader's Briefing

Real-time interaction is becoming the organizing question for AI builders. Swyx argues that human-level real-time intelligence is both necessary and sufficient for AGI, calls input-blocking compaction an antipattern that coding tools should eliminate by 2027, and points to SkyDive, Thinky Interaction and Gemini Live as a swing back toward live co-working. The same concern runs through the voice stack: Kwindla Hultman Kramer says the core rule is to never block the voice loop, even while slower reasoning, sub-agents and guardrails run alongside it.

Vercel CEO Guillermo Rauch thinks personal computing is entering a Gentoo-like era: open-source building blocks stay shared, while coding agents assemble a personalized, verified and secure last mile for each user. He also sees a rich-get-richer effect for experts, noting that the AI feats he admires most consistently come from seasoned engineers who understand performance, security and product usability. In his view, expertise is more valuable, not less, as execution gets cheaper.

Y Combinator President and CEO Garry Tan expects AI to expand the number of founders rather than make them obsolete. Because AI lowers the resource and intelligence barriers that once kept problems unsolved, someone who cares enough about a problem can get much closer to fixing it for everyone. Tan also pushed back on an NYT headline he said took a friend's quote out of context, reiterating that AI will create more founders, not fewer.

Taste and concrete workflow gains are where agents enter daily work. Every CEO Dan Shipper argues that taste cannot be treated as a fixed "thing": once it becomes a thing, it is no longer taste. On the practical side, OpenAI Codex team member Nan Yu suggests using Skydive to clear out stale addresses and expired credit cards that Apple keeps autofilling, a small example of an agent taking over a tedious personal-housekeeping task.

Voice agents are moving from demos to enterprise infrastructure. Kwindla Hultman Kramer, CEO of Daily and Pipecat and now head of open source at Deepgram, says voice demand has surged in customer support, and that Pipecat will remain open source and vendor-neutral under Deepgram, with an independent foundation and a technical steering committee that includes competitors. His Real-Time Context Standard aims to coordinate context across models in a fast voice loop and asynchronous reasoning loops.

For now, Kramer argues, engineered multi-model pipelines beat end-to-end speech-to-speech models on latency, tool-calling accuracy, cost and observability, so his team is post-training open-weight models such as Nemotron 3 and Gemma to fill gaps frontier labs leave while they focus on coding agents. He also warns that general public benchmarks do more harm than good, favors custom point evals, and sees small audio models as accessible research territory: a couple of billion parameters, a consumer GPU or an RTX 6000 in the cloud, and help from Claude or Codex.

## X / Twitter

### Swyx

Swyx argues that human-level real-time intelligence is both necessary and sufficient for AGI. He calls input-blocking compaction an antipattern that should die in 2027, noting that Codex, Claude Code and similar tools still rely on it, and says slow AGI may be artificial intelligence without being artificial life. He sees chain-of-thought and looping reasoning as increasingly efficient but a dead end for the general population and for deeply focused synchronous live co-working, pointing to SkyDive, Thinky Interaction and Gemini Live as a major swing back toward real-time interaction. He adds that bot, dot and duet patterns already solve blocking compaction, though nobody has committed to making them primary.

[Source](https://x.com/swyx/status/2138042198377803999)

### Vercel CEO Guillermo Rauch

Vercel CEO Guillermo Rauch compares today's coding-agent era to his switch to Gentoo more than 20 years ago: compiling everything from source produced architecture-optimized software and a hardcore feeling, but the time cost kept Gentoo niche, and he returned to Debian. He thinks personal computing is now entering a Gentoo-like era in which foundational pieces come from open source while coding agents build, verify and secure a personalized last mile, making machines faster, more custom and more secure than trusting opaque third-party binaries. Separately, Rauch says the AI feats that impress him most come from expert, seasoned engineers, creating a rich-get-richer effect for expertise in systems engineering, cybersecurity, performance and product usability.

[Source 1](https://x.com/rauchg/status/2138091180613398757) | [Source 2](https://x.com/rauchg/status/2138007487752372594)

### Y Combinator President and CEO Garry Tan

Y Combinator President and CEO Garry Tan argues that AI will do more of the work of building a company, which is precisely why there will be more founders. The scarcity of resources and intelligence that stopped people and kept problems unsolved will shrink, so caring enough about a problem to start brings someone much closer to fixing it for others. He also disputes the claim that AI makes founders obsolete, saying AI will create far more of them, and says an NYT headline took a friend's quote out of context because it omitted that the speaker included himself.

[Source 1](https://x.com/garrytan/status/2138039505995419876) | [Source 2](https://x.com/garrytan/status/2138036358736392320)

### Nan Yu

Nan Yu, who works on Codex at OpenAI and previously at Linear, suggests a practical use for Skydive when you have nothing else to do: have it remove old addresses and expired credit cards that Apple keeps trying to autofill. It is a narrow but concrete example of handing a repetitive personal-data cleanup task to an agent.

[Source](https://x.com/thenanyu/status/2138059920809632148)

### Every CEO Dan Shipper

Every CEO Dan Shipper argues that taste is not a fixed "thing": once it becomes a thing, it is no longer taste. He frames that distinction as an important idea to grok in the current era.

[Source](https://x.com/danshipper/status/2137837529751494941)

## Podcast

### Latent Space: The Future of Computing Is a Conversation — Kwindla Hultman Kramer, Deepgram

**The Takeaway:** The next computing interface is real-time conversation, and building it well depends on fast non-blocking voice loops and composable models rather than waiting for one end-to-end model.

Kwindla Hultman Kramer, CEO of Daily and Pipecat and now head of open source at Deepgram, has spent years building low-latency infrastructure and developer tooling for real-time AI. After Deepgram acquired Daily, Pipecat remains vendor-neutral and open source, and Kramer is setting up an independent Pipecat Foundation with a technical steering committee that includes Deepgram competitors. He frames the problem around three requirements: latency, accuracy and reliability over long multi-turn conversations, and naturalness, including interruption handling and whether people actually want to keep talking to the system. "You never wanna block that voice loop," Kramer says, whether it is powered by speech-to-speech or a pipeline of transcription, an LLM and voice generation.

Kramer argues that today's end-to-end speech-to-speech models still trail engineered multi-model pipelines on instruction following, tool calling, latency, cost, observability and flexibility, so few production voice agents rely on them. "There are very few production voice agents that use a speech-to-speech, end-to-end speech-to-speech model. That will change," he says, but the near-term hard problem is sharing context across many models with different roles, including a fast voice loop and asynchronous reasoning, sub-agents and guardrail classifiers. Pipecat is developing a Real-Time Context Standard to address that exchange.

He also sees a training gap: frontier labs are focused on coding agents and long-horizon reasoning, leaving long multi-turn voice interactions under-served. Kramer's team is turning to open-weight models such as Nemotron 3 and Gemma, post-training them for fast production loops. At the local-computing edge, Kramer has been scheduling inference on a unified-memory DGX Spark, running voice generation on CPU and prioritizing the first sentence's prefill so time-to-first-audio stays low. He argues small audio models are unusually accessible to researchers: they have only a couple billion parameters, and adding encoders or decoders to open models transfers well. His five-part map for the future of software includes voice everywhere, sub-agents, very long context, continual learning and generative UI. His blunt warning on measurement: "all public benchmarks for all AI modalities are doing more harm than good."

[Episode link](https://www.youtube.com/@LatentSpacePod)

## Blog

The validated blog feed contained no new qualifying items for this digest.

Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders
