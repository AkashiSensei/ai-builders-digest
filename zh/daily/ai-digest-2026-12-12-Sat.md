[English](../../en/daily/ai-digest-2026-12-12-Sat.md) | [中文](./ai-digest-2026-12-12-Sat.md) | [双语](../../bilingual/daily/ai-digest-2026-12-12-Sat.md)

---

# AI Builders Digest

## 导读
GPT-6.3 Astra 是今天最受关注的话题。在 OpenAI 负责 Codex 和 ChatGPT 的 Thibault Sottiaux 提到了这次 reset，指出 3X 的使用量意味着 reset 的冲击也放大 3 倍，并分享了一个技巧：Astra 对明确的时间约束反应很好。Replit CEO Amjad Masad 说，一个连续三代模型都停滞不前的 ML 项目，终于被 Astra 突破了。Box CEO Aaron Levie 称这是又一次惊人的跃升，并认为任何与 coding 相邻的领域，从设计、网络安全到制造、生命科学和建筑，都会加速。Every CEO Dan Shipper 分析了 Astra 的写作风格，认为它更随意也更简洁；FPV Ventures 合伙人 Nikunj Kothari 虽然期待这个模型，但表示 OpenAI 的 model picker 已经让人难以理解。

Agent 产品管理正在从约束模型转向释放模型。Box CEO Aaron Levie 描述了团队如何不断拆除那些为了让 agent 勉强可用的脚手架，用 sandbox、更广泛的 tool use 和 eval 取代精确流程，让 agent 承担更大的工作。在 OpenAI 负责 Codex 的 Nan Yu 认为，现在分发单机软件最有效的方式，是把一份相当完整的 spec 发给对方，让对方的 Codex 在自己机器上构建，再通过 prompt 做定制。他称这才是真正的 malleable software，而不是一桶永远拼不合适的零件。

今天的播客为 software factory 提供了论据。Factory 联合创始人兼 CEO Matan Grinberg 认为，未来六到十二个月里，每一款软件都可能需要重写，至少部分需要重写；而且每出现一个新的前沿模型，软件都要继续被重写。他更尖锐的观点是，coding 从来都不是软件开发最难的部分；真正难的是理解问题的约束，并以稳健、高效且安全的方式解决它。他认为企业真正的瓶颈是 context 和信息的架构，而不是模型能力，因此 spec、测试、linter 和机构知识才是持久的资产，底层的代码则保持流动。

差异化正在成为稀缺资源。Swyx 认为 AI slop 一直存在，真正的游戏是找到信号。Meta AI 高级总监 Madhu Guru 讽刺了新的文档工作流：团队并行运行 agent 好几天，最后自己把文档写完，再对外宣称是一支 agent 舰队完成了重活。Zara Zhang 警告说，AI 正在把所有人变得千篇一律，人们需要更好的方式表达个性和品味。Peter Yang 补充说，大多数病毒式传播的 AI 游戏 demo 最终都没有变成真正可玩的游戏。

Builder 们正在把模型能力变成人们可以触摸的东西。Vercel CEO Guillermo Rauch 基于 NVIDIA 和 Dalian University 的 Neural Deformable Optimizer 做了一个 Vercel store demo，展示了布料物理在浏览器里流畅运行，并感叹 Vercel 用自己的产品构建 Vercel 之后交付速度有多快。Google Labs 向所有人开放了 Project Genie 的 live session，无需订阅或邀请，Google AI Ultra 订阅者还可以自己主持。在 Anthropic 做研究的 Alex Albert 推出了一档播客，并向大家征集最尖锐的问题，包括语音留言，用于未来的嘉宾。

谁控制这项技术、谁从中受益，是今天反复出现的问题。Y Combinator 总裁兼 CEO Garry Tan 称 Capy Captains 几乎肯定是 agentic coding 的 SOTA，并认为保护通用技术不被垄断捕获会让每个美国人受益。在 OpenAI 工作、此前在 Anthropic 做 Claude Code 的 Thariq 说，千禧一代和 Z 世代常常把非营利组织和 NGO 看作骗局，因此衡量它们的效用很重要，他也把这种犬儒心态视为机构衰落的信号。播客则提供了一个具体的例子：Factory 在新的加密指南发布后一天内就开源了 post-quantum 迁移 skill，并通过在不同模型之间路由来控制成本。

## X / Twitter
### 在 OpenAI 负责 Codex 和 ChatGPT 的 Thibault Sottiaux
Thibault Sottiaux 提到了 GPT-6.3 Astra 的 reset，并说 3X 的使用量意味着 reset 的冲击也放大 3 倍。他还分享了一个实用技巧：Astra 对明确的时间约束反应很好，比如告诉它 "Quick, I need this in 2 mins"，或者说 "You can take 20 mins on this, no problem, I prefer it to be very polished"，它的工作方式会随之改变。

Sources: https://x.com/thsottiaux/status/2131494304573215049 https://x.com/thsottiaux/status/2131634402371518654

### Box CEO Aaron Levie
Box CEO Aaron Levie 描述了 agent 产品管理正在发生的变化。团队不断拆除那些为了让 agent 勉强可用的脚手架，同时扩展 agent 可以安全使用的系统。过去需要给模型层层包裹，并给出高度精确的流程，但更强的模型在有空间时表现更好，因此工作重心转向 sandbox、更广泛的 tool use、eval 和安全。他说，最终状态可能是让模型处理几乎所有事情，人类则负责定义领域、UX、数据访问和工具。

他还称 GPT-6.3 Astra 是又一次惊人的跃升，并认为最大的影响是任何与 coding 相邻的领域都会加速。Coding 会渗透到设计、网络安全、制造、生命科学、建筑和其他领域，而能够使用 computer、工具和代码的 agent 可以自动化更广泛的任务。

Sources: https://x.com/levie/status/2131605029044044078 https://x.com/levie/status/2131487204321202420

### Replit CEO Amjad Masad
Replit CEO Amjad Masad 说，Replit 一直在努力为客户找到价格最低、质量最好的 token。他还分享说，一个 ML 项目曾经陷入停滞，过去三代模型都没有进展，直到 GPT-6.3 Astra 终于取得突破。

Sources: https://x.com/amasad/status/2131551171441827898 https://x.com/amasad/status/2131534965041205721

### Every CEO Dan Shipper
Every CEO Dan Shipper 说，Astra 6.3 的写作模式比 6.2 和其他前沿模型更随意、更有亲和力，更常使用 "you"，也更常谈论现实世界里的具体事物。在一张对比不同模型写作方式的可视化图里，他说 Astra 偏爱短句和简短回答，这让简洁既是它的优势，也是它的弱点。

Sources: https://x.com/danshipper/status/2131471281119977977 https://x.com/danshipper/status/2131471022029160857

### FPV Ventures 合伙人 Nikunj Kothari
FPV Ventures 合伙人 Nikunj Kothari 说，他很期待 6.3 Astra，但完全看不懂 OpenAI 的 model picker，并追问 default、latest 和 6.3 Astra 之间到底有什么区别。他指出，即便是每天花三个多小时研究模型的人，也已经说不清该在什么场景用什么模型。

Source: https://x.com/nikunj/status/2131605451796275568

### 实用 AI 教程与访谈作者 Peter Yang
Peter Yang 让 Astra 6.3 用 threeJS 和 Blender 重现 GTA 6 预告片里的四个场景。他把预告片本身指给模型，把设置调到 extra high，并允许它修改五次。他评价结果还不错，但低于预期，并向大家请教技巧。在后续帖子里，他认为这类生成内容中有 99% 都不会变成真正可玩的游戏，并追问为什么更多人不把作品发布到 App Store 或 Steam，而是停留在 20 秒的 Twitter tech demo。

Sources: https://x.com/petergyang/status/2131582821026369825 https://x.com/petergyang/status/2131563954426290339

### 在 OpenAI 负责 Codex 的 Nan Yu
在 OpenAI 负责 Codex 的 Nan Yu 认为，模型已经足够好，现在分发单机软件最有效的方式，是把一份相当完整的 spec 发给对方，让对方的 Codex 在自己机器上构建。如果对方不喜欢结果，只要再 prompt 几次就能定制。他称这才是真正的 malleable software，而不是一桶永远拼不合适的零件。

Source: https://x.com/thenanyu/status/2131499527731589212

### Swyx
Swyx 认为 AI slop 一直存在，真正的游戏是找到信号。他分享了一些自己称为 mostly slop 的例子，用来说明过滤信息比抱怨信息量更重要。

Source: https://x.com/swyx/status/2131621015105294557

### Meta AI 高级总监 Madhu Guru
Meta AI 高级总监 Madhu Guru 讽刺了 2026 年写文档的方式。"Based" 的做法是把想法倒进 AI，启动多个并行 agent，给出越来越挑剔的反馈，三天写了 50 个版本后放弃，自己把文档写完，然后告诉大家是一支 agent 舰队完成了重活。"Cringe" 的做法是打开空白文档，自己写下每一个字，一天内完成，然后被人叫作 boomer。

Source: https://x.com/realmadhuguru/status/2131527015643902347

### Zara Zhang
Zara Zhang 认为，AI 正在把所有人变得千篇一律，人们需要更好的方式来表达自己的个性和品味。

Source: https://x.com/zarazhangrui/status/2131493777907003718

### Vercel CEO Guillermo Rauch
Vercel CEO Guillermo Rauch 基于 NVIDIA 和 Dalian University 的 Neural Deformable Optimizer 做了一个 Vercel store demo，称赞这项开放研究解决了布料物理问题，并且在浏览器里运行得很漂亮。他还说，Vercel 的交付速度提升得非常惊人，Vercel 越是用自己的产品构建自己，速度就越快。

Sources: https://x.com/rauchg/status/2131560563985756662 https://x.com/rauchg/status/2131440812827525386

### Google Labs
Google Labs 说，现在任何人都可以体验 Project Genie 的 live session，无需订阅或邀请。用户可以登录，进入一个 live session，和其他人一起实时影响事件走向；Google AI Ultra 订阅者则可以从 livestream app 中选择并自己开播。

Source: https://x.com/GoogleLabs/status/2131529602875174973

### 在 Anthropic 做研究的 Alex Albert
在 Anthropic 做研究的 Alex Albert 宣布自己正在主持一档 Anthropic 播客，并向大家征集最尖锐的问题，可以回复，也可以发语音留言，问题有机会出现在节目里。他还请大家到常用的播客平台收听第一批节目。

Sources: https://x.com/alexalbert__/status/2131429731061146017 https://x.com/alexalbert__/status/2131429732638142839

### Y Combinator 总裁兼 CEO Garry Tan
Y Combinator 总裁兼 CEO Garry Tan 说，Capy Captains 改变了他对自己 software factory 能如何运作的理解，并称它几乎肯定是 agentic coding 的 SOTA。他还认为，保护通用技术不被垄断捕获会让每个美国人受益。

Sources: https://x.com/garrytan/status/2131598959835853265 https://x.com/garrytan/status/2131531718616400305

### 在 OpenAI 工作、此前在 Anthropic 做 Claude Code 的 Thariq
在 OpenAI 工作、此前在 Anthropic 做 Claude Code 的 Thariq 认为，千禧一代和 Z 世代常常把非营利组织和 NGO 看作某种骗局，因此衡量它们的效用很重要，不过他把这种犬儒心态视为机构衰落的信号。他说，好的非营利组织是可能且重要的，旧金山的相关生态集中在特定社群，应该有更多人支持那些能服务多元议题的朋友。

Source: https://x.com/trq212/status/2131522629748375631

## Podcast
### Every Piece of Software Will Need to Be Rewritten | Matan Grinberg (Factory)
**核心结论：** AI coding 的下一个优势不在于生成代码，而在于构建一座能够持续重写代码的 software factory，让验证和 context 架构承担主要工作。

Matan Grinberg 是 Factory 的联合创始人兼 CEO。他在理论物理领域待了十年，后来转而构建写软件的 AI agent。Factory 已经成为一家估值 50 亿美元的公司。他的判断是，未来六到十二个月里，每一款软件都可能需要重写，至少部分需要重写；而且每出现一个新的前沿模型，软件还要继续被重写。这听起来很吓人，但更深层的含义是，代码不再是持久的资产。spec、测试、linter 和机构知识才是真正的产品，底层的代码则保持流动。

这颠覆了常见的 AI coding 叙事。"Coding was actually never the hard part of software development," Grinberg 说。"The hard part is understanding the constraints of the problem that you're trying to solve and then solving it in a manner that is robust, efficient, and these days, really importantly, secure." 用代码行数或 PR 数量衡量成功的团队，优化的是管道里错误的那一段；把某一段撑大，其他部分反而会成为瓶颈。他认为，企业 ROI 的瓶颈与其说是模型能力，不如说是 context 和信息的架构。

于是就有了 software factory：一条多 agent 的装配线，把 work stream 和 mission 映射出来，按需增减 agent，并把部落知识固化进确定性的 validator、测试和 CI，这样就不必把它塞进 context window。"Just because you can stuff everything into context does not mean you should," 他说。人类不再手工构建软件，而是构建那座构建软件的工厂。Grinberg 的重新框定是，工程师正在变成安全工程师和工厂工程师，而最终胜出的组织会以乘法而不是百分比来思考。

Factory 的 model-agnostic router 可以把不同任务路由到成本合适的模型，它开源的 post-quantum 迁移 skill 则展示了这套模式的缩影：扫描代码库，判断脆弱的加密实现，然后提交修复 PR。工作的重点不再是写下每一行代码，而是定义领域、UX、数据访问和工具，然后让 agent 在清晰的约束下持续迭代。

Source: https://www.youtube.com/@DataDrivenNYC/videos

## Blog
本次 run 的已验证 feed 中没有新的合格博客文章。

Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders
