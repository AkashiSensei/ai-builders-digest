[English](./ai-digest-2026-12-24-Thu.md) | [中文](../../zh/daily/ai-digest-2026-12-24-Thu.md) | [Bilingual](../../bilingual/daily/ai-digest-2026-12-24-Thu.md)

---

# AI Builders Digest

## Reader's Briefing

The regulatory debate moved from abstract concern to concrete architecture. Sam Altman proposed a federal AI agency focused on the handful of frontier developers and systems capable of catastrophic harm, with capability limits, safety-case requirements, inspection, and a national rather than state-by-state framework. Aaron Levie argued that frontier regulation is now inevitable and warned that safety rules must preserve productive deployment, new entrants, and open-source options.

Agentic organizations emerged as the organizing metaphor for 2027. Guillermo Rauch expects massive ensembles of agents to extend human intelligence across company operations and scientific work, while Aditya Agarwal called multi-agent coordination the next frontier, citing TeamCUA's work on open-ended tasks across real teams. Aaron Levie added the enterprise prerequisite: agents need accurate organizational context, and they will consume it at far greater scale than people ever did.

AI is also changing the build-versus-buy calculation. Madhu Guru challenged the assumption that AI-built custom software will remain static while SaaS products keep improving; he expects small internal teams to iterate quickly and eventually build self-improving tools, though he still sees a role for specialized AI-native products and agents.

The model layer is splitting along cost, access, and speed. Swyx argued that many "fast AI" products quietly rely on smaller models and that the real contest will be uncompromising fast inference and hardware. Matt Turck flagged a different access risk: a gated reasoning model available by invitation only, which he says raises the importance of open weights, local AI, managed post-training, small models, and multi-vendor strategies.

On the product side, the useful changes were concrete. Claude added customizable iPhone and Android widgets, OpenAI's Thibault Sottiaux highlighted sound generation for animation, games, podcasts, and videos, and Thariq suggested using reference audio to steer Codex output. Boris Cherny and Peter Yang focused on how people should use these systems: ask Claude for larger jobs and explanatory artifacts, while also asking harder questions about chain-of-thought visibility and alignment.

Execution, not capability, was the final theme. Sahil Lavingia described rebuilding the IRS mobile app in three months with Claude and roughly 5 billion tokens, yet the decisive work was mapping approvals and building before pitching. Nikunj Kothari offered the opposite mirror: a satirical 2027 playbook for assembling hype, benchmarks, compute partnerships, and research credentials around an agent company, warning that the formula works unless a founder brings a real mission.

## X / Twitter

### Swyx

Swyx argued that much of the "fast AI" discussion hides reliance on smaller models: he noted that Skydive runs on GPT 6.1 Terra and described Jev as a suspected "35BA3B MoE," while arguing that true fast AI must be fast without compromises. He pointed to Etched, Cerebras, MatX, Groq/Nvidia, Taalas, and AMD as players preparing for the 2027 fast-AI battle. He also laid out a media thesis: newsletters are dying, podcasts are not growing, readers want just-in-time information, and trends matter more than individual news items. His proposed response includes a continuously updated curated MCP/LLM, a private crawl and search index curated 100 times more tightly than broad search engines, and a team that maintains trends while news becomes a commodity. ([Post 1](https://x.com/swyx/status/2135818653023256763), [Post 2](https://x.com/swyx/status/2135628539936612407))

### Boris Cherny

Boris Cherny of Claude at Anthropic urged users to ask Claude for bigger jobs as models improve: instead of fixing one test, fix and keep all tests passing; instead of fixing one bug, monitor the feedback queue and verify each fix; instead of building a fragment, design and build a whole system while keeping people involved in key architectural decisions. He also recommends using Claude to generate interactive artifacts and explanatory videos for understanding unfamiliar codebases and sharing technical designs in code reviews. ([Post 1](https://x.com/bcherny/status/2135821804933611812), [Post 2](https://x.com/bcherny/status/2135821803000156538))

### Thibault Sottiaux

Thibault Sottiaux, Codex & ChatGPT at OpenAI, highlighted new sound generation for animation work, game development, podcasts, and videos. He said things were "weirdly silent before." ([Post](https://x.com/thsottiaux/status/2135894450614550969))

### Peter Yang

Peter Yang, who creates practical AI tutorials and interviews for busy people, questioned how models are trained to expose chain of thought and whether future systems might hide it or communicate at a volume and in forms people cannot follow. He also framed the competition leading toward superintelligence as a prisoner's dilemma and asked why AI safety and alignment have not been explained more clearly, suggesting competitive pressure may be a reason. ([Post 1](https://x.com/petergyang/status/2135678227997950192), [Post 2](https://x.com/petergyang/status/2135673383497109810))

### Madhu Guru

Madhu Guru, Senior Director of AI at Meta and formerly a Google leader on Gemini, Veo, and Nano Banana, pushed back on the assumption that AI-written custom software will stay static while SaaS products keep iterating. He argued that smaller in-house teams can now iterate with focus and velocity on homegrown software, that self-improving software may need only minimal human supervision, and that incumbents' organizational baggage could slow them down. He still expects room for specialized software: weak products may fall away first, followed by AI-native versions of specialized software and agents. ([Post](https://x.com/realmadhuguru/status/2135985067834876224))

### Thariq

Thariq, at OpenAI and formerly of Claude Code at Anthropic, called the sound-generation capability great for making games. He suggested giving Codex a reference recording, even a vocal imitation of a beat or effect, when more control over the sound is needed. ([Post](https://x.com/trq212/status/2135902019483480122))

### Guillermo Rauch

Vercel CEO Guillermo Rauch argued that 2027 will show the rise of agentic organizations, where massive ensembles of agents run aspects of businesses and scientific pursuits and extend human intelligence and leverage. He tied that shift to the coordination foundations Vercel Board is enabling and to Max Weber's 1909 analysis of instrumental rationality and permanent administrative records, calling the prospect both intimidating and exciting. ([Post](https://x.com/rauchg/status/2135878253055508813))

### Aaron Levie

Box CEO Aaron Levie argued that agents change the value equation for knowledge management. People can ask a colleague for missing context, but agents need accurate context about plans, past decisions, and existing artifacts, and they will use enterprise data 100 to 1,000 times more than people do today. Too much or wrong context makes agents lose track, while too little leaves them ineffective, making context delivery a core part of enterprise agent strategy. Levie also said frontier AI regulation is now inevitable and that agents will be involved in financial decisions, industrial systems, cyber, healthcare, biopharma, and law. He called for shared safety commitments, model evaluations, and protocols while preserving productive use, new entrants, and open-source options. ([Post 1](https://x.com/levie/status/2135889424432922678), [Post 2](https://x.com/levie/status/2135847534958682299))

### Matt Turck

FirstMark Capital VC and MAD Podcast host Matt Turck added a "velvet rope" risk: GPT-Ada, described as OpenAI's gated reasoning model available by invitation only. He argued that 2027 needs to be a big year for open weights, local AI, managed post-training, small models, and multi-vendor strategies. ([Post](https://x.com/mattturck/status/2135847386505150970))

### Nikunj Kothari

FPV Ventures partner Nikunj Kothari argued that X engagement farming is as simple as posting takes or essays that read like horoscopes: broad enough for everyone to see themselves, and precise enough to trigger a "this" share. He also sketched a satirical playbook for building a $100B product-first company in 2027: market an agent wrapper as "swarms," land trendy logos and enterprises, publish benchmarks, post-train Pareto-efficient models, show compute partnerships, launch a labs division and adjacent verticals, and recruit conspicuous operators and researchers. He warned that capital is likely to reward this formula, and that founders need a genuine mission rather than simply riding the hype. ([Post 1](https://x.com/nikunj/status/2135970421958922681), [Post 2](https://x.com/nikunj/status/2135740963196678213))

### Aditya Agarwal

SPC General Partner and Bevel Health co-founder Aditya Agarwal called effective multi-agent coordination the next frontier for AI. He praised TeamCUA for capturing learning signals through complex, open-ended work across real teams. ([Post](https://x.com/adityaag/status/2135793728506020007))

### Sam Altman

Sam Altman called this an urgent moment for AI because models are now smarter than people in some important ways, and said OpenAI has substantially slowed its capability improvement to focus on safety and security. He proposed a federal agency with a dual mandate: protecting people from serious AI harms and ensuring abundant access to AI's benefits. The agency would focus only on the handful of companies developing the most advanced systems and on systems capable of causing catastrophic harm, set common capability limits with safety-case requirements for going further, inspect regulated developers, eventually limit AI intelligence relative to people as human capability rises, and lead international standards. He also argued for a national framework over state-by-state rules. ([Post](https://x.com/sama/status/2135841878721589325))

### Claude

Claude, the AI assistant built by Anthropic, added customizable widgets on iPhone and Android. Users can ask Claude Opus 5.6 for a style, add matching widgets to the Lock Screen, Control Center, or iPhone Action button, and change settings such as city or temperature unit. ([Post](https://x.com/claudeai/status/2135828725987987575))

## Podcast

### How Sahil Lavingia Built an IRS App With Claude

**AI & I by Every**

**The Takeaway:** The hardest part of shipping software inside government is not the code; it is mapping the people, approvals, and context needed to get a working product over the finish line.

Sahil Lavingia, founder of Gumroad and an IT specialist at the IRS, had long wanted to put software to work on public problems, but initially saw no route into government. His path eventually led to the IRS online accounts group, where he worked on taxpayer-facing systems and helped rebuild the IRS mobile app in three months. The project merged about 3,000 pull requests and consumed roughly 5 billion tokens, with Claude doing most of the coding. The app took months rather than the years traditional vendor-led work might require, but Lavingia is careful about what that proves. The harder obstacle is institutional: people are already overloaded, hiring is constrained, and the comment "it's done" can sound impossible when nobody has added headcount.

His operating philosophy is pragmatic. First, assume the people across the organization want the same outcome you do; they want good service for taxpayers, and treating them as obstacles only makes coordination harder. Second, build the thing instead of pitching an idea, so approval becomes a decision about whether to turn something on rather than whether to fund a long project. In his words, "The building is easy. The building is easy." The real work is positioning, sequencing approvals, and learning the hidden order behind them: "What's hard is memorizing the order of the nine people you have to email."

AI changes that equation by making internal systems legible. Lavingia describes using Claude to query thousands of Jira tickets and years of code, produce prototypes grounded in existing systems, and answer historical questions that would otherwise take a new employee weeks to investigate. He also sees limits: the IRS must serve everyone, including blind users, and a public-facing app carries policy questions that no engineer should settle alone. His broader lesson is about ambition. As software becomes easier to build, the scarce skill is finding difficult, high-impact systems and taking responsibility for making them work, rather than merely generating more code. ([Episode](https://www.youtube.com/playlist?list=PLuMcoKK9mKgHtW_o9h5sGO2vXrffKHwJL))

## Blog

The validated blog feed contained no new qualifying items.

Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders
