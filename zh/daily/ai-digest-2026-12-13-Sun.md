[English](../../en/daily/ai-digest-2026-12-13-Sun.md) | [中文](./ai-digest-2026-12-13-Sun.md) | [双语](../../bilingual/daily/ai-digest-2026-12-13-Sun.md)

---

# AI Builders Digest

## 导读
GPT-6.3 Astra 是今天最受关注的话题。Sam Altman 列出了它能做的事情：构建复杂的软件系统、发现新的数学、自动化大量枯燥工作、控制机器人，甚至还能帮你点一份龙虾沙拉。在 OpenAI 负责 Codex 和 ChatGPT 的 Thibault Sottiaux 表示，愿意给 500 人免费一个月 Pro 100 来试用它；Every CEO Dan Shipper 则把同一个代码库重写任务分别在 high、xhigh 和 persistent 三种模式下重跑，用可视化方式展示 Astra 的 Persistent mode。Garry Tan 的评价更直接：用 Astra 6.3 同时修好手上所有项目，比周六玩 GTA 6 还有意思。

模型本身正在变成容易的那部分，真正的杠杆在模型周围的系统。Y Combinator 总裁兼 CEO Garry Tan 认为，模型只是超级智能的核心引擎，真正有魔力的地方在于把围绕它的机制搭起来。Box CEO Aaron Levie 给出了类似的判断：过去几十年，知识工作的各个领域都已经有了大量数字工具，而模型现在既能写代码也能使用计算机，因此 agent 可以在游戏、影视制作、制造、机器人、生命科学和金融等领域放大生产力。Thibault Sottiaux 让 Astra 从一条 thread 里挑出十个多样化的例子并剪成视频，也是同一个模式的缩影。

获取渠道和经济学正在成为产品叙事的一部分。Thibault Sottiaux 发出 500 个免费 Pro 100 名额，既关乎分发，也关乎慷慨。SPC 普通合伙人、Bevel Health 联合创始人 Aditya Agarwal 把一份报告浓缩成一条更锋利的小结：Open Models get used, Closed Models get paid。Dan Shipper 对 Astra 的 high、xhigh 和 persistent 三种模式做并排比较，也指向每个团队现在都要回答的问题：一个任务到底需要多少模型能力，多花的那部分钱什么时候不再换来更好的结果。

Agent 正在走出 IDE，进入日常和物理世界。FPV Ventures 合伙人 Nikunj Kothari 在父母家花了一个小时，用最新模型找出坏掉的网线、把网速提升约三倍、清理两台电视的系统，还搭建了一个更好的自定义安防摄像头应用。在 Build 设计 Cursor、也曾在 Notion 和 Stripe 工作过的 Ryo Lu，用 GPT-6.3 Astra 做了一个受台湾日月潭启发的实时 WebGPU 浏览器作品。Sam Altman 的清单走得更远，把控制机器人和软件、龙虾沙拉并列在同一张能力表上。

手艺和品味仍然是稀缺的输入。做实用 AI 教程和访谈的 Peter Yang 让 GPT-6.3 Astra 和 Gemini 4 Neon 各自写一篇讽刺 AI 网红吹捧新模型发布的文章，随后又在玩了 70 小时 GTA 6 之后表示，目前没有任何 AI 能在没有人类引导的情况下做出接近这款游戏的东西；他期待的未来属于既在乎手艺、又能用好最强工具的开发者，而不是 one-shot slop。在 OpenAI 工作、此前在 Anthropic 做 Claude Code 的 Thariq 说，他想要更多高质量的 short form 游戏，最好是能玩 30 到 60 分钟、愿意花 5 美元的那种。Swyx 的公开身份关联包括 Smol AI、Cognition、Temporal、AI Engineer 和 Latent Space 播客，他的推荐更具体：任何做搜索功能的应用，都应该立刻接入 Bramus 的组件。

播客提供了当天最深的框架。Cognition 联合创始人兼 CEO Scott Wu 讲述了 Devin 从 2024 年 9 月录得第一笔收入，增长到超过 13 亿美元 run rate 的过程，并认为任何以产出为导向的知识工作，最终都可能交给计算机。他提出的 intelligence saturation 解释了为什么日常任务不再值得用最贵的模型，而药物发现、交易和软件工程的顶峰仍然能受益于更强的智能。他还警告说，安全问题会变得越来越大，2027 年会是关键的一年；谈到行业格局时，他的判断很直接：AI 公司要么死掉，要么被卖掉，要么冲刺到 hyperscale 的规模。

## X / Twitter
### Swyx，公开身份关联包括 Smol AI、Cognition、Temporal、AI Engineer 和 Latent Space 播客
Swyx 说，任何带搜索功能的应用，都应该立刻接入 Bramus 的组件。

Source: https://x.com/swyx/status/2131660072971342019

### Google VP Josh Woodward
Google VP Josh Woodward 负责 Google Labs、Gemini App 和 Google AI Studio 相关工作。他分享说，截至前一天，用户已经在 home screen 上生成了 5 亿根香蕉，并开玩笑说自己还没看到有人发视频教大家怎么把这些香蕉清理干净。

Source: https://x.com/joshwoodward/status/2131796260906803644

### 在 OpenAI 负责 Codex 和 ChatGPT 的 Thibault Sottiaux
在 OpenAI 负责 Codex 和 ChatGPT 的 Thibault Sottiaux 表示，愿意给 500 人免费一个月 Pro 100，用来试用 GPT-6.3 Astra。他还展示了一个用法：让 Astra 浏览一条 thread，挑出十个令人印象深刻且多样化的例子，再配乐剪成视频，并特意要求不要选游戏和动画，因为大家已经知道模型在这方面很强。

Sources: https://x.com/thsottiaux/status/2131982894872789205 https://x.com/thsottiaux/status/2131944016975696273

### 做实用 AI 教程和访谈的 Peter Yang
做实用 AI 教程和访谈的 Peter Yang 让 GPT-6.3 Astra 和 Gemini 4 Neon 各自写一篇讽刺 AI 网红吹捧新模型发布的文章，并把结果做成让读者猜哪个是哪个的对比。在另一条玩了 70 小时 GTA 6 的评测里，他认为目前没有任何 AI 能在没有人类引导的情况下做出接近这款游戏的东西，并把未来押在既在乎手艺、又能用好最强工具的开发者身上，而不是 one-shot slop。

Sources: https://x.com/petergyang/status/2131856665037418497 https://x.com/petergyang/status/2131891791440019772

### 在 OpenAI 工作、此前在 Anthropic 做 Claude Code 的 Thariq
在 OpenAI 工作、此前在 Anthropic 做 Claude Code 的 Thariq 说，他想要更多高质量的 short form 游戏，最好是能玩 30 分钟到 1 小时、愿意花 5 美元的那种。

Source: https://x.com/trq212/status/2131839966821163019

### Box CEO Aaron Levie
Box CEO Aaron Levie 认为，任何纯粹与代码相关、或与代码相邻的领域，都会因为 AI 迎来巨大的加速。过去几十年，行业已经为主要的知识工作领域建好了数字工具，而模型现在既能写代码也能使用计算机，因此 agent 越来越擅长调用这些工具；如果某个领域还没有工具，通常也会有人把它做出来。他预计，软件工程里看到的杠杆会流向游戏、影视制作、制造、机器人、生命科学、金融以及其他高度依赖信息处理的领域。

Source: https://x.com/levie/status/2131805294619676965

### 在 Build 设计 Cursor、也曾在 Notion 和 Stripe 工作过的 Ryo Lu
在 Build 设计 Cursor、也曾在 Notion 和 Stripe 工作过的 Ryo Lu，在访问台湾日月潭之后，用 GPT-6.3 Astra 做了一个实时浏览器体验。这个作品通过 WebGPU 在浏览器里实时运行，他邀请大家打开声音、让它下雨，并待到日落。

Source: https://x.com/ryolu_/status/2131953317786083708

### Y Combinator 总裁兼 CEO Garry Tan
Y Combinator 总裁兼 CEO Garry Tan 认为，模型本身只是超级智能的核心引擎，真正有魔力的地方在于把围绕它的机制搭起来。他还说，用 Astra 6.3 同时修好手上所有项目，比周六玩 GTA 6 还有意思。

Sources: https://x.com/garrytan/status/2131862450823905352 https://x.com/garrytan/status/2131933774892118036

### FPV Ventures 合伙人 Nikunj Kothari
FPV Ventures 合伙人 Nikunj Kothari 在离家 18 个月后回到父母家，第一次把最新模型全都用上。只花了一个小时，模型就找出坏掉的网线、把网速提升约三倍、更新网络设置、清理两台电视的系统，还搭建了一个比外包顾问方案更好的自定义安防摄像头应用；他的下一个目标是检查并重新谈判父母订阅的各种服务。

Source: https://x.com/nikunj/status/2131728344714772732

### Every CEO Dan Shipper
Every CEO Dan Shipper 把 GPT-6.3 Astra 的 Persistent mode 做成可视化：同一个任务，也就是重写一个 vibe-coded 的代码库，分别在 high、xhigh 和 persistent 三种模式下运行。他还把完整实验记录链接到 Every 的 frontier feed。

Sources: https://x.com/danshipper/status/2131880392089075846 https://x.com/danshipper/status/2131883963006468135

### SPC 普通合伙人、Bevel Health 联合创始人 Aditya Agarwal
SPC 普通合伙人、Bevel Health 联合创始人 Aditya Agarwal 分享了一份他认为信息量很大的报告，并给出一个结论：Open Models get used, Closed Models get paid。

Source: https://x.com/adityaag/status/2131796031075680326

### Sam Altman
Sam Altman 说，GPT-6.3 Astra 可以构建复杂的软件系统、发现新的数学、自动化大量枯燥工作、控制机器人，甚至还能帮你点一份龙虾沙拉。

Source: https://x.com/sama/status/2131870791688175710

## Podcast
### How Devin Hit $1.3B in 2 Years: Cognition CEO Scott Wu on Agentic AI
**核心结论：** AI coding 的下一阶段，重点不只是生成代码，而是把智能推到任务饱和，再围绕剩下的瓶颈重建组织。

Cognition 联合创始人兼 CEO Scott Wu 对 agentic coding 的走向有一个很有用的框架。Cognition 的 Devin 从 2024 年 9 月录得第一笔收入，到 2026 年 9 月突破 10 亿美元 run rate，如今又超过 13 亿美元。增长很疯狂，但 Wu 更有意思的判断是，约束正在移动。"我坚信有一天 Devin 会取代我当 CEO，"他说，因为任何以产出为导向的知识工作，最终都没有理由不能交给计算机。这不只是对自动化的豪言，而是在讨论剩余价值到底在哪里。

他的 intelligence saturation 概念解释了这种转变。2026 年之前，团队大多直接用最贵的模型；现在大家会先问，这个任务到底需要多少智能。模板化的工作和常规迁移很快就饱和；软件工程的顶峰，以及药物发现、高频交易这类领域，仍然会从更强的智能中获益。最反直觉的数据是差距有多大：那些并不刻意利用人类弱点的扑克 bot，赢钱的幅度仍然让专家震惊；第一批超越人类的围棋 AI，以大约 50 点的优势击败职业棋手，而人们原本以为只会差个位数。"在智能带来的增量价值方面，我觉得我们还没看到真正的开始，"Wu 说。

实际含义是，瓶颈转移到了模型周围的一切：验证、变更管理，以及采用新工具时那些琐碎而混乱的人类工作。Wu 说，今天的模型终于开始带着真实的世界模型运作，而不是像那只旁边放着死苍蝇却仍会饿死的青蛙，只对运动作出反应。这对安全很重要，他预计 2027 年会成为安全领域的关键一年；对行业结构也很重要，他认为 AI 公司只有三种结局：死掉、被卖掉，或者做到 hyperscale。Cognition 押注的是第三种。

Source: https://www.youtube.com/watch?v=K-7ml6dpVJo

## Blog
本次 run 的已验证 feed 中没有新的合格博客文章。

Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders
