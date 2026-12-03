[English](../../en/daily/ai-digest-2026-12-03-Thu.md) | [中文](../../zh/daily/ai-digest-2026-12-03-Thu.md) | [Bilingual](./ai-digest-2026-12-03-Thu.md)

---

# AI Builders Digest

## Reader's Briefing / 导读

OpenAI pushed its Dots rollout to Plus subscribers and the EU, while Sam Altman also flagged a ChatGPT app redesign he likes much better. The product discussion around it is less about novelty than fit: Every CEO Dan Shipper relayed Andrew Ambrosino's view that Codex app features can become crutches when the next model makes them unnecessary, that Dot deliberately borrows the familiarity of a coworker, and that simplicity and sub-100 ms interactions are now the goal. ([OpenAI](https://x.com/thsottiaux/status/2128180097371021400), [Altman](https://x.com/sama/status/2128248766792618217), [Shipper](https://x.com/danshipper/status/2128176755274113260))

OpenAI 将 Dots 推送给 Plus 订阅用户和欧盟用户，Sam Altman 还提到他更喜欢新版 ChatGPT 应用的设计。围绕这次更新的讨论重点不是新鲜感，而是产品契合度：Every CEO Dan Shipper 转述了 Andrew Ambrosino 的看法，认为当下一代模型让某些功能变得不再必要时，Codex 应用里的这些功能就可能成为拐杖；Dot 有意借用同事般的熟悉感；简化体验并把每次点击控制在 100 毫秒以内，才是当前目标。

Google's Gemini is moving beyond Q&A. Google VP Josh Woodward said Gemini now accepts tasks free in 184 additional countries and territories, taking coverage from 6 to 184 in 15 days, with Europe next. He framed the shift as a background personal assistant that saves time and money, not just a chat box. ([rollout](https://x.com/joshwoodward/status/2128229982975689048), [Europe](https://x.com/joshwoodward/status/2128229984515006638))

Google 的 Gemini 正在从问答工具走向任务执行。Google VP Josh Woodward 表示，Gemini 现在可以在另外 184 个国家和地区免费接收任务，覆盖范围在 15 天内从 6 个增加到 184 个，欧洲是下一步。他把这种转变描述为能在后台节省时间和金钱的个人助理，而不只是一个聊天框。

Claude is taking an enterprise deployment path through AWS. The model can now run on premises via AWS AI Factories in approved geographies, with prompts and outputs staying in customer data centers while AWS builds and runs the infrastructure. Anthropic said new Claude models will follow AWS regional availability, and highlighted Garvan Institute scientists using Claude in disease research. ([on-premises](https://x.com/claudeai/status/2128280613883162826), [availability](https://x.com/claudeai/status/2128280617129275698), [research](https://x.com/claudeai/status/2128148913991397700))

Claude 正在通过 AWS 走企业部署路线。现在，获批地区的组织可以通过 AWS AI Factories 在本地运行 Claude，prompt 和输出都留在客户自己的数据中心，由 AWS 负责构建和运行基础设施。Anthropic 表示，新的 Claude 模型会跟随 AWS 各区域的可用情况上线，并提到 Garvan Institute 的科学家正在用 Claude 研究疾病。

The agent stack is filling in around models. Vercel shipped AI Gateway MCP tools that let a connected coding agent generate AI gateway text and decisions, and even images, while pointing toward MCP events for callbacks and batch inference; Next.js also gained experimental native Go routes and a faster compiler. FPV Ventures partner Nikunj Kothari made the case for reading raw traces and open-source model reasoning, where he sees remaining alpha. ([MCP](https://x.com/rauchg/status/2128193805446746423), [Next.js](https://x.com/rauchg/status/2128184275874746566), [traces](https://x.com/nikunj/status/2128331561821184437))

模型周围的 agent 工具链正在补齐。Vercel 推出了 AI Gateway MCP tools，让接入的 coding agent 能生成 AI Gateway 文本和决策，甚至生成图像，并展望通过 MCP events 支持回调和批量推理；Next.js 也加入了实验性的原生 Go routes 和更快的编译器。FPV Ventures partner Nikunj Kothari 则主张认真阅读 trace 和开源模型的原始推理，他认为这里仍有大量 alpha。

Two builders framed model access as a safety and fairness question. OpenAI's Thariq said internal models more powerful than public ones has felt contrary to fairness and abundance, though pricing and classifier design remain unresolved; Replit CEO Amjad Masad argued that the best safety proposals work with competitive dynamics, calling public deployment tied to RSI an elegant example. ([Thariq](https://x.com/trq212/status/2128294166715380114), [Masad](https://x.com/amasad/status/2128279527873028432))

两位从业者把模型访问权限放在安全与公平的框架下讨论。OpenAI 的 Thariq 认为，内部模型比公开模型更强，这违背公平与丰裕的精神，不过定价和分类器设计仍是难题；Replit CEO Amjad Masad 认为，最好的 AI 安全提案应当利用行业竞争动态，而不是与之对抗，并把 RSI 与公开发布挂钩称为一个优雅的例子。

Octant Bio CEO Sri Kosuri argued that drug discovery's bottleneck is not effort but bad models of biology. His bet is that LLMs may master the scientific method, the iterative process of making and testing bets, before they master biology itself, so the durable advantage belongs to teams that can generate high-quality experimental data, run many fast cycles, and evaluate claims through blinded competitions such as OpenADMET. ([Latent Space](https://www.youtube.com/watch?v=lOqm7UGEbwo))

Octant Bio CEO Sri Kosuri 认为，药物发现的瓶颈不是努力不够，而是对生物学的模型太差。他判断，LLM 可能先掌握科学方法，也就是不断提出假设、下注并验证的迭代过程，而不是先掌握生物学本身。因此，持久优势属于那些能生成高质量实验数据、快速跑很多轮迭代，并通过 OpenADMET 这类盲测竞赛评估结果的团队。

## X / Twitter

### Josh Woodward

Google VP Josh Woodward said users in 184 additional countries and territories can now give tasks to Gemini for free. With the new Gemini models, coverage went from 6 to 184 in 15 days, and he said Google hopes to enable the capability in Europe next. Woodward described the shift from treating AI like a Q&A machine to handing off tasks that Gemini can handle in the background as a personal assistant. ([task rollout](https://x.com/joshwoodward/status/2128229982975689048), [Europe](https://x.com/joshwoodward/status/2128229984515006638))

Google VP Josh Woodward 表示，Gemini 现在可以在另外 184 个国家和地区免费接收任务。借助新的 Gemini 模型，覆盖范围在 15 天内从 6 个增加到 184 个，他还表示希望下一步覆盖欧洲。Woodward 把这种转变描述为用户不再只把 AI 当作问答机器，而是把任务交给 Gemini，让它在后台像个人助理一样处理。

### Thibault Sottiaux

OpenAI's Thibault Sottiaux, who works on Codex and ChatGPT, said Dots are now available to users in the EU and to Plus subscribers, included in the plan. He invited users to give it a hard task, or not. ([post](https://x.com/thsottiaux/status/2128180097371021400))

在 OpenAI 负责 Codex 和 ChatGPT 的 Thibault Sottiaux 表示，Dots 现在已向欧盟用户和 Plus 订阅用户开放，并包含在套餐内。他还邀请用户给它一个难题，或者随便试试。

### Sam Altman

Sam Altman said Dots had arrived for Plus users and the EU. He also pointed to a redesign of the ChatGPT app that he likes much better. ([post](https://x.com/sama/status/2128248766792618217))

Sam Altman 表示，Dots 已向 Plus 用户和欧盟开放。他还提到新版 ChatGPT 应用的设计让他更喜欢。

### Claude

Claude, Anthropic's AI assistant, can now run on premises through AWS AI Factories in approved geographies. Organizations can keep prompts and outputs in their own data centers while AWS builds and runs the infrastructure. Anthropic said new Claude models will be available in AWS Regions as they launch, with availability varying by geography, and highlighted Sydney's Garvan Institute, where scientists use Claude to study disease and develop medicines. ([on-premises](https://x.com/claudeai/status/2128280613883162826), [regional availability](https://x.com/claudeai/status/2128280617129275698), [research](https://x.com/claudeai/status/2128148913991397700))

Anthropic 的 AI 助手 Claude 现在可以通过 AWS AI Factories 在获批地区本地部署。组织可以把 prompt 和输出留在自己的数据中心，由 AWS 构建并运行基础设施。Anthropic 还表示，新的 Claude 模型会在 AWS 各区域上线时同步提供，具体可用性因地区而异，并介绍了悉尼 Garvan Institute 的科学家使用 Claude 研究疾病、开发新药的工作。

### Thariq

OpenAI's Thariq, formerly on Claude Code at Anthropic, said having internal models that are more powerful than public ones has felt contrary to the spirit of fairness and abundance. He recognized RSI pacing benefits, while saying pricing and classifiers still raise tricky questions. ([post](https://x.com/trq212/status/2128294166715380114))

曾在 Anthropic 参与 Claude Code、现供职于 OpenAI 的 Thariq 表示，内部模型比公开模型更强，一直让他觉得违背公平与丰裕的精神。他认可 RSI 节奏带来的好处，但也指出定价和分类器仍有棘手问题。

### Amjad Masad

Replit CEO Amjad Masad argued that the best AI safety proposals use the industry's competitive dynamics instead of fighting them. He called tying RSI to public deployment an elegant example. ([post](https://x.com/amasad/status/2128279527873028432))

Replit CEO Amjad Masad 认为，最好的 AI 安全提案会利用行业的竞争动态，而不是与竞争对抗。他把 RSI 与公开发布挂钩称为一个优雅的例子。

### Guillermo Rauch

Vercel CEO Guillermo Rauch shipped AI Gateway MCP tools in Vercel MCP, letting a connected coding agent generate AI gateway text and decisions and, in his example, images. He expects MCP events to unlock callbacks for image and video generation and batch AI inference. Vercel also added experimental native Go routes to Next.js and a much faster compiler. ([MCP](https://x.com/rauchg/status/2128193805446746423), [Next.js](https://x.com/rauchg/status/2128184275874746566))

Vercel CEO Guillermo Rauch 在 Vercel MCP 中推出了 AI Gateway MCP tools，让接入的 coding agent 能生成 AI Gateway 文本和决策，按他的例子还能生成图像。他预计，MCP events 广泛部署后，图像和视频生成回调、批量 AI 推理调度都会变得更强。Vercel 还为 Next.js 加入了实验性的原生 Go routes 支持，并显著提升了编译器速度。

### Nikunj Kothari

FPV Ventures partner Nikunj Kothari urged founders to read their traces, arguing there is still a lot of alpha in trace data and the raw reasoning of open-source models. He added that he still cannot believe people do not read their traces. ([post](https://x.com/nikunj/status/2128331561821184437))

FPV Ventures partner Nikunj Kothari 建议创始人认真阅读 trace，认为 trace 数据和开源模型的原始推理中仍有大量 alpha。他说自己仍然很难相信很多人不看 trace。

### Dan Shipper

Every CEO Dan Shipper relayed lessons from Andrew Ambrosino, who helped build the Codex app. Ambrosino said the app has too much in it, that some features become crutches when newer models no longer need them, and that the team is nearing the point of deleting some of it. He defended Dot's skeuomorphic coworker design as a familiar way to surface suggestions instead of presenting an empty box, while arguing the app needs to get back to simplicity and clicks under 100 milliseconds. The discussion centers on building for models that can change every three months. ([post](https://x.com/danshipper/status/2128176755274113260))

Every CEO Dan Shipper 转述了参与构建 Codex 应用的 Andrew Ambrosino 的经验。Ambrosino 承认应用里塞了太多东西，一些功能会在新模型不再需要它们时变成拐杖，团队已经接近需要删掉一部分内容的阶段。他还解释了 Dot 为什么有意做得像同事一样熟悉，目的是主动给出建议，而不是让用户面对一个空白输入框；同时，应用需要回到简单、快速，把每次点击控制在 100 毫秒以内。整段讨论的核心，是为每三个月就可能变化的模型做产品。

## Podcast

### 🔬 Why LLMs May Get the Scientific Method Before They Get Biology — Sri Kosuri, Octant

**The Takeaway:** Drug discovery is limited less by effort than by bad models of biology, and LLMs may become better at the scientific method than at biology itself.

**核心结论：** 药物发现真正的限制，不是努力不够，而是对生物学的模型太差；LLM 也许会更擅长科学方法，而不是直接理解生物学。

Sri Kosuri, co-founder and CEO of Octant Bio, has spent his career making biology programmable at scale: refactoring the T7 bacteriophage genome, working in George Church's lab, and later becoming a UCLA professor before founding Octant. His company now has its first drug in clinical trials and is building OpenADMET, a blinded competition around small-molecule safety.

Octant Bio 联合创始人兼 CEO Sri Kosuri 的职业生涯一直在把生物学变成可规模化操作的系统：他重构过 T7 噬菌体基因组，在 George Church 实验室工作过，后来成为 UCLA 教授，之后创立 Octant。现在，Octant 的首个药物已进入临床试验，公司还在建设 OpenADMET，这是一个围绕小分子安全性的盲测竞赛。

His central complaint is that data volume is often mistaken for insight. A model can predict gene expression across arbitrary perturbations, but if nobody can explain what decision that changes, the exercise is empty. The same gap appears in teams: the best experimentalists understand computation enough to see its limits, and the best modelers understand the messiness of the underlying experiment. Kosuri treats that overlap as a superpower, which is why Octant deliberately uses open-source models that may trail the frontier by months or years and concentrates its investment in differentiated experiments and data.

他最核心的批评，是把数据量误当成洞察。模型当然可以预测任意扰动下的基因表达，但如果没人能说清这个预测会改变哪个决策，这项练习就是空的。团队里也有同样的断层：最好的实验人员要懂一些计算，才知道计算的边界；最好的建模者也要理解实验本身的粗糙与不确定。Kosuri 把这种交叉能力视为超能力，所以 Octant 有意使用可能落后前沿几个月到几年的开源模型，把资源集中在真正有差异的实验和数据上。

That logic extends to drug hunting. Octant builds comprehensive mutational maps and runs thousands of experiments a week, then uses those loops to search for small-molecule correctors that rescue misfolded proteins. Kosuri believes the next step is an agentic decision layer that can take bets across long, uncertain programs, but only after the program record and execution layer exist. The Ginkgo Bioworks project with OpenAI ran four cycles; Octant can run about 500 platform cycles in the same period.

这套逻辑也延伸到药物猎取。Octant 会构建尽可能完整的突变图谱，每周运行成千上万个实验，再用这些循环寻找能修复错误折叠蛋白的小分子 correctors。Kosuri 认为下一步是建立 agentic 决策层，在周期长、不确定性高的项目里持续下注，但前提是先有 program record 和执行层。Ginkgo Bioworks 与 OpenAI 的项目跑了四轮，而 Octant 在同样时间里可以跑大约 500 轮平台循环。

For him, the missing infrastructure is evaluation. OpenADMET borrows the logic of CASP and the Protein Data Bank: large, well-designed datasets plus blinded tests that tell the field who is actually making progress. Current results show the field is not yet differentiated, much as protein folding looked before AlphaFold. As Kosuri puts it, “Drug discovery is bad not because people are idiots... it's bad 'cause we have bad models.” The implication is blunt: more hype will not close the gap, but better experiments, better benchmarks, and more cycles might.

在他看来，真正缺失的基础设施是评估。OpenADMET 借用了 CASP 和 Protein Data Bank 的思路：用设计良好的大型数据集和盲测，告诉整个领域谁真的在进步。目前的结果显示，各家方法还没有明显拉开差距，就像 AlphaFold 出现前的蛋白质折叠领域。Kosuri 的原话是：“Drug discovery is bad not because people are idiots... it's bad 'cause we have bad models.” 意思很直接：更多宣传补不上差距，更好的实验、更好的基准和更多轮迭代才有可能。

https://www.youtube.com/watch?v=lOqm7UGEbwo

## Blog

The validated blog feed contained no new qualifying items.

已验证的博客 feed 中没有新的合格内容。

Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders
