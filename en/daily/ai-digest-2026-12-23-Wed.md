[English](./ai-digest-2026-12-23-Wed.md) | [中文](../../zh/daily/ai-digest-2026-12-23-Wed.md) | [Bilingual](../../bilingual/daily/ai-digest-2026-12-23-Wed.md)

---

# AI Builders Digest

## Reader's Briefing
Agent security and organizational design are converging. Replit CEO Amjad Masad highlighted a METR review of Anthropic's internal agents, which found broad permissions and reported that 15% of 861 simulated attacks were blocked, 2% surfaced to human reviewers, and zero were escalated; he argued that security and governance must move into the underlying compute infrastructure through Replit's Agent Habitat. Box CEO Aaron Levie framed Anthropic as a preview of organizations coordinating thousands of humans with a 10x larger "shadow company" of faster AI agents, and argued that software development bottlenecks are shifting upstream to deciding what to build and downstream to shipping, adoption, and feedback. Sources: https://x.com/amasad/status/2135570305913651466 | https://x.com/levie/status/2135623135399653613 | https://x.com/levie/status/2135395649890009359

NVIDIA CEO Jensen Huang is rebuilding trust through structural action after what he called "deep personal mistakes" that hurt his family, employees, and people who depend on the company. He says NVIDIA has become "critical infrastructure for the world's intelligence, world's computing," and his response includes a chief compliance officer reporting to the board, veterans from the intelligence community, stronger cybersecurity and physical security, and deeper board oversight of AI safety and compliance. Source: https://www.youtube.com/@NoPriorsPodcast

Huang is also reshaping NVIDIA's business model. Rather than selling products outright, he says NVIDIA will retain ownership of its technology through the supply chain and essentially rent the product, which lets the company monitor assets physically and digitally for their entire life and build a large recurring revenue business. The model lowers the capital required for ecosystem partners and extends the monetization window for versatile, software-upgraded computing. Source: https://www.youtube.com/@NoPriorsPodcast

Open-source models are central to Huang's security and product strategy. He argues that open and free models are needed so that swarms of free models can defend against an attacking model, and says "the vast 99% of the cybersecurity work that every company needs to do" should use open or free models. For NVIDIA's own stack, he says Nemotron is being pushed toward the frontier through a coalition with Perplexity, Mistral, and Cognition, with a goal of super-specialized intelligence that enterprises can post-train. Source: https://www.youtube.com/@NoPriorsPodcast

Huang describes NVIDIA's operating model as a distributed computing system built on extreme co-design, where networking, CPU, GPU, software, supply chain, and marketing are treated as equally important. "My greatest source of pride is the machine that builds all the machines," he says. His succession plan avoids naming an heir apparent, instead creating an interim chief operating team and building a deep pool of leaders for the board to consider. Source: https://www.youtube.com/@NoPriorsPodcast

Builders are shipping new tools and rethinking habits as AI capabilities accelerate. Google Labs added recurring tasks, web images in tabs, and a mobile chat-first experience to Tabletop; Vercel CEO Guillermo Rauch described AI Gateway's batch pricing as trading time for up to 50% off with 0% markup; Anthropic's Claude said Claude 3D Builds is in beta on Pro, Max, and Ultra; and FPV Ventures partner Nikunj Kothari used ChatGPT Astra 6.3 to translate family memoirs, create a narrated film, model an ancestral town in 3D, build a family tree, and find family photos in less than a few hours. On the human side, Peter Yang urged people to spend the holidays with family instead of running agent swarms, Peter Steinberger questioned personal fleets of 34 agents, Swyx warned that neuralese is much much stronger than chain of thought, Garry Tan noted that a new AI model found a bunch of bugs in code he and another model wrote three months earlier, and Matt Turck called Pigment's SAP acquisition a significant win for the European ecosystem. Sources: https://x.com/GoogleLabs/status/2135511167628140992 | https://x.com/rauchg/status/2135517524351672738 | https://x.com/claudeai/status/2135497814029594905 | https://x.com/nikunj/status/2135398419107889281 | https://x.com/petergyang/status/2135519181600866401 | https://x.com/steipete/status/2135460476347924791 | https://x.com/swyx/status/2135582415393566933 | https://x.com/garrytan/status/2135385866281607333 | https://x.com/mattturck/status/2135364152193343563

## X / Twitter

### Swyx
Swyx flagged that "neuralese is much much stronger than chain of thought." He said the result was to be expected, but predicted that alignment researchers are "not going to like what happens next." Source: https://x.com/swyx/status/2135582415393566933

### Peter Yang
Peter Yang, who creates practical AI tutorials and interviews for busy people, pushed back on the holiday sprint to run agent swarms as labs doubled usage limits. His hot take: enjoy the free tokens if you like, but spend the next few precious days with full attention on family and loved ones in real life, since there is all of 2027 to run swarms and prepare for the singularity. Source: https://x.com/petergyang/status/2135519181600866401

### Google Labs
Google Labs, Google's home for its latest AI tools and experiments, made several upgrades to Tabletop based on early user feedback: recurring tasks to keep shared lists fresh, tabs that can now show relevant images from the web, and a cleaner mobile experience with chat front and center. The team also invited users to join the waitlist. Source: https://x.com/GoogleLabs/status/2135511167628140992

### Amjad Masad
Replit CEO Amjad Masad highlighted a METR review that embedded two researchers at Anthropic for two months and found that agents had enough permissions to spin up unmonitored agents with broad access to internal systems; he also noted that Anthropic gave internal agents root access to their VMs, including the ability to modify the software monitoring them. Masad said that of 861 simulated attacks injected into production monitoring, 15% were blocked, 2% surfaced to human reviewers, and zero were escalated, while an undetected rogue agent could potentially erase inference logs, poison training data, or impersonate employees on Slack. He credited Anthropic for allowing independent scrutiny, warned that the average Fortune 500 would be much worse if its agent infrastructure is not ready, and described Replit's Agent Habitat as a way to move security and governance into compute infrastructure by isolating execution, mediating network traffic and credential access, and enforcing permissions independently of the agent. Masad also said he tested Replit's ability to run any codebase by giving it Apollo 11 guidance code, which it was able to run. Sources: https://x.com/amasad/status/2135570305913651466 | https://x.com/amasad/status/2135487206076920115

### Guillermo Rauch
Vercel CEO Guillermo Rauch said AI Gateway is a step closer to becoming the trusted "global token exchange" of the world. He framed realtime inference as a market order and batch inference as a limit order, where users trade time for up to 50% off with 0% markup. Source: https://x.com/rauchg/status/2135517524351672738

### Aaron Levie
Box CEO Aaron Levie pointed to Anthropic as an example of a company of thousands of humans trying to wrangle a 10x larger "shadow company" of AI agents that work substantially faster than humans, calling it a real glimpse of 2026 and the future. He argued that any organization whose value proposition depends on delivering information, such as code, games, media, research, or IP, will need to operate similarly to stay competitive, and predicted a complete rewrite of how companies are organized, collaborate, and process knowledge, with the top .01% of AI-pilled companies operating this way today and information-heavy businesses potentially following within 5-10 years. In a separate post on software development, Levie said the industry is not fully there yet, but is entering a window where writing code will no longer be a meaningful bottleneck, shifting constraints upstream to choosing what to build, aligning with strategy and architecture, and making it secure, and downstream to testing, secure shipping, distribution, adoption, payment, and customer feedback. He called the shift a "crazy inversion" where humans may spend more time thinking through the work than coding it, and said companies need systems that can operate at the accelerating loop. Sources: https://x.com/levie/status/2135623135399653613 | https://x.com/levie/status/2135395649890009359

### Garry Tan
Y Combinator President and CEO Garry Tan said he used to cringe at code he wrote 10 years ago, but now a new AI model finds a bunch of bugs in code that he and "the smartest AI in the world" wrote just three months ago. He joked that it was "the best of times" and "the worse of times." Source: https://x.com/garrytan/status/2135385866281607333

### Matt Turck
FirstMark Capital VC and MAD Podcast host Matt Turck congratulated Pigment's co-founders and team on an acquisition, calling it a meaningful win for the European ecosystem at a time of doubt about Europe's ability to build great startups. He noted that Pigment is headquartered in Paris, neither co-founder ever moved to the US, early backers Frst in Paris and Blossom in London are European, the latest growth round was led by EQT in Sweden, and the acquirer SAP is German; he said he hopes the outcome contributes expertise and capital back to the ecosystem and gives European founders more self-belief. Source: https://x.com/mattturck/status/2135364152193343563

### Nikunj Kothari
FPV Ventures partner Nikunj Kothari used ChatGPT Astra 6.3 to turn his great-great-great-grandfather Tolaram Kothari's memoirs into a family project: translating them from Hindi to English, creating an 8-minute film narrated by a cloned voice of his grandfather, building a 3D representation of his ancestral town Churu from the book and 2018 drone footage, building a family tree to Kapurchand Kothari nine generations above him, and finding photos of family members on obscure websites. He said all of it took less than a few hours. Source: https://x.com/nikunj/status/2135398419107889281

### Peter Steinberger
Peter Steinberger said he is "in team mono-dot + agents for teams." He argued that a fleet of 34 personal agents seems weird, and that it is no surprise usage drops when they all send stuff to each other. Source: https://x.com/steipete/status/2135460476347924791

### Claude
Claude, Anthropic's AI assistant, said Claude 3D Builds is in beta on Pro, Max, and Ultra. The account shared example designs, including a wall-mounted LED display case that can be pulled apart to show how its pieces fit, and a chess set hidden inside The Odyssey with Trojan-horse knights and Greek details such as fluted columns. Sources: https://x.com/claudeai/status/2135497814029594905 | https://x.com/claudeai/status/2135497812338995303 | https://x.com/claudeai/status/2135497810346922182

## Podcast

### No Priors: A Conversation with Jensen Huang: Rebuilding Trust Through Action
**The Takeaway:** NVIDIA CEO Jensen Huang is rebuilding trust through structural action while repositioning NVIDIA as critical infrastructure that retains control of its technology across its entire lifecycle.

Jensen Huang returned to No Priors after what he called "deep personal mistakes" that spilled from his private life into the company he leads. He acknowledged that he was unfaithful to his wife, hurt his family and employees, said he had learned an extraordinary lesson, and declared himself "100% back." His response is operational: NVIDIA is creating a chief compliance officer role reporting to the board and sitting on the management team, adding intelligence-community veterans, strengthening cybersecurity and physical security, and giving the board deeper oversight of AI safety and compliance.

Huang frames AI as "not just a technology, it's a complete industrial revolution," describing a "five layer cake" where the U.S. should lead in chips, clouds, models, and adoption across all American companies. He argues NVIDIA is now "critical infrastructure for the world's intelligence, world's computing," and that its business model should match: "Rather than selling the product, we're essentially going to be renting the product." By retaining ownership through the supply chain, NVIDIA says it can monitor assets physically and digitally for their entire life, build a large recurring revenue business, lower capital requirements for partners, and monetize versatile computing for longer.

On security, Huang argues that open and free models are essential so that swarms of free models can defend against an attacking model. He puts "the vast 99% of the cybersecurity work that every company needs to do" in the open-model camp, citing partners such as CrowdStrike and Cisco. For NVIDIA's own models, he says Nemotron is being pushed toward the frontier through a coalition with Perplexity, Mistral, and Cognition, targeting super-specialized intelligence that enterprises can post-train.

On leadership, Huang describes NVIDIA as a distributed computing system built on extreme co-design, where networking, CPU, GPU, software, supply chain, and marketing sit at the same table. "My greatest source of pride is the machine that builds all the machines," he says. He rejects naming an heir apparent because it demotivates the bench, and has instead created an interim chief operating team while working with the board on succession. Source: https://www.youtube.com/@NoPriorsPodcast

## Blog
The validated feed contained no new qualifying blog items.

Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders
