[English](../../en/daily/ai-digest-2026-12-22-Tue.md) | [中文](./ai-digest-2026-12-22-Tue.md) | [双语](../../bilingual/daily/ai-digest-2026-12-22-Tue.md)

---

# AI Builders Digest

## 导读

Claude Opus 5.6 与 Sonnet 5.6 的发布，划出了更清晰的产品分工。Swyx 认为，Opus 5.6 此前的代号是 model 6，model 7 已经离它不远，内部模型也没有比公开模型强出太多；Sonnet 则明显低于趋势线，在 Opus 的成本区间内处于帕累托劣势，成了面向单任务低于 1 美元场景的“the new haiku”。Peter Yang 把 Opus 5.6 选为自己最喜欢的编程模型，并称赞它在写作和长任务上的表现，但把年度最佳模型给了在个性与写作上更突出的 Neon；Claude 官方账号则展示了 Sonnet 5.6 在 60 张模拟幻灯片上完成 1,048 处手写红笔修改全部命中的成绩，并演示了用 Opus 5.6 构建的 3D 机械表。

Agentic coding 正在同时改变工作内容和产品手艺。Box CEO Aaron Levie 认为，coding“actually is going to become most things”，因为 AI 在代码和代码相邻任务上表现更强，自动化激励足以让 cyber、healthcare、robotics 和 film 等领域一起加速。Alex Albert 展示了 Opus 5.6 一次生成、完全以代码实现的赛车模拟，以及它自行搭建的气流模拟；Thariq 则提醒，agent 会在最后一公里加入自己的理解，让人越来越难看出哪些部分承载了人的意图。Amjad Masad 认为 swarms 已经达到逃逸速度，Vercel CEO Guillermo Rauch 则称漂亮的 3D 生成只是干扰项，很快会变成商品，真正应该选的是能增强智能和控制力的模型。

产品分发与构建本身正在变得更难分开。Peter Yang 认为，个人应用和开源工具比以往更容易发布，但对 solo builder 或 bootstrapped team 来说，想靠纯软件做成真正的生意反而更难，越来越多人把开源软件当作分发和获客渠道，再去销售服务。Zara Zhang 的 Pomelo 把视觉提示变成重做网站、幻灯片、PDF 等素材的入口；Google Labs 把可用国家从 63 个更新到 113 个；Boris Cherny 则说 Claude Code 用户在 1 月 3 日前可获得最高 2 倍用量，用于假期里用 Opus 5.6 和 Sonnet 5.6 做东西。

前沿能力正在和安全、治理动作同步推进。Sam Altman 说，AI 可以帮助互联网变得比今天安全得多，目标是与密码学社区合作；他同时称出现了“a very, very capable new model”，能帮助科学发现和各类发明。Thibault Sottiaux 表示，OpenAI 正在为网络防御者带来 Daybreak Blue & Red 的新前沿能力；Anthropic 哲学家与伦理学家 Amanda Askell 则说，Claude 的 constitution 已更新为更短的版本，更充分地覆盖 autonomous behavior 等主题，并新增了反馈表单。

Y Combinator 已经悄然变成一家 AI 原生软件公司。YC 合伙人、Scribd 联合创始人 Jared Friedman 说，YC 在过去九个月里写出的代码超过 400 万行，而前二十年加起来还不到 100 万行；这些产能被用来把 Bookface 打造成公司大脑，覆盖销售、营销、招聘、融资以及法律和财务后台。YC 合伙人重新开始写代码，Friedman 也认为，随着 GLM 和 DeepSeek 等开放模型变强，开放模型 post-training 正在迎来新一波机会。

创业公司的成长速度也在加快，并更多转向硬科技。Friedman 说，现在 YC 公司在一期三个月的 batch 中经常能做到 200 万美元 ARR，四人团队可以做到 1,000 万美元 ARR，硬科技在最新一期 batch 中的占比已从 5% 到 10% 升到 20% 以上。他还提到 AgentMail、AgentPhone、Supabase 这类 agent-first 基础设施，从 TSMC、ASML 一直延伸到电力和数据中心设备的算力瓶颈，以及 StarCloud 的轨道数据中心、Boom Supersonic 的燃气轮机等大胆项目，并提醒创始人不要过度迷恋 moats，因为真正长期成立的护城河往往要到多年以后才看得清。

## X / Twitter

### Swyx

Swyx 的 bio 列出了 smol_ai、cognition、temporalio、aidotengineer 和 latentspacepod 等关联项目。他说 Opus 5.6 此前的代号是 model 6，model 7 已经离它不远，内部模型并没有比公开模型强出太多。他还指出，Sonnet 明显低于趋势线，在 Opus 的成本区间内处于帕累托劣势，称其为“the new haiku”，建议只用于单任务成本低于 1 美元、对智能要求不高的任务（[帖子](https://x.com/swyx/status/2135134970553528709)）。

### Boris Cherny

在 Anthropic 负责 Claude 的 Boris Cherny 说，编程方式、团队构建产品的方式、规划的时间尺度以及追求的目标都在变化，并以“We all get to decide what's next”收尾（[帖子 1](https://x.com/bcherny/status/2135160262756123032)）。他还说，Claude Code 用户在 1 月 3 日前可获得最高 2 倍用量，用于假期里用 Opus 5.6 和 Sonnet 5.6 做点有趣的东西（[帖子 2](https://x.com/bcherny/status/2135104183485501802)）。

### Thibault Sottiaux

负责 Codex 与 ChatGPT 的 OpenAI 成员 Thibault Sottiaux 表示，公司正在为网络防御者带来 Daybreak Blue & Red 的新前沿能力（[帖子 1](https://x.com/thsottiaux/status/2135116346262430156)）。他还向 Daybreak 用户征集改进建议，无论大小都可以提（[帖子 2](https://x.com/thsottiaux/status/2135243751832363451)）。

### Peter Yang

制作实用 AI 教程和访谈的 Peter Yang 认为，虽然个人应用和开源工具现在更容易发布，但对 solo builder 或 bootstrapped team 来说，想靠纯软件做成真正的生意反而比以往更难；他看到越来越多人把开源软件当作分发和获客渠道，再销售服务，并公开征集反例（[帖子 1](https://x.com/petergyang/status/2135178547841114533)）。在他的模型盘点中，他把 Opus 5.6 列为最喜欢的编程模型，并称赞它在写作和长任务上的表现，同时也指出它有时显得爱评判、会直接拒绝某些任务；他认为 Astra-6.3 在 3D、动态图形、computer use 和设计上最好，Neon 的个性与写作最强，Gemini 的多模态和 live voice 最好（[帖子 2](https://x.com/petergyang/status/2135156368684495254)）。他还把 Neon 选为年度最佳模型，仍然略微偏爱 Claude Code 和 Codex 作为 harness，并称 Antigravity 随着新移动端应用上线正在快速追赶。

### Amanda Askell

Anthropic 哲学家与伦理学家 Amanda Askell 说，Claude 的 constitution 已经更新，新版更短，也更充分地覆盖了 autonomous behavior 等主题。她表示 constitution 会持续演进，并新增了一个供大家反馈意见的表单（[帖子](https://x.com/AmandaAskell/status/2135103250059989411)）。

### Thariq

OpenAI 的 Thariq，此前在 Anthropic 参与 Claude Code，描述了一种 agent 辅助创作中的新张力：agent 会按指令搭出原型，却在最后一公里加入自己的理解，让人很难说明哪些部分真正承载了人的意图。他说，解决办法是让 agent 把东西收回来，再由自己有意补上空白，但当前模型和 harness 的使用体验让这件事很别扭，也让人很容易想直接发布；尽管如此，他仍相信人们能“闻出”产品里的意图（[帖子](https://x.com/trq212/status/2135125305446859146)）。

### Google Labs

Google Labs，Google 最新 AI 工具与实验的聚集地，把可用国家数量从 63 个更正为 113 个，并给出了完整名单（[帖子](https://x.com/GoogleLabs/status/2135075534812127683)）。这个账号还调侃说，现在知道大家假期要做什么了。

### Amjad Masad

Replit CEO Amjad Masad 写道“Swarms just achieved escape velocity”（[帖子 1](https://x.com/amasad/status/2135163067411640469)）。在另一条帖子中，他写道：“Just swarm it. Zerg it. Zerg rush it.”，随后又补了一句：“Or just give Replit a mission”（[帖子 2](https://x.com/amasad/status/2135060042953224206)）。

### Guillermo Rauch

Vercel CEO Guillermo Rauch 称，漂亮的 3D 生成只是干扰项，很快会变成商品；他建议采用最能增强自身智能、并让自己保有所有权和控制力的模型（[帖子 1](https://x.com/rauchg/status/2135132422383812937)）。他还说，Vercel 设想的是一个 AI 增强和推动人类前进、而不是取代人类的未来（[帖子 2](https://x.com/rauchg/status/2135106295145574482)）。

### Alex Albert

Anthropic 研究员、Inside Anthropic 播客主持人 Alex Albert 展示了一段用 Opus 5.6 一次生成、完全以代码实现的赛车模拟（[帖子 1](https://x.com/alexalbert__/status/2135115179168072052)）。他说，在获得 CPU 和 Blender 等开源库的工具权限后，模型自行搭建了气流模拟，让水滴能围绕赛车正确运动（[帖子 2](https://x.com/alexalbert__/status/2135115181240066430)）。Albert 还补充，高质量输出来自几个要点：提供参考图，告诉模型它有无限时间、应该花很多小时打磨，并要求它把渲染、迭代和审阅做到极致；他也提醒，这类输出非常耗时间和 token，他经常用 xhigh 或 max effort 启动后让任务跑一整晚（[帖子 3](https://x.com/alexalbert__/status/2135109377476681749)）。

### Aaron Levie

Box CEO Aaron Levie 认为，coding“actually is going to become most things”，因为 AI 在代码和代码相邻任务上表现更好，强大的自动化激励会让它们吞并大多数其他工作（[帖子](https://x.com/levie/status/2135220766698537062)）。他说，agent 已经擅长 computer use、工具调用、自己写代码，以及利用开源工具解决问题，因此 cyber、science research、healthcare、manufacturing、robotics、gaming、animation、film 和 finance 等“长得像 coding”的领域都会加速自动化。长远看，他预计会出现帮助 agent 提升能力的软件生态，甚至可能出现类似 RSI 的软件自我改进速度。

### Garry Tan

Y Combinator 总裁兼 CEO Garry Tan 发问：ASI 是否能让“millions of flowers bloom instead of only one”？他说，只要人们为 open weights、自由市场准入和竞争而战，这不仅可能，而且相当大概率（[帖子](https://x.com/garrytan/status/2135212958137589999)）。这条帖子把 open weights 和竞争视为形成多元 AI 未来的前提，而不是只留下一个赢家。

### Zara Zhang

Zara Zhang 说 Pomelo 能修复“AI slop”，并把它当作圣诞礼物，免费帮大家重做网站，邀请人们在评论里留下网址，再写一句希望如何改进（[帖子 1](https://x.com/zarazhangrui/status/2135148222243082495)）。她还分享了视觉提示的使用建议：给 Pomelo 一个想重做的素材，比如网站链接、HTML 文件、PPT、PDF 或文档，再加一两句希望变成什么样；不要把另一个 AI 写好的长 prompt 直接贴进去，因为 Pomelo 靠视觉提示工作；至少选一个参考，最好选两到五个风格相近的参考；如果第一版不满意，可以开一个新 session，用同样的提示配另一组参考继续迭代（[帖子 2](https://x.com/zarazhangrui/status/2134918136226807941)）。

### Sam Altman

Sam Altman 说，AI 可以帮助互联网变得比今天安全得多，并希望与密码学社区合作推进这件事（[帖子 1](https://x.com/sama/status/2135179055028662577)）。在另一条帖子中，他称出现了“a very, very capable new model”，能帮助科学发现和各类发明；他说会利用这个项目中学到的东西，尽快且尽可能安全地推动面向所有人开放的模型，并写道“the future should be awesome, and broadly distributed”（[帖子 2](https://x.com/sama/status/2135018874408239401)）。

### Claude

Claude 官方账号宣布，Claude Opus 5.6 和 Claude Sonnet 5.6 今天正式可用（[帖子 1](https://x.com/claudeai/status/2135145214217965960)）。它展示了一项在同样 60 张模拟幻灯片上处理手写红笔修改的测试：Sonnet 5.6 在选出的五次运行中 1,048 处全部做对，Sonnet 5.5 漏掉了 44 处（[帖子 2](https://x.com/claudeai/status/2135145212263690320)）；同时还展示了用 Opus 5.6 构建的 3D 机械表，用来呈现各部件如何协同工作（[帖子 3](https://x.com/claudeai/status/2135145210166251836)）。

## Podcast

### Latent Space：How Y Combinator Reinvented Itself for AI：Jared Friedman | Forward Deployed

**核心结论：** Y Combinator 用 AI 编程把自己变成了一家 AI 原生软件公司，而没有扩建成庞大的工程团队；但算力、go-to-market 和人的偏好，仍是下一步真正的约束。

Jared Friedman 是 Y Combinator 合伙人、Scribd 联合创始人。他说，YC 从 Paul Graham 在 2007 年做出 Hacker News 起就一直在写软件，但到 2025 年总共写了不到 100 万行代码；到了今年，这个数字已经冲过 400 万行。他的总结很直接：“we wrote way more code in the last nine months than we wrote in the first twenty years.”

这些产出集中在 YC 的创始人网络 Bookface 上，它正在被改造成覆盖销售、营销、客户研究、融资、招聘以及法律和财务后台的公司大脑。YC 合伙人重新开始写代码，Friedman 说这让他们重新获得对创始人的共情，也提升了给建议和做投资的能力。YC 合伙人还是 Conductor、Capi、CMUX 等 batch 公司的早期用户。

Friedman 认为，随着 GLM 和 DeepSeek 等开放模型变强，post-training 和 fine-tuning 正在进入新一波浪潮；与此同时，面向消费者的 AI 公司要承担真实的 COGS 和昂贵的推理成本，算力则在 TSMC、ASML、电力、数据中心空间和电气设备等环节全面紧张。YC 与 Together AI 等伙伴搭建了 GPU 集群，Friedman 也提到 StarCloud 的轨道数据中心、Boom Supersonic 的 Superpower 天然气轮机等大胆项目。

创业公司的成立速度也在加快：如今公司在三个月的 batch 中经常做到 200 万美元 ARR，四人团队可以做到 1,000 万美元 ARR，最新一期 batch 中硬科技占比已超过 20%。Friedman 看好 AgentMail、AgentPhone、Supabase 这类 agent-first 工具，也提醒创始人不要过度迷恋 moats：“most of the moats that end up really working in the long run are not visible to the founders at the early stages.”

[单集](https://www.youtube.com/watch?v=Jb9useQG_TE)

## Blog

本次已验证的博客 feed 中没有新的合格内容。

Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders
