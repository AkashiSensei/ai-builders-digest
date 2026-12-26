[English](../../en/daily/ai-digest-2026-12-26-Sat.md) | [中文](./ai-digest-2026-12-26-Sat.md) | [双语](../../bilingual/daily/ai-digest-2026-12-26-Sat.md)

---

# AI Builders Digest

## 导读

**99/1 的加速分化。** No Priors 主持人 Sarah 和 Elad 预测会出现一次社会分层：99% 的人会觉得 AI 有用，但生活不会发生根本改变；另外 1% 则会沿着指数曲线加速，把其他人远远甩开。Sarah 提醒，充分发挥杠杆的人与普通用户之间的差距只会越来越大；两人都认为，现有大公司和创业公司也会出现同样的 99/1 分化。（[No Priors](https://www.youtube.com/watch?v=mWmSEsssR9Y)）

**RSI 需要更严格的定义。** Elad 认为，行业目前只具备很弱的递归自我改进能力：大约 90% 的代码由 AI 编写，很多实验也由 AI 提出。他借用 Databricks 的 Ali 提出的四项标准，认为真正的 RSI 必须做到每次运行使用更少算力、缩短构建时间、提高准确率，并且能够稳定重复。如果每一轮都要消耗 5 倍算力、花上 10 倍时间，那“就太慢了”。他把数学视为最近最明显的跃迁：曾经连加法都会出错的模型，如今已经能证明人类迄今未能证明的定理。（[No Priors](https://www.youtube.com/watch?v=mWmSEsssR9Y)）

**生物学撞上监管瓶颈。** Elad 设想，如果单个模型就能同时预测分子结合、毒性、吸收和代谢，就能解锁海量候选分子。他提到一位名叫 Sid 的人，把自己的影像、基因组和诊断数据上传到模型中，用来设计治疗；他还指出，中国的供应商现在只要收到分子图片，几周内就能寄出高纯度化合物。他说，传统药企主要靠监管壁垒和长达 15 年的临床试验获得保护；十年后，最大的生物医药公司将是垂直整合的 AI 公司，而 biohacking 和 peptides 会更早带来现实影响。（[No Priors](https://www.youtube.com/watch?v=mWmSEsssR9Y)）

**机器人和硬件走出 demo 阶段。** Sarah 说，真正规模化的机器人部署只是在过去六个月才出现，目前仍有关于灵巧操作和端侧算力的开放问题；她预计人们会很快习以为常，就像自动驾驶汽车一样。Elad 提到 Claude 在 30 分钟内自学操作一只机械臂，Sarah 则描述了零样本 prompt 在没有任何 CAD 经验的情况下生成可 3D 打印的 CAD 设计。Elad 预计，硬件瓶颈会催生新的供应链。（[No Priors](https://www.youtube.com/watch?v=mWmSEsssR9Y)）

**Agent 团队与“谁来监督监督者”的问题。** Elad 认为，下一个转变是 agent swarm，不过他更愿意称之为“agent teams”或“agent departments”，因为“swarm 要来找你了”听起来像威胁。Sarah 警告，模型现在已经能以“swarm 速度，而不是团队速度”寻找漏洞，这会迫使企业进行大规模的 DevSecOps 升级；同时，监督 agent 团队还会带来“谁来监督监督者”的问题。Garry Tan 提出了一个简单的 agent swarm 自评 prompt：从 1 到 10 打分，10 分代表世界上最好、最快的创业公司，0 分代表拥有数万名员工却什么都做不好的官僚大厂，然后追问为什么不是 10 分、还能怎么改；他补充说，“只要 prompt 用得对，agent swarm 确实能自我修复”。Peter Yang 从 35 条 Claude Code 技巧中得到的体会也很接近：验证工作，并清楚定义什么才算“完成”。（[No Priors](https://www.youtube.com/watch?v=mWmSEsssR9Y)，[Garry Tan](https://x.com/garrytan/status/2136540370943246390)，[Garry Tan](https://x.com/garrytan/status/2136540637625475343)，[Peter Yang](https://x.com/petergyang/status/2136628100087882236)）

**构建产品的门槛继续下降。** Anthropic 的 Boris Cherny 说，现在构建东西从未如此容易，包括那些人们一直想要的小工具。Peter Yang 分享了一个用 LLM 整理 iPhone 相册的简单方法，并下定决心只持续打磨少数几个项目，而不是启动 50 多个生命周期很短的一次性项目。Zara Zhang 展示了三个用 Pomelo 快速完成的重设计；OpenAI 的 Thibault Sottiaux 则发布了一条简短的状态更新：“大部分已经生效。第二次重置将在明天太平洋时间下午 4 点前上线。”（[Boris Cherny](https://x.com/bcherny/status/2136513920458514691)，[Peter Yang](https://x.com/petergyang/status/2136588060007833946)，[Peter Yang](https://x.com/petergyang/status/2136690975393407070)，[Zara Zhang](https://x.com/zarazhangrui/status/2136569067909869642)，[Zara Zhang](https://x.com/zarazhangrui/status/2136570383969173978)，[Zara Zhang](https://x.com/zarazhangrui/status/2136572171413786818)，[Thibault Sottiaux](https://x.com/thsottiaux/status/2136595292728484104)）

## X / Twitter

### Anthropic 的 Boris Cherny

Anthropic 的 Boris Cherny 负责 Claude 相关工作。他说，现在做东西从来没有这么容易过，那些“你一直希望存在的小东西”都可以被做出来。（[来源](https://x.com/bcherny/status/2136513920458514691)）

### OpenAI 的 Thibault Sottiaux

OpenAI 的 Thibault Sottiaux 负责 Codex 和 ChatGPT 相关工作。他发布了一条简短的状态更新：“大部分已经生效。第二次重置将在明天太平洋时间下午 4 点前上线。”最后他祝大家节日快乐。（[来源](https://x.com/thsottiaux/status/2136595292728484104)）

### Peter Yang

Peter Yang 为忙碌的人制作实用的 AI 教程和访谈。他说，自己免费 Claude Code 视频课程中的 35 条技巧里，最重要的体会是验证工作，并清楚定义什么才算“完成”，因为这两步能让你避免无休止地写 prompt。他还定了一个新年目标：持续打磨少数几个项目，而不是启动 50 多个生命周期很短的一次性项目；他建议所有深度拥抱 agent 的人都这样做。另外，他分享了一个用 LLM 整理 iPhone 相册的方法：用数据线把手机连接到笔记本电脑，保持解锁，然后粘贴 prompt。（[来源](https://x.com/petergyang/status/2136628100087882236)，[来源](https://x.com/petergyang/status/2136690975393407070)，[来源](https://x.com/petergyang/status/2136588060007833946)）

### Y Combinator 总裁兼 CEO Garry Tan

Y Combinator 总裁兼 CEO Garry Tan 分享了一个用于审查 agent swarm 的简单 prompt：让 swarm 从 1 到 10 打分，10 分代表世界上最好、最快的创业公司，0 分代表“拥有数万名员工却什么都做不好的官僚大厂”，然后追问为什么不是 10 分、还能怎么改进。他随后补充说：“只要 prompt 用得对，agent swarm 确实能自我修复。”（[来源](https://x.com/garrytan/status/2136540370943246390)，[来源](https://x.com/garrytan/status/2136540637625475343)）

### Zara Zhang

Zara Zhang 分享了一组用 Pomelo 快速完成的重设计：她形容其中一个“干净多了”，另一个是一次“快速焕新”，第三个则是快速的圣诞改版。（[来源](https://x.com/zarazhangrui/status/2136569067909869642)，[来源](https://x.com/zarazhangrui/status/2136570383969173978)，[来源](https://x.com/zarazhangrui/status/2136572171413786818)）

## Podcast

### [What's Next in AI for 2027? RSI, Biology, Robotics &amp; Cybersecurity](https://www.youtube.com/watch?v=mWmSEsssR9Y)

**核心观点：** 2027 年的加速会很不均衡：递归自我改进仍然很弱，agent team 会成为焦点，生物学和机器人会快速推进，但大多数人在一开始几乎感受不到变化。

No Priors 主持人 Sarah 和 Elad 认为，目前的递归自我改进还只停留在很弱的阶段：大约 90% 的代码由 AI 编写，很多实验也由 AI 提出。Elad 借用 Databricks 的 Ali 提出的更严格标准：真正的 RSI 必须让每次模型运行消耗更少算力、缩短构建时间、提高准确率，并且能够稳定重复。如果每一轮都要消耗 5 倍算力、花上 10 倍时间，“那就太慢了”。曾经连加法都会出错的模型，如今已经能证明人类迄今未能证明的定理。

Elad 预测会出现一次社会分层：99% 的人会觉得 AI 有用，但生活不会因此发生根本改变；另外 1% 则会沿着指数曲线加速，远远甩开其他人。Sarah 说，充分发挥杠杆的人与普通用户之间的差距只会越来越大：“AI 是个体力量的胜利，但前提是每个人必须主动选择加入。”两人都认为，现有大公司和创业公司也会出现同样的 99/1 分化。

生物学最清楚地暴露了模型能力与制度速度之间的错配。Elad 设想，如果单个模型就能同时预测分子结合、毒性、吸收和代谢，就能解锁海量候选分子。他提到一位名叫 Sid 的人，把自己的影像、基因组和诊断数据上传到模型中，用来设计治疗；他还指出，中国的供应商现在只要收到分子图片，几周内就能寄出高纯度化合物。他说，传统药企靠监管壁垒和长达 15 年的临床试验获得保护；十年后，最大的生物医药公司将是垂直整合的 AI 公司，而 biohacking 和 peptides 会更早带来现实影响。

机器人和硬件正在走出 demo 阶段。Sarah 说，真正规模化的机器人部署只是在过去六个月才出现，目前仍有关于灵巧操作和端侧算力的开放问题；她预计人们会很快习以为常，就像自动驾驶汽车一样。Elad 提到 Claude 在 30 分钟内学会操作一只机械臂，Sarah 则描述了零样本 prompt 在没有任何 CAD 经验的情况下生成可 3D 打印的 CAD 设计。Elad 预计，硬件瓶颈会催生新的供应链。

Elad 认为，下一个转变是 agent swarm，不过他更愿意称之为“agent teams”或“agent departments”，因为“swarm 要来找你了”听起来像威胁。Sarah 警告，模型现在已经能以“swarm 速度，而不是团队速度”寻找漏洞，这会迫使企业进行大规模的 DevSecOps 升级；而且监督 agent 团队还会带来“谁来监督监督者”的问题。Elad 希望接下来的一两年只是“稍微有些颠簸”，并依靠持续监控和内部护栏撑过去。（[来源](https://www.youtube.com/watch?v=mWmSEsssR9Y)）

## Blog

通过验证的 feed 中没有新的符合条件的博客文章。

Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders
