[English](../../en/daily/ai-digest-2026-12-28-Mon.md) | [中文](./ai-digest-2026-12-28-Mon.md) | [双语](../../bilingual/daily/ai-digest-2026-12-28-Mon.md)

---

# AI Builders Digest

## 导读

Agent 脚手架的有效期正在迅速缩短。Box CEO Aaron Levie 把这称为 agent 的 bitter lesson：模型进步可能每 3 到 6 个月就让原有约束或变通方案失效，因此 agent 架构必须发生根本变化，僵化的设计反而会成为负担。他建议团队保持架构灵活，不要对过去的方案产生执念，并把目标从严格限制 agent 转向在安全前提下扩大其能力边界。

尽管政治环境和需求预期存在不确定性，算力供给依然偏紧。Sail CEO Neil Movva 表示，新数据中心的审批正在变难，靠近人口密集区的大型设施尤其如此，这推动行业转向模块化项目以及电力更充足的地区。即便某类客户消失看似削去了约 20% 的 NVIDIA 芯片需求，他说新签三年期数据中心的报价并未下降，价格仍在继续上涨。

NVIDIA 对长尾 neocloud 的支持只是一段有限缓冲期，而非永久护城河。Movva 表示，NVIDIA 有意把相当一部分供给分给规模较小的云厂商，以维持生态多样性，也为 AMD、Intel、Trainium、TPU 和其他挑战者争取成熟时间。他预计到 2028 年，非 NVIDIA 芯片将承担大部分 inference 负载；训练则仍会留在 NVIDIA，因为训练失败是二元结果，很难衡量回报，也很难投保。

训练、post-training 和 inference 不会遵循同一套经济逻辑。Movva 认为 NVIDIA 在训练端仍会保持强势领先，但 inference 会被拆解到多种芯片组合中，这些芯片分别在 FLOPS、显存带宽或 scale-up 网络上占优。他还警告，post-training as a service 是一台停不下来的跑步机：企业应预期模型的有效期只有大约两到三个月，而许多企业既缺乏跟上节奏的专业能力，也缺乏合适的数据。

可靠性和功率密度已经成为一线约束。Movva 指出，机架功率已从五年前约 20 千瓦升至新一代 Rubin 系统的约 200 千瓦，使液冷和故障处理成为核心问题。由于分布式 GPU 系统很难验证，而且故障率高于 CPU，拥有生产环境经验的资深工程师依然非常宝贵；他预计形式化验证会变得更像测试覆盖率这样的工程指标。

简单、与具体工作流高度匹配的系统，正在胜过泛化抽象。Peter Yang 认为 Claude Projects 很适合并行开发多个功能的 app 和游戏，却不太适合需要围绕单一线索深入展开的知识工作；Swyx 则指出，Hacker News 仍靠一套十年前的单机架构承担每天 7000 万次来自人类和 agent 的访问。算力市场也受类似约束：Movva 认为 GPU 无法像大宗商品那样标准化，因为可连续使用的集群规模会带来非线性价值，SLA 质量也很难标准化；他引用的 OpenRouter 数据显示，开源模型拿下了约 70% 的 token 流量，但前沿实验室仍获得 70% 的收入。

## X / Twitter

### Swyx

在一则引用帖中，Swyx 指出，Hacker News 的单机架构十年来几乎没有变化，如今每天仍要处理来自人类和 agent 的 7000 万次访问。他提到，这套系统采用 Intel Xeon E5-2637 v4 CPU，运行 FreeBSD/SMP，配置为 2 路、每路 4 核、每核 2 个硬件线程，数据盘使用镜像 SSD，日志盘使用镜像机械硬盘。

[来源](https://x.com/swyx/status/2137315027711643712)

### Peter Yang

Peter Yang 认为，Claude Projects 很适合开发多个功能的 app 和游戏，因为它允许同时推进多项功能；但在知识工作上，他往往希望围绕一个主题深入展开，因此对 Projects 的体验并不满意。他还批评 Reddit 上那些声称 AI 做不出任何好东西的游戏玩家，认为这种否定态度近乎卢德主义。

[来源 1](https://x.com/petergyang/status/2137393998381953215) | [来源 2](https://x.com/petergyang/status/2137339572547883505)

### Box CEO Aaron Levie

Box CEO Aaron Levie 认为，agent 的 bitter lesson 确实存在：为了让 agent 发挥作用而搭建的 agent 脚手架，其半衰期之短在科技行业前所未见。随着模型能力提升，许多旧有约束会迅速失去意义，因此 agent 架构可能每 3 到 6 个月就要发生根本变化。他建议团队转向扩展 agent 能安全完成的任务，而不是过度限制；一旦模型让某些设计变得多余，就应果断放弃，不要对投入了数个季度甚至数年的旧方案产生感情。

[来源](https://x.com/levie/status/2137398295471509893)

## Podcast

### Unsupervised Learning: Ep 100: The State of Compute With Sail CEO Neil Movva

**核心要点：** AI 算力的下一阶段属于那些能把受限电力、异构芯片和不够可靠的基础设施转化为低成本 token 的运营者，而不是最擅长提高每兆瓦收入的公司。

Sail CEO Neil Movva 所在的公司专注于效率和分布式算力，他认为算力市场远没有外界想象的那样大宗商品化。数据中心审批日益困难，靠近人口密集区的大型项目尤其难落地，因此开发方正转向模块化站点和电力更丰富的地区。即便某类客户消失看似削去了约 20% 的 NVIDIA 芯片需求，Movva 说新签三年期数据中心合同的报价仍未下降，价格甚至还在上涨。更重要的市场信号是，NVIDIA 选择把大量供给分配给小型 neocloud，以维持生态多样性，也为 AMD、Intel、Trainium、TPU 等替代芯片争取成熟时间。

这种多元化对 inference 影响最大。Movva 预计，到 2028 年，非 NVIDIA 芯片将承担大部分 inference 负载，因为 inference 可以拆解给在 FLOPS、显存带宽或 scale-up 网络上各有所长的专用芯片。训练则不同：他认为 NVIDIA 的性能优势和文化惯性都会延续，因为一次训练失败是二元结果，很难按 ROI 衡量，也很难投保。他还把 post-training as a service 比作一台停不下来的跑步机，提醒企业模型的有效期通常只有约两到三个月。

真正的运营瓶颈是可靠性。机架功率已从五年前约 20 千瓦升至新一代 Rubin 系统的约 200 千瓦，使液冷和故障处理成为核心问题。Movva 表示，可靠的分布式系统仍然难以验证，因此有生产环境实战经验的资深工程师依然关键，他也预计形式化验证会变得更系统化。算力交易市场同样远未成熟，因为可连续使用的集群规模会带来非线性价值，SLA 质量也很难标准化。

他的策略紧跟经济规律，而不是新闻标题。他引用 OpenRouter 的数据称，开源模型如今占到约 70% 的 token 流量，而前沿实验室仍拿到 70% 的收入，因此 Sail 的竞争方式是买入便宜的长尾供给，并按 token 出售，而不是按独占 GPU 容量收费。他说：“效率是道德上的善。我们就是一家追求效率的公司。我们不会让 GPU 白白浪费。”

[节目链接](https://www.youtube.com/@RedpointAI)

## Blog

经校验的博客 feed 中没有新的符合收录条件的内容。

Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders
