[English](../../en/daily/ai-digest-2026-12-08-Tue.md) | [中文](./ai-digest-2026-12-08-Tue.md) | [双语](../../bilingual/daily/ai-digest-2026-12-08-Tue.md)

---

# AI Builders Digest

## 导读

上下文正在成为企业 agent 的控制面。Box CEO Aaron Levie 认为，能否获得正确信息，将决定企业能不能真正从 AI 获得杠杆，因为 agent 需要以机器速度和近乎无限的规模获取正确数据。这让知识管理从一项收益有限、维护繁重的 IT 杂务，变成关键基础设施。反过来，过时或错误的上下文，也会以同样规模制造失败。

Agent 时代正在把职场分成两种情绪现实。Peter Yang 转述了 Spawn 的说法：agent 现在能完成大约一千人份的工作，因此公司“never hire a thousand people”。fpvventures 的 partner Nikunj Kothari 描述了两种人：一种是把多年时间投入 coding 或数学、如今感到失去位置的匠人，另一种是凭借分销、销售或行动力，突然能构建软件、店铺和教学工具的非专家。他的结论不是赢家通吃，而是“us AND AI”。

创意软件正在从空白页生成转向素材重组。Google Labs VP Josh Woodward 强调，Pillowfort 的 Remix 既能从零开始，也能拿一个示例改造成新东西；Pomelli 则把小企业已有的照片和手机片段变成带品牌风格的竖屏视频。Google Labs 官方账号补充说，Pomelli 现在支持多场景宣传视频、精彩集锦和实操产品演示。两个产品依赖的都是用户已有的素材，或者一个可以拿来 remix 的示例。

Physical AI 正在通过更好的示范数据变得实用，而不是靠遥操作农场。Multiply Labs 联合创始人兼 CEO Fred Parietti 说，现代机器人已经转向固定摄像头或可穿戴摄像头，因为这样不会打扰科学家，也更容易扩展。每个任务所需的示范从大约 100 到 1,000 次，降到了 1 到 10 次，这让即使是稀有、昂贵的患者细胞，也能用来训练机器人。

在生物制造里，自动化的价值不只是节省人力，更在于无菌和可重复。一个 CAR T 批次可能要在两周内完成 5,000 到 6,000 个任务，而一个游离的细菌就能毁掉整批产品。因此，Multiply Labs 不去重新设计生物流程，而是自动化一个固定的、已获 FDA 批准的流程，通过复制 incubator 等瓶颈模块来获得并行吞吐，并把人员挡在洁净室之外。

剩下的瓶颈是制度，不是技术。Parietti 认为，FDA 以数据为导向，历史上也支持自动化，而设施团队和项目负责人更倾向于沿用自己熟悉的流程。他说，一套系统一年可以生产 2,000 到 5,000 个疗程，但全世界每年制造的 CAR T 剂量不到 20,000 个。这个差距提醒人们，更好的工厂不会自动规模化，除非 C-suite 改变采用它们的激励。

## X / Twitter

### Swyx

Swyx 的 bio 列出了他与 smol.ai、Cognition、Temporal、AI Engineer 和 Latent Space 的关联。他指出，Codex 某天突然不再公布每日增长数据，却没有人抱怨，也没有人想念这些数字。他拿这一点与 Antigravity 已报告的 500 万用户作对比，并说 Codex 在 5 月就达到过这个水平。[原文](https://x.com/swyx/status/2130149628951793938)

### Josh Woodward

Google Labs VP Josh Woodward 强调，Pillowfort 的 Remix 让用户可以从空白画布开始，也可以拿一个示例改造成新东西，包括 meme、视频和游戏。他还把 Pomelli 介绍为小企业工具，能把已有照片和手机片段变成竖屏宣传视频、精彩集锦和循环片段，并使用品牌自己的颜色和字体。Google Labs 官方账号补充说，Pomelli 现在支持多场景宣传视频、精彩集锦和实操产品演示。[Pillowfort 帖](https://x.com/joshwoodward/status/2130138895178506438) [Pomelli 帖](https://x.com/joshwoodward/status/2130022205451026576) [Google Labs 帖](https://x.com/GoogleLabs/status/2129999575306187070)

### Peter Yang

Peter Yang 写实用的 AI 教程和访谈。他转述了 Spawn 的一条说法：公司“never hire a thousand people”，因为 agent 现在能完成大约一千人份的工作。被引用的 Spawn 帖子说，它在 2024 年提出的观点没有变化，即一家公司可以用不到 20 人完成 IPO，而现在这可能意味着团队还要更小。[原文](https://x.com/petergyang/status/2130105107627102466)

### Amjad Masad

Replit CEO Amjad Masad 回顾说，1956 年 AI 成为一个领域，那年第一个主要应用就是自动定理证明器。他指出，Bertrand Russell 很喜欢它，并预测“everything in deductive logic can be done by a machine”，然后补了一句：“It only took 70 years。”[原文](https://x.com/amasad/status/2129955003079250084)

### Guillermo Rauch

Vercel CEO Guillermo Rauch 说，他本来想发布一份“request for startups”，寻找能构建自主公司的 agent，但后来判断这类公司已经出现了。他还说，Vercel Sandbox 现在能以 120fps 流式运行 VTA6，而且 Vercel 每三个月新增的 deployment 数量，已经超过它前 10 年的总和。[自主公司帖](https://x.com/rauchg/status/2130009338416951585) [Sandbox 帖](https://x.com/rauchg/status/2130002505111400901) [Deployment 帖](https://x.com/rauchg/status/2129983256737259716)

### Aaron Levie

Box CEO Aaron Levie 认为，上下文对 agent 来说就是一切，并将决定企业能否真正从 AI 获得杠杆。他写道，人需要获得正确数据才能高效工作，而 agent 对正确数据的需求要“100X more”。知识管理过去是一项不受重视、收益有限的类别，因为信息过时会把收益限制在每天可能节省一小时；agent 改变了这个算式，因为它们能以机器速度和近乎无限的规模读取、处理信息，杠杆更大，错误上下文造成的灾难也更大。机会属于那些能组织、治理并连接企业内人员与 agent 信息的公司。[原文](https://x.com/levie/status/2130181274728046692)

### Ryo Lu

Designer Ryo Lu 的 bio 列出了 Cursor、Notion 和 Stripe。他宣布 ryOS 已在 App Store 上线，其高密度 UI 是为手机设计的。他说它适用于 iPhone、iPad 和 iPhone Duo。[ryOS 帖](https://x.com/ryolu_/status/2129983077518922230) [设备帖](https://x.com/ryolu_/status/2129983303457579247)

### Nikunj Kothari

fpvventures 的 partner Nikunj Kothari 把 AI 带来的变化形容为“two wolves”：一边是把多年时间投入到一门手艺的人，如今感到无力；另一边是拥有分销、销售或行动力的人，突然能构建以前做不到的东西。他举了这些例子：程序员失去手写代码的欲望，数学家在一个又一个实验被 AI 攻克时感到失落，一名外科医生构建了端到端软件，一位朋友的祖母通过 Muse 开起了店铺。他没有宣布谁赢，而是认为抽象层会继续上升，未来是“us AND AI”。[原文](https://x.com/nikunj/status/2130134221817802837)

## Podcast

### [Latent Space：为一位患者打造工厂，Fred Parietti, Multiply Labs](https://www.youtube.com/watch?v=Ra9R_egIXLQ)

**核心观点：** 先进生物疗法卡在昂贵、依赖人力的制造瓶颈里，physical AI 只有在保留已批准生物流程的同时把人移出洁净室，才能真正释放规模。

Multiply Labs 联合创始人兼 CEO Fred Parietti 制造的机器人，服务于药物发现之后的环节：为患者生产无菌、受 FDA 监管的疗法。一个 CAR T 疗程可能要在两周内完成 5,000 到 6,000 个任务。一个游离的细菌就能毁掉整批产品，而由于流程在生物学上是固定的，工程师不能随便重新设计它。Parietti 的原则很直接：“Never mess with biology。”他的机器人选择复现现有流程，用可互换模块和软件层，让生物流程保持已批准的样子。

最引人注目的技术转变，是机器人如何学习。遥操作的信息很丰富，但成本高、笨拙，而且在不破坏示范数据的前提下几乎无法在洁净室里规模化。Parietti 说，前沿已经转向固定摄像头或可穿戴摄像头，因为这样不会打扰科学家。每个任务所需的数据，从大约 100 到 1,000 次示范，降到只要 1 到 10 次，这对来自患者的材料尤其重要。他认为硬件未来会是混合形态：大约 75% 是追求吞吐的专用机器人，25% 是用于灵活装卸的通用轮式 humanoid。

经济账同样具体。一套 Multiply Labs 系统根据流程不同，一年可以生产 2,000 到 5,000 个疗程，并通过并行 incubator 和机械臂同时处理多名患者。但全世界每年制造的 CAR T 剂量不到 20,000 个，大约相当于 Ferrari 一年的汽车产量。每位患者的制造成本可以达到 10 万到 30 万美元，而疗法售价可以达到 40 万到 50 万美元。自动化通过减少污染、提高吞吐，并把洁净室里所需的人减少到室外的监督者，改变了这个算式。

在 Parietti 看来，瓶颈已经不再是科学。他说，FDA 以数据为导向，历史上也支持自动化，证明与人工流程的统计等效性已经成为熟悉的工作。阻力来自设施团队和项目负责人，他们更愿意沿用自己熟悉的流程。因此，采用自动化需要 C-suite 施压，并制定新的设施爬坡策略，而不是和监管机构对抗。他对时机判断的经验很直接：“The only way I think to time it is to be ahead of time, and then to not die for long enough。”

## Blog

本次验证的博客 feed 中没有新的合格内容。

Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders
