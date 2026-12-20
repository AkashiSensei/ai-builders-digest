[English](../../en/daily/ai-digest-2026-12-19-Sat.md) | [中文](./ai-digest-2026-12-19-Sat.md) | [双语](../../bilingual/daily/ai-digest-2026-12-19-Sat.md)

---

# AI Builders Digest

## 导读

AI 应用最大的分化已经转向工作流架构。Box CEO Aaron Levie 认为，AI-native 团队和初创公司会围绕 agent 从零设计流程，从而获得优势；而只是在既有跨部门工作流上外挂 agent 的企业，往往保留原有步骤和负责人，收益可能只有 2 倍而不是 10 倍，也难以随着模型能力提升而持续复利。他还指出，推动这种变革所需的既懂技术又深度使用 AI 的人才仍然短缺，并称现在是 FDE 的时代。

算力市场仍由多个瓶颈组成，而不是一个统一的大池子。在 Unsupervised Learning 中，Sail CEO Neil Movva 谈到大型数据中心面临的阻力、新容量价格继续上涨，以及 NVIDIA 把相当一部分供给，可能接近一半，分散给长尾客户的策略。他预计到 2028 年，大部分 inference 将运行在异构芯片上，而 training 仍会留在 NVIDIA，原因包括文化惯性和难以投保的模型训练风险。他的策略是调动不同的 megawatts，包括分布式电力和 async 工作负载，而不是在每兆瓦收入上追赶前沿实验室。

控制权与合法性之间的张力正在加剧。Every CEO Dan Shipper 批评了模型公司声称只有自己值得信任掌握强大技术的说法，认为这在道德上前后矛盾，也服务于自身商业利益。Y Combinator 总裁兼 CEO Garry Tan 警告，如果 singularity 在封闭环境中发生，后果会很糟；他也设想，如果创始人和科学家能够使用 Model 7，世界会有多令人振奋。同时，Replit CEO Amjad Masad 认为，pretraining 即将显著变得更便宜、更高效，从而降低进入门槛。

产品交付与设计正越来越受可靠性和隐私约束。Vercel CEO Guillermo Rauch 表示，所有 Node.js 26.x Functions 已在 19 个区域完成修补，无需重新部署。OpenAI 的 Thariq 讨论了当模型很少输出敏感信息时 streamer mode 还能发挥什么作用，并提议隐藏置顶聊天和自定义分区，或把聊天标题缩短为首字母。Movva 还指出，五年内 GPU 机架功率密度提升了约 10 倍，这使可靠的分布式系统成为稀缺的资深技能，也让算力市场难以像普通商品一样标准化。

人类如何采用 AI，仍然是关键限制因素。FPV Ventures 合伙人 Nikunj Kothari 表示，恐惧和自负让很多人没有深入使用 AI，他建议多动手实验，不要把 AI 只当作 copilot，而要把它当作 supervisor 来用，并持续推动它主动工作；谈到孩子时，他更强调好奇心和共同学习。Thariq 注意到，一些 vibecoded 游戏正在 Instagram 上传播，却完全不提 AI；Ryo Lu 则展示了一个完全运行在浏览器中的开放世界多人游戏，用 gpt-6.3 astra 制作。Movva 提醒当前模型过于轻信，这也说明真正的杠杆取决于更敏锐的人类判断和主动监督。

## X / Twitter

### Nan Yu

Nan Yu 表示自己目前在 OpenAI 的 Codex 团队工作，曾在 Linear 任职。他给出一个大胆判断：远程办公将被从第一性原理出发重新发明。[原帖](https://x.com/thenanyu/status/2134403515871310011)

### Thariq

Thariq 表示自己就职于 OpenAI，之前参与 Claude Code，他称 streamer mode 已经上线，但发现模型其实很难输出敏感信息，因此用户看到的效果可能有限。他还说侧边栏在 streamer mode 下仍有改进空间，但究竟该隐藏哪些内容并不明确，并提议隐藏置顶聊天和自定义分区，或者像 Discord 一样把聊天标题缩短为只显示首字母。他还观察到，所有真正出色的 vibecoded 游戏内容都在 Instagram 上传播，却完全不提 AI 或 agent。[Streamer mode](https://x.com/trq212/status/2134383291226787907) [侧边栏提案](https://x.com/trq212/status/2134383293135200449) [关于 vibecoded 游戏](https://x.com/trq212/status/2134421595569709102)

### Amjad Masad, Replit CEO

Replit CEO Amjad Masad 从近期信号中判断，AI 即将让 pretraining 显著变得更高效、更便宜，并降低进入门槛。他认为这令人兴奋，即使相关能力目前仍被少数人控制。[原帖](https://x.com/amasad/status/2134173987920113918)

### Guillermo Rauch, Vercel CEO

Vercel CEO Guillermo Rauch 表示，Vercel 已在 19 个区域为所有 Node.js 26.x Functions 完成修补，无需重新部署。他感谢 Vercel 团队全天候保障平台安全，并提到 Sandbox、Builds 和 Containers 的缓解措施详情。[原帖](https://x.com/rauchg/status/2134495279487549595)

### Aaron Levie, Box CEO

Box CEO Aaron Levie 认为，AI-native 团队与传统企业之间的生产力差距正在拉大，关键不只是模型访问权，而是工作流如何设计：两三年前，善用 AI 的团队可能带来 10% 到 20% 的生产力差距，而如今他认为这一差距更接近 10 到 20 倍。初创公司可以围绕 agent 从零设计工作流，并随着模型进步持续放大收益；大企业往往只是把 agent 嫁接到跨部门流程上，保留原有步骤和负责人，结果可能只有 2 倍提升，而不是 10 倍。

他还认为，市场低估了让 agent 真正进入企业所需要的人才。企业需要既懂技术又深度使用 AI 的人，来处理实施、evals、agent swarm、网络安全问题、post-training 和变革管理；Levie 称现在是 FDE 的时代。[第一条](https://x.com/levie/status/2134492217263935788) [第二条](https://x.com/levie/status/2134193749857042681)

### Ryo Lu

Ryo Lu 说，现在可以走进他的屏保：“日月潭”已经变成一个在浏览器中运行的开放世界多人游戏。游戏里有汽车、船只、实时天气、配音、支线任务、电台，以及一个装有 9 个应用的手机；他说这是用 gpt-6.3 astra 制作的。[原帖](https://x.com/ryolu_/status/2134499713105920390)

### Garry Tan, Y Combinator President and CEO

Y Combinator 总裁兼 CEO Garry Tan 警告，“如果 singularity 在封闭环境中发生，将是一件非常糟糕的事”。在另一条帖子中，他设想如果创始人和科学家能够使用 Model 7，世界会变得多么令人振奋。[第一条](https://x.com/garrytan/status/2134507027468845080) [第二条](https://x.com/garrytan/status/2134474546413744295)

### Nikunj Kothari, FPV Ventures partner

FPV Ventures 合伙人 Nikunj Kothari 曾在 Meter、Opendoor 和 Atlassian 担任早期员工。他表示，恐惧和自负让很多人没有深入学习 AI；在 CommunionIndia 的交流中，他发现即使有人用过 ChatGPT 或 Claude，也往往只是浅尝辄止。他的建议是大量使用这些工具，让模型继续深入挖掘，用示例说明想要的结果，不要把 AI 只当作 copilot，而要把它当作 supervisor，并持续推动它更主动。

谈到 AI 时代的育儿，他说现场观众更关心如何为孩子做准备，而不是如何把 AI 引入工作。作为孩子都不到 5 岁的父亲，他建议教孩子热爱学习、保持好奇，和他们一起学习，并鼓励他们的好奇心与抱负；他还提到一个家庭有个很好的晚餐习惯：每位家庭成员要教大家一件事，并列出当天向 ChatGPT 提出的问题。[原帖](https://x.com/nikunj/status/2134288652058382737)

### Dan Shipper, Every CEO

Every CEO Dan Shipper 尖锐批评了一种说法：一家公司造出强大的技术后，声称只有自己值得信任、可以掌控它。他认为这种立场在道德上站不住脚，也同时巩固了公司的商业地位；真正前后一致的道德立场，是像审视他人一样审视自己并施加同样的控制，或者让经过验证的开发者以同等水平使用这项技术。他的结论是：如果利用人类知识的全部总和造出一样东西，就不能只把它留给自己，还称之为道德。[原帖](https://x.com/danshipper/status/2134325134206833023)

## Podcast

### [Unsupervised Learning: Ep 100: The State of Compute With Sail CEO Neil Movva](https://www.youtube.com/@RedpointAI)

**核心要点：** 算力不是一个统一市场，而是由许多不同市场组成；最有利的位置是调动不同的 megawatts、芯片和使用方式，而不是在每兆瓦收入上追赶前沿实验室。

Sail CEO Neil Movva 的公司是 Redpoint 投资组合企业。他谈到大型数据中心面临的阻力、新容量价格持续上涨，以及 NVIDIA 把相当一部分供给，可能接近一半，分配给长尾客户的决定。这种长尾分配催生了大量小型 neocloud，不过 Movva 预计，压力之后会推动更多供给重新流向大型实验室。他预测到 2028 年，多数 inference 将运行在非 NVIDIA 芯片上，而 training 仍会留在 NVIDIA，因为模型训练结果非成即败，切换风险很难衡量或投保。

在可靠性方面，Movva 表示 GPU 是一类全新且条件更苛刻的算力：五年内单机架功率密度提升约 10 倍，从每机架约 20 千瓦升至 Rubin 系统的 200 千瓦，NVIDIA 也把液冷推向主流。这使可靠的分布式系统成为资深工程师最后的重要阵地，因为可靠性测试成本很高，随机故障往往只在大规模运行时才会显现。他对算力很快成为可自由交易的流动性商品持怀疑态度：集群规模存在非线性，实物交割不便，而 99.9% 的正常运行时间 SLA 也可能掩盖巨大差异，例如每分钟中断一秒，与每年停机一天，完全是两回事。

Movva 也改变了对 scale-up 网络的看法。Sail 原本假设世界会走向全异步，现在则会服务不同范围的延迟需求，先按客户当前的状态提供支持，再逐步引导他们转向 async，低延迟服务只是 10% 的对冲。他还认为模型市场不会形成垄断，并引用 OpenRouter 的 State of AI 报告指出，开源模型占据大部分 token 流量，而前沿模型拿走大部分收入。他估计模型的可用寿命只有约两到三个月，因此 post-training 会变成一场持续奔跑；他的应对方式是抓住供给侧，把效率当作第一原则：“效率就是道德上的善。我们就是效率公司。”

## Blog

通过验证的 feed 中没有新的合格博客文章。

Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders
