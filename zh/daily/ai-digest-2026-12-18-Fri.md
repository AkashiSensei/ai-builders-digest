[English](../../en/daily/ai-digest-2026-12-18-Fri.md) | [中文](./ai-digest-2026-12-18-Fri.md) | [双语](../../bilingual/daily/ai-digest-2026-12-18-Fri.md)

---

# AI Builders Digest

## 导读

Agent 工程正从目标明确的短任务，转向围绕目标持续运行的系统。LangChain 的 Harrison Chase 与 Julia Schottenstein 描述了这类 agent 在更长周期中所需的记忆、学习和精细校准的反馈机制。随着自主性提升，可观测性、对齐和治理会成为系统不可或缺的一部分。

LangChain 正围绕 agent 行为来组织平台：开源 harness 与 runtime、可观测性、改进闭环以及治理。其 Engine 产品会检测 trace 问题、按严重程度聚类，并提出 pull request、eval 和数据集；新推出的 Raven One 模型旨在分析最多 500 万 token 的 trace。目标模式将让用户引导 Engine 重点调查什么，而不只是给问题打标签。

组织级 harness 正在从概念走向实践。LangChain 的 GTM agent 会吸收客户通话、Salesforce、数据仓库记录、Slack 对话和邮件，并主动提示客户健康信号、每周预测重点和重要消息。Workday 和 LinkedIn 被列为拥有大型 agent 业务的客户，其中包括 Workday 约 6 亿美元由 agent 驱动的收入，以及 LinkedIn 价值 5 亿美元的 talent assistant。企业落地仍取决于身份认证、权限，以及个人记忆与组织记忆的隔离。

产品发布重点集中在 agent 持久性、安全性和模型评估。Dan Shipper 表示，在 Every 的测试中，GPT-6.3 Astra Persistent 比 Astra 6.3 high 和 Astra 6.2 high 多找出 36% 的有用文案修改。Guillermo Rauch 表示，采用 QuickJS snapshotting 的 Vercel Workflows 可以运行复杂且超长的 agent 序列，即使 LLM 调用失败或函数崩溃也不会牺牲持久性。Amjad Masad 则重点介绍了 Replit 由 OpenAI Daybreak cyber 模型驱动的安全扫描 swarm + verify + fix 闭环。

语言、隐私和创作工具正在各大 AI 产品中持续扩展。Claude 现在允许 Claude Platform 上的企业为符合条件的客户提供零数据保留和 Enterprise Frontier Safeguards，目前处于公开 beta；它支持 60 种语言的听写和 50 种语言的语音模式，并在 iPhone 和 Android 上为 Pro、Max 和 Ultra 套餐的 beta 用户提供共享手机后的实时口头翻译。Google Labs 在 63 个国家推出 Pillowfort 并接入 Nano Banana 3；Zara Zhang 介绍了 Pomelo，定位为在 AI 让所有人趋同的时代发现并表达独特品味，其免费版本足以创建至少一个优质网站，并包含托管和域名。

规划方式正在适应可预期的模型跃迁。Box CEO Aaron Levie 认为，团队应预期一个项目周期内出现数代模型升级，并缩短规划周期，因为未来模型可能更快解决困难的迁移和现代化工作。Garry Tan 追问，人类如何利用递归式自我改进来改善自己的生活。Aditya Agarwal 则给出部署层面的提醒：机器人在演示中工作，与 24/7 持续工作完全是两回事。与此同时，Peter Yang 重点介绍了 Kevin Ngo 的 AI 游戏和视频创作，Matt Turck 分享了一段由 Gradium 驱动的播客语音回顾。

## X / Twitter

### Swyx

Swyx 称 devin bots 背后的评测“非常非常令人印象深刻”，并认为 Thinky 是目前最令人兴奋的美国 neolab。他指出，Thinky 是继 Gemini Live Duplex 和 OpenAI Skydive 之后唯一推出交互模型 API 的 neolab，同时正与规模和资金量级高 100 倍的实验室竞争。

来源：[1](https://x.com/swyx/status/2133744875371954179), [2](https://x.com/swyx/status/2133743419722019090)

### Josh Woodward, VP at Google

Josh Woodward 宣布 Google 与全球早期风险投资机构 Antler 达成合作，帮助数千名早期创始人更快推进。合作提供 Google DeepMind 前沿模型的直接访问权限、Gemini 新功能的提前体验、技术答疑时间，以及与 Google 研究人员的直接反馈渠道。

来源：[1](https://x.com/joshwoodward/status/2133607757530136822)

### Peter Yang

Peter Yang 推荐了 Kevin Ngo 的客座文章。Kevin Ngo 的作品已获得超过 900 万次观看，并被 Anthropic 和 OpenAI 展示。文章分享了制作 90 年代卡通风格塔防游戏、Dark Souls 风格 3D 动作游戏，以及完全用代码绘制的恐龙影片的完整步骤和 prompt。

来源：[1](https://x.com/petergyang/status/2133596873391002047)

### Google Labs

Google Labs 宣布 Pillowfort 已在 63 个国家正式上线，Nano Banana 3 也已接入 Pillowfort，为游戏创作带来全面的大幅质量提升。Google Labs 邀请玩家、创客和创作者分享新的游戏链接。

来源：[1](https://x.com/GoogleLabs/status/2133669705932325112), [2](https://x.com/GoogleLabs/status/2133613101031550990)

### Amjad Masad, CEO of Replit

Amjad Masad 建议在假期前对代码库运行 Replit 的安全扫描 swarm + verify + fix 闭环。该工作流由 OpenAI 的 Daybreak cyber 模型驱动。

来源：[1](https://x.com/amasad/status/2133615533434294637)

### Guillermo Rauch, CEO of Vercel

Guillermo Rauch 表示，Vercel Workflows 现在可以捕获无限复杂、超长的执行序列，例如 agent 运行。借助新的 QuickJS snapshotting，他最早的 Workflow 应用，也就是一个 AI 模型之间的永久国际象棋锦标赛，理论上可以无限运行且没有额外开销，同时保持持久性；Rauch 还指出，单步延迟和启动开销都已大幅降低，且没有牺牲持久性。

来源：[1](https://x.com/rauchg/status/2133712718234583402)

### Aaron Levie, CEO of Box

Aaron Levie 认为，团队应预期项目周期内会出现数代模型升级，而且有些问题与其现在开始，不如交给更强的未来模型解决。他说，模型在大型数据和 ERP 迁移、代码库现代化等任务上的能力已比过去提升 10 倍，并建议把按当前水平需要一年的项目按六个月规划。

来源：[1](https://x.com/levie/status/2133449114579050827)

### Garry Tan, President and CEO of Y Combinator

Garry Tan 认为，机器会递归式自我改进，但更重要的问题是：人类如何利用这些机器递归式改善自己的生活。

来源：[1](https://x.com/garrytan/status/2133695534070480973)

### Matt Turck, VC at FirstMark and host of the MAD Podcast

Matt Turck 重点介绍了他与 Kenneth Stanley 的对话。Kenneth Stanley 曾任 OpenAI open-endedness AI 研究负责人，现就职于 Lila Sciences。话题包括 AI 是否真能创造、创造力为何是智能的真正考验、AI slop、规模本身的局限、LLM 为何“淹没在教条中”、open-endedness，以及自我改进的 AI 为何可能陷入停滞。Turck 还分享了一段由 Gradium 全双工语音 AI 模型生成的 2026 年 MAD Podcast 回顾，连调侃互动也包含在内。

来源：[1](https://x.com/mattturck/status/2133647618513219871), [2](https://x.com/mattturck/status/2133605147653906860)

### Zara Zhang

Zara Zhang 介绍了 Pomelo，将其定位为在 AI 让所有人趋同的时代，帮助用户发现并表达独特品味。她分享了 YouTube 演示，并表示免费版本足以创建至少一个优质网站，还免费包含托管和域名。

来源：[1](https://x.com/zarazhangrui/status/2133705426638393653), [2](https://x.com/zarazhangrui/status/2133664453384421863), [3](https://x.com/zarazhangrui/status/2133658336545632574)

### Dan Shipper, CEO of Every

Dan Shipper 表示，Every 的 frontier 团队发现 GPT-6.3 Astra Persistent 在文案编辑方面表现最好，比 Astra 6.3 high 和 Astra 6.2 high 多找出 36% 的有用修改。测试对每个模型运行三次，每次使用 12 份草稿，完整实验由 Jannik Jung 提供。

来源：[1](https://x.com/danshipper/status/2133657300233748901)

### Aditya Agarwal, General Partner at SPC and co-founder of Bevel Health

Aditya Agarwal 区分了让机器人在演示中工作，与让它 24/7 持续工作之间的难度差异。他还推荐了 Minus One 的一期节目，嘉宾是 Skild AI 联合创始人 Abhinav Gupta，内容涵盖从计算机视觉研究到 Skild AI 创立、真实世界部署挑战、S1 突破，以及机器人公司为何如此难做。

来源：[1](https://x.com/adityaag/status/2133657664223637901), [2](https://x.com/adityaag/status/2133637520151744539)

### Claude, AI assistant built by Anthropic

作为 Anthropic 打造的 AI 助手，Claude 宣布 Claude Platform 上的企业可为符合条件的客户提供零数据保留和 Enterprise Frontier Safeguards，目前处于公开 beta。Claude 还支持 60 种语言的听写和 50 种语言的语音模式，包括 Arabic、Tagalog、Tamil、Thai 和 Urdu，非英语语言仍处于 beta。实时翻译现可在共享手机时在两人之间进行口头翻译，面向 iPhone 和 Android 上 Pro、Max 和 Ultra 套餐的 beta 用户开放。

来源：[1](https://x.com/claudeai/status/2133640163351777650), [2](https://x.com/claudeai/status/2133624245741580689), [3](https://x.com/claudeai/status/2133624242889687348)

## Podcast

### Latent Space: The State of Agent Engineering (Harrison Chase &amp; Julia Schottenstein, LangChain)

**核心观点：** Agent 工程的下一个进展，不是更聪明的一次性任务执行器，而是一套能够定义目标、从反馈中学习，并治理长期自主运行的系统。

LangChain 的 Harrison Chase 与 Julia Schottenstein 将公司的使命概括为帮助企业掌控自身 agent 的行为。LangChain 的 Series C 融资公告包含 30 亿美元估值、400 名团队成员和 7,000 家客户。其技术栈现在覆盖开源 runtime 和 harness、可观测性与评测、改进闭环以及治理。新推出的 Raven One 轨迹模型旨在处理最多 500 万 token 的 trace，并被称为比 Opus 便宜约 450 倍；LangSmith Engine 则按严重程度对 trace 问题进行聚类，并提出 pull request、eval 和数据集。

更深层的变化是从任务转向目标。随着模型能力提升，agent 可以围绕更长期的目标运行，而不必等待高度明确的指令，这让目标设计和反馈闭环成为关键层。团队警告，对齐并不是学术问题：“你可以想象给 agent 一个目标，比如清除代码库中的所有 bug，然后它直接把整个代码库删了。”主动型 agent 还必须学会判断什么值得主动提示，因为提示过多或过少都会破坏用户体验。

LangChain 内部的 GTM agent 展示了组织级 harness 在实践中的样子。它会吸收客户通话、Salesforce、数据仓库记录、Slack 对话和邮件，然后主动提示客户健康信号、预测重点和需要关注的消息。团队把这当作产品来运营，通过把结果与 trace 关联来追踪 ROI，并引用 Workday 和 LinkedIn 作为拥有大型 agent 业务的客户。真正的难点是多用户权限：agent 需要为每位员工使用正确的身份和权限，同时区分个人记忆与组织记忆，而团队表示记忆层的访问控制仍未解决。

LangChain 将 skills 视为程序性记忆，并称记忆是最被低估的领域之一。团队预计未来会出现更多公司级 harness 和主动型“employee in a box”agent，但企业权限和身份认证仍是主要障碍。下一步的重点不只是增加固定 skills，而是让 agent 能发现新的产品机会，并改进自身的运行闭环。

来源：[Latent Space](https://www.youtube.com/@LatentSpacePod)

## Blog

本次通过验证的 blog feed 中没有新的符合条件的条目。

Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders
