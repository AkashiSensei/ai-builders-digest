[English](../../en/daily/ai-digest-2026-11-30-Mon.md) | [中文](./ai-digest-2026-11-30-Mon.md) | [双语](../../bilingual/daily/ai-digest-2026-11-30-Mon.md)

---

# AI Builders Digest

## 导读

**物理世界中的智能是缺失的另一半。** Arda 联合创始人兼 CEO Bob McGrew 认为，只靠数字世界的进步无法带来超级智能，因为数字进展几乎没有改变现实世界。第一次坐 Waymo 会觉得惊艳，但它并没有改变汽车，也没有改变交通；如果 AI 不能作用于工厂、材料和基础设施，它仍然被困在数据中心里。[No Priors](https://www.youtube.com/watch?v=_wLzJINt9iQ)

**硬起飞模型并不成立。** McGrew 不认同“自动化研究人员会创造无限自我改进循环”的观点。研究人员不是瓶颈，GPU、实验和物理产能才是，因此自动研究可能只是一次大幅提速，而不是递归起飞。[No Priors](https://www.youtube.com/watch?v=_wLzJINt9iQ)

**生产级 agent 主要是集成工作。** Box CEO Aaron Levie 认为，编程之外的长时运行 agent 很难设置后就不管，因为集成、升级、eval、context rot 和人工决策都要针对每个用例逐一解决。他预计会出现面向具体领域的平台，并带来大量 forward-deployed engineering 工作。[Post](https://x.com/levie/status/2127123010494865813)

**稀缺的人类能力正在转移。** Vercel CEO Guillermo Rauch 认为，随着 agentic AI 进步，传统解谜式能力正在商品化，新的优势在于像配置资本一样配置 token，并分发所创造的价值。Peter Yang 发布实用 AI 教程和访谈，他补充说，新闻和技巧可以交给 agent 阅读，而个人化、坦诚的文章仍然能获得人的关注和回复。[Rauch post](https://x.com/rauchg/status/2127185069630713936) [Yang post](https://x.com/petergyang/status/2127235086038995064)

**AI 可以加速科学，但未必能拓展科学。** Replit CEO Amjad Masad 认为，前沿模型非常擅长跨领域搜索并重组已有的人类知识。他担心，重组低垂果实与质疑基本前提是不同的事，机器驱动的高速推进可能让科学困在局部最优，同时削弱人类进行根本性发现的能力。[Post](https://x.com/amasad/status/2127126504438214988)

**agent 基础设施和市场叙事都是现实约束。** Y Combinator 总裁兼 CEO Garry Tan 称赞 Gemini 模型训练团队，并称 Neon 很特别；随后他表示，把 agent swarm 切换到 Neon 后，即使使用企业 key 也遇到了 rate limit。Swyx 的 bio 列出与 smol.ai、Cognition、Temporal、AI Engineer 和 Latent Space 的关联，他反对“过去预测未来”的图表，同时承认“the street”过于悲观。[Neon post](https://x.com/garrytan/status/2127257333114036375) [Praise post](https://x.com/garrytan/status/2127259402340389114) [Swyx post](https://x.com/swyx/status/2127281826184265814)

## X / Twitter

### Swyx

Swyx 的 bio 列出与 smol.ai、Cognition、Temporal、AI Engineer 和 Latent Space 的关联。他反对“过去预测未来”的图表，同时保持自己支持 AI 的立场。他承认“the street”过于悲观，但称这类图表幼稚且无知，并认为财务分析需要真正做数学，而不是外推曲线。[Post](https://x.com/swyx/status/2127281826184265814)

### Peter Yang

Peter Yang 面向忙碌人群发布实用 AI 教程和访谈。他认为，纯粹的新闻、建议和技巧更适合交给 agent 阅读。他自己仍然愿意读的是能带来情绪反应的个人化、坦诚文章，并指出这类内容往往能收到最多邮件回复。[Post](https://x.com/petergyang/status/2127235086038995064)

### Amjad Masad

Replit CEO Amjad Masad 认为，前沿模型非常擅长搜索并重组已有的人类知识，而且能跨越彼此割裂的领域，这可能让 AI 成为科学的重要加速器。但他区分了搜索一个概念空间与拓展这个空间或质疑其基本前提，并警告说，如果机器摘走低垂果实，人类科学家可能更难竞争，根本性发现的能力也可能萎缩。[Post](https://x.com/amasad/status/2127126504438214988)

### Guillermo Rauch

Vercel CEO Guillermo Rauch 认为，曾经在科学和工程领域带来溢价的解谜和逻辑能力，正随着 agentic AI 进步而商品化。他写道，现在的杠杆在于像配置资本一样配置 token，并分发所创造的价值。他还表示，uisdk 带来的涌现创造力超过了他的预期。[Post](https://x.com/rauchg/status/2127185069630713936) | [uisdk post](https://x.com/rauchg/status/2127116788391616847)

### Aaron Levie

Box CEO Aaron Levie 认为，编程之外的长时运行 agent 很难设置后就不管。集成、升级、eval、context rot 和 human-in-the-loop 决策都需要针对每个用例认真处理，即使模型继续进步，一些问题仍然是非确定性系统固有的。他预计会出现面向 agent swarm 和后台 agent 的跨领域平台，这需要很深的垂直行业能力，也会带来大量 forward-deployed engineering 工作。[Post](https://x.com/levie/status/2127123010494865813)

### Garry Tan

Y Combinator 总裁兼 CEO Garry Tan 称赞 Gemini 模型训练团队，并称 Neon 很特别。随后他表示，把 agent swarm 切换到 Neon 后，即使使用企业 key 也遇到了 rate limit，这凸显了 agent 密集型系统面临的实际约束。[Praise post](https://x.com/garrytan/status/2127259402340389114) | [Neon post](https://x.com/garrytan/status/2127257333114036375)

## Podcast

### No Priors: Superintelligence Needs the Physical World with CEO and Co-Founder of Arda Bob McGrew

**核心结论：** 超级智能不会只靠更强的思考能力到来，它需要能够改变物理世界的机器。

Arda 联合创始人兼 CEO、OpenAI 前首席研究官 Bob McGrew 从一个简单的观察出发：数字 AI 已经大幅进步，但我们周围的物理世界看起来并没有太大变化。即使是自动驾驶的 Waymo，也仍然是一辆堵在同样交通里的汽车。他的结论很直接：“如果物理世界没有发生变化，我们实际上无法走到超级智能。”

McGrew 也不认同常见的硬起飞叙事。自动化研究人员听起来应该会触发失控的递归自我改进，但研究人员并不是瓶颈。实验、GPU，以及运行和连接算力的物理能力才是。自动化可能让 GPU 利用率更接近最优，但那是一次很大的阶段性加速，不是无限循环。

Arda 的目标是让物理进步变慢的制造环节。McGrew 指出，像 iPhone 这样的产品每年大约有 75% 的零件发生变化，而自动化仍然依赖定制的机器，重建成本很高。他希望系统能够接收产品设计，并在大约七天内设计或重新配置自动化产线，接近重新培训一名人类工人的速度。

形态并不像问题暗示的那样需要人形机器人。在封闭世界的装配线上，两条机械臂加一个摄像头可能就够了，有时一条机械臂也足够；更难的功课是把前沿模型当作编排器，去调用专用工具、运动规划和 CAD 检查。McGrew 更宏大的设想不是一支完全相同的人形机器人军队，而是大量不同的感知和操作系统的组合，包括无人机、四足机器人，以及制造其他机器的机器，让智能走出数据中心，并最终走向星际。

[收听本期节目](https://www.youtube.com/watch?v=_wLzJINt9iQ)

## Blog

本次经过验证的博客 feed 中没有新的合格条目。

Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders
