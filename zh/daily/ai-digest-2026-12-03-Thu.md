[English](../../en/daily/ai-digest-2026-12-03-Thu.md) | [中文](./ai-digest-2026-12-03-Thu.md) | [双语](../../bilingual/daily/ai-digest-2026-12-03-Thu.md)

---

# AI Builders Digest

## 导读

OpenAI 将 Dots 推送给 Plus 订阅用户和欧盟用户，Sam Altman 还提到他更喜欢新版 ChatGPT 应用的设计。围绕这次更新的讨论重点不是新鲜感，而是产品契合度：Every CEO Dan Shipper 转述了 Andrew Ambrosino 的看法，认为当下一代模型让某些功能变得不再必要时，Codex 应用里的这些功能就可能成为拐杖；Dot 有意借用同事般的熟悉感；简化体验并把每次点击控制在 100 毫秒以内，才是当前目标。([OpenAI](https://x.com/thsottiaux/status/2128180097371021400), [Altman](https://x.com/sama/status/2128248766792618217), [Shipper](https://x.com/danshipper/status/2128176755274113260))

Google 的 Gemini 正在从问答工具走向任务执行。Google VP Josh Woodward 表示，Gemini 现在可以在另外 184 个国家和地区免费接收任务，覆盖范围在 15 天内从 6 个增加到 184 个，欧洲是下一步。他把这种转变描述为能在后台节省时间和金钱的个人助理，而不只是一个聊天框。([上线范围](https://x.com/joshwoodward/status/2128229982975689048), [欧洲](https://x.com/joshwoodward/status/2128229984515006638))

Claude 正在通过 AWS 走企业部署路线。现在，获批地区的组织可以通过 AWS AI Factories 在本地运行 Claude，prompt 和输出都留在客户自己的数据中心，由 AWS 负责构建和运行基础设施。Anthropic 表示，新的 Claude 模型会跟随 AWS 各区域的可用情况上线，并提到 Garvan Institute 的科学家正在用 Claude 研究疾病。([本地部署](https://x.com/claudeai/status/2128280613883162826), [区域可用性](https://x.com/claudeai/status/2128280617129275698), [科研应用](https://x.com/claudeai/status/2128148913991397700))

模型周围的 agent 工具链正在补齐。Vercel 推出了 AI Gateway MCP tools，让接入的 coding agent 能生成 AI Gateway 文本和决策，甚至生成图像，并展望通过 MCP events 支持回调和批量推理；Next.js 也加入了实验性的原生 Go routes 和更快的编译器。FPV Ventures partner Nikunj Kothari 则主张认真阅读 trace 和开源模型的原始推理，他认为这里仍有大量 alpha。([MCP](https://x.com/rauchg/status/2128193805446746423), [Next.js](https://x.com/rauchg/status/2128184275874746566), [trace](https://x.com/nikunj/status/2128331561821184437))

两位从业者把模型访问权限放在安全与公平的框架下讨论。OpenAI 的 Thariq 认为，内部模型比公开模型更强，这违背公平与丰裕的精神，不过定价和分类器设计仍是难题；Replit CEO Amjad Masad 认为，最好的 AI 安全提案应当利用行业竞争动态，而不是与之对抗，并把 RSI 与公开发布挂钩称为一个优雅的例子。([Thariq](https://x.com/trq212/status/2128294166715380114), [Masad](https://x.com/amasad/status/2128279527873028432))

Octant Bio CEO Sri Kosuri 认为，药物发现的瓶颈不是努力不够，而是对生物学的模型太差。他判断，LLM 可能先掌握科学方法，也就是不断提出假设、下注并验证的迭代过程，而不是先掌握生物学本身。因此，持久优势属于那些能生成高质量实验数据、快速跑很多轮迭代，并通过 OpenADMET 这类盲测竞赛评估结果的团队。([Latent Space](https://www.youtube.com/watch?v=lOqm7UGEbwo))

## X / Twitter

### Josh Woodward

Google VP Josh Woodward 表示，Gemini 现在可以在另外 184 个国家和地区免费接收任务。借助新的 Gemini 模型，覆盖范围在 15 天内从 6 个增加到 184 个，他还表示希望下一步覆盖欧洲。Woodward 把这种转变描述为用户不再只把 AI 当作问答机器，而是把任务交给 Gemini，让它在后台像个人助理一样处理。([任务上线](https://x.com/joshwoodward/status/2128229982975689048), [欧洲](https://x.com/joshwoodward/status/2128229984515006638))

### Thibault Sottiaux

在 OpenAI 负责 Codex 和 ChatGPT 的 Thibault Sottiaux 表示，Dots 现在已向欧盟用户和 Plus 订阅用户开放，并包含在套餐内。他还邀请用户给它一个难题，或者随便试试。([帖子](https://x.com/thsottiaux/status/2128180097371021400))

### Sam Altman

Sam Altman 表示，Dots 已向 Plus 用户和欧盟开放。他还提到新版 ChatGPT 应用的设计让他更喜欢。([帖子](https://x.com/sama/status/2128248766792618217))

### Claude

Anthropic 的 AI 助手 Claude 现在可以通过 AWS AI Factories 在获批地区本地部署。组织可以把 prompt 和输出留在自己的数据中心，由 AWS 构建并运行基础设施。Anthropic 还表示，新的 Claude 模型会在 AWS 各区域上线时同步提供，具体可用性因地区而异，并介绍了悉尼 Garvan Institute 的科学家使用 Claude 研究疾病、开发新药的工作。([本地部署](https://x.com/claudeai/status/2128280613883162826), [区域可用性](https://x.com/claudeai/status/2128280617129275698), [科研应用](https://x.com/claudeai/status/2128148913991397700))

### Thariq

曾在 Anthropic 参与 Claude Code、现供职于 OpenAI 的 Thariq 表示，内部模型比公开模型更强，一直让他觉得违背公平与丰裕的精神。他认可 RSI 节奏带来的好处，但也指出定价和分类器仍有棘手问题。([帖子](https://x.com/trq212/status/2128294166715380114))

### Amjad Masad

Replit CEO Amjad Masad 认为，最好的 AI 安全提案会利用行业的竞争动态，而不是与竞争对抗。他把 RSI 与公开发布挂钩称为一个优雅的例子。([帖子](https://x.com/amasad/status/2128279527873028432))

### Guillermo Rauch

Vercel CEO Guillermo Rauch 在 Vercel MCP 中推出了 AI Gateway MCP tools，让接入的 coding agent 能生成 AI Gateway 文本和决策，按他的例子还能生成图像。他预计，MCP events 广泛部署后，图像和视频生成回调、批量 AI 推理调度都会变得更强。Vercel 还为 Next.js 加入了实验性的原生 Go routes 支持，并显著提升了编译器速度。([MCP](https://x.com/rauchg/status/2128193805446746423), [Next.js](https://x.com/rauchg/status/2128184275874746566))

### Nikunj Kothari

FPV Ventures partner Nikunj Kothari 建议创始人认真阅读 trace，认为 trace 数据和开源模型的原始推理中仍有大量 alpha。他说自己仍然很难相信很多人不看 trace。([帖子](https://x.com/nikunj/status/2128331561821184437))

### Dan Shipper

Every CEO Dan Shipper 转述了参与构建 Codex 应用的 Andrew Ambrosino 的经验。Ambrosino 承认应用里塞了太多东西，一些功能会在新模型不再需要它们时变成拐杖，团队已经接近需要删掉一部分内容的阶段。他还解释了 Dot 为什么有意做得像同事一样熟悉，目的是主动给出建议，而不是让用户面对一个空白输入框；同时，应用需要回到简单、快速，把每次点击控制在 100 毫秒以内。整段讨论的核心，是为每三个月就可能变化的模型做产品。([帖子](https://x.com/danshipper/status/2128176755274113260))

## Podcast

### 🔬 为什么 LLM 可能先掌握科学方法，再掌握生物学：Octant 的 Sri Kosuri

**核心结论：** 药物发现真正的限制，不是努力不够，而是对生物学的模型太差；LLM 也许会更擅长科学方法，而不是直接理解生物学。

Octant Bio 联合创始人兼 CEO Sri Kosuri 的职业生涯一直在把生物学变成可规模化操作的系统：他重构过 T7 噬菌体基因组，在 George Church 实验室工作过，后来成为 UCLA 教授，之后创立 Octant。现在，Octant 的首个药物已进入临床试验，公司还在建设 OpenADMET，这是一个围绕小分子安全性的盲测竞赛。

他最核心的批评，是把数据量误当成洞察。模型当然可以预测任意扰动下的基因表达，但如果没人能说清这个预测会改变哪个决策，这项练习就是空的。团队里也有同样的断层：最好的实验人员要懂一些计算，才知道计算的边界；最好的建模者也要理解实验本身的粗糙与不确定。Kosuri 把这种交叉能力视为超能力，所以 Octant 有意使用可能落后前沿几个月到几年的开源模型，把资源集中在真正有差异的实验和数据上。

这套逻辑也延伸到药物猎取。Octant 会构建尽可能完整的突变图谱，每周运行成千上万个实验，再用这些循环寻找能修复错误折叠蛋白的小分子 correctors。Kosuri 认为下一步是建立 agentic 决策层，在周期长、不确定性高的项目里持续下注，但前提是先有 program record 和执行层。Ginkgo Bioworks 与 OpenAI 的项目跑了四轮，而 Octant 在同样时间里可以跑大约 500 轮平台循环。

在他看来，真正缺失的基础设施是评估。OpenADMET 借用了 CASP 和 Protein Data Bank 的思路：用设计良好的大型数据集和盲测，告诉整个领域谁真的在进步。目前的结果显示，各家方法还没有明显拉开差距，就像 AlphaFold 出现前的蛋白质折叠领域。Kosuri 的原话是：“Drug discovery is bad not because people are idiots... it's bad 'cause we have bad models.” 意思很直接：更多宣传补不上差距，更好的实验、更好的基准和更多轮迭代才有可能。

https://www.youtube.com/watch?v=lOqm7UGEbwo

## Blog

已验证的博客 feed 中没有新的合格内容。

Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders
