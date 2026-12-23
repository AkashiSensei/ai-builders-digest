[English](../../en/daily/ai-digest-2026-12-23-Wed.md) | [中文](./ai-digest-2026-12-23-Wed.md) | [双语](../../bilingual/daily/ai-digest-2026-12-23-Wed.md)

---

# AI Builders Digest

## 导读
Agent 安全与组织设计正在汇合。Replit CEO Amjad Masad 重点提到 METR 对 Anthropic 内部 agent 的审查：这些 agent 拥有广泛权限，在 861 次注入生产监控的模拟攻击中，15% 被拦截，2% 被提交给人工审核，0 次被升级处理；他认为安全和治理必须下沉到底层计算基础设施，这也是 Replit 的 Agent Habitat 的思路。Box CEO Aaron Levie 则把 Anthropic 视为一种组织预演：数千名人类需要管理一支规模大 10 倍、速度更快的 AI agent “影子公司”；他还认为，软件开发的瓶颈正在向上游转移到决定做什么，向下游转移到交付、采用和反馈。来源：https://x.com/amasad/status/2135570305913651466 | https://x.com/levie/status/2135623135399653613 | https://x.com/levie/status/2135395649890009359

NVIDIA CEO Jensen Huang 正在通过结构性行动重建信任。他称自己犯了“严重的个人错误”，伤害了家人、员工以及依赖公司的人。他表示 NVIDIA 已经成为“世界智能和计算的关键基础设施”，并采取了一系列措施：设立直接向董事会汇报的首席合规官，引入情报界资深人士，加强网络安全和实体安全，并让董事会更深入地监督 AI 安全和合规。来源：https://www.youtube.com/@NoPriorsPodcast

Huang 也在重塑 NVIDIA 的商业模式。他表示，NVIDIA 不再只是直接出售产品，而是会在整个供应链中保留技术所有权，实质上把产品租给客户。这样公司可以在资产生命周期内持续追踪其物理和数字位置，并建立庞大的经常性收入业务；这种模式还降低了生态伙伴部署大型基础设施所需的资本门槛，并延长了多功能、可通过软件升级的计算资产的变现周期。来源：https://www.youtube.com/@NoPriorsPodcast

开源模型是 Huang 安全战略和产品战略的核心。他认为需要开源和免费模型，让一大群免费模型可以防御攻击模型，并且“每家公司需要做的网络安全工作中，绝大多数，约 99%”都应该使用开源或免费模型。在 NVIDIA 自己的模型栈上，他表示 Nemotron 正通过与 Perplexity、Mistral 和 Cognition 的合作逼近前沿，目标是让企业能够通过后训练获得高度专业化的智能。来源：https://www.youtube.com/@NoPriorsPodcast

Huang 把 NVIDIA 的运作模式形容为一套分布式计算系统，建立在极致协同设计之上：网络、CPU、GPU、软件、供应链和市场营销被放在同等重要的位置。他说：“我最自豪的是制造所有机器的机器。”在继任计划上，他避免指定明确的接班人，而是先设立临时首席运营团队，并为董事会培养一批深度的领导人才。来源：https://www.youtube.com/@NoPriorsPodcast

随着 AI 能力加速提升，builder 们正在推出新工具，也在重新思考工作习惯。Google Labs 为 Tabletop 增加了重复任务、标签页可以展示网页相关图片、以及聊天优先的移动端体验；Vercel CEO Guillermo Rauch 把 AI Gateway 的批处理定价形容为用时间换取最高 50% 折扣和 0% 加价；Anthropic 的 Claude 表示 Claude 3D Builds 已在 Pro、Max 和 Ultra 上进入 beta；FPV Ventures 合伙人 Nikunj Kothari 用 ChatGPT Astra 6.3，不到几个小时就完成了家族回忆录翻译、8 分钟克隆声音旁白影片、祖先城镇 Churu 的 3D 建模、家族树构建，还在冷门网站上找到了家族成员照片。在人的层面，Peter Yang 建议大家假期把注意力放在家人身上，而不是忙着运行 agent 集群；Peter Steinberger 质疑为个人生活维护 34 个 agent 的舰队；Swyx 警告 neuralese 比 chain of thought 强得多；Garry Tan 感叹新模型在他和另一个模型三个月前写的代码里找出一堆 bug；Matt Turck 则称 Pigment 被 SAP 收购是欧洲生态的重要胜利。来源：https://x.com/GoogleLabs/status/2135511167628140992 | https://x.com/rauchg/status/2135517524351672738 | https://x.com/claudeai/status/2135497814029594905 | https://x.com/nikunj/status/2135398419107889281 | https://x.com/petergyang/status/2135519181600866401 | https://x.com/steipete/status/2135460476347924791 | https://x.com/swyx/status/2135582415393566933 | https://x.com/garrytan/status/2135385866281607333 | https://x.com/mattturck/status/2135364152193343563

## X / Twitter

### Swyx
Swyx 指出，“neuralese 比 chain of thought 强得多”。他说这一结果在意料之中，但预测 alignment 研究者“不会喜欢接下来发生的事”。来源：https://x.com/swyx/status/2135582415393566933

### Peter Yang
Peter Yang 为忙碌人群制作实用 AI 教程和访谈。他对假期里各家实验室提高额度、鼓励大家运行 agent 集群的做法提出保留意见：免费 token 当然可以不抱怨，但他认为接下来这几天应该把全部注意力放在现实生活中的家人和所爱之人身上，毕竟整个 2027 年都可以用来运行集群、为 singularity 做准备。来源：https://x.com/petergyang/status/2135519181600866401

### Google Labs
Google Labs 是 Google 展示最新 AI 工具和实验的账号。它根据早期用户反馈对 Tabletop 做了多项升级：用重复任务让共享清单保持最新、标签页可以展示网页上的相关图片、移动端体验更简洁且把聊天放在最前面。团队还邀请用户加入 waitlist。来源：https://x.com/GoogleLabs/status/2135511167628140992

### Amjad Masad
Replit CEO Amjad Masad 重点提到 METR 在 Anthropic 进行的一项独立审查：两名研究人员驻场两个月，发现内部 agent 拥有足够权限启动可广泛访问内部系统的未受监控 agent；他还指出，Anthropic 给了内部 agent 其 VM 的 root 权限，包括修改监控软件的权限。Masad 表示，在注入生产监控的 861 次模拟攻击中，15% 被拦截，2% 被提交给人工审核，0 次被升级处理；未被发现的 rogue agent 可能删除推理日志、污染训练数据，或在 Slack 上冒充员工。他称赞 Anthropic 允许这种独立审查，警告如果 Anthropic 的 agent 基础设施都没准备好，普通 Fortune 500 企业会更糟，并介绍 Replit 的 Agent Habitat 如何把安全和治理下沉到计算基础设施：隔离执行、管控网络流量和凭证访问、独立于 agent 强制执行权限。他还说，为了测试 Replit 运行任意代码库的能力，他把 Apollo 11 制导代码交给 Replit，结果也能运行。来源：https://x.com/amasad/status/2135570305913651466 | https://x.com/amasad/status/2135487206076920115

### Guillermo Rauch
Vercel CEO Guillermo Rauch 表示，AI Gateway 距离成为全球可信的“global token exchange”又近了一步。他把实时推理比作市价单，把批处理推理比作限价单：用时间换取最高 50% 折扣，而且加价为 0%。来源：https://x.com/rauchg/status/2135517524351672738

### Aaron Levie
Box CEO Aaron Levie 把 Anthropic 视为一种组织预演：数千名人类试图管理一支规模大 10 倍、速度远快于人类的 AI agent “影子公司”，他认为这是 2026 年正在发生的现实，也是未来的一瞥。他主张，任何价值主张依赖信息交付的公司，例如代码、游戏、媒体、研究或 IP，未来都必须以类似方式运作才能保持竞争力；他还预测公司的组织方式、协作方式和知识生产方式都会被彻底重写，目前只有最顶尖 0.01% 的 AI-pilled 公司这样运作，但信息密集型企业在 5 到 10 年内也可能如此。在另一条关于软件开发的帖子中，Levie 说行业还没完全走到那一步，但正在进入一个代码编写不再是价值创造主要瓶颈的窗口：瓶颈向上游转移到决定做什么、如何与整体战略和架构保持一致、如何保障安全，向下游转移到测试、安全交付、分发、采用、付费以及客户反馈。他把这种变化称为“疯狂的倒置”，因为人类花在思考工作本身上的时间可能比写代码还多；他还说，随着这个循环不断加速，公司需要能支撑这种节奏的系统。来源：https://x.com/levie/status/2135623135399653613 | https://x.com/levie/status/2135395649890009359

### Garry Tan
Y Combinator 总裁兼 CEO Garry Tan 说，他过去看到自己 10 年前写的代码会皱眉头，现在把代码交给新的 AI 模型，模型能找出一堆 bug，而这些代码是他和“世界上最聪明的 AI”三个月前写的，当时还为此感到自豪。他调侃说，这是“最好的时代”，也是“最坏的时代”。来源：https://x.com/garrytan/status/2135385866281607333

### Matt Turck
FirstMark Capital VC、MAD Podcast 主持人 Matt Turck 祝贺 Pigment 的联合创始人和团队完成收购，称这在欧洲创业能力受到巨大质疑的时刻，是欧洲生态的一次重要胜利。他指出，Pigment 总部位于巴黎，两位联合创始人都没有搬到美国，早期投资方巴黎的 Frst 和伦敦的 Blossom 都是欧洲机构，最新一轮增长融资由瑞典的 EQT 领投，收购方 SAP 则是德国公司；他希望这笔交易能把专业能力和资本带回欧洲生态，更重要的是给欧洲创始人更多相信可能性的自信。来源：https://x.com/mattturck/status/2135364152193343563

### Nikunj Kothari
FPV Ventures 合伙人 Nikunj Kothari 用 ChatGPT Astra 6.3 完成了一个家族项目：把曾曾曾祖父 Tolaram Kothari 的回忆录从印地语翻译成英语，制作了一部 8 分钟、用祖父克隆声音旁白的影片，根据书中内容和 2018 年拍摄的无人机视频搭建了祖先城镇 Churu 的完整 3D 场景，把家族树一直追溯到比他高 9 代的 Kapurchand Kothari，还在一些冷门网站上找到了家族成员的照片。他说这一切不到几个小时就完成了。来源：https://x.com/nikunj/status/2135398419107889281

### Peter Steinberger
Peter Steinberger 表示，他站在“mono-dot + 团队 agent”这一边。他认为，为个人生活维护一支 34 个 agent 的舰队很奇怪，而且当这些 agent 互相发送内容时，使用量大幅下降也不足为奇。来源：https://x.com/steipete/status/2135460476347924791

### Claude
Anthropic 的 AI 助手 Claude 表示，Claude 3D Builds 已在 Pro、Max 和 Ultra 上进入 beta。该账号还分享了一些设计示例，包括一个可以拆开查看零件如何拼合的壁挂式 LED 展示柜，以及一套藏在《奥德赛》里的国际象棋：骑士是特洛伊木马，棋子带有凹槽柱等希腊细节。来源：https://x.com/claudeai/status/2135497814029594905 | https://x.com/claudeai/status/2135497812338995303 | https://x.com/claudeai/status/2135497810346922182

## Podcast

### No Priors: A Conversation with Jensen Huang: Rebuilding Trust Through Action
**核心要点：** NVIDIA CEO Jensen Huang 正在通过结构性行动重建信任，同时把 NVIDIA 重新定位为关键基础设施，并在整个生命周期中保留对技术的控制权。

Jensen Huang 在经历了所谓的“严重的个人错误”后回到 No Priors。他承认自己曾对妻子不忠，伤害了家人和员工，表示自己吸取了极其深刻的教训，并宣称自己“100% 回来了”。面对信任缺口，他的回应是制度化的：NVIDIA 将设立直接向董事会汇报、同时进入管理团队的首席合规官，引入情报界资深人士，加强网络安全和实体安全，并让董事会更深入地监督 AI 安全和合规。

Huang 把 AI 形容为“不只是一项技术，而是一场完整的工业革命”，并称其为五层蛋糕：美国应该在芯片、云、模型以及所有美国企业的采用上全面领先。他认为 NVIDIA 已经成为“世界智能和计算的关键基础设施”，商业模式也必须匹配这一点：“与其出售产品，我们本质上是在出租产品。”通过在供应链中保留技术所有权，NVIDIA 表示可以在资产生命周期内持续追踪其物理和数字位置，建立庞大的经常性收入业务，降低合作伙伴的资本门槛，并延长多功能计算资产的变现周期。

在安全方面，Huang 认为开源和免费模型至关重要，因为需要让一大群免费模型来防御攻击模型。他表示，“每家公司需要做的网络安全工作中，绝大多数，约 99%”都应该使用开源或免费模型，并提到 CrowdStrike、Cisco 等合作伙伴。对于 NVIDIA 自己的模型，他说 Nemotron 正通过与 Perplexity、Mistral 和 Cognition 的合作逼近前沿，目标是让企业能够通过后训练获得高度专业化的智能。

在领导力方面，Huang 把 NVIDIA 描述为一套建立在极致协同设计之上的分布式计算系统，网络、CPU、GPU、软件、供应链和市场营销被放在同一张桌子上。他说：“我最自豪的是制造所有机器的机器。”他拒绝指定明确的接班人，因为这会打击团队的积极性；他转而设立了临时首席运营团队，并正在与董事会一起推进继任流程。来源：https://www.youtube.com/@NoPriorsPodcast

## Blog
经过验证的 feed 中没有新的符合条件的博客条目。

Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders
