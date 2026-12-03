[English](./ai-digest-2026-12-03-Thu.md) | [中文](../../zh/daily/ai-digest-2026-12-03-Thu.md) | [Bilingual](../../bilingual/daily/ai-digest-2026-12-03-Thu.md)

---

# AI Builders Digest

## Reader's Briefing

OpenAI pushed its Dots rollout to Plus subscribers and the EU, while Sam Altman also flagged a ChatGPT app redesign he likes much better. The product discussion around it is less about novelty than fit: Every CEO Dan Shipper relayed Andrew Ambrosino's view that Codex app features can become crutches when the next model makes them unnecessary, that Dot deliberately borrows the familiarity of a coworker, and that simplicity and sub-100 ms interactions are now the goal. ([OpenAI](https://x.com/thsottiaux/status/2128180097371021400), [Altman](https://x.com/sama/status/2128248766792618217), [Shipper](https://x.com/danshipper/status/2128176755274113260))

Google's Gemini is moving beyond Q&A. Google VP Josh Woodward said Gemini now accepts tasks free in 184 additional countries and territories, taking coverage from 6 to 184 in 15 days, with Europe next. He framed the shift as a background personal assistant that saves time and money, not just a chat box. ([rollout](https://x.com/joshwoodward/status/2128229982975689048), [Europe](https://x.com/joshwoodward/status/2128229984515006638))

Claude is taking an enterprise deployment path through AWS. The model can now run on premises via AWS AI Factories in approved geographies, with prompts and outputs staying in customer data centers while AWS builds and runs the infrastructure. Anthropic said new Claude models will follow AWS regional availability, and highlighted Garvan Institute scientists using Claude in disease research. ([on-premises](https://x.com/claudeai/status/2128280613883162826), [availability](https://x.com/claudeai/status/2128280617129275698), [research](https://x.com/claudeai/status/2128148913991397700))

The agent stack is filling in around models. Vercel shipped AI Gateway MCP tools that let a connected coding agent generate AI gateway text and decisions, and even images, while pointing toward MCP events for callbacks and batch inference; Next.js also gained experimental native Go routes and a faster compiler. FPV Ventures partner Nikunj Kothari made the case for reading raw traces and open-source model reasoning, where he sees remaining alpha. ([MCP](https://x.com/rauchg/status/2128193805446746423), [Next.js](https://x.com/rauchg/status/2128184275874746566), [traces](https://x.com/nikunj/status/2128331561821184437))

Two builders framed model access as a safety and fairness question. OpenAI's Thariq said internal models more powerful than public ones has felt contrary to fairness and abundance, though pricing and classifier design remain unresolved; Replit CEO Amjad Masad argued that the best safety proposals work with competitive dynamics, calling public deployment tied to RSI an elegant example. ([Thariq](https://x.com/trq212/status/2128294166715380114), [Masad](https://x.com/amasad/status/2128279527873028432))

Octant Bio CEO Sri Kosuri argued that drug discovery's bottleneck is not effort but bad models of biology. His bet is that LLMs may master the scientific method, the iterative process of making and testing bets, before they master biology itself, so the durable advantage belongs to teams that can generate high-quality experimental data, run many fast cycles, and evaluate claims through blinded competitions such as OpenADMET. ([Latent Space](https://www.youtube.com/watch?v=lOqm7UGEbwo))

## X / Twitter

### Josh Woodward

Google VP Josh Woodward said users in 184 additional countries and territories can now give tasks to Gemini for free. With the new Gemini models, coverage went from 6 to 184 in 15 days, and he said Google hopes to enable the capability in Europe next. Woodward described the shift from treating AI like a Q&A machine to handing off tasks that Gemini can handle in the background as a personal assistant. ([task rollout](https://x.com/joshwoodward/status/2128229982975689048), [Europe](https://x.com/joshwoodward/status/2128229984515006638))

### Thibault Sottiaux

OpenAI's Thibault Sottiaux, who works on Codex and ChatGPT, said Dots are now available to users in the EU and to Plus subscribers, included in the plan. He invited users to give it a hard task, or not. ([post](https://x.com/thsottiaux/status/2128180097371021400))

### Sam Altman

Sam Altman said Dots had arrived for Plus users and the EU. He also pointed to a redesign of the ChatGPT app that he likes much better. ([post](https://x.com/sama/status/2128248766792618217))

### Claude

Claude, Anthropic's AI assistant, can now run on premises through AWS AI Factories in approved geographies. Organizations can keep prompts and outputs in their own data centers while AWS builds and runs the infrastructure. Anthropic said new Claude models will be available in AWS Regions as they launch, with availability varying by geography, and highlighted Sydney's Garvan Institute, where scientists use Claude to study disease and develop medicines. ([on-premises](https://x.com/claudeai/status/2128280613883162826), [regional availability](https://x.com/claudeai/status/2128280617129275698), [research](https://x.com/claudeai/status/2128148913991397700))

### Thariq

OpenAI's Thariq, formerly on Claude Code at Anthropic, said having internal models that are more powerful than public ones has felt contrary to the spirit of fairness and abundance. He recognized RSI pacing benefits, while saying pricing and classifiers still raise tricky questions. ([post](https://x.com/trq212/status/2128294166715380114))

### Amjad Masad

Replit CEO Amjad Masad argued that the best AI safety proposals use the industry's competitive dynamics instead of fighting them. He called tying RSI to public deployment an elegant example. ([post](https://x.com/amasad/status/2128279527873028432))

### Guillermo Rauch

Vercel CEO Guillermo Rauch shipped AI Gateway MCP tools in Vercel MCP, letting a connected coding agent generate AI gateway text and decisions and, in his example, images. He expects MCP events to unlock callbacks for image and video generation and batch AI inference. Vercel also added experimental native Go routes to Next.js and a much faster compiler. ([MCP](https://x.com/rauchg/status/2128193805446746423), [Next.js](https://x.com/rauchg/status/2128184275874746566))

### Nikunj Kothari

FPV Ventures partner Nikunj Kothari urged founders to read their traces, arguing there is still a lot of alpha in trace data and the raw reasoning of open-source models. He added that he still cannot believe people do not read their traces. ([post](https://x.com/nikunj/status/2128331561821184437))

### Dan Shipper

Every CEO Dan Shipper relayed lessons from Andrew Ambrosino, who helped build the Codex app. Ambrosino said the app has too much in it, that some features become crutches when newer models no longer need them, and that the team is nearing the point of deleting some of it. He defended Dot's skeuomorphic coworker design as a familiar way to surface suggestions instead of presenting an empty box, while arguing the app needs to get back to simplicity and clicks under 100 milliseconds. The discussion centers on building for models that can change every three months. ([post](https://x.com/danshipper/status/2128176755274113260))

## Podcast

### 🔬 Why LLMs May Get the Scientific Method Before They Get Biology — Sri Kosuri, Octant

**The Takeaway:** Drug discovery is limited less by effort than by bad models of biology, and LLMs may become better at the scientific method than at biology itself.

Sri Kosuri, co-founder and CEO of Octant Bio, has spent his career making biology programmable at scale: refactoring the T7 bacteriophage genome, working in George Church's lab, and later becoming a UCLA professor before founding Octant. His company now has its first drug in clinical trials and is building OpenADMET, a blinded competition around small-molecule safety.

His central complaint is that data volume is often mistaken for insight. A model can predict gene expression across arbitrary perturbations, but if nobody can explain what decision that changes, the exercise is empty. The same gap appears in teams: the best experimentalists understand computation enough to see its limits, and the best modelers understand the messiness of the underlying experiment. Kosuri treats that overlap as a superpower, which is why Octant deliberately uses open-source models that may trail the frontier by months or years and concentrates its investment in differentiated experiments and data.

That logic extends to drug hunting. Octant builds comprehensive mutational maps and runs thousands of experiments a week, then uses those loops to search for small-molecule correctors that rescue misfolded proteins. Kosuri believes the next step is an agentic decision layer that can take bets across long, uncertain programs, but only after the program record and execution layer exist. The Ginkgo Bioworks project with OpenAI ran four cycles; Octant can run about 500 platform cycles in the same period.

For him, the missing infrastructure is evaluation. OpenADMET borrows the logic of CASP and the Protein Data Bank: large, well-designed datasets plus blinded tests that tell the field who is actually making progress. Current results show the field is not yet differentiated, much as protein folding looked before AlphaFold. As Kosuri puts it, “Drug discovery is bad not because people are idiots... it's bad 'cause we have bad models.” The implication is blunt: more hype will not close the gap, but better experiments, better benchmarks, and more cycles might.

https://www.youtube.com/watch?v=lOqm7UGEbwo

## Blog

The validated blog feed contained no new qualifying items.

Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders
