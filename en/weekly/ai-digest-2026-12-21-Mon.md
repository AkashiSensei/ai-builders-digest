[English](./ai-digest-2026-12-21-Mon.md) | [中文](../../zh/weekly/ai-digest-2026-12-21-Mon.md) | [Bilingual](../../bilingual/weekly/ai-digest-2026-12-21-Mon.md)

---

# AI Builders Digest

Coverage: 2026-12-14 00:00 to 2026-12-21 00:00 Asia/Shanghai
Known feed coverage gaps (UTC): X/Twitter 2026-12-20T06:25:51.553Z to 2026-12-20T06:35:32.674Z (0.16h).

## Reader's Briefing

Agents are moving from chat answers to persistent, parallel work. Aaron Levie sees a 10 to 20X gap between teams designed around agent swarms and enterprises that merely add agents to existing steps, while Dan Shipper says Astra's persistent mode has changed what Every expects from background work. Boris Cherny calls the cultural shift "tech credit": teams defer work to stronger future models because human engineering time is increasingly valuable. Adoption is becoming an organization-design problem, not a tool license.

Releases point to a new competition layer: models that see, hear, speak, and act inside ongoing workflows. Google's Gemini agent, Lyria 4, Gemini Decision 2, and Gemini Helium; OpenAI's Skydive and ChatGPT's live video and audio; Anthropic's live translation and dictation; and Vercel's durable Workflows all push in the same direction. Builders are testing them in real tasks, from Ryo Lu's browser multiplayer world built with GPT-6.3 Astra to Peter Yang's trailer recreations and StarCraft play through Skydive. The benchmark is shifting from single-turn quality to whether an interface can sustain context, voice, vision, and long-running execution.

The stack underneath AI is being repriced as data and compute become strategic assets. Datalogy founder Ari argues the data wall is overstated: compute is finite, filtering removes useful material, and rephrasing real examples is safer than whole-cloth synthetic generation. Enterprises are weighing specialized models they control against frontier APIs whose providers may compete with them. In compute, Sail CEO Neil Movva describes local resistance to new data centers, volatile chip demand and pricing, and bottlenecks in tape-outs, TSMC capacity, and HBM supply rather than design ideas alone.

AI engineering is becoming a discipline of loops, reviews, and guardrails rather than autonomous magic. Atlassian CEO Mike Cannon-Brookes rejects dark factories in favor of a living factory where humans and agents pair, delegate, and run autonomous loops on shared surfaces; the hard question is what actually needs review. Guillermo Rauch's security review fixing 110,000+ vulnerabilities and Amjad Masad's security scanning plus formal verification of billing logic reinforce the same lesson: faster generation demands stronger verification and ownership. Quality, security, and workflow design are becoming part of the product, not cleanup after shipping.

Cheaper production exposes what remains scarce: taste, problem selection, and organizational agency. Aaron Levie and Peter Yang expect AI to lower production costs while rewarding experts who know what to make and how to frame it; Yang also argues game builders must nail core loops before visual polish. Thariq frames the opportunity as new creative processes rather than automated creativity, and Kenneth Stanley warns that LLMs are "drowning in dogma" and reinforce past patterns unless designed for open-ended divergence. Yang expects white-collar displacement in 2027, while Nikunj Kothari emphasizes curiosity, ambition, and agency and Aditya Agarwal argues AI should expand ambition.

## X / Twitter

### Aaron Levie

Box CEO Aaron Levie argues agents will reprice creative production across gaming, film, design, and marketing, while experts with taste and full-stack skills keep the biggest advantage. He expects digital work to accelerate at least 100X, shifting durable moats toward trust, networks, proprietary data, regulation, IP, and customer feedback loops. Tools will be rebuilt for agent swarms rather than human serial workflows, and project plans should assume several model generations. He sees the gap between AI-native teams and enterprises grafting agents onto legacy processes widening from 10-20% to 10-20X, making forward-deployed engineers and workflow redesign central.
Sources: https://x.com/levie/status/2132346105824502059 | https://x.com/levie/status/2132709049334734938 | https://x.com/levie/status/2133084083085312409 | https://x.com/levie/status/2133449114579050827 | https://x.com/levie/status/2134193749857042681 | https://x.com/levie/status/2134492217263935788

### Aditya Agarwal

SPC General Partner and Bevel Health co-founder Aditya Agarwal says faster AI teams still converge on the same ideas, so SPC is focusing on founders attempting genuinely frontier work. He cites Goodfire's $200M raise as an odd early demo hiding a serious technical thesis, and says SPC has raised $575M plus $500K in compute credits, with dedicated clusters planned for 2027. Agarwal also warns Apple's software stack is being disrupted, says robots must work 24/7 rather than only in demos, and argues AI should expand ambition rather than narrow it.
Sources: https://x.com/adityaag/status/2133263628061049275 | https://x.com/adityaag/status/2132698868924170478 | https://x.com/adityaag/status/2133657664223637901 | https://x.com/adityaag/status/2134088547909210272

### Amjad Masad

Replit CEO Amjad Masad says AI is changing software economics enough to favor cyber defenders and enable self-healing software for aging critical infrastructure. Replit Missions optimized the company's billing stack, making it 9x faster for top customers, cutting database writes 77%, and proving the billing math in Lean. Masad also welcomed Cline to Replit and promoted a security scanning swarm powered by OpenAI's Daybreak cyber model. He expects AI to make pretraining cheaper and lower barriers to entry.
Sources: https://x.com/amasad/status/2132195021084610570 | https://x.com/amasad/status/2132894608556486732 | https://x.com/amasad/status/2133238550019653859 | https://x.com/amasad/status/2133615533434294637 | https://x.com/amasad/status/2134173987920113918

### Boris Cherny

Boris Cherny, who works on Claude at Anthropic, calls "tech credit" the opposite of tech debt: teams defer features to future, stronger models because human engineering time is increasingly valuable. He sees this as both a rational response to rapid progress and a possible sign that engineers avoid work models cannot yet handle autonomously, suggesting "tech deflation" as another name.
Sources: https://x.com/bcherny/status/2133385146942529738 | https://x.com/bcherny/status/2133392876956704898

### Claude

Claude's official account launched beta Home Screen widgets on iOS and Android, live spoken translation and dictation across dozens of languages, and general availability for Claude for Outlook with Word redlining and faster PowerPoint deck building. Anthropic is also folding Claude Science into the main app while adding Salesforce skills and a public beta for zero data retention on the Claude Platform.
Sources: https://x.com/claudeai/status/2132534213522149429 | https://x.com/claudeai/status/2132915468659052919 | https://x.com/claudeai/status/2132962348159676551 | https://x.com/claudeai/status/2133249367868092649 | https://x.com/claudeai/status/2133624242889687348 | https://x.com/claudeai/status/2133624245741580689 | https://x.com/claudeai/status/2133640163351777650

### Dan Shipper

Every CEO Dan Shipper says GPT-6.3 Astra in persistent mode changed his team's view by enabling genuinely new workflows and making the absence of a six-hour background loop feel strange. In an Every experiment on 12 drafts and three runs per model, Astra Persistent found 36% more useful edits than Astra 6.3 high and 6.2 high. Shipper also argues it is morally bankrupt for one company to keep the most powerful AI to itself, and says verified developers should access it at the same level.
Sources: https://x.com/danshipper/status/2133336668480421945 | https://x.com/danshipper/status/2133657300233748901 | https://x.com/danshipper/status/2134325134206833023

### Garry Tan

Y Combinator President and CEO Garry Tan says founders keep moats in taste, agency, personal and company context, skill files, and deterministic tests for agent output even as agents build more. He promotes self-hostable GStack and GBrain tooling for existing agents, and describes using Gemini Decision 2 to process voice messages as building the computer from Her. Tan frames the bigger question as using recursive self-improvement to improve human lives, warning that a private singularity is "a very bad thing."
Sources: https://x.com/garrytan/status/2132154384587100174 | https://x.com/garrytan/status/2132175412239483178 | https://x.com/garrytan/status/2133334907284070621 | https://x.com/garrytan/status/2133695534070480973 | https://x.com/garrytan/status/2134507027468845080

### Guillermo Rauch

Vercel CEO Guillermo Rauch expects non-coders to keep building ambitious software, and says engineering should work backward from user delight and focus on shipping. Vercel is adding an agent interface that can build and operate online businesses, Workflows with QuickJS snapshotting for long-running agent runs, and platform patches across 19 regions without redeploys. Rauch says Vercel Security Review fixed 110,000+ vulnerabilities, including 27,000 critical or high ones, in its first six weeks, emphasizing prevention.
Sources: https://x.com/rauchg/status/2132198167341109454 | https://x.com/rauchg/status/2132615010811851148 | https://x.com/rauchg/status/2133712718234583402 | https://x.com/rauchg/status/2134027907999887617 | https://x.com/rauchg/status/2134495279487549595

### Josh Woodward

Google VP Josh Woodward says the new Gemini agent is a free, continuous thread for quick questions and background errands, and that users asked for it as the default within 24 hours. Google also rolled out Lyria 4 for conversational music co-production, Gemini Decision 2 for one-pass multimodal grading at 143 ms median latency, and Immersive Audio Overviews with up to 10 hosts. Woodward announced an Antler partnership for early-stage founders and Gemini Helium for fast multi-step, multi-turn tasks.
Sources: https://x.com/joshwoodward/status/2132521071551402326 | https://x.com/joshwoodward/status/2133435077417943283 | https://x.com/joshwoodward/status/2132899782121365980 | https://x.com/joshwoodward/status/2132967719947633087 | https://x.com/joshwoodward/status/2133262953063534669 | https://x.com/joshwoodward/status/2133607757530136822 | https://x.com/joshwoodward/status/2133966794465632637

### Nikunj Kothari

FPV Ventures partner Nikunj Kothari predicts 2027 will combine a broad rewrite of technical architecture with heavy token spend on security patching, a shift he thinks the market still underappreciates. He argues people should stop treating AI as a copilot and start supervising it actively, noting that fear and ego keep many professionals from using the tools deeply. Kothari ties the transition to education and parenting, naming curiosity and ambition as durable traits.
Sources: https://x.com/nikunj/status/2132287124024303811 | https://x.com/nikunj/status/2134288652058382737

### Peter Yang

Peter Yang, who writes practical AI tutorials and interviews, says GPT-6.3 Astra Ultra in persistent mode recreated four GTA 6 trailer shots in about an hour using 3% of his Pro limit. He says Skydive's faster computer use comes from models that understand video and audio, and that it can beat Easy and maybe Medium in StarCraft 2 but loses to Hard because it is good at macro and poor at microing units. He amplifies a warning from Linear's CEO that running many agents can leave people unsure what they accomplished, and argues game builders should prioritize core loops and progression over graphics slop. Yang expects real white-collar displacement and a shift toward high-agency work in 2027, even as AI accelerates science.
Sources: https://x.com/petergyang/status/2132254033054498842 | https://x.com/petergyang/status/2132699950538805428 | https://x.com/petergyang/status/2132709803478905193 | https://x.com/petergyang/status/2132279447936254228 | https://x.com/petergyang/status/2132996647269605812 | https://x.com/petergyang/status/2134041191406813392 | https://x.com/petergyang/status/2134078960518762551

### Ryo Lu

Ryo Lu, who has designed at Cursor, Notion, and Stripe, turned his screensaver project into an open-world multiplayer game set in 日月潭, with cars, boats, live weather, voice acting, side quests, a radio station, and a nine-app phone. He says it was made with GPT-6.3 Astra and can be played solo or with friends directly in the browser.
Sources: https://x.com/ryolu_/status/2133033327535984686 | https://x.com/ryolu_/status/2134499713105920390 | https://x.com/ryolu_/status/2134499860426732031

### Sam Altman

Sam Altman says Skydive feels like a superhero tool when it works well, and announced it is coming to Windows with some access for Plus users over the holidays. Altman also says GPT-6.3 Astra can generate a mini flying car from a 140-character prompt, though parts and motors can require hundreds of dollars of authorized spend.
Sources: https://x.com/sama/status/2132570430586376613 | https://x.com/sama/status/2133338112294302061 | https://x.com/sama/status/2133338224638742597 | https://x.com/sama/status/2134404866571399541

### Swyx

Swyx, whose affiliations include smol_ai, Cognition, Temporal, AI Engineer, and Latent Space, says the book he wrote six years ago matters more now because it covers what remains if coding is solved. He calls Thinky the most exciting American neolab and the only neolab shipping interaction-model APIs right after Gemini Live Duplex and OpenAI Skydive, and points to Atlassian's Story Factory, Jira links to Claude Code, Codex, and Cursor, and Teamwork Graph as a serious attempt to make context and human-agent teamwork central. Swyx reports Teamwork Graph delivered 44% better quality with 48% fewer tokens and welcomed Atlassian CEO Mike Cannon-Brookes cosigning the No AI Slop manifesto.
Sources: https://x.com/swyx/status/2132179190464340183 | https://x.com/swyx/status/2133743419722019090 | https://x.com/swyx/status/2133952036786110841

### Thariq

Thariq, who works at OpenAI and previously worked on Claude Code at Anthropic, argues agents should enable new creative processes rather than automate creativity, letting creators build on their own sketches, mocap footage, PSDs, clips, and beats. He announced that Codex streamer mode is live and proposed hiding pinned chats and custom sections there, while noting the model is already hard to coax into exposing sensitive information. He observes that the strongest vibe-coded game content appears on Instagram without mentioning AI or agents.
Sources: https://x.com/trq212/status/2133367730829152601 | https://x.com/trq212/status/2134383291226787907 | https://x.com/trq212/status/2134383293135200449 | https://x.com/trq212/status/2134421595569709102

### Thibault Sottiaux

Thibault Sottiaux, who works on Codex and ChatGPT at OpenAI, says Skydive can run alongside GPT-6.3 Astra in persistent mode and that live video and audio are rolling out to ChatGPT across paid plans with upgraded voice quality and intelligence. He also notes Skydive is coming to Microsoft Windows.
Sources: https://x.com/thsottiaux/status/2132943121143239029 | https://x.com/thsottiaux/status/2134009075126161575 | https://x.com/thsottiaux/status/2134161957360218387

## Podcast

### Unsupervised Learning: Ep 99: What’s Next for AI Training Data: Synthetic Data, RL &amp; Owning Your Model

**The Takeaway:** The data wall is less a shortage of internet text than a shortage of good curation and control. Datalogy founder Ari argues that the premise "we had exhausted the entire public Internet" is wrong, adding, "I just don't think that's true." Because compute is finite even at frontier labs, selecting informative data matters more than dumping everything into training. Filtered Common Crawl subsets produce similar models while sharing almost no data, evidence that pipelines over-filter useful material. Ari prefers rephrasing over generator-driven synthetic data: transform real examples into varied formats instead of asking a larger model to invent them. Whole-cloth generation risks distillation and mode collapse; rephrasing preserves real signals and can let smaller models outperform their rephraser. Ari also warns that weak RL environments can be gamed by formatting hacks, teaching models the wrong lesson. The strategic point is ownership: at equal cost, specialized models beat general-purpose ones, so companies may train a few models for critical workflows to control costs, cutoffs, and margins. Betasmith and other auto research agents lower the expertise barrier, but control remains the driver.

Link: https://www.youtube.com/watch?v=dL4GstJ-s-Y

### The MAD Podcast with Matt Turck: AI Cracked Riemann. But Can It Really Invent? | Kenneth Stanley (ex-OpenAI)

**The Takeaway:** AI can produce genuinely novel results, but current LLMs are trained to imitate the past and may need a different objective to become reliably inventive. Kenneth Stanley, an open-endedness pioneer, former OpenAI researcher, Lila Sciences researcher, and co-author of Why Greatness Cannot Be Planned, treats creativity as a continuum rather than a binary human monopoly. Recent math results show large compute budgets can compensate for low insight efficiency when verification is cheap, but that does not prove models can choose worthwhile problems without an objective. An LLM is like a very old, widely read expert, and "it's absolutely drowning in dogma." Training on past successes reinforces imitation, Stanley's creative paradox: examples meant to teach creativity push models away from divergence. Fresh eyes are a real creative advantage, he argues, because newcomers are not trapped by a field's crystallized assumptions. At Lila Sciences, he pairs objective-driven science factories with open-ended exploration along interesting stepping stones, letting experiments and unexpected results shape the next search rather than a fixed endpoint.

Link: https://www.youtube.com/@DataDrivenNYC/videos

### Latent Space: Dark Factories Are Total Bullshit — Atlassian CEO Mike Cannon-Brookes

**The Takeaway:** Agentic software production is a living social system, not a lights-out factory that removes human judgment. Atlassian CEO Mike Cannon-Brookes rejects the idea that autonomous dark factories will build software without people. "These dark factories are just magically gonna build technology by themselves, which I think is a total bullshit idea that everyone will learn has gone really badly," he says. His alternative is a living factory that evolves alongside its products, with humans and agents pairing, delegating, conversing, and running autonomous loops. Cannon-Brookes maps the last 18 months from prompts to agents, reusable harnesses, context and loops, then factories coordinating many loops. Organizations cannot jump everyone to the frontier, he argues; they need a path from horse to bicycle to spaceship so each team gains value. That is why Atlassian built its agentic multiplayer protocol into Jira, Confluence, Trello, and Loom instead of betting on terminals. Its Story Factory turns shipped code into user-facing narratives, while the No Slop Manifesto asks which outputs deserve human review: some work may not need review, but not nothing does.

Link: https://www.youtube.com/@LatentSpacePod

### Also published

- Unsupervised Learning: Ep 100: The State of Compute With Sail CEO Neil Movva: https://www.youtube.com/@RedpointAI

## Blog

The validated weekly feed contained no qualifying blog items.

Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders
