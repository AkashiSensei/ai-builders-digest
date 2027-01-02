[English](../../en/daily/ai-digest-2027-01-02-Sat.md) | [中文](./ai-digest-2027-01-02-Sat.md) | [双语](../../bilingual/daily/ai-digest-2027-01-02-Sat.md)

---

# AI Builders Digest

## 导读

Guillermo Rauch 和 Thariq 为 2027 年定下了乐观基调。Rauch 预测软件会被持续重写，企业将从 SaaS 大规模转向 agentic 部署平台，AI harness 会显著提速，而理清 RSI loops 的组织将拥有 1000 倍的价值；他还预计 token 需求会激增，操作系统、浏览器和 agent 将走向融合，开放智能将被证明无法靠监管消除。Thariq 的新年预测更简洁：intelligence 将变得充沛、对齐，并对所有人可及。

应用型 AI 层正在成为一门可持续的生意。Aaron Levie 认为，企业会持续需要外部帮助来落地法律、金融、文档处理、医疗流程、IT 自动化和 HR 等领域的 agent，尤其是当更强的 agent 带来更多复杂性、变更管理与实施支持时。Matt Turck 的数据让这一点更具体：他提到单季度 1 亿美元净新增 ARR，以及仅 12 月就新增 850 多家客户，以此反驳“只是薄薄一层封装”的质疑。Peter Yang 则补充了工作方式上的变化：把大胆的任务交给 agent，让它自行衡量进度，人离开一天后再回来，结果往往超出预期。

agent-native 软件的方向大体得到了验证，但形态与预期不同。Dan Shipper 指出，如今的 SaaS 产品普遍提供 MCP 或 CLI，并把 agent 当作用户；但“每款应用都在核心嵌入自己的 agent”并未成为主流，因为写代码已经又快又便宜，用户也更愿意带入自己的订阅和 agent。订阅的可携带性让 AI 套餐越来越像手机流量包，而主要工作界面则正从终端回到 Claude 和 Codex 这类 GUI 应用。

公司规模化依赖共享标准，而不只是个人工具。Dan Shipper 把 company agent 描述为共享上下文、工具和决策的基础层，用来支持新人上手、模型评估和更大范围的委派。Proof 的经历还催生了他的“海盗与建筑师”模型：让快速、混乱的探索者与擅长系统化的建设者搭档，后者负责把有价值的实验变成可靠的基础设施。

AI 改变的是哪些工作更有价值，而不是直接消灭工作。Dan Shipper 认为，AI 让昨天的能力变便宜，把溢价转向差异化、验证和系统建设。Proof 展示了这种压缩速度：早先一款实时文档编辑器从想法到发布要 6 到 12 周，Proof 大约用了两周，后来一个 agent 从一条 prompt 出发，用大约两小时就重建了它，而相关 benchmark 如今已接近被解决。

人的判断仍然决定上限。Dan Shipper 和 Natalia Quintero 预计写作会分成两类：功能性的 AI 写作，以及作者身份和关系本身很重要的文字；Natalia 同时好奇，阅读更多 AI 输出是否会推高整体阅读率，并表示文学仍然提醒我们 AI 没有在做的事。Zara Zhang 提醒人们不要提前焦虑：如果不成功，问题根本不会发生；如果成功，问题总有解。Aditya Agarwal 则主张竞争者应全力争胜，而不是一边参赛一边抱怨有多难或不公平。

## X / Twitter

### Peter Yang

Peter Yang 为忙碌人群制作实用 AI 教程与访谈。他认为，工作正在转向把极具野心的任务交给 agent，并让 agent 自己衡量进展，人则可以离开一天再回来，看到令人惊讶的结果。他还预计，在 Grok 5 与后续模型的推动下，AI 会彻底改变游戏行业：过去工作室主要做面向大众、耗时多年的 AAA 续作，或让人不断刷进度、花钱的免费手游；现在小群朋友可以白天做出一款古怪的定制游戏，晚上一起联机，想改玩法也只需再写一条 prompt。他把 2027 年称为游戏黄金时代的开端，并举例说，一位工程师让 AI 去看 YouTube 上的实机视频，就做出了类似 Diablo 的游戏。[来源 1](https://x.com/petergyang/status/2139162280231395544) [来源 2](https://x.com/petergyang/status/2139216297150099637)

### Thariq

OpenAI 的 Thariq 曾在 Anthropic 从事 Claude Code 相关工作。他的新年判断是：“intelligence 将变得充沛、对齐，并对所有人可及。” [来源](https://x.com/trq212/status/2139156505916268610)

### Guillermo Rauch

Vercel CEO Guillermo Rauch 给出了一份覆盖面很广的 2027 年预测：软件会被持续重写；企业将大规模采用“personal software”，并从 SaaS 转向 agentic 部署平台；今天的 AI harness 会显得静态而低效；理清 RSI loops 的组织将比没有理清的组织有价值 1000 倍。他还预计 token 需求会大幅增长，开放智能无法靠监管消除，而随着人类输入与输出大多转向 agent，操作系统、浏览器和 agent 将走向融合。在另一条帖子中，他说自己让 Grok 5 制作了一段关于生命起源与未来的视频，模型写故事、写渲染代码，然后反思、批评并改进结果。[来源 1](https://x.com/rauchg/status/2138949567148433826) [来源 2](https://x.com/rauchg/status/2139136403187630309)

### Aaron Levie

Box CEO Aaron Levie 看好应用型与垂直 AI 层。他认为，builder 容易低估这一层的价值，因为他们乐于追踪每一个模型和 harness 更新；但真实客户往往更想要现成解决方案，希望有人持续维护技术栈、吸收最新突破，并把其他客户的实践带进自己的组织。随着 agent 更强、更复杂，Levie 预计企业在法律、金融、文档处理、医疗流程、IT 自动化和 HR 等场景中会需要更多落地支持、变更管理和帮助，从而提高应用型 AI 层的 ROI。[来源](https://x.com/levie/status/2139173126785396990)

### Matt Turck

FirstMark Capital 的 VC、MAD Podcast 主持人 Matt Turck 反驳了“只是薄薄一层封装”和“法律市场规模很小”这两种说法。他提到单季度 1 亿美元净新增 ARR，以及仅 12 月就新增 850 多家客户。[来源](https://x.com/mattturck/status/2139059659088781751)

### Zara Zhang

Zara Zhang 认为，人们常常过早担心那些其实不一定发生的问题：如果没有成功，问题根本不成立；如果成功了，问题总能解决。[来源](https://x.com/zarazhangrui/status/2139217597107433669)

### Aditya Agarwal

SPC 普通合伙人、Bevel Health 联合创始人 Aditya Agarwal 认为，既然要竞争，就应该全力以赴并争取胜利，而不是一边参赛一边抱怨游戏太难或规则不公。[来源](https://x.com/adityaag/status/2139071315521024218)

## Podcast

### AI & I by Every: The AI Predictions We Got Right in 2026

**核心要点：** AI 正让昨天的能力变得廉价，真正的优势因此转向能够定义“好工作”、把探索与系统化结合，并验证 agent 产出的个人和组织。

Every CEO Dan Shipper 和 Natalia Quintero 回顾了 Dan 对 2026 年的预测，最终战绩是 5 次命中、3 次落空，并梳理了 AI 在构建、购买和使用方式上的变化。agent-native 的大方向基本正确：SaaS 产品越来越多地提供 MCP server 或 CLI，agent 也被当作一类用户。但 Dan 认为，“每款应用都把自己的 agent 嵌在最核心位置”并未成为主流。写代码已经足够便宜，开发者可以直接加功能；用户也更愿意把自己的订阅和 agent 带进产品。这种订阅可携带性让 AI 套餐越来越像手机流量包，可以跨应用消费；主要工作界面也从终端转回了 Claude、Codex 这类 GUI 应用。

Proof 的经历能说明变化速度。Dan 曾做过一款协作式 Markdown 编辑器 Proof，他把它和早年一款基于 GPT-3 的实时文档编辑器对比：后者从想法到发布用了 6 到 12 周，Proof 大约用了两周，后来一个 agent 从一条 prompt 出发，用大约两小时就重建了它，而 Proof 故障夜的代码库也成了一个如今几乎被解决的模型 benchmark。这段经历还催生了“海盗与建筑师”的分工：一个人负责快速、混乱地探索并找到价值，另一个人负责把它变成可靠的系统。Dan 也用同样逻辑理解 company agent：它提供共享上下文、工具和标准，让团队更容易带新人、评估模型，并更安全地扩大委派范围。

经济上的结果不是大规模失业，而是工作重新分配。Dan Shipper 的总结是：“AI 的运作方式，是让去年或昨天的能力变廉价，并允许所有人使用这种能力。”生成出来的东西越多，就越需要专家去区分、验证并搭建系统。写作也出现类似分化：功能性报告和个性化回答越来越适合交给 AI，但当作者身份、关系与思考本身重要时，人们仍然想要人写的文字。Natalia 则好奇，阅读更多 AI 输出是否反而会提高整体阅读率；她说自己晚上更愿意读文学作品，因为这提醒她 AI 没有在做的事，也让她看到优秀人类写作的美。

[YouTube](https://www.youtube.com/playlist?list=PLuMcoKK9mKgHtW_o9h5sGO2vXrffKHwJL)

## Blog

已验证的博客 feed 在 72 小时回溯窗口内没有新的符合条件的内容。

Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders
