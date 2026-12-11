[English](../../en/daily/ai-digest-2026-12-10-Thu.md) | [中文](./ai-digest-2026-12-10-Thu.md) | [双语](../../bilingual/daily/ai-digest-2026-12-10-Thu.md)

---

# AI Builders Digest

## 导读
AI 产品的界面正在变得既更公开，也更可编程。Anthropic 的 Claude 推出了 Explore，这是一个浏览他人分享的 artifact 并基于其制作自己版本的页面；Team 和 Enterprise 客户拥有自己的 Explore 页面，任何人都能浏览公共页面，无需登录，但该页面暂不覆盖欧盟和英国。Notion 上线了自定义视图，Ryo Lu 在 2024 年用 Cursor 和 Claude 3.5 做过原型。Vercel 一方面与 Google AI 合作接入 Ultra 订阅，另一方面推出面向未来构建者的项目，向 dearcchq 捐赠 30 万美元的 AI Gateway 和 v0 额度，并为 Hack Club 成员提供免费的 AI Gateway Token Pass 订阅。

瓶颈正在从代码生成转向注意力和编辑判断。Peter Yang 认为，产品团队过度关注交付 1000 个以上 PR 和软件工厂，却忽略了更难回答的问题：为什么要做这个，它是否解决了谁的问题，它是否让产品更好，我们怎么知道。Nikunj Kothari 最喜欢的收尾 prompt 是让模型把文章大声读一遍，并指出哪一句不够动听。Dan Shipper 的团队做了实验，证明 AI 能识别 “slop chop”，也就是每句话都很漂亮但彼此不连贯的 AI 写作缺陷，也能识别写作中泄露过程、上下文和无关保留意见的情况；他们的 Jev 检测器达到 84% 的准确率，与 Sonnet 5.5 持平。

Agent 时代的管理正在围绕明确的记分牌重做。Garry Tan 提出用统一的评估基准衡量结果、成本和延迟，输掉的团队要交出人头和 token 预算。他还预测，每家创业公司可能都需要一支 skunk works AI 团队，每 18 个月颠覆一次自己的代码库。共同点是，agent 能力本身已经不再稀缺到足以成为战略，团队需要可衡量的利害关系和周期性的自我颠覆。

基础设施的维护正在变得紧迫。Guillermo Rauch 提醒，Apple 已加入 Google Chrome 的行列，从 2027 年 3 月 15 日起弃用面向证书颁发机构的 ECDSA P-256 密钥，之后受影响的网站以及 iOS 或 macOS 应用会拒绝连接；Vercel 已经在自动部署 P-384 证书。Matt Turck 则试图理清 AI 基础设施的命名混乱：Nscale 没有收购 Anyscale，这与被收购的 Scale 不同，而 Scaleway 和 Nscale 一样是欧洲公司。

泡沫之争本质上是可验证性和时机之争。Walleye Capital CEO Will England 预计，未来五年的建设投入会占到 GDP 的 3.5%，超过高速公路和电力；他同意 AI 很可能存在泡沫，但强调泡沫并非均匀分布。他认为，数学和代码这类封闭、可验证的领域，与作为开放博弈、参与会改变输出的市场不同，也与生物和物理世界这类各自复杂的领域不同；即使对现实世界的方向判断正确，时机错了也可能在金融资产上亏很多钱。Sequoia 合伙人 Lauren Reeder 则更看好外溢效应，认为编码能力正在进入机器人控制软件，她寻找的是能创造新市场的创始人，而不是只符合静态终值模型的人。

机器人和硬件仍然取决于防御性，而不是新鲜感。Aditya Agarwal 重点介绍了 Noble Machines 的 Moby，这是一款为工地打造的机器人，“甚至穿着工靴”，他称赞这个团队把美元变成已交付机器的能力。播客中的讨论提供了一个有用的过滤器：如果事情真的很难且足够差异化，资本密集本身并不是问题；但人形机器人和其他物理世界的赌注，仍然要面对制造、责任和经济学问题，这些是软件不必面对的。

## X / Twitter
### Swyx
Swyx 用 “vision banana” 的例子说明，视觉感知远没有看起来那么确定：一个理性的观察者可以为两种解释都找到理由，这个问题的开放程度不亚于智能本身。他还关注到 Apple Podcasts 的一次重大排名调整，新算法按收听模式和完播率重新排序，下架了容易被刷的 “new follows” 页面，清掉了大量明显的垃圾节目。他表示，新排名更能反映节目质量和影响力的整体水平，尽管他自己的节目也下降了几位。

Sources: https://x.com/swyx/status/2130672517320949942 https://x.com/swyx/status/2130639720166404205

### 在 Anthropic 负责 Claude 的 Boris Cherny
Boris Cherny 回忆，2024 年他让 Sonnet 3.5 画一个火腿三明治和一杯咖啡，结果竟然真的画出来了，他当时不敢相信。他为《纽约时报》写了那套三明治、他祖父的打孔卡，以及他对 AI 走向的看法，并表示虽然不确定一切会走向何方，但他抱有希望。

Source: https://x.com/bcherny/status/2130776914809979363

### 实用 AI 教程与访谈作者 Peter Yang
Peter Yang 认为，产品开发的瓶颈已经不是代码，而是人的注意力。他觉得行业过度关注交付 1000 个以上 PR 和打造软件工厂，并称赞 Karri Saarinen 的 Orbit 主题演讲提出了那些并没有变简单的问题：为什么要做这个？它是否解决了谁的问题？它是否让产品更好？我们怎么知道？Yang 对 Linear 转向真正重要的方向感到兴奋。

Source: https://x.com/petergyang/status/2130828048664871185

### Vercel CEO Guillermo Rauch
Vercel CEO Guillermo Rauch 提醒，证书颁发机构面临一个硬性截止日期：Apple 已加入 Google Chrome 的行列，将于 2027 年 3 月 15 日弃用 ECDSA P-256 密钥，之后受影响的网站以及 iOS 或 macOS 应用会遇到安全错误并拒绝连接。Vercel 已经在自动部署 P-384 证书。他还宣布与 Google AI 合作，把 Google AI Ultra 订阅接入 Vercel，并推出 Vercel AI 项目，向 dearcchq 捐赠 30 万美元的 AI Gateway 和 v0 额度，同时为 Hack Club 成员提供免费的 AI Gateway Token Pass 订阅。

Sources: https://x.com/rauchg/status/2130844732251324793 https://x.com/rauchg/status/2130797506183467454 https://x.com/rauchg/status/2130788550509830350

### 设计师 Ryo Lu
Ryo Lu 宣布 Notion 的自定义视图正式上线。他在 2024 年用 Cursor 和 Claude 3.5 做了这个功能的原型，并称用代码定义自己的视图是 Notion 世界里最后缺失的几块乐高之一。

Source: https://x.com/ryolu_/status/2130575864945602692

### Y Combinator 总裁兼 CEO Garry Tan
Garry Tan 希望 agent 团队在一个统一的评估基准上竞争，衡量结果、成本和延迟，输掉的团队要交出人头和 token 预算。他还预测，每家创业公司可能都需要组建一支 skunk works AI 团队，每 18 个月颠覆一次自己的代码库。

Sources: https://x.com/garrytan/status/2130828544985149816 https://x.com/garrytan/status/2130828309609255196

### FirstMark Capital 风投、MAD Podcast 主持人 Matt Turck
Matt Turck 试图澄清 AI 基础设施领域的一波命名混乱。Nscale 并没有收购 Anyscale，这与被收购的 Scale 不同，而 Scaleway 和 Nscale 一样是欧洲公司。

Source: https://x.com/mattturck/status/2130824300663800100

### FPV Ventures 合伙人 Nikunj Kothari
Nikunj Kothari 分享了他最喜欢的文章收尾 prompt：“read it out aloud, make sure every sentence sings. tell me where it doesn't.” 在他有限的评测中，这个 prompt 比任何其他方法都更能让信息传达到位，尽管让一台电脑去“大声朗读”并理解什么叫“动听”，本身就很荒诞。

Source: https://x.com/nikunj/status/2130565589131477298

### Every CEO Dan Shipper
Dan Shipper 的团队研究了 AI 能否可靠识别 “slop chop”，也就是 AI 写作中每句话都显得干净漂亮、但句子之间并不连贯的典型缺陷。答案是能，而且方法让他感到意外。在另一个实验里，他们研究 AI 能否识别写作中泄露上下文、过程和无关保留意见的情况，而不是让最终结果干净地成立；他们的 Jev 检测器达到 84% 的准确率，与 Sonnet 5.5 持平。

Sources: https://x.com/danshipper/status/2130712074187657332 https://x.com/danshipper/status/2130750427490578507

### SPC 普通合伙人 Aditya Agarwal
Aditya Agarwal 重点介绍了 Noble Machines 的 Moby，这是一款为工地打造的机器人，“甚至穿着工靴”。他说，在机器人领域，没有人像 Wei 和 Noble Machines 团队那样把美元变成已交付的机器，并指出 SPC 是自豪的支持者。

Source: https://x.com/adityaag/status/2130778387258159545

### Anthropic 的 Claude
Claude 推出了 Explore，这是一个寻找他人分享的 artifact 并制作自己版本的新页面。Team 和 Enterprise 客户拥有自己的 Explore 页面，任何人都能浏览包含 Anthropic 和其他创作者想法的公共页面；该功能在网页和桌面端处于 beta，暂不覆盖欧盟和英国。要在公司 Explore 页面展示 artifact，用户需要开启 “Show on Explore”，而在 Enterprise 套餐中，Explore 会一直关闭，直到管理员开启。Ultra 套餐用户可以在支持地区认领用户名并公开个人资料。

Sources: https://x.com/claudeai/status/2130738235211129256 https://x.com/claudeai/status/2130738238063354047 https://x.com/claudeai/status/2130738241930481735

## Podcast
### Is AI a Bubble? A VC and a Hedge Fund CEO Weigh In
**核心结论：** AI 建设既可能规模巨大，也可能分布极不均匀，因此关键问题不是泡沫是否存在，而是哪些环节能在时机逆转之前，把支出转化为可持续、可验证的回报。

Walleye Capital 的 CEO 兼首席投资官 Will England 管理着一只约 180 亿美元、运行约 100 种策略的对冲基金。他认为，未来五年的建设投入可能占到 GDP 的 3.5%，超过我们在高速公路和电力上的支出。他也愿意直接说，市场存在泡沫。更重要的限定条件是：“I very much agree, but it's not evenly distributed.” England 受过数学训练，习惯思考结果的分布，而不是单点估计，因为真实价格每天就是这样波动的。对于那些认为显而易见的交易一定奏效的人，他的警告很直接：“You can be right in terms of what's going to happen in the real world and still lose a lot of money in financial assets if you get the timing wrong.”

这种区分决定了他对 AI 下一步走向的判断。数学和代码是封闭、可验证的系统，模型在这些领域进步很快。市场则是开放博弈，参与本身会改变输出；生物和物理世界同样复杂，进展还会撞上制造、责任和人类免疫系统。England 提到，放射科医生被预测会消失已经大约 30 年，但他们仍然在岗，原因不是技术不可能，而是采用过程很复杂。

Lauren Reeder 是 Sequoia Capital 的合伙人，做早期和种子轮投资，她对技术外溢更乐观。她认为编码能力会进入机器人控制软件：一个团队过去需要六个月才能搭好机械臂，现在两周就能完成，因为模型补齐了控制参数。她更关注市场机会和能创造新市场的创始人，而不是静态的终值，并提到 Sequoia 25 年前对 Nvidia 的种子投资。她还看到 Harvey、Pace、Serval 和 Profound 等公司从客户需求倒推，缩小技术扩散的缺口。

务实的结论是，算力可能到明年、甚至大概率到 2028 年都保持紧张，但资本密集本身并不决定赢家。真正困难且差异化的工作能留住价值，商品化的产能则不能。

Source: https://www.youtube.com/watch?v=qnMXWDf4_lQ

## Blog
本次经过验证的 feed 中没有新的合格博客文章。

Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders
