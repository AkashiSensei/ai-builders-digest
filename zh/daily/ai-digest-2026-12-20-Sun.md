[English](../../en/daily/ai-digest-2026-12-20-Sun.md) | [中文](./ai-digest-2026-12-20-Sun.md) | [双语](../../bilingual/daily/ai-digest-2026-12-20-Sun.md)

---

# AI Builders Digest

## 导读

企业采用 AI 的节奏正在分成两档。Box CEO Aaron Levie 认为，AI 原生团队会从一开始就围绕 agent 设计工作流，而成熟企业往往把 agent 嫁接到现有流程上，保留原有的人员和步骤，最终只能获得约 2 倍的提升，而不是 10 到 20 倍。他还看到人才缺口正在扩大：企业需要懂技术、熟悉 AI 的人来重构工作流、维护 evals、处理网络安全问题并推动组织变革。

算力的竞争正在从单纯的芯片竞赛，转向经济性与基础设施问题。在 Unsupervised Learning 中，Sail CEO Neil Movva 预测，到 2028 年，非 NVIDIA 硬件将承担“轻松过半”的 inference 工作负载。运营方会组合在 FLOPS、memory bandwidth 或 scale-up networking 上各有优势的芯片，并利用更便宜或更分散的电力。他认可 NVIDIA 有意把供给分散给长尾 neocloud，但也预计 NVIDIA 会在 training 上保持优势，因为一次训练失败只有成功和失败两种结果，而且代价高昂。

获取前沿能力正在成为道德和政治问题。Replit CEO Amjad Masad 从信号中判断，pretraining 即将显著提效并降低成本，从而降低进入门槛，尽管目前这种能力仍由少数方把关。Y Combinator 总裁兼 CEO Garry Tan 警告，如果 singularity 发生在封闭环境中，那将是“一件非常糟糕的事”；他设想创始人和科学家能用上“Model 7”会有多好。Every CEO Dan Shipper 则认为，借用全人类知识的总和造出强大 AI，却只留给建造者自己，是“道德上破产”的做法。

可靠性正在成为产品和基础设施的核心挑战。Vercel CEO Guillermo Rauch 表示，Vercel 已在 19 个区域修复所有 Node.js 26.x Functions，用户无需重新部署。OpenAI 的 Thariq 宣布 streamer mode 已经上线，同时指出模型很少输出敏感信息，而且目前仍不清楚侧边栏里哪些元素应该隐藏。Movva 还补充说，机架功率密度已从 2020 年 CPU 服务器的约 20 千瓦升至新 Rubin 系统的 200 千瓦；他称可靠的分布式系统是工程领域“最后的堡垒”，因为这类系统很难验证。

创造和好奇心正在改变人们的采用方式。Ryo Lu 推出了 日月潭，这是一款运行在浏览器里的开放世界多人游戏，使用 gpt-6.3 astra 制作，包含汽车、船只、实时天气、配音、支线任务、广播电台和装有 9 个应用的手机。Zara Zhang 认为，对软件来说，人们更享受创造过程，而不是消费；她还指出，人们其实并不会把软件当成内容来消费。FPV Ventures 合伙人 Nikunj Kothari 表示，恐惧和自负让很多人没有深入使用 AI，而好奇的孩子只要被鼓励热爱学习、保持好奇，并与大人一起学习，就会有很好的发展。

## X / Twitter

### Thariq

OpenAI 的 Thariq（曾任 Anthropic Claude Code）观察到，Instagram 上最出色的 vibe coding 游戏内容，往往完全不提 AI 或 agent（[帖子](https://x.com/trq212/status/2134421595569709102)）。他还宣布 streamer mode 已经上线，同时指出模型其实很难输出敏感信息，而且目前仍不清楚侧边栏里哪些内容应该隐藏（[帖子](https://x.com/trq212/status/2134383291226787907)）。在随后的提议中，他建议在 streamer mode 下隐藏置顶聊天和自定义分区，或者像 Discord 那样把聊天标题缩短到只显示首字母（[帖子](https://x.com/trq212/status/2134383293135200449)）。

### Amjad Masad

Replit CEO Amjad Masad 表示，从种种信号看，AI 即将让 pretraining 显著提效并降低成本，从而降低进入门槛。他认为这令人兴奋，尽管目前仍由少数方把关（[帖子](https://x.com/amasad/status/2134173987920113918)）。

### Guillermo Rauch

Vercel CEO Guillermo Rauch 表示，Vercel 已在 19 个区域修复所有 Node.js 26.x Functions，用户无需重新部署。他感谢团队全天候保障平台安全，并提示读者查看 Sandbox、Builds 和 Containers 的缓解措施详情（[帖子](https://x.com/rauchg/status/2134495279487549595)）。

### Aaron Levie

Box CEO Aaron Levie 认为，AI 原生团队和创业公司正在对把 agent 嫁接到旧流程上的组织拉开 10 到 20 倍的生产力差距；而当 AI 主要还只是聊天问答工具时，这种差距只有 10% 到 20%。他说，创业公司可以从一开始就围绕 agent 重新设计工作流，而大企业往往保留原有的人员和步骤，产出提升大约只有 2 倍，也让改进很难随模型进步一起复利（[帖子](https://x.com/levie/status/2134492217263935788)）。Levie 还认为，市场低估了在企业里落地 agent 所需的人才，这包括能够重构工作流、维护 evals、处理网络安全问题并推动变革的技术人员。他称当下是“FDE 的时代”（[帖子](https://x.com/levie/status/2134193749857042681)）。

### Ryo Lu

Ryo Lu 推出了 日月潭：一款运行在浏览器里的开放世界多人游戏，使用 gpt-6.3 astra 制作。游戏里有汽车、船只、实时天气、配音、支线任务、广播电台，以及装有 9 个应用的手机；Lu 表示可以单人游玩，也可以和朋友一起玩（[帖子 1](https://x.com/ryolu_/status/2134499713105920390)，[帖子 2](https://x.com/ryolu_/status/2134499860426732031)）。

### Garry Tan

Y Combinator 总裁兼 CEO Garry Tan 警告说，“如果 singularity 在私下发生，那将是一件非常糟糕的事”（[帖子](https://x.com/garrytan/status/2134507027468845080)）。他还表示，如果创始人和科学家能用上“Model 7”，世界会变得非常了不起（[帖子](https://x.com/garrytan/status/2134474546413744295)）。

### Zara Zhang

Zara Zhang 写道，她所观察到的这一动态至少已经持续了一年。她认为，对软件来说，人们似乎更享受创造过程，而不是消费过程；她还指出，其实并没有多少人真的把软件当成内容来消费（[帖子](https://x.com/zarazhangrui/status/2134316320389026099)）。

### Nikunj Kothari

FPV Ventures 合伙人 Nikunj Kothari 认为，恐惧和自负让很多人没有真正用好 AI；他提到，当被问到使用情况时，不少人其实只是偶尔用一下 ChatGPT 或 Claude。他建议大家大量使用 AI，不断让它往深处推进，不要把它当 copilot，而要当成主管来用，并推动它主动做事。Kothari 还说，为孩子准备 AI 时代，要从教他们热爱学习、保持好奇开始，然后和他们一起学习（[帖子](https://x.com/nikunj/status/2134288652058382737)）。

### Dan Shipper

Every CEO Dan Shipper 认为，声称某项强大技术太危险、只有自己能用，同时又把这项技术攥在手里，是“道德上破产”的做法，尤其当这一举动还能巩固商业地位。他说，唯一前后一致的道德立场，是像审视别人一样审视自己、把同样的控制标准用在自己身上，或者让经过验证的开发者获得同等水平的访问权限；用全人类知识总和造出的东西，不能只留给自己，还称之为道德（[帖子](https://x.com/danshipper/status/2134325134206833023)）。

### Sam Altman

Sam Altman 向读者推荐了 Birch and Swinnerton-Dyer 关于 Q 上椭圆曲线的秩猜想（[帖子](https://x.com/sama/status/2134459705598894566)）。他还提到“Skydive for Windows”，并表示假期期间会向部分 Plus 用户开放一些访问权限（[帖子](https://x.com/sama/status/2134404866571399541)）。

## Podcast

### Unsupervised Learning: Ep 100: The State of Compute With Sail CEO Neil Movva

**核心结论：** AI 算力的下一阶段，不会只由谁拥有最快的芯片决定，而会由谁能把异构芯片、受限电力和艰难的可靠性工程，转化为最便宜、最可靠的 token 来决定。

Neil Movva 是 Sail 的 CEO，他预计 inference 会变成一场经济效率的较量，而不是单一供应商的垄断。他预测到 2028 年，非 NVIDIA 芯片将承担“轻松过半”的 inference 工作负载。他从三个维度评估芯片：FLOPS、memory bandwidth 和 scale-up networking，并预计专攻其中一两个维度的挑战者会胜出，而运营方会像拼马赛克一样组合不同硬件。training 则不同：NVIDIA 的文化惯性、训练失败的二元风险，以及多年积累的融资历史，都会让实验室不愿轻易换芯片。Movva 说：“The inference should be going to the lowest bidder.” 他还说，NVIDIA 的芯片非常出色，但“太擅长做其他事情”，因此未必始终是最便宜的选择。

在这里，NVIDIA 的供给分配策略很关键。Movva 认为，NVIDIA 会有意把供给分给长尾 neocloud，可能只把一半留给最大的实验室，这让小型买家在替代芯片成熟前获得一个窗口期。随着前沿实验室出价更高，这个窗口可能收窄。电力也是约束：Movva 指出，建 1000 个 1 兆瓦站点可能比建一个 1 吉瓦园区更可行；如果成本与电网价值不同，“兆瓦”也不是可以简单互换的单位。因此，Sail 希望在任何有富余算力的地方灵活采购，并按 token 出售 inference，而不是出租专用 GPU。

开源模型的经济学进一步支持这一策略。Movva 引用 OpenRouter 的数据指出，开源模型在 token 总量上占主导，而前沿实验室仍拿走约 70% 的收入；他认为开源服务商会在效率上竞争，而不是争每兆瓦收入。最难的是可靠性。机架功率密度已经从 2020 年 CPU 服务器的约 20 千瓦升到新 Rubin 系统的 200 千瓦，GPU 故障也比 CPU 服务更常见，而分布式系统又很难靠简单验证保证正确。Movva 说，有生产实战经验的资深工程师仍然不可替代，formal verification 也仍在推进中。

[来源：Unsupervised Learning](https://www.youtube.com/@RedpointAI)

## Blog

经过验证的博客 feed 中没有新的符合条件的内容。

Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders
