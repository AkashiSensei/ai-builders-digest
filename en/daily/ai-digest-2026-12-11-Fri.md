[English](./ai-digest-2026-12-11-Fri.md) | [中文](../../zh/daily/ai-digest-2026-12-11-Fri.md) | [Bilingual](../../bilingual/daily/ai-digest-2026-12-11-Fri.md)

---

# AI Builders Digest

## Reader's Briefing
Agentic work is shifting from a chat turn to a persistent workstream. Anthropic's Claude Duet now spans iOS, Android, Mac, and web, can start a project or Claude Code session, and can check on a session running on a user's computer. Nan Yu says Codex has undergone a major simplification pass after feedback that the app felt too complex, while Boris Cherny describes talking through a to-do list on a walk and returning to a working PR or landed code. Lovable's Fabian Hadin describes the same direction at production scale, with forked agents and computers working in parallel on software tasks.

Model choice is becoming an evaluation and routing problem. Vercel CEO Guillermo Rauch says Vercel built harder internal Next.js evals with Harbor and concluded that Fable is the strongest model by IQ while Neon has the best price-performance, with the company's job shifting from developer-experience engineering to eval engineering. Peter Yang says the Antigravity team is preparing a harness change comparable to the jump from Gemini 3.5 to Neon. Lovable routes simple requests to smaller or fine-tuned open-source models and escalates to larger models when confidence drops.

Verification is now the boundary on agent autonomy. Claude Duet asks about a third less often before email, calendar, and document work, but still asks for approval before payments and deletions. Rauch frames evals as the way to get agents to perform, and Hadin argues that parallel agents can scale only when their work can be verified. For Lovable's business-building users, that verification has to extend beyond build and type errors to whether customers pay and receive value.

Enterprise opportunity is moving from model access to diffusion. Box CEO Aaron Levie sees arbitrage in bridging frontier AI and real company work, with openings for internal AI and forward-deployed engineering roles, deployment companies, applied AI firms, and agent-native services firms. Lovable is pushing in a similar direction by adding payments, analytics, A/B testing, and eventually incorporation and banking capabilities around generated software.

Open models are being framed as both an ethical default and a policy fight. Replit CEO Amjad Masad argues that AI trained on public data should be a public good, with at least pretrained base models made public while companies keep private post-training on private data and environments. Y Combinator President and CEO Garry Tan separately says open-weight models should remain legal. Both posts treat openness as a live question about who can build on the technology.

The frontier is also moving into physical interfaces and scientific discourse. Google VP Josh Woodward launched glasses that weigh 41 grams, run up to nine hours on a charge, translate more than 70 languages live, and include a physical off switch. Meta Senior Director Madhu Guru predicts breakthroughs in biology, medicine, and materials science and jokes that people will need strong opinions on each within hours. Garry Tan adds that speech-to-speech is a major capability for multimodal models doing real work.

## X / Twitter
### Google VP Josh Woodward
Google VP Josh Woodward announced that the glasses are available starting today. He said they weigh 41 grams, last up to nine hours on a single charge, translate more than 70 languages live, and have a physical off switch. He also praised the audio for phone calls on the go and listening to music.

Source: https://x.com/joshwoodward/status/2131074439009947711

### Anthropic's Claude
Claude Duet is now available on iOS, Android, Mac, and web; Enterprise plans can request private beta access through sales, and Anthropic is working to bring it to the EEA, the UK, and Switzerland next. Anthropic describes Duet as a separate app for coordinating work across Claude, where users can start a project or Claude Code session and choose what it can read and act on. It asks about a third less often before email, calendar, and document-related work, and users can tell it once which steps it can take without asking, though it still asks for approval before higher-risk actions such as payments and deletions.

Sources: https://x.com/claudeai/status/2131090980371575010 https://x.com/claudeai/status/2131090978971033981 https://x.com/claudeai/status/2131090975585914994

### Boris Cherny, who works on Claude at Anthropic
Boris Cherny said he talks through his to-do list with Duet on walks, and by the time he returns Claude has either produced a working PR or landed code ready to use. From the same thread he can start a project or Claude Code session, or check on one running on his computer. Duet is out of research preview with no waitlist on Pro, Max, Ultra, and Team plans where it is available.

Source: https://x.com/bcherny/status/2131105499487887415

### Nan Yu, who works on Codex at OpenAI
Nan Yu said the Codex team heard feedback that the app had become too complex and completed a major round of simplification. He said things are starting to feel much nicer and that the team will keep pushing quality and usability.

Source: https://x.com/thenanyu/status/2131080812401737931

### Peter Yang, who publishes practical AI tutorials and interviews
Peter Yang said the Antigravity team is preparing harness work comparable to the jump from Gemini 3.5 to Neon, based on a dinner conversation with Kevin Hou. He also argued that LinkedIn is overwhelmed by AI slop, said he uses a Grok bot on X to block AI-slop replies, and warned that social media could die if the problem is not brought under control.

Sources: https://x.com/petergyang/status/2131183066236465495 https://x.com/petergyang/status/2131199082932977989

### Meta Senior Director of AI Madhu Guru
Madhu Guru argued that model intelligence is growing exponentially and joked that people's larp game may not keep up. He predicted coming breakthroughs in biology, medicine, and materials science and said people will need to develop strong opinions on all of them within hours.

Source: https://x.com/realmadhuguru/status/2131193127457403283

### Replit CEO Amjad Masad
Amjad Masad argued that AI trained on public data should be a public good. He said Replit trained coding models in 2022 and 2023, and that training on open-source code made it ethically obvious to him that the model should be open-source too. He proposed that pretrained base models should at minimum be public, while companies can keep private models post-trained on private data and environments. He also made a T-shirt containing the full weight of a language model downloaded from Hugging Face, in the spirit of 1990s RSA protest T-shirts.

Sources: https://x.com/amasad/status/2131273343470915880 https://x.com/amasad/status/2131109776130252818

### Vercel CEO Guillermo Rauch
Guillermo Rauch said Vercel built harder stealth Next.js evals with Harbor, based on the hardest internal problems the company has solved in Vercel codebases. He said the data confirms Fable is the smartest model by IQ and Neon is the best price-performance model available, while stressing that models still have a long way to go. His conclusion is that Vercel's job has shifted from developer-experience engineering to eval engineering.

Source: https://x.com/rauchg/status/2131082259918938388

### Box CEO Aaron Levie
Aaron Levie argued that the pace of AI change creates substantial arbitrage for people who can bridge the frontier with real work inside companies. He said almost every week brings a new harness best practice, model, capability, security paradigm, or way to orchestrate agents, and that enterprises will struggle to keep up with both the technology and the process change. He listed opportunities in internal AI and forward-deployed engineering roles, deployment companies, applied AI companies selling end-to-end solutions, and agent-native services firms that deliver complete outcomes.

Source: https://x.com/levie/status/2130921538115469704

### Y Combinator President and CEO Garry Tan
Garry Tan said open-weight models should stay legal. He also argued that speech-to-speech is a huge deal for multimodal models doing real work.

Sources: https://x.com/garrytan/status/2131265227027312837 https://x.com/garrytan/status/2131100120309694571

### FirstMark Capital VC and MAD Podcast host Matt Turck
Matt Turck described the data infrastructure market as increasingly overlapping: Datadog built a database on ClickHouse's turf, ClickHouse moved into Datadog's turf, and Databricks, Snowflake, ClickHouse, and Microsoft compete and partner across one another. He also highlighted MatanSF's argument that every piece of software will need to be continuously rewritten, noting that 70% of code in parts of Factory is AI-written and that the IDE isn't dead but is not the future.

Sources: https://x.com/mattturck/status/2131170165882773775 https://x.com/mattturck/status/2131126601186189373

## Podcast
### Inside Lovable: Engineering the $13B Vibe Coding Machine — A Latent Space × Syntax.fm Special
**The Takeaway:** Lovable's edge is not only generating code; it is turning an agentic coding loop into a full operating stack, with verification deciding how far the automation can scale.

Fabian Hadin, CTO and co-founder of Lovable, started from the idea of "the last piece of software": a system that could create everything else. Lovable has reached a $13 billion valuation, $600 million in annualized revenue, more than 70 million user-built projects, and over a billion monthly visits. The product evolved from a simple prompt-and-regex prototype into a full stack with compute, Postgres, inference, email, payments, analytics, A/B testing, and hosting.

The technical lesson is that verification unlocks parallelism. Lovable used errors across its fleet to inject the right knowledge through RAG, then moved to multiple agents that can talk to one another, fork their computers, and run in parallel; Hadin describes 100 agents exploring the same problem and merging toward one solution. His rule is direct: "As long as you're able to verify what you're doing, you can start scaling it out." For users trying to build a business, verification also has to include whether customers pay and receive value, not just whether the build compiles. Hadin says 80% of Lovable users come to create value for others and monetize in some way.

The contrarian advice is to build for the present capability rather than over-engineering for an imagined future model. "Build for what works today" is Hadin's summary, because there is so much value in applying current model intelligence to a concrete problem. Lovable routes simple requests to smaller or fine-tuned open-source models, sends harder work to stronger models, and now finds its main constraint in DRAM supply rather than architecture. One engineer even rewrote Vite in Rust in a week because a few hundred megabytes saved per run matters at Lovable's scale.

The next frontier is the real world of business operations: incorporation, bank accounts, and cards for both users and their agents.

Source: https://www.youtube.com/watch?v=BSh9_j5MtOA

## Blog
The validated feed contained no new qualifying blog posts for this run.

Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders
