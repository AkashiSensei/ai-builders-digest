[English](../../en/daily/ai-digest-2026-12-31-Thu.md) | [中文](./ai-digest-2026-12-31-Thu.md) | [双语](../../bilingual/daily/ai-digest-2026-12-31-Thu.md)

---

# AI Builders Digest

## 导读

AI builder 对产品品质的判断，正在从单纯追求模型能力转向更完整的体验。Peter Yang 认为，大多数人更喜欢智力够用、个性出色的 AI；OpenAI 的 Thibault Sottiaux 则为 12 月发布过于密集、rate limit 频繁调整而道歉，并坦言开发者不该靠盯着 X 通知，才知道自己的额度会不会在夜里重置。Swyx 从另一个角度提出关于评测与可信度的警告：他说 Pangram 的 AI 写作检测器假阳性率高得惊人，而句级判断忽略了需要多少熵，以及必须提前知道具体模型才能得出高置信度。这些信号共同说明，信任、沟通和产品判断，与模型本身的能力同样重要。

AI 在工作场所最清晰的影响，是重新分配现有岗位中的时间。Box CEO Aaron Levie 说，编程已经从大量枯燥、低附加值的工作，转向以天而不是月计算的客户反馈循环；他也从医生、建筑师和律师那里听到类似的故事。Every CEO Dan Shipper 对 2026 年预测做事后打分，列出的相邻变化包括 agent-native software、公司 agent 胜过个人 agent、knowledge worker 离开 terminal，以及 AI 创造更多工作而不是造成大规模失业。Vercel CEO Guillermo Rauch 则给出软件开发速度的信号：2026 年 merged PR 数量大幅加速，他预计 2027 年会更快。

医疗正在成为 agent 最清晰的应用试验场之一，因为这里的流程充满规则、文书和延迟反馈。Meta AI 高级总监 Madhu Guru 认为，AI 对健康影响的一个领先指标，可能是患者带着什么问题去见医生；她提到有两位医生认为她借助 AI 研究得出的假设值得考虑，还向她索要详细笔记。在 Latent Space 的对话中，Commure CTO Dhruv Parthasarathy 认为后台自动化可能更快落地：Commure 的 agent 目前处理大部分 billing 工作，撰写并发送约 70% 的 appeals，完成约 90% 的 portal determinations，而首次提交仍有约 15% 到 20% 的 claim 会被拒绝。

面对医疗行政体系的复杂流程，Commure 选择的答案是整合，而不是再做一个点解决方案。Parthasarathy 描述的平台覆盖 intake、scheduling、voice、referral、coverage、documentation、coding、claim 和 collection，因为医生不想拼接二十家供应商，而且每个环节都依赖上一个环节。他预计采购周期会从单点工具回到 EHR 和 revenue-cycle 平台，biller 生产力可能提升 10 倍，下一波机会会从效率转向通过 lead generation 和 retention 推动增长。这个平台判断也解释了 Commure 为何建立 forward-deployed team：企业高层知道需要 AI，却往往不知道该由哪个产品或流程来承载。

AI 时代谁会被信任、谁会被奖励，仍然是一场关于制度和意识形态的争夺。Replit CEO Amjad Masad 认为，许多做 AI 的人明确带着厌世情绪，并说自己为 Jensen Huang 辩护，是因为 Huang 把 AI 当作由人类控制、人人可用的工具，也把 AI safety 当成可解决的技术问题。FirstMark Capital VC、MAD Podcast 主持人 Matt Turck 描述了一种相互强化的闭环：顶尖大学录取已经被预验证的学生，顶尖 VC 选择最容易被看懂的创始人，投行挑中最可能被收购的公司，于是预先被看好的成功又反过来强化品牌。两种观察从不同方向提出了同一个问题：AI 究竟是在扩大机会，还是让优势更集中到那些容易被体制识别的圈内人手里。

## X / Twitter

### Swyx

Swyx 认为，Pangram 的 AI 文本检测器假阳性率高得惊人，而所谓句级检测本身就有误导性，因为要做到可靠归因，需要积累大量熵，而且还得事先知道具体模型。他警告说，人们太容易相信营销，甚至拿一个有缺陷的工具去逼迫当事人屈服；他指出，有些作者写作量足够大，反而会让 AI 写得像他们，而不是他们写得像 AI。他强调，与其这样审视文字，不如去解决真正造成的伤害。

[来源](https://x.com/swyx/status/2138456364330443216)

### OpenAI Codex 与 ChatGPT 团队成员 Thibault Sottiaux

OpenAI Codex 与 ChatGPT 团队成员 Thibault Sottiaux 为 12 月发布节奏过密、rate limit 频繁变化而道歉。他列出短短几周内推出的 GPT-6.3 Astra、原生音频与视频理解、Codex 的 Persistent mode、Skydive、GPT-Live-1.2 和 GPT-Ada，称 Astra 的用量曾提高到 3 倍，之后他注意到用量下降并多次介入；他写道，用户不该为了知道自己的额度夜里是否会重置而打开 X 通知。他表示重置由人决定，而这次那个人就是他，并在强调透明的语境下承认，当自己宣布年度最后一次重置时，下一次重置其实已经排好。

[来源](https://x.com/thsottiaux/status/2138488687654748540)

### Peter Yang

Peter Yang 从事实用 AI 教程和访谈内容，他认为模型智力对大多数用户的重要性，没有产品团队想象的那么高。在他看来，大多数人更喜欢“智力够用、个性出色”的 AI。

[来源](https://x.com/petergyang/status/2138443332359700723)

### Meta AI 高级总监 Madhu Guru

Meta AI 高级总监 Madhu Guru 认为，AI 对医疗影响的一个领先指标，可能是患者在借助 AI 研究病情后向医生提出的问题质量。她描述了自己带着 AI 研究去看了两位医生，对方认为一些出乎意料的假设值得考虑，还向她索要详细笔记并跟进；她认为这说明在 AI 采用初期，影响主要体现在患者研究、医患沟通和诊断探索上，而健康结果层面的规模效应还需要更长时间才能衡量。她也在询问，是否已经有人看到相关数据，或者医生是否普遍观察到这种变化。

[来源](https://x.com/realmadhuguru/status/2138414517575107061)

### Replit CEO Amjad Masad

Replit CEO Amjad Masad 认为，许多从事 AI 的人明确带着厌世情绪，想毁掉别人珍视的东西，这也是他出面为 Jensen Huang 辩护的部分原因。Masad 将 Huang 描述为少数相信 AI 应该是受人类控制、人人可用的工具，并把 AI safety 视为可解决技术问题的领导者；他还说，Huang 被政治立场一致的建制派当成替罪羊。

[来源](https://x.com/amasad/status/2138187559565971732)

### Vercel CEO Guillermo Rauch

Vercel CEO Guillermo Rauch 说，更新后的指南现已正式弃用 P-256/Ed25519。另外，他把 2026 年形容为 merged PR 数量大幅加速的一年，并预测 2027 年还会更快。

[来源 1](https://x.com/rauchg/status/2138481898263556439) | [来源 2](https://x.com/rauchg/status/2138451554386813098)

### Box CEO Aaron Levie

Box CEO Aaron Levie 认为，编程已经展示出 AI 如何反转枯燥工作与有趣工作的比例：工程师过去大部分时间都在做必要但乏味的任务，如今可以把更多精力放在有趣的部分，也更快把软件交付给客户。他说，过去以月计算的反馈循环，现在可以缩短到几天；他还从医生、建筑师、律师等职业那里听到类似故事，这些工作同样有大量重复且长尾的事务，并不是人们入行的原因。

[来源](https://x.com/levie/status/2138161568659677228)

### FirstMark Capital VC 与 MAD Podcast 主持人 Matt Turck

FirstMark Capital VC、MAD Podcast 主持人 Matt Turck 描述了一种顶尖机构之间的自我强化循环：常春藤学校录取最容易被预先验证的学生，顶尖 VC 选择最容易被看懂的创始人，顶尖投行挑中最可能被收购的公司。预先注定的成功反过来强化品牌，然后循环往复。

[来源](https://x.com/mattturck/status/2138332816811450601)

### Every CEO Dan Shipper

Every CEO Dan Shipper 说，他正在给自己一年前对 2026 年 AI 的预测打分，盘点哪些说对了、哪些说错了。他的复盘涵盖 agent-native software、AI 订阅作为新的手机流量套餐、他判断错误的 Cursor 预测、knowledge worker 离开 terminal、Proof 走红又崩溃并成为 Every benchmark、“一个海盗加一个建筑师”的双切片团队、company agent 胜过 personal agent、AI 创造更多工作而非大规模失业，以及他有时宁愿读 AI 写作的场景。

[来源](https://x.com/danshipper/status/2138273921585774879)

## Podcast

### Latent Space：How AI Agents are Transforming Healthcare | Dhruv Parthasarathy, Commure

**核心要点：** 医疗 AI 的真正价值，在于 agent 能否接手那些让医疗机构收不到钱的行政与报销工作，而不只是把一次问诊总结得更漂亮。

Dhruv Parthasarathy 是 Commure 的 CTO 和联合创始人。公司近十年前以 Athelas 起步，最初做出一款获 FDA 批准的居家血细胞计数设备，随后延伸到 billing software，并在 2023 年 10 月与 Commure 合并。这个演进路径很关键，因为公司一直在追同一团摩擦：美国医疗体系把接受服务的人和付款的人分开，小诊所必须验证 coverage、收取 copay、提交 claim、追讨拒付、核对回款，还要为少付打官司。Parthasarathy 把这种结构形容为不对称战争：付款方拖延的成本很低，诊所追款的成本却很高。

这种不对称也解释了为什么“第一次就把 claim 提交清楚”，比后端的自动化更值钱。在运营良好的诊所，first pass acceptance 通常在 80% 多，意味着至少有 15% 到 20% 的 claim 首次提交会被拒；而 claim 拖得越久，预期回收金额就越低。因此 Commure 的重点放在拒付发生之前的 routing、coding、documentation 和 submission。它的 agent 目前处理大部分 billing 工作：约 70% 的 appeal 由 agent 撰写并发送，约 90% 的 portal determination 由 agent 完成。电话是杠杆较低的方向，因为部分付款方的合同禁止 bot 外呼，而且付款方自己也在部署 agent。Parthasarathy 说：“这是一场双向战争，他们现在也有 agent 接电话了。”

Commure 正在把这些工作整合进一个 AI-native 平台，覆盖 intake、scheduling、voice 和 text、referral、coverage check、pre-visit brief、ambient documentation、coding、claim 以及 patient collection。Parthasarathy 预计，买家会从单点工具回到中央 EHR 和 revenue-cycle 平台，billing 生产力有望提升 10 倍，下一波则会从效率转向通过 lead generation 和 retention 推动增长。他还认为，AI 会让设计纪律变得更重要：“你可以朝一个方向猛跑，但那个方向可能完全错了，而且现在会跑得快得多、激进得多。”Forward-deployed engineer 和更通才化的团队，正是让所有方向保持一致的工作方式之一。

[节目链接](https://www.youtube.com/@LatentSpacePod)

## Blog

经过验证的博客 feed 中没有新的符合收录条件的条目。

Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders
