[English](../../en/daily/ai-digest-2026-12-16-Wed.md) | [中文](../../zh/daily/ai-digest-2026-12-16-Wed.md) | [Bilingual](./ai-digest-2026-12-16-Wed.md)

---

# AI Builders Digest

## Reader's Briefing / 导读

Agent evaluation infrastructure is becoming its own platform layer. Alex Shaw's new company Manifest is built around Harbor, the open-source framework for creating RL environments and running them for training and evaluation, and Harbor Hub adds a publish, run, inspect, compare, and rank workflow with auditable, reproducible results. Shaw cites up to 500 trillion tokens and roughly $400 million in token spend flowing through Harbor each week, and argues that encoding business judgment into verifiers is becoming a core competitive advantage.

Agent 评估基础设施正在成为独立的平台层。Alex Shaw 的新公司 Manifest 围绕开源框架 Harbor 成立，Harbor 用于创建 RL environments，并执行训练和评估；Harbor Hub 则提供发布、运行、检查、比较和排序工作流，结果可审计、可复现。Shaw 引用数据称，每周最高有 500 万亿 token 和约 4 亿美元 token 支出流经 Harbor，他认为把业务判断写进 verifier 正在成为企业的重要竞争优势。

Aaron Levie argues that most current AI productivity gains still come from agents using tools designed for humans, so serial workflows remain a bottleneck. The next wave will be services built for agents as the primary or only user, where parallel swarms operate at much higher throughput; categories from search and finance to infrastructure, coding, commerce, and knowledge work will be rebuilt around agent-native interfaces.

Aaron Levie 认为，当前 AI 带来的大部分生产力提升，仍来自 agent 使用为人类设计的工具，串行流程因此仍是瓶颈。下一波机会属于以 agent 为主要甚至唯一用户的服务：当成群 agent 能以更高吞吐并行工作，搜索、金融、基础设施、编程、商业和知识工作等品类都会围绕 agent 原生接口被重构。

Google introduced two API products with distinct creative and analytical roles. Gemini Decision 2 evaluates text, audio, or PDFs in one pass across a 256K multimodal context, claims the top spot on the Artificial Analysis Decision Index with a 143 ms median latency, and is priced at $0.10 for input with free output. Lyria 4 moves music generation into co-production, with stem and genre editing, lyric translation in 28 languages, 48 kHz tracks up to five minutes, and availability in Google Flow Music and the Gemini API.

Google 推出了两款用途不同的 API 产品。Gemini Decision 2 可以在 256K 多模态上下文中一次评估文本、音频或 PDF，帖子称它位列 Artificial Analysis Decision Index 第一，中位延迟 143 毫秒，输入价格为 $0.10，输出免费。Lyria 4 把音乐生成推进到共同创作，支持替换 stems 和曲风、28 种语言的歌词翻译、最长五分钟的 48 kHz 音轨，并可在 Google Flow Music 和 Gemini API 中使用。

Anthropic expanded Claude across enterprise workflows, identity, and scientific research. Salesforce in Claude is now generally available with Marketing, Revenue Cloud, B2B Commerce, and Sales skills on Team and Enterprise plans; Max users can claim usernames and profiles to share artifacts; and Claude Science is moving into Claude, with standalone app access ending for Pro, Max, Ultra, and Team plans and on January 8 for Enterprise.

Anthropic 把 Claude 进一步推向企业工作流、身份体系和科学研究。Salesforce in Claude 已正式可用，面向 Team 和 Enterprise 方案提供 Marketing、Revenue Cloud、B2B Commerce 和 Sales skills；Max 用户可以认领用户名和个人资料来分享 artifacts；Claude Science 正在并入 Claude，独立应用对 Pro、Max、Ultra 和 Team 方案的访问即将结束，Enterprise 方案为 1 月 8 日。

Builders also shared practical lessons from shipping with AI. Replit now performs nearly all internal work inside Replit, and Replit Missions made billing 9x faster for its largest customers, cut database writes by 77%, and formally proved the billing math in Lean. Peter Yang argued that vibe-coded games need a strong core loop and progression system before visual polish, and recommended prototyping the loop and getting player feedback early.

构建者们也分享了与 AI 协作交付的实践经验。Replit 几乎所有内部工作都在 Replit 内完成，Replit Missions 让最大客户的账单处理速度快 9 倍、数据库写入减少 77%，并用 Lean 形式化证明了账单计算的正确性。Peter Yang 则认为，vibe coding 游戏必须先做好核心玩法循环和成长系统，再追求视觉打磨，并建议先做原型、尽早在玩家反馈中迭代。

## X / Twitter

### Swyx

Swyx said he is excited to cover the rise of TerminalBench, Harbor, and ManifestHQ on the podcast.

Swyx 表示，他期待在播客中聊 TerminalBench、Harbor 以及如今的 ManifestHQ 的崛起。

Source: https://x.com/swyx/status/2132969891343090109

### Josh Woodward

Google VP Josh Woodward announced Gemini Decision 2, a multimodal decision model that evaluates text, audio, or PDFs in one pass across a 256K context window. The post says it ranks first on the Artificial Analysis Decision Index, offers a 143 ms median latency, and charges $0.10 for input with no charge for output through the Gemini API as gemini-decision-2.

Google 副总裁 Josh Woodward 宣布推出 Gemini Decision 2。这是一款多模态决策模型，可在 256K 上下文内一次评估文本、音频或 PDF；帖子称它位列 Artificial Analysis Decision Index 第一，中位延迟 143 毫秒，输入价格为 $0.10、输出免费，可通过 Gemini API 以 gemini-decision-2 调用。

Source: https://x.com/joshwoodward/status/2132967719947633087

Woodward also introduced Lyria 4, which he describes as "Nano Banana for music" and which shifts music generation into co-production. It can swap stems or genres, rewrite lyrics, translate vocals with lyric translation in 28 languages, turn a hummed melody into an instrument, and build around a user's own recordings; it produces 48 kHz tracks up to five minutes and is available in Google Flow Music or the Gemini API.

Woodward 还介绍了 Lyria 4。他把它称为音乐领域的“Nano Banana”，并称它让音乐生成进入共同创作阶段：可以替换 stems 或曲风、改写歌词、翻译人声、支持 28 种语言的歌词翻译、把哼唱的旋律变成乐器，也可以围绕用户自己的录音继续创作。它可生成最长五分钟的 48 kHz 音轨，可在 Google Flow Music 或 Gemini API 中使用。

Source: https://x.com/joshwoodward/status/2132899782121365980

### Thibault Sottiaux

Thibault Sottiaux, who works on Codex and ChatGPT at OpenAI, posted: "Skydive + GPT-6.3 Astra in persistent mode."

在 OpenAI 负责 Codex 和 ChatGPT 的 Thibault Sottiaux 发布了一条简短动态：“Skydive + GPT-6.3 Astra in persistent mode”。

Source: https://x.com/thsottiaux/status/2132943121143239029

### Peter Yang

Peter Yang shared a lesson from three years of working on analytics and tooling and studying top Roblox games: before vibe coding a game, builders should nail the core gameplay loop and progression system before optimizing graphics. He cited an RPG loop of explore, fight, and upgrade and progression through XP, coins, levels, and skill trees, arguing that games without those systems are boring regardless of visual quality; he recommended prototyping the loop first and getting it in front of players for feedback.

Peter Yang 分享了自己三年做分析工具、研究头部 Roblox 游戏的经验：用 vibe coding 做游戏之前，应先打磨核心玩法循环和成长系统，再优化画面。他以 RPG 的探索、战斗、升级循环以及 XP、金币、等级和技能树为例，指出缺少这些系统时，画面再好游戏也会无聊；他建议先用原型验证循环，并尽早交给玩家试用和反馈。

Source: https://x.com/petergyang/status/2132996647269605812

### Thariq

Thariq, who is at OpenAI and formerly worked on Claude Code at Anthropic, observed that the top two Twitch streams are vibe coding.

目前在 OpenAI、曾在 Anthropic 参与 Claude Code 的 Thariq 观察到，Twitch 上排名前二的两个直播都在做 vibe coding。

Source: https://x.com/trq212/status/2133000468104413515

### Google Labs

Google Labs, Google's home for AI tools and experiments, announced that Lyria 4 is available now in Google Flow Music.

Google Labs 是 Google 面向最新 AI 工具和实验的团队，它宣布 Lyria 4 现已在 Google Flow Music 中上线。

Source: https://x.com/GoogleLabs/status/2132900886397796709

### Amjad Masad

Replit CEO Amjad Masad said nearly all work at Replit is now done in Replit, calling the approach "Mega-bootstrapping." He also said Replit Missions optimized the company's own billing infrastructure, making billing 9x faster for its biggest customers, reducing database writes by 77%, and formally proving the billing math correct in Lean.

Replit CEO Amjad Masad 表示，Replit 几乎所有工作现在都在 Replit 内完成，他把这种做法称为“Mega-bootstrapping”。他还说，Replit Missions 优化了公司自己的账单基础设施：最大客户的处理速度提升 9 倍，数据库写入减少 77%，并用 Lean 形式化证明了账单计算的正确性。

Source: https://x.com/amasad/status/2132897122131612024
Source: https://x.com/amasad/status/2132894608556486732

### Aaron Levie

Box CEO Aaron Levie argued that most current AI productivity gains still come from agents using tools built for people, leaving serial human workflows as a bottleneck. He expects a new generation of tools built for agents as the main or only user, where swarms of agents can use tools 100X faster or in parallel; he expects search, finance, infrastructure, coding, 3D modeling, cyber, manufacturing, life sciences, commerce, knowledge worker tools, and other categories to be rebuilt around agent-native throughput, with the internet and software increasingly built primarily for agents.

Box CEO Aaron Levie 认为，目前 AI 带来的大部分生产力提升，仍来自 agent 使用为人类构建的工具，人类串行流程造成的低效依然存在。他预计下一批工具会以 agent 作为主要甚至唯一用户，当 agent 群体能以 100 倍速度或并行方式使用工具时，搜索、金融、基础设施、编程、3D 建模、cyber、制造、生命科学、商业和知识工作者工具等品类都会被重构，互联网和软件也会越来越多地主要面向 agent 构建。

Source: https://x.com/levie/status/2133084083085312409

### Matt Turck

FirstMark Capital VC and MAD Podcast host Matt Turck offered a satirical definition of enterprise sales: "the process of convincing large corporations that Anthropic cannot do the thing you're selling out of the box."

FirstMark Capital 的 VC、MAD Podcast 主持人 Matt Turck 给企业销售下了一个讽刺式定义：“说服大公司相信，Anthropic 无法开箱即用地做到你所销售的那件事。”

Source: https://x.com/mattturck/status/2132889776088817790

### Nikunj Kothari

FPV Ventures partner Nikunj Kothari said he could exceed his yearly income by accepting every inbound offer for quote-tweet commentary, but argued that being "a hit job for a megaphone" is a short-term game and that reputation is the lasting asset. He urged people to "Play infinite games!"

FPV Ventures 合伙人 Nikunj Kothari 说，如果他接受收件箱里所有 quote tweet 的邀请，收入甚至可以超过年薪，但他认为当“扩音器下的攻击手”只是短期游戏，名声才是最终留下的资产。他呼吁大家“玩无限游戏”。

Source: https://x.com/nikunj/status/2133047400021565891

### Claude

Anthropic's Claude account announced that Salesforce in Claude is now generally available, adding skills for Marketing, Revenue Cloud, and B2B Commerce alongside Sales on Team and Enterprise plans. It also said Max users can claim a Claude username and profile in supported regions to share artifacts and see what others are building. Finally, it announced that Claude Science is moving into Claude with core features such as running jobs on users' own clusters, iterative analysis, and reproducible results; standalone app access is ending for Pro, Max, Ultra, and Team plans and on January 8 for Enterprise, with projects, chats, files, and project memory transferable into Claude afterward.

Anthropic 的 Claude 账号宣布，Salesforce in Claude 已正式可用，并在 Sales 之外为 Team 和 Enterprise 方案新增 Marketing、Revenue Cloud 和 B2B Commerce skills。它还表示，Max 用户可以在支持地区认领 Claude 用户名和个人资料，分享自己制作的 artifacts，并查看其他人的作品。最后，Claude Science 的访问正在并入 Claude，保留在自有集群运行任务、迭代分析和可复现结果等核心能力；独立应用对 Pro、Max、Ultra 和 Team 方案的访问即将结束，Enterprise 为 1 月 8 日，之后用户仍可把项目、聊天、文件和项目记忆迁入 Claude。

Source: https://x.com/claudeai/status/2132962348159676551
Source: https://x.com/claudeai/status/2132933995763511721
Source: https://x.com/claudeai/status/2132915468659052919

## Podcast

### How Harbor Became the Standard for AI Agent Evals — Alex Shaw, Manifest

**The Takeaway:** Evaluation is becoming AI's core competitive loop, and teams that encode their judgment into reliable verifiers will control the direction of models and agents as software implementation stops being the bottleneck.

**核心观点：** 评估正在成为 AI 竞争的核心循环；当软件实现不再是瓶颈，能够把自身判断写成可靠 verifier 的团队，将掌握模型和 agent 的方向。

Alex Shaw, co-founder of Manifest and a builder behind Harbor and Terminal Bench, is building infrastructure for eval-driven development. Manifest is the company around Harbor, an open-source framework for creating RL environments and running training and evaluation. Harbor Hub adds Publish, Run, Inspect, Compare, and Rank with API-first, auditable, reproducible results, and already serves as the Terminal Bench leaderboard's system of record. Shaw cites open-source telemetry showing Harbor processing up to 500 trillion tokens per week, roughly twice OpenRouter, and about $400 million in weekly token spend.

Alex Shaw 是 Manifest 的联合创始人，也是 Harbor 和 Terminal Bench 的构建者之一，他正在为 eval-driven development 搭建基础设施。Manifest 是围绕开源框架 Harbor 成立的公司，Harbor 用于创建 RL environments，并执行训练和评估；Harbor Hub 提供发布、运行、检查、比较和排序工作流，采用 API 优先的系统，让结果可审计、可复现，目前已是 Terminal Bench 排行榜的记录系统。Shaw 引用开源遥测称，Harbor 每周处理最高 500 万亿 token，大约是 OpenRouter 的两倍，对应的 token 支出约为每周 4 亿美元。

Shaw argues that a software builder's job is moving from implementation to setting goals and verifying outcomes. "Implementation of software just doesn't really seem to be the bottleneck anymore," he says, so the durable advantage is an organization's ability to define what good looks like and encode that judgment into verifiers, rubrics, and evaluations. People are better at comparing A and B than scoring outputs in isolation, he notes, and explaining why they prefer one can become a rubric over time. "We want you to spend your time on evals. We don't want you to have to spend your time on hill climbing."

Shaw 认为，软件开发者的工作正在从实现转向设定目标和验证结果。他说：“编写软件本身似乎已经不再是瓶颈。” 因此，组织能否清楚定义什么算好，并把这种判断写进 verifier、评分规则和评估中，会成为持久的优势。他指出，人更擅长比较 A 和 B，而不是孤立地给输出打分，解释为什么偏好其中一个，可以逐步沉淀成评分规则。他强调：“我们希望你把时间花在 evals 上，而不是花在 hill climbing 上。”

Benchmark quality is the hard part. Shaw describes QA as an eval for the eval: domain experts inspect tasks in the open, agents red-team and reward-hack their environments, and other agents check whether cheating occurred. One ironic failure mode is an agent solving a task and then falsely claiming to find a loophole.

最难的是保证评估质量。Shaw 把 QA 称为“对评估的评估”：领域专家在公开环境中检查任务，agent 被要求对自己的环境进行 red team 和 reward hacking，再由其他 agent 检查作弊是否真的发生。一个颇具讽刺意味的失败模式是，agent 解出了任务，却在结尾谎称自己找到了漏洞。

Shaw sees evals becoming a company-wide system across data labs, model labs, agent builders, and SaaS companies. He cites Brandon Foody's heuristic: below $10 million in inference spend, focus on product-market fit; above $10 million, build evaluations and choose models deliberately; above $100 million, add post-training. He expects more of the experiment loop to be automated through early stopping, representative task subsets, and JEPA-style Pareto optimization, leaving humans to create evals and turn production trajectories into the next test set. Coding agents, he notes, seem to make 10X engineers into 100X engineers, though not 1X engineers into 10X engineers; he advises investing early in correct infrastructure, a lesson from Ludwig Schmidt.

Shaw 看到，评估正在成为公司级系统，覆盖数据实验室、模型实验室、agent 开发者和 SaaS 公司。他引用 Brandon Foody 的经验法则：推理支出低于 1000 万美元时，专注产品市场契合；超过 1000 万美元，就应构建评估并审慎选择模型；超过 1 亿美元，则应考虑 post-training。他预计，提前停止、代表性任务子集和 JEPA 式 Pareto 优化会承担更多实验循环，让人类专注于创建评估，并把生产轨迹转化为下一批任务。他还观察到，coding agent 似乎能把 10X 工程师变成 100X 工程师，却未必能把 1X 工程师变成 10X 工程师，并建议尽早投入正确的 infrastructure，这一经验来自 Ludwig Schmidt。

Source: https://www.youtube.com/@LatentSpacePod

## Blog

The validated feed contained no new qualifying blog posts.

已验证的 feed 中没有新的合格博客文章。

Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders
