[English](../../en/daily/ai-digest-2026-12-04-Fri.md) | [中文](./ai-digest-2026-12-04-Fri.md) | [双语](../../bilingual/daily/ai-digest-2026-12-04-Fri.md)

---

# AI Builders Digest

## 导读

agent 正在从聊天窗口变成数字同事。Swyx 推荐的 Grok Bot 1.0 深潜内容，以及配套播客，都指向同一种变化：bot 拥有自己的虚拟机、在 Slack 中出现、代替主人参加会议，还能找同事的 bot 调查问题并交回 PR。真正有价值的不是更快的对话，而是可以交出去、被检查、在团队中不断累积的工作。

Peter Yang 认为，AI 正在把内容拆成两个产品：人想要 TL;DR，agent 却愿意读 100 多页。这会改变付费墙、广告和赞助的经济逻辑，也会推动创作者往情绪、归属感和真实人际连接走，而不是只提供基础信息价值。

后量子安全正在从专家议题变成产品默认能力。Replit 表示托管应用现在默认启用后量子加密，Vercel 正在测试更强的 P-384 证书并搭配后量子密钥交换，Box 也在加速迁移。企业得到的信号很明确：这件事已经不是理论问题，而是需要尽快处理的现实任务。

AI 产品也在通过更轻的入口触达用户。Claude 已登陆 Apple Watch，Personal Finance beta 也向美国全部 Pro、Max 和 Ultra 用户开放；Google Labs 的 Pillowfort 则把游戏创作变成一个可玩、可 remix 的画布。界面正在更自然地融入日常场景，创作循环也变得更即时。

创业与基础设施层正在接受现实检验。Nikunj Kothari 提醒，ARR、runway 和盈利能力都可能被包装成误导性的故事；Aditya Agarwal 则称 inference 是有史以来最大的市场。Matt Turck 与 Nathan Lambert 的对话又补上另一条线索：开放模型、中美竞争和 post-training 成本，仍然是悬而未决的战略问题。

## X / Twitter

### Swyx

Swyx 的公开简介列出的关联包括 smol.ai、Cognition、Temporal、AI Engineer 和 Latent Space。他推荐了一期 Grok Bot 1.0 深潜内容，其中一个 bot 会让同事的 bot 调查变更并交回 PR。内容还讨论了 Slack 中的多人 bot、会议参与、共享技能、harness 设计，以及一个很扎眼的生产数据：一个月 11,000 个 pull request，其中可能不到 20% 是新功能。他还表示 Latent Space 正在招聘全职记者、制作人和研究员，覆盖创业公司、企业以及模型和产品评测，优先 San Francisco，也接受美国远程。

来源：[Grok Bot 深潜内容](https://x.com/swyx/status/2128724609763877013) | [Latent Space 招聘](https://x.com/swyx/status/2128659841426325550)

### Peter Yang

Peter Yang 认为，AI 正在把内容拆成两个产品：人想要 TL;DR，agent 却愿意读 100 多页。他说付费订阅存在流失问题，订阅者越来越愿意为权益和社区付费，而 agent 流量会冲击广告与赞助；创作者应往 Maslow 需求层次的上方走，提供情绪与归属感。他还说，Ramp 榜单里 OpenAI 的增长排名比 Anthropic 低 12 位，是最令他意外的细节。

来源：[AI 与媒体文章](https://x.com/petergyang/status/2128547882261532843) | [Ramp 增长观察](https://x.com/petergyang/status/2128634684859097546)

### Google Labs

Google Labs 发布了 Pillowfort，这是一个实验性的游戏创作画布，可以把想法或草图变成可玩、可 remix 的 2D 和 3D 游戏，每一步都保留手动控制。随后它邀请创作者围绕节日混乱制作游戏并提交 Pillowfort 链接，优秀作品可能进入展示区。该实验面向支持国家或地区的 18 岁以上用户开放。

来源：[Pillowfort 发布](https://x.com/GoogleLabs/status/2128554301614420249) | [节日游戏挑战](https://x.com/GoogleLabs/status/2128600927053758801)

### Amjad Masad

Replit CEO Amjad Masad 表示，Replit 托管应用现在默认包含后量子加密。他还说，用户开始把 Replit Agent 用于持续一周的项目，并取得不错结果，这让他觉得 AI 正在成为真正的队友。

来源：[后量子默认加密](https://x.com/amasad/status/2128710373033619560) | [持续一周的 Agent 项目](https://x.com/amasad/status/2128602747851116555)

### Guillermo Rauch

Vercel CEO Guillermo Rauch 表示，Vercel 正在 CDN 上测试 P-384 证书，把更强的 384 位椭圆曲线与 X25519MLKEM768 后量子流量加密结合。他称这是当前开放网络上最强的 TLS 配置，并说剩余 4 分要留给浏览器和 CA 正在瞄准 2027 年的原生后量子证书。他还发布了一份密码学迁移实地指南，并开源了后量子网络就绪检查工具。

来源：[P-384 部署测试](https://x.com/rauchg/status/2128619417483592118) | [实地指南与检查工具](https://x.com/rauchg/status/2128588951602811012)

### Aaron Levie

Box CEO Aaron Levie 表示，Box 正在加速向后量子安全迁移，但仍有大量工作要做。他的判断很直接：每家企业都应假设这件事即将变得非常重要，并现在就行动。

来源：[Box 迁移](https://x.com/levie/status/2128654817367363949) | [企业警示](https://x.com/levie/status/2128393047834816869)

### Matt Turck

FirstMark Capital 投资人、MAD Podcast 主持人 Matt Turck 分享了他与 Nathan Lambert 的对话，话题覆盖 Google 的回归、美国与中国的竞争、实验室文化、Anthropic 的安全盲点、是否应把最强模型留在内部、可读 chain of thought 的消失、开放模型 post-training 的成本，以及对 2027 年生物学突破的预测。

来源：[与 Nathan Lambert 的对话](https://x.com/mattturck/status/2128599927366300118)

### Nikunj Kothari

fpvventures 合伙人 Nikunj Kothari 提醒，创始人经常把 ARR 说得远高于实际到账收入，把合同收入算成 runway，再在剔除成本后重新定义盈利。他认为，投资人问基本经营健康时，不应该需要一套自创定义，因为真相可能在交割时变成重大事项，并损害创始人的声誉。他还提到，使用 Ramp 的企业中有 4% 使用 Railway，而他希望明年把这个比例大幅提高。

来源：[创业公司指标警示](https://x.com/nikunj/status/2128534336895111609) | [Railway 采用率](https://x.com/nikunj/status/2128648091540865518)

### Aditya Agarwal

SPC 普通合伙人、Bevel Health 联合创始人 Aditya Agarwal 称 inference 是“有史以来最大的市场”。他指出，Baseten 于 2019 年在 SPC 起步，当时 BERT 和 GPT-2 还像玩具 demo，并向团队表示祝贺。

来源：[Inference 市场](https://x.com/adityaag/status/2128541316476772715)

### Claude

Anthropic 的 AI 助手 Claude 表示，Personal Finance 已在 beta 阶段向美国全部 Pro、Max 和 Ultra 用户开放。Claude 也已登陆 Apple Watch，所有套餐用户更新 iPhone 应用后，都可以从手腕发起语音对话，或继续最近的对话。

来源：[Personal Finance 开放](https://x.com/claudeai/status/2128554320027066723) | [Apple Watch 上线](https://x.com/claudeai/status/2128507514912407674)

## Podcast

### Deep Dive on Grok Bot 1.0

**核心要点：** 有用的 agent 不再只是一个聊天窗口，而是拥有自己的电脑、能获取共享上下文、并能在你开口前行动的数字同事。

Lauren Tan 和 Matt Palmer 都在做 Grok Bot。他们描述的路径是：先把应用连接起来并提问，再把整段工作交给 bot，最后让一组 bot 互相协作。关键产品选择是给每个 bot 一台独立虚拟机，配有终端和浏览器，于是它可以安装软件，像同事一样工作，而不是被困在桌面应用里的一个功能。这也让多人协作成立：bot 可以待在 Slack 里，代替主人参加会议，拉取相关上下文，还能找同事的 bot 一起调查变更并交回 pull request。

Tan 和 Palmer 也没有回避限制。模型在群组场景里仍不擅长理解身份和社交线索，harness 还要替模型承担一部分能力，直到模型学会这些行为。Skills 很有用，但仍是相当基础的构件。技能太多会污染上下文，把 bug 清单做成 skill 也会过拟合；Tan 更喜欢 attack the premise 这类原则，Palmer 则从真实 agent 工作里提炼可复用抽象。Tan 预计，她维护的 PStack 会随着模型进步而缩小，甚至消失。

生产数据让讨论保持具体。Tan 说：“我们上个月合并了 11,000 个 pull request。这不代表我们新增了 11,000 个功能。”她指出，新功能不到 20%，大部分工作用于打磨、可靠性和速度。更深的启示是，agent 的进展应按完成的工作和更好的结果来衡量，而不是看 token 消耗、复杂的自动化设置或一堆 PR。Palmer 最后给出的标准很简单：问自己到底交付了什么。

单集：[Deep Dive on Grok Bot 1.0](https://www.youtube.com/watch?v=v5IJwVnTxzg)

## Blog

本次运行所验证的博客 feed 没有新的合格内容。

Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders
