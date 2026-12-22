[English](../../en/weekly/ai-digest-2026-12-21-Mon.md) | [中文](../../zh/weekly/ai-digest-2026-12-21-Mon.md) | [Bilingual](./ai-digest-2026-12-21-Mon.md)

---

# AI Builders Digest

Coverage: 2026-12-14 00:00 to 2026-12-21 00:00 Asia/Shanghai
覆盖范围：2026-12-14 00:00 至 2026-12-21 00:00（Asia/Shanghai）
Known feed coverage gaps (UTC): X/Twitter 2026-12-20T06:25:51.553Z to 2026-12-20T06:35:32.674Z (0.16h).
已知 feed 覆盖缺口（UTC）：X/Twitter 2026-12-20T06:25:51.553Z 至 2026-12-20T06:35:32.674Z（0.16 小时）。

## Reader's Briefing / 导读

Agents are moving from chat answers to persistent, parallel work. Aaron Levie sees a 10 to 20X gap between teams designed around agent swarms and enterprises that merely add agents to existing steps, while Dan Shipper says Astra's persistent mode has changed what Every expects from background work. Boris Cherny calls the cultural shift "tech credit": teams defer work to stronger future models because human engineering time is increasingly valuable. Adoption is becoming an organization-design problem, not a tool license.

Agent 正从聊天回答转向持续运行、并行处理任务。Aaron Levie 认为，围绕 agent swarm 设计流程的团队，与只在现有步骤上叠加 agent 的企业之间会出现 10 到 20 倍差距；Dan Shipper 表示，Astra 的 persistent mode 已经改变了 Every 对后台任务的预期。Boris Cherny 用“tech credit”概括这种文化变化：团队把工作留给未来更强的模型，因为人类工程时间越来越宝贵。AI 采用正在变成组织设计问题，而不只是采购工具的问题。

Releases point to a new competition layer: models that see, hear, speak, and act inside ongoing workflows. Google's Gemini agent, Lyria 4, Gemini Decision 2, and Gemini Helium; OpenAI's Skydive and ChatGPT's live video and audio; Anthropic's live translation and dictation; and Vercel's durable Workflows all push in the same direction. Builders are testing them in real tasks, from Ryo Lu's browser multiplayer world built with GPT-6.3 Astra to Peter Yang's trailer recreations and StarCraft play through Skydive. The benchmark is shifting from single-turn quality to whether an interface can sustain context, voice, vision, and long-running execution.

产品发布显示，竞争正在转向能看、能听、能说、能在持续工作流中行动的模型层。Google 的 Gemini agent、Lyria 4、Gemini Decision 2 和 Gemini Helium，OpenAI 的 Skydive 与 ChatGPT 的实时视频和音频，Anthropic 在 Claude 中的实时翻译和听写，以及 Vercel 的持久化 Workflows，都指向同一方向。Builder 们正用这些能力完成真实任务：Ryo Lu 用 GPT-6.3 Astra 做浏览器多人世界，Peter Yang 重制预告片镜头并通过 Skydive 玩 StarCraft。评判标准正从单轮质量，转向界面能否持续承载上下文、语音、视觉和长时间执行。

The stack underneath AI is being repriced as data and compute become strategic assets. Datalogy founder Ari argues the data wall is overstated: compute is finite, filtering removes useful material, and rephrasing real examples is safer than whole-cloth synthetic generation. Enterprises are weighing specialized models they control against frontier APIs whose providers may compete with them. In compute, Sail CEO Neil Movva describes local resistance to new data centers, volatile chip demand and pricing, and bottlenecks in tape-outs, TSMC capacity, and HBM supply rather than design ideas alone.

随着数据和算力成为战略资产，AI 底层的定价也在变化。Datalogy 创始人 Ari 认为数据墙被夸大了：算力始终有限，过滤会丢掉有用材料，而基于真实样本的 rephrasing 比完全生成的 synthetic data 更稳妥。企业正在权衡自己掌控的专用模型与可能反过来竞争的前沿 API。在算力市场，Sail CEO Neil Movva 描述了新建数据中心面临地方阻力、芯片需求与价格波动，以及真正瓶颈在 tape-out、TSMC 产能和 HBM 供应，而不只是设计想法。

AI engineering is becoming a discipline of loops, reviews, and guardrails rather than autonomous magic. Atlassian CEO Mike Cannon-Brookes rejects dark factories in favor of a living factory where humans and agents pair, delegate, and run autonomous loops on shared surfaces; the hard question is what actually needs review. Guillermo Rauch's security review fixing 110,000+ vulnerabilities and Amjad Masad's security scanning plus formal verification of billing logic reinforce the same lesson: faster generation demands stronger verification and ownership. Quality, security, and workflow design are becoming part of the product, not cleanup after shipping.

AI 工程正在变成一门围绕 loop、review 和 guardrail 的学科，而不是自动化的魔法。Atlassian CEO Mike Cannon-Brookes 否定 dark factory，更倾向于 human 与 agent 在共享工作面上 pairing、delegation 和运行自主 loop 的 living factory；最难的问题是判断哪些产出真正需要 review。Guillermo Rauch 的 security review 修复了 11 万多个漏洞，Amjad Masad 的安全扫描和对计费逻辑的形式化验证，都指向同一课：生成速度越快，越需要更强的验证和责任归属。质量、安全和流程设计正在成为产品的一部分，而不是上线后的清理工作。

Cheaper production exposes what remains scarce: taste, problem selection, and organizational agency. Aaron Levie and Peter Yang expect AI to lower production costs while rewarding experts who know what to make and how to frame it; Yang also argues game builders must nail core loops before visual polish. Thariq frames the opportunity as new creative processes rather than automated creativity, and Kenneth Stanley warns that LLMs are "drowning in dogma" and reinforce past patterns unless designed for open-ended divergence. Yang expects white-collar displacement in 2027, while Nikunj Kothari emphasizes curiosity, ambition, and agency and Aditya Agarwal argues AI should expand ambition.

生产成本下降，也让真正稀缺的东西更明显：品味、选题能力和组织里的 agency。Aaron Levie 和 Peter Yang 都预计 AI 会压低制作成本，同时奖励知道该做什么、如何定义问题的专家；Yang 还认为游戏开发者必须先打磨核心循环，再追求画面。Thariq 把机会定义为新的创作流程，而不是自动化创造力；Kenneth Stanley 则警告 LLM 正“淹没在教条中”，会不断强化过去模式，除非系统被设计成开放式发散。Yang 预计 2027 年白领岗位会受到冲击，而 Nikunj Kothari 强调好奇心、抱负和 agency，Aditya Agarwal 则认为 AI 应该扩展人的抱负。

## X / Twitter

### Aaron Levie

Box CEO Aaron Levie argues agents will reprice creative production across gaming, film, design, and marketing, while experts with taste and full-stack skills keep the biggest advantage. He expects digital work to accelerate at least 100X, shifting durable moats toward trust, networks, proprietary data, regulation, IP, and customer feedback loops. Tools will be rebuilt for agent swarms rather than human serial workflows, and project plans should assume several model generations. He sees the gap between AI-native teams and enterprises grafting agents onto legacy processes widening from 10-20% to 10-20X, making forward-deployed engineers and workflow redesign central.
Sources: https://x.com/levie/status/2132346105824502059 | https://x.com/levie/status/2132709049334734938 | https://x.com/levie/status/2133084083085312409 | https://x.com/levie/status/2133449114579050827 | https://x.com/levie/status/2134193749857042681 | https://x.com/levie/status/2134492217263935788

Box CEO Aaron Levie 认为，agent 会重新定义游戏、影视、设计和营销等创意行业的生产成本，而拥有品味并能调动完整技术栈的专家仍占最大优势。他预计数字工作的速度至少提升 100 倍，长期护城河将转向信任、网络效应、专有数据、监管、IP 和客户反馈闭环。工具会围绕 agent swarm 重建，而不是继续适配人类串行流程，项目规划也应假定会出现数代模型升级。他认为，AI-native 团队与在旧流程上嫁接 agent 的企业之间，效率差距会从 10-20% 扩大到 10-20 倍，因此 forward-deployed engineer 和流程重构会越来越关键。
来源：https://x.com/levie/status/2132346105824502059 | https://x.com/levie/status/2132709049334734938 | https://x.com/levie/status/2133084083085312409 | https://x.com/levie/status/2133449114579050827 | https://x.com/levie/status/2134193749857042681 | https://x.com/levie/status/2134492217263935788

### Aditya Agarwal

SPC General Partner and Bevel Health co-founder Aditya Agarwal says faster AI teams still converge on the same ideas, so SPC is focusing on founders attempting genuinely frontier work. He cites Goodfire's $200M raise as an odd early demo hiding a serious technical thesis, and says SPC has raised $575M plus $500K in compute credits, with dedicated clusters planned for 2027. Agarwal also warns Apple's software stack is being disrupted, says robots must work 24/7 rather than only in demos, and argues AI should expand ambition rather than narrow it.
Sources: https://x.com/adityaag/status/2133263628061049275 | https://x.com/adityaag/status/2132698868924170478 | https://x.com/adityaag/status/2133657664223637901 | https://x.com/adityaag/status/2134088547909210272

SPC 普通合伙人兼 Bevel Health 联合创始人 Aditya Agarwal 表示，更快的 AI 团队仍会做出相似想法，因此 SPC 专注支持尝试真正前沿工作的创始人。他以 Goodfire 2 亿美元融资为例，说明古怪的早期 demo 背后可能藏着严肃技术判断，并称 SPC 已募集 5.75 亿美元，另外提供 50 万美元算力额度，并计划在 2027 年提供专用集群。Agarwal 还警告 Apple 的软件栈正受到冲击，指出机器人必须全天候运行而不只是完成 demo，并认为 AI 应该扩展人的抱负，而不是让人变得狭隘。
来源：https://x.com/adityaag/status/2133263628061049275 | https://x.com/adityaag/status/2132698868924170478 | https://x.com/adityaag/status/2133657664223637901 | https://x.com/adityaag/status/2134088547909210272

### Amjad Masad

Replit CEO Amjad Masad says AI is changing software economics enough to favor cyber defenders and enable self-healing software for aging critical infrastructure. Replit Missions optimized the company's billing stack, making it 9x faster for top customers, cutting database writes 77%, and proving the billing math in Lean. Masad also welcomed Cline to Replit and promoted a security scanning swarm powered by OpenAI's Daybreak cyber model. He expects AI to make pretraining cheaper and lower barriers to entry.
Sources: https://x.com/amasad/status/2132195021084610570 | https://x.com/amasad/status/2132894608556486732 | https://x.com/amasad/status/2133238550019653859 | https://x.com/amasad/status/2133615533434294637 | https://x.com/amasad/status/2134173987920113918

Replit CEO Amjad Masad 表示，AI 正在改变软件经济学，足以让网络安全更偏向防御方，并让老化的关键基础设施实现“自愈”。Replit Missions 优化了公司的计费系统，让头部客户的计费速度提升 9 倍、数据库写入减少 77%，还用 Lean 证明了计费逻辑的正确性。Masad 也欢迎 Cline 加入 Replit，并推广由 OpenAI Daybreak 网络安全模型驱动的安全扫描 swarm。他预计 AI 会让预训练更便宜，并降低准入门槛。
来源：https://x.com/amasad/status/2132195021084610570 | https://x.com/amasad/status/2132894608556486732 | https://x.com/amasad/status/2133238550019653859 | https://x.com/amasad/status/2133615533434294637 | https://x.com/amasad/status/2134173987920113918

### Boris Cherny

Boris Cherny, who works on Claude at Anthropic, calls "tech credit" the opposite of tech debt: teams defer features to future, stronger models because human engineering time is increasingly valuable. He sees this as both a rational response to rapid progress and a possible sign that engineers avoid work models cannot yet handle autonomously, suggesting "tech deflation" as another name.
Sources: https://x.com/bcherny/status/2133385146942529738 | https://x.com/bcherny/status/2133392876956704898

在 Anthropic 负责 Claude 的 Boris Cherny 把“tech credit”称为 tech debt 的反面：团队把功能推迟到未来更强的模型上，因为人类工程时间越来越宝贵。他认为这既是对快速进步的理性反应，也可能是工程师回避模型尚不能自主完成的工作的信号；他还提出“tech deflation”这一说法。
来源：https://x.com/bcherny/status/2133385146942529738 | https://x.com/bcherny/status/2133392876956704898

### Claude

Claude's official account launched beta Home Screen widgets on iOS and Android, live spoken translation and dictation across dozens of languages, and general availability for Claude for Outlook with Word redlining and faster PowerPoint deck building. Anthropic is also folding Claude Science into the main app while adding Salesforce skills and a public beta for zero data retention on the Claude Platform.
Sources: https://x.com/claudeai/status/2132534213522149429 | https://x.com/claudeai/status/2132915468659052919 | https://x.com/claudeai/status/2132962348159676551 | https://x.com/claudeai/status/2133249367868092649 | https://x.com/claudeai/status/2133624242889687348 | https://x.com/claudeai/status/2133624245741580689 | https://x.com/claudeai/status/2133640163351777650

Claude 官方账号推出了 iOS 和 Android 测试版的主屏幕 widget、覆盖数十种语言的实时语音翻译和听写，以及正式上线的 Claude for Outlook，后者支持 Word 修订和更快的 PowerPoint 演示文稿生成。Anthropic 还把 Claude Science 并入主应用，同时增加 Salesforce skills，并在 Claude Platform 上公测零数据留存能力。
来源：https://x.com/claudeai/status/2132534213522149429 | https://x.com/claudeai/status/2132915468659052919 | https://x.com/claudeai/status/2132962348159676551 | https://x.com/claudeai/status/2133249367868092649 | https://x.com/claudeai/status/2133624242889687348 | https://x.com/claudeai/status/2133624245741580689 | https://x.com/claudeai/status/2133640163351777650

### Dan Shipper

Every CEO Dan Shipper says GPT-6.3 Astra in persistent mode changed his team's view by enabling genuinely new workflows and making the absence of a six-hour background loop feel strange. In an Every experiment on 12 drafts and three runs per model, Astra Persistent found 36% more useful edits than Astra 6.3 high and 6.2 high. Shipper also argues it is morally bankrupt for one company to keep the most powerful AI to itself, and says verified developers should access it at the same level.
Sources: https://x.com/danshipper/status/2133336668480421945 | https://x.com/danshipper/status/2133657300233748901 | https://x.com/danshipper/status/2134325134206833023

Every CEO Dan Shipper 表示，GPT-6.3 Astra 的 persistent mode 改变了团队看法：它能促成真正新的工作流，也让人开始觉得没有“去后台干六小时”的能力很别扭。在 Every 针对 12 份草稿、每个模型运行三次的实验中，Astra Persistent 找到的有用修改比 Astra 6.3 high 和 6.2 high 多 36%。Shipper 还认为，把最强 AI 只留在一家公司手里在道德上站不住脚，并主张经过验证的开发者应当能以同等水平访问它。
来源：https://x.com/danshipper/status/2133336668480421945 | https://x.com/danshipper/status/2133657300233748901 | https://x.com/danshipper/status/2134325134206833023

### Garry Tan

Y Combinator President and CEO Garry Tan says founders keep moats in taste, agency, personal and company context, skill files, and deterministic tests for agent output even as agents build more. He promotes self-hostable GStack and GBrain tooling for existing agents, and describes using Gemini Decision 2 to process voice messages as building the computer from Her. Tan frames the bigger question as using recursive self-improvement to improve human lives, warning that a private singularity is "a very bad thing."
Sources: https://x.com/garrytan/status/2132154384587100174 | https://x.com/garrytan/status/2132175412239483178 | https://x.com/garrytan/status/2133334907284070621 | https://x.com/garrytan/status/2133695534070480973 | https://x.com/garrytan/status/2134507027468845080

Y Combinator 总裁兼 CEO Garry Tan 表示，即使 agent 能完成更多工作，创始人的护城河仍在于品味、agency、个人与公司的上下文、skill files，以及为 agent 输出设计的确定性测试。他推广可与现有 agent 配合的自托管 GStack 和 GBrain 工具，并称用 Gemini Decision 2 处理语音消息，像在造《Her》里的电脑。Tan 把更大的问题定义为用递归自我改进改善人类生活，同时警告“singularity 私有化”会是“a very bad thing”。
来源：https://x.com/garrytan/status/2132154384587100174 | https://x.com/garrytan/status/2132175412239483178 | https://x.com/garrytan/status/2133334907284070621 | https://x.com/garrytan/status/2133695534070480973 | https://x.com/garrytan/status/2134507027468845080

### Guillermo Rauch

Vercel CEO Guillermo Rauch expects non-coders to keep building ambitious software, and says engineering should work backward from user delight and focus on shipping. Vercel is adding an agent interface that can build and operate online businesses, Workflows with QuickJS snapshotting for long-running agent runs, and platform patches across 19 regions without redeploys. Rauch says Vercel Security Review fixed 110,000+ vulnerabilities, including 27,000 critical or high ones, in its first six weeks, emphasizing prevention.
Sources: https://x.com/rauchg/status/2132198167341109454 | https://x.com/rauchg/status/2132615010811851148 | https://x.com/rauchg/status/2133712718234583402 | https://x.com/rauchg/status/2134027907999887617 | https://x.com/rauchg/status/2134495279487549595

Vercel CEO Guillermo Rauch 预计，不会写代码的人会继续做出令人惊叹的软件，并认为工程应当从用户体验出发倒推，并专注于交付。Vercel 正在增加能够构建和运营在线业务的 agent 界面、用 QuickJS snapshotting 承载长时间 agent 运行的 Workflows，以及无需重新部署就能在 19 个区域修补平台的能力。Rauch 表示，Vercel Security Review 在头六周修复了 11 万多个漏洞，其中 2.7 万个属于严重或高危漏洞，重点是把漏洞挡在上线之前。
来源：https://x.com/rauchg/status/2132198167341109454 | https://x.com/rauchg/status/2132615010811851148 | https://x.com/rauchg/status/2133712718234583402 | https://x.com/rauchg/status/2134027907999887617 | https://x.com/rauchg/status/2134495279487549595

### Josh Woodward

Google VP Josh Woodward says the new Gemini agent is a free, continuous thread for quick questions and background errands, and that users asked for it as the default within 24 hours. Google also rolled out Lyria 4 for conversational music co-production, Gemini Decision 2 for one-pass multimodal grading at 143 ms median latency, and Immersive Audio Overviews with up to 10 hosts. Woodward announced an Antler partnership for early-stage founders and Gemini Helium for fast multi-step, multi-turn tasks.
Sources: https://x.com/joshwoodward/status/2132521071551402326 | https://x.com/joshwoodward/status/2133435077417943283 | https://x.com/joshwoodward/status/2132899782121365980 | https://x.com/joshwoodward/status/2132967719947633087 | https://x.com/joshwoodward/status/2133262953063534669 | https://x.com/joshwoodward/status/2133607757530136822 | https://x.com/joshwoodward/status/2133966794465632637

Google VP Josh Woodward 表示，新的 Gemini agent 是一个免费的连续线程，适合快速提问和后台任务，用户刚用上就要求把它设为默认，这一需求在 24 小时内得到满足。Google 还推出了用于对话式音乐共同创作的 Lyria 4、以 143 毫秒中位延迟完成多模态单次判断的 Gemini Decision 2，以及支持最多 10 位主持人的 Immersive Audio Overviews。Woodward 还宣布与 Antler 合作支持早期创始人，并推出适合快速多步骤、多轮任务的 Gemini Helium。
来源：https://x.com/joshwoodward/status/2132521071551402326 | https://x.com/joshwoodward/status/2133435077417943283 | https://x.com/joshwoodward/status/2132899782121365980 | https://x.com/joshwoodward/status/2132967719947633087 | https://x.com/joshwoodward/status/2133262953063534669 | https://x.com/joshwoodward/status/2133607757530136822 | https://x.com/joshwoodward/status/2133966794465632637

### Nikunj Kothari

FPV Ventures partner Nikunj Kothari predicts 2027 will combine a broad rewrite of technical architecture with heavy token spend on security patching, a shift he thinks the market still underappreciates. He argues people should stop treating AI as a copilot and start supervising it actively, noting that fear and ego keep many professionals from using the tools deeply. Kothari ties the transition to education and parenting, naming curiosity and ambition as durable traits.
Sources: https://x.com/nikunj/status/2132287124024303811 | https://x.com/nikunj/status/2134288652058382737

FPV Ventures 合伙人 Nikunj Kothari 预测，2027 年会同时出现技术架构的大规模重写和巨额 token 安全修补支出，而市场仍未充分定价这一变化。他主张不要把 AI 当成 copilot，而要以监督者的方式更主动地使用它，并指出恐惧和自尊让许多专业人士没有深入使用这些工具。Kothari 把这场转变与教育和育儿联系起来，认为好奇心和抱负是可以长期依赖的品质。
来源：https://x.com/nikunj/status/2132287124024303811 | https://x.com/nikunj/status/2134288652058382737

### Peter Yang

Peter Yang, who writes practical AI tutorials and interviews, says GPT-6.3 Astra Ultra in persistent mode recreated four GTA 6 trailer shots in about an hour using 3% of his Pro limit. He says Skydive's faster computer use comes from models that understand video and audio, and that it can beat Easy and maybe Medium in StarCraft 2 but loses to Hard because it is good at macro and poor at microing units. He amplifies a warning from Linear's CEO that running many agents can leave people unsure what they accomplished, and argues game builders should prioritize core loops and progression over graphics slop. Yang expects real white-collar displacement and a shift toward high-agency work in 2027, even as AI accelerates science.
Sources: https://x.com/petergyang/status/2132254033054498842 | https://x.com/petergyang/status/2132699950538805428 | https://x.com/petergyang/status/2132709803478905193 | https://x.com/petergyang/status/2132279447936254228 | https://x.com/petergyang/status/2132996647269605812 | https://x.com/petergyang/status/2134041191406813392 | https://x.com/petergyang/status/2134078960518762551

撰写实用 AI 教程和访谈的 Peter Yang 表示，GPT-6.3 Astra Ultra 在 persistent mode 下用约一小时、3% 的 Pro 额度重制了《GTA 6》预告片中的四个镜头。他说 Skydive 更快的电脑操作能力来自能理解视频和音频的模型，而且它在《StarCraft 2》里能击败 Easy、也许能击败 Medium，但会输给 Hard，因为它的 macro 不错，单位 micro 却很差。他转述了 Linear CEO 的提醒：同时运行很多 agent 会让人说不清自己完成了什么；他同时主张游戏开发者应先打磨核心循环和成长感，而不是只追求画面。Yang 预计 2027 年白领岗位会受到真实冲击，高 agency 的工作方式会成为必须，尽管 AI 也会加速科学突破。
来源：https://x.com/petergyang/status/2132254033054498842 | https://x.com/petergyang/status/2132699950538805428 | https://x.com/petergyang/status/2132709803478905193 | https://x.com/petergyang/status/2132279447936254228 | https://x.com/petergyang/status/2132996647269605812 | https://x.com/petergyang/status/2134041191406813392 | https://x.com/petergyang/status/2134078960518762551

### Ryo Lu

Ryo Lu, who has designed at Cursor, Notion, and Stripe, turned his screensaver project into an open-world multiplayer game set in 日月潭, with cars, boats, live weather, voice acting, side quests, a radio station, and a nine-app phone. He says it was made with GPT-6.3 Astra and can be played solo or with friends directly in the browser.
Sources: https://x.com/ryolu_/status/2133033327535984686 | https://x.com/ryolu_/status/2134499713105920390 | https://x.com/ryolu_/status/2134499860426732031

曾在 Cursor、Notion 和 Stripe 做过设计的 Ryo Lu，把屏保项目变成了设定在日月潭的开放世界多人游戏，里面有汽车、船、实时天气、配音、支线任务、电台和一个装有 9 个 app 的手机。他说这个游戏用 GPT-6.3 Astra 制作，可以直接在浏览器里独自或和朋友一起玩。
来源：https://x.com/ryolu_/status/2133033327535984686 | https://x.com/ryolu_/status/2134499713105920390 | https://x.com/ryolu_/status/2134499860426732031

### Sam Altman

Sam Altman says Skydive feels like a superhero tool when it works well, and announced it is coming to Windows with some access for Plus users over the holidays. Altman also says GPT-6.3 Astra can generate a mini flying car from a 140-character prompt, though parts and motors can require hundreds of dollars of authorized spend.
Sources: https://x.com/sama/status/2132570430586376613 | https://x.com/sama/status/2133338112294302061 | https://x.com/sama/status/2133338224638742597 | https://x.com/sama/status/2134404866571399541

Sam Altman 表示，Skydive 在顺利工作时会让人感觉像拥有超级英雄的能力，并宣布它即将登陆 Windows，假期期间会向部分 Plus 用户开放。Altman 还说，GPT-6.3 Astra 可以用 140 字符的 prompt 生成一辆迷你飞行汽车，不过零件和电机可能需要数百美元的授权支出。
来源：https://x.com/sama/status/2132570430586376613 | https://x.com/sama/status/2133338112294302061 | https://x.com/sama/status/2133338224638742597 | https://x.com/sama/status/2134404866571399541

### Swyx

Swyx, whose affiliations include smol_ai, Cognition, Temporal, AI Engineer, and Latent Space, says the book he wrote six years ago matters more now because it covers what remains if coding is solved. He calls Thinky the most exciting American neolab and the only neolab shipping interaction-model APIs right after Gemini Live Duplex and OpenAI Skydive, and points to Atlassian's Story Factory, Jira links to Claude Code, Codex, and Cursor, and Teamwork Graph as a serious attempt to make context and human-agent teamwork central. Swyx reports Teamwork Graph delivered 44% better quality with 48% fewer tokens and welcomed Atlassian CEO Mike Cannon-Brookes cosigning the No AI Slop manifesto.
Sources: https://x.com/swyx/status/2132179190464340183 | https://x.com/swyx/status/2133743419722019090 | https://x.com/swyx/status/2133952036786110841

Swyx 的简介列出 smol_ai、Cognition、Temporal、AI Engineer 和 Latent Space 等关联身份，他说自己六年前写的编程职业书现在更有意义，因为它讨论的是“假设编程已被解决，还剩下什么”。他称 Thinky 是当前最令人兴奋的美国 neolab，也是紧随 Gemini Live Duplex 和 OpenAI Skydive 之后唯一推出 interaction model API 的 neolab；他还指出 Atlassian 的 Story Factory、Jira 与 Claude Code、Codex、Cursor 的连接，以及 Teamwork Graph，都是把上下文和人机协作做成企业 AI 核心的认真尝试。Swyx 表示，Teamwork Graph 带来了 44% 的质量提升和 48% 的 token 节省，并欢迎 Atlassian CEO Mike Cannon-Brookes 联署 No AI Slop manifesto。
来源：https://x.com/swyx/status/2132179190464340183 | https://x.com/swyx/status/2133743419722019090 | https://x.com/swyx/status/2133952036786110841

### Thariq

Thariq, who works at OpenAI and previously worked on Claude Code at Anthropic, argues agents should enable new creative processes rather than automate creativity, letting creators build on their own sketches, mocap footage, PSDs, clips, and beats. He announced that Codex streamer mode is live and proposed hiding pinned chats and custom sections there, while noting the model is already hard to coax into exposing sensitive information. He observes that the strongest vibe-coded game content appears on Instagram without mentioning AI or agents.
Sources: https://x.com/trq212/status/2133367730829152601 | https://x.com/trq212/status/2134383291226787907 | https://x.com/trq212/status/2134383293135200449 | https://x.com/trq212/status/2134421595569709102

在 OpenAI 工作、此前在 Anthropic 参与 Claude Code 的 Thariq 认为，agent 的目标应是开启新的创作流程，而不是自动化创造力：创作者可以带着自己的草图、动作捕捉素材、PSD、视频片段和节拍，让 agent 配合现有工具工作。他还宣布 Codex streamer mode 已上线，并提出在里面隐藏置顶聊天和自定义区域的方案，同时指出模型本身已经很难被诱导输出敏感内容。他观察到，最强的 vibe-coded 游戏内容往往出现在 Instagram 上，而且完全不提 AI 或 agent。
来源：https://x.com/trq212/status/2133367730829152601 | https://x.com/trq212/status/2134383291226787907 | https://x.com/trq212/status/2134383293135200449 | https://x.com/trq212/status/2134421595569709102

### Thibault Sottiaux

Thibault Sottiaux, who works on Codex and ChatGPT at OpenAI, says Skydive can run alongside GPT-6.3 Astra in persistent mode and that live video and audio are rolling out to ChatGPT across paid plans with upgraded voice quality and intelligence. He also notes Skydive is coming to Microsoft Windows.
Sources: https://x.com/thsottiaux/status/2132943121143239029 | https://x.com/thsottiaux/status/2134009075126161575 | https://x.com/thsottiaux/status/2134161957360218387

在 OpenAI 负责 Codex 和 ChatGPT 的 Thibault Sottiaux 表示，Skydive 可以与 GPT-6.3 Astra 在 persistent mode 下配合运行，ChatGPT 也正面向付费方案推出实时视频和音频，并升级语音质量与智能水平。他还提到，Skydive 即将登陆 Microsoft Windows。
来源：https://x.com/thsottiaux/status/2132943121143239029 | https://x.com/thsottiaux/status/2134009075126161575 | https://x.com/thsottiaux/status/2134161957360218387

## Podcast

### Unsupervised Learning: Ep 99: What’s Next for AI Training Data: Synthetic Data, RL &amp; Owning Your Model

**The Takeaway:** The data wall is less a shortage of internet text than a shortage of good curation and control. Datalogy founder Ari argues that the premise "we had exhausted the entire public Internet" is wrong, adding, "I just don't think that's true." Because compute is finite even at frontier labs, selecting informative data matters more than dumping everything into training. Filtered Common Crawl subsets produce similar models while sharing almost no data, evidence that pipelines over-filter useful material. Ari prefers rephrasing over generator-driven synthetic data: transform real examples into varied formats instead of asking a larger model to invent them. Whole-cloth generation risks distillation and mode collapse; rephrasing preserves real signals and can let smaller models outperform their rephraser. Ari also warns that weak RL environments can be gamed by formatting hacks, teaching models the wrong lesson. The strategic point is ownership: at equal cost, specialized models beat general-purpose ones, so companies may train a few models for critical workflows to control costs, cutoffs, and margins. Betasmith and other auto research agents lower the expertise barrier, but control remains the driver.

Link: https://www.youtube.com/watch?v=dL4GstJ-s-Y

**核心观点：** 与其说数据墙是互联网文本不够，不如说是高质量筛选和控制能力不足。Datalogy 创始人 Ari 认为，“我们已经耗尽了整个公共互联网”这个前提是错的，并补充说：“我就是不认为这是真的。”即使在前沿实验室，算力也有限，因此挑选有信息量的数据比把所有内容灌进训练更重要。不同的 Common Crawl 过滤子集能训练出效果相近的模型，筛选出的数据却几乎没有重叠，这说明当前流程过滤掉了不少有用材料。相比由大模型从零生成数据的路线，Ari 更看好 rephrasing：把真实样本改写成多种格式，而不是让更大的模型凭空编造。整段生成会带来蒸馏和 mode collapse 风险；rephrasing 保留了真实信号，甚至可以让更小的模型超过负责改写的模型。Ari 还警告，劣质 RL 环境可能被格式技巧钻空子，反而教会模型错误做法。战略重点在于所有权：同等成本下，专用模型会胜过通用模型，所以企业可以为关键工作流训练少量模型，以控制成本、截止线和利润。Betasmith 等自动研究 agent 可以降低专业门槛，但控制权才是驱动力。

链接：https://www.youtube.com/watch?v=dL4GstJ-s-Y

### The MAD Podcast with Matt Turck: AI Cracked Riemann. But Can It Really Invent? | Kenneth Stanley (ex-OpenAI)

**The Takeaway:** AI can produce genuinely novel results, but current LLMs are trained to imitate the past and may need a different objective to become reliably inventive. Kenneth Stanley, an open-endedness pioneer, former OpenAI researcher, Lila Sciences researcher, and co-author of Why Greatness Cannot Be Planned, treats creativity as a continuum rather than a binary human monopoly. Recent math results show large compute budgets can compensate for low insight efficiency when verification is cheap, but that does not prove models can choose worthwhile problems without an objective. An LLM is like a very old, widely read expert, and "it's absolutely drowning in dogma." Training on past successes reinforces imitation, Stanley's creative paradox: examples meant to teach creativity push models away from divergence. Fresh eyes are a real creative advantage, he argues, because newcomers are not trapped by a field's crystallized assumptions. At Lila Sciences, he pairs objective-driven science factories with open-ended exploration along interesting stepping stones, letting experiments and unexpected results shape the next search rather than a fixed endpoint.

Link: https://www.youtube.com/@DataDrivenNYC/videos

**核心观点：** AI 可以产出真正新颖的结果，但当前 LLM 的训练方式偏向模仿过去，若想稳定创新，可能需要不同目标。Kenneth Stanley 是 open-endedness 先驱、前 OpenAI 研究员、现 Lila Sciences 研究者，也是《Why Greatness Cannot Be Planned》的合著者；他把创造力看作连续谱，而不是人类独有的二元能力。最近的数学结果表明，当验证成本很低时，大量算力可以弥补洞察效率不足，但这并不证明模型能在没有明确目标时选出值得研究的问题。LLM 像一个读过所有东西、经验极其丰富的老人，而且“它绝对淹没在教条之中”。用过去的成功训练模型会强化模仿，这就是 Stanley 所说的创造力悖论：本来想教创造力的样本，反而把模型推离发散。他认为，fresh eyes 是真实的创造优势，因为新来者没有被领域里固化的假设困住。在 Lila Sciences，他把目标驱动的科学工厂与沿有趣 stepping stones 前进的开放式探索配对，让实验和意外结果塑造下一轮搜索，而不是只优化固定终点。

链接：https://www.youtube.com/@DataDrivenNYC/videos

### Latent Space: Dark Factories Are Total Bullshit — Atlassian CEO Mike Cannon-Brookes

**The Takeaway:** Agentic software production is a living social system, not a lights-out factory that removes human judgment. Atlassian CEO Mike Cannon-Brookes rejects the idea that autonomous dark factories will build software without people. "These dark factories are just magically gonna build technology by themselves, which I think is a total bullshit idea that everyone will learn has gone really badly," he says. His alternative is a living factory that evolves alongside its products, with humans and agents pairing, delegating, conversing, and running autonomous loops. Cannon-Brookes maps the last 18 months from prompts to agents, reusable harnesses, context and loops, then factories coordinating many loops. Organizations cannot jump everyone to the frontier, he argues; they need a path from horse to bicycle to spaceship so each team gains value. That is why Atlassian built its agentic multiplayer protocol into Jira, Confluence, Trello, and Loom instead of betting on terminals. Its Story Factory turns shipped code into user-facing narratives, while the No Slop Manifesto asks which outputs deserve human review: some work may not need review, but not nothing does.

Link: https://www.youtube.com/@LatentSpacePod

**核心观点：** Agent 驱动的软件生产是一个持续演化的社会系统，而不是抽掉人类判断的黑灯工厂。Atlassian CEO Mike Cannon-Brookes 否定自主 dark factory 能在没有人参与的情况下构建软件。他说：“这些 dark factory 会神奇地自己造出技术，我觉得这完全是 bullshit，所有人都会发现事情搞得很糟。”他的替代方案是 living factory：与产品一起演化，让人类和 agent 进行 pairing、delegation、对话和自主 loop。Cannon-Brookes 把过去 18 个月概括为从 prompt 到 agent、可复用 harness、上下文和 loop，再到协调多个 loop 的 factory。他认为组织不可能让所有人一步跳到最前沿，而是需要从骑马到自行车再到飞船的路径，让每个团队获得价值。因此，Atlassian 把 agentic multiplayer protocol 做进 Jira、Confluence、Trello 和 Loom，而不是押注终端。Story Factory 会把已交付代码转成面向用户的故事；No Slop Manifesto 则追问哪些产出值得人类审查：有些工作也许不需要 review，但不是什么都不用 review。

链接：https://www.youtube.com/@LatentSpacePod

### Also published / 其他已发布

- Unsupervised Learning: Ep 100: The State of Compute With Sail CEO Neil Movva: https://www.youtube.com/@RedpointAI

## Blog

The validated weekly feed contained no qualifying blog items.

经验证的每周 feed 中没有符合条件的博客文章。

Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders
