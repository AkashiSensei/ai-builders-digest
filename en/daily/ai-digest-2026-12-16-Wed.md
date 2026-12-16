[English](./ai-digest-2026-12-16-Wed.md) | [中文](../../zh/daily/ai-digest-2026-12-16-Wed.md) | [Bilingual](../../bilingual/daily/ai-digest-2026-12-16-Wed.md)

---

# AI Builders Digest

## Reader's Briefing

Agent evaluation infrastructure is becoming its own platform layer. Alex Shaw's new company Manifest is built around Harbor, the open-source framework for creating RL environments and running them for training and evaluation, and Harbor Hub adds a publish, run, inspect, compare, and rank workflow with auditable, reproducible results. Shaw cites up to 500 trillion tokens and roughly $400 million in token spend flowing through Harbor each week, and argues that encoding business judgment into verifiers is becoming a core competitive advantage.

Aaron Levie argues that most current AI productivity gains still come from agents using tools designed for humans, so serial workflows remain a bottleneck. The next wave will be services built for agents as the primary or only user, where parallel swarms operate at much higher throughput; categories from search and finance to infrastructure, coding, commerce, and knowledge work will be rebuilt around agent-native interfaces.

Google introduced two API products with distinct creative and analytical roles. Gemini Decision 2 evaluates text, audio, or PDFs in one pass across a 256K multimodal context, claims the top spot on the Artificial Analysis Decision Index with a 143 ms median latency, and is priced at $0.10 for input with free output. Lyria 4 moves music generation into co-production, with stem and genre editing, lyric translation in 28 languages, 48 kHz tracks up to five minutes, and availability in Google Flow Music and the Gemini API.

Anthropic expanded Claude across enterprise workflows, identity, and scientific research. Salesforce in Claude is now generally available with Marketing, Revenue Cloud, B2B Commerce, and Sales skills on Team and Enterprise plans; Max users can claim usernames and profiles to share artifacts; and Claude Science is moving into Claude, with standalone app access ending for Pro, Max, Ultra, and Team plans and on January 8 for Enterprise.

Builders also shared practical lessons from shipping with AI. Replit now performs nearly all internal work inside Replit, and Replit Missions made billing 9x faster for its largest customers, cut database writes by 77%, and formally proved the billing math in Lean. Peter Yang argued that vibe-coded games need a strong core loop and progression system before visual polish, and recommended prototyping the loop and getting player feedback early.

## X / Twitter

### Swyx

Swyx said he is excited to cover the rise of TerminalBench, Harbor, and ManifestHQ on the podcast.

Source: https://x.com/swyx/status/2132969891343090109

### Josh Woodward

Google VP Josh Woodward announced Gemini Decision 2, a multimodal decision model that evaluates text, audio, or PDFs in one pass across a 256K context window. The post says it ranks first on the Artificial Analysis Decision Index, offers a 143 ms median latency, and charges $0.10 for input with no charge for output through the Gemini API as gemini-decision-2.

Source: https://x.com/joshwoodward/status/2132967719947633087

Woodward also introduced Lyria 4, which he describes as "Nano Banana for music" and which shifts music generation into co-production. It can swap stems or genres, rewrite lyrics, translate vocals with lyric translation in 28 languages, turn a hummed melody into an instrument, and build around a user's own recordings; it produces 48 kHz tracks up to five minutes and is available in Google Flow Music or the Gemini API.

Source: https://x.com/joshwoodward/status/2132899782121365980

### Thibault Sottiaux

Thibault Sottiaux, who works on Codex and ChatGPT at OpenAI, posted: "Skydive + GPT-6.3 Astra in persistent mode."

Source: https://x.com/thsottiaux/status/2132943121143239029

### Peter Yang

Peter Yang shared a lesson from three years of working on analytics and tooling and studying top Roblox games: before vibe coding a game, builders should nail the core gameplay loop and progression system before optimizing graphics. He cited an RPG loop of explore, fight, and upgrade and progression through XP, coins, levels, and skill trees, arguing that games without those systems are boring regardless of visual quality; he recommended prototyping the loop first and getting it in front of players for feedback.

Source: https://x.com/petergyang/status/2132996647269605812

### Thariq

Thariq, who is at OpenAI and formerly worked on Claude Code at Anthropic, observed that the top two Twitch streams are vibe coding.

Source: https://x.com/trq212/status/2133000468104413515

### Google Labs

Google Labs, Google's home for AI tools and experiments, announced that Lyria 4 is available now in Google Flow Music.

Source: https://x.com/GoogleLabs/status/2132900886397796709

### Amjad Masad

Replit CEO Amjad Masad said nearly all work at Replit is now done in Replit, calling the approach "Mega-bootstrapping." He also said Replit Missions optimized the company's own billing infrastructure, making billing 9x faster for its biggest customers, reducing database writes by 77%, and formally proving the billing math correct in Lean.

Source: https://x.com/amasad/status/2132897122131612024
Source: https://x.com/amasad/status/2132894608556486732

### Aaron Levie

Box CEO Aaron Levie argued that most current AI productivity gains still come from agents using tools built for people, leaving serial human workflows as a bottleneck. He expects a new generation of tools built for agents as the main or only user, where swarms of agents can use tools 100X faster or in parallel; he expects search, finance, infrastructure, coding, 3D modeling, cyber, manufacturing, life sciences, commerce, knowledge worker tools, and other categories to be rebuilt around agent-native throughput, with the internet and software increasingly built primarily for agents.

Source: https://x.com/levie/status/2133084083085312409

### Matt Turck

FirstMark Capital VC and MAD Podcast host Matt Turck offered a satirical definition of enterprise sales: "the process of convincing large corporations that Anthropic cannot do the thing you're selling out of the box."

Source: https://x.com/mattturck/status/2132889776088817790

### Nikunj Kothari

FPV Ventures partner Nikunj Kothari said he could exceed his yearly income by accepting every inbound offer for quote-tweet commentary, but argued that being "a hit job for a megaphone" is a short-term game and that reputation is the lasting asset. He urged people to "Play infinite games!"

Source: https://x.com/nikunj/status/2133047400021565891

### Claude

Anthropic's Claude account announced that Salesforce in Claude is now generally available, adding skills for Marketing, Revenue Cloud, and B2B Commerce alongside Sales on Team and Enterprise plans. It also said Max users can claim a Claude username and profile in supported regions to share artifacts and see what others are building. Finally, it announced that Claude Science is moving into Claude with core features such as running jobs on users' own clusters, iterative analysis, and reproducible results; standalone app access is ending for Pro, Max, Ultra, and Team plans and on January 8 for Enterprise, with projects, chats, files, and project memory transferable into Claude afterward.

Source: https://x.com/claudeai/status/2132962348159676551
Source: https://x.com/claudeai/status/2132933995763511721
Source: https://x.com/claudeai/status/2132915468659052919

## Podcast

### How Harbor Became the Standard for AI Agent Evals — Alex Shaw, Manifest

**The Takeaway:** Evaluation is becoming AI's core competitive loop, and teams that encode their judgment into reliable verifiers will control the direction of models and agents as software implementation stops being the bottleneck.

Alex Shaw, co-founder of Manifest and a builder behind Harbor and Terminal Bench, is building infrastructure for eval-driven development. Manifest is the company around Harbor, an open-source framework for creating RL environments and running training and evaluation. Harbor Hub adds Publish, Run, Inspect, Compare, and Rank with API-first, auditable, reproducible results, and already serves as the Terminal Bench leaderboard's system of record. Shaw cites open-source telemetry showing Harbor processing up to 500 trillion tokens per week, roughly twice OpenRouter, and about $400 million in weekly token spend.

Shaw argues that a software builder's job is moving from implementation to setting goals and verifying outcomes. "Implementation of software just doesn't really seem to be the bottleneck anymore," he says, so the durable advantage is an organization's ability to define what good looks like and encode that judgment into verifiers, rubrics, and evaluations. People are better at comparing A and B than scoring outputs in isolation, he notes, and explaining why they prefer one can become a rubric over time. "We want you to spend your time on evals. We don't want you to have to spend your time on hill climbing."

Benchmark quality is the hard part. Shaw describes QA as an eval for the eval: domain experts inspect tasks in the open, agents red-team and reward-hack their environments, and other agents check whether cheating occurred. One ironic failure mode is an agent solving a task and then falsely claiming to find a loophole.

Shaw sees evals becoming a company-wide system across data labs, model labs, agent builders, and SaaS companies. He cites Brandon Foody's heuristic: below $10 million in inference spend, focus on product-market fit; above $10 million, build evaluations and choose models deliberately; above $100 million, add post-training. He expects more of the experiment loop to be automated through early stopping, representative task subsets, and JEPA-style Pareto optimization, leaving humans to create evals and turn production trajectories into the next test set. Coding agents, he notes, seem to make 10X engineers into 100X engineers, though not 1X engineers into 10X engineers; he advises investing early in correct infrastructure, a lesson from Ludwig Schmidt.

Source: https://www.youtube.com/@LatentSpacePod

## Blog

The validated feed contained no new qualifying blog posts.

Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders
