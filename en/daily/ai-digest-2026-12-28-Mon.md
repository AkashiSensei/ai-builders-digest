[English](./ai-digest-2026-12-28-Mon.md) | [中文](../../zh/daily/ai-digest-2026-12-28-Mon.md) | [Bilingual](../../bilingual/daily/ai-digest-2026-12-28-Mon.md)

---

# AI Builders Digest

## Reader's Briefing

The shelf life of agent scaffolding is collapsing. Box CEO Aaron Levie calls this the agent bitter lesson: model progress can erase a constraint or workaround every 3 to 6 months, so agent architectures need to change in fundamental ways and rigid designs become liabilities. He recommends a flexible architecture and zero sentimentality toward prior work, with teams shifting from tightly constraining agents to safely expanding what they can do.

Compute supply remains tight despite political and demand uncertainty. Sail CEO Neil Movva says new data-center approvals are getting harder, especially for large facilities near population centers, pushing the industry toward modular projects and locations with more abundant power. Even if roughly 20% of NVIDIA chip demand has disappeared with a class of buyers, he says asking rates for new three-year contracts have not fallen and prices are still rising.

NVIDIA's support for the neocloud long tail is a finite buffer, not a permanent moat. Movva says NVIDIA has allocated meaningful supply to smaller cloud buyers to keep its ecosystem diverse, buying time for AMD, Intel, Trainium, TPU, and challengers to mature. He expects non-NVIDIA chips to handle the majority of inference by 2028, while NVIDIA keeps training because failed training runs are binary and hard to price or insure.

Training, post-training, and inference will not follow the same economics. Movva sees NVIDIA retaining a strong training lead, but he expects inference to be disaggregated across a mosaic of chips that win on FLOPS, memory bandwidth, or scale-up networking. He also warns that post-training as a service is a treadmill: enterprises should plan for a model's useful life to be only about two to three months, and many lack the expertise or data to keep pace.

Reliability and power density are now first-order constraints. Movva notes that rack power has risen from roughly 20 kilowatts five years ago to around 200 kilowatts for new Rubin systems, making liquid cooling and failure handling central. Because distributed GPU systems are hard to verify and fail more often than CPUs, experienced production engineers remain valuable, and he expects formal verification to become a discipline closer to test coverage.

Simple, narrowly matched systems are beating generic abstractions. Peter Yang finds Claude Projects strong for coding apps and games with multiple parallel features, but less suited to deep single-thread knowledge work; Swyx points out that Hacker News still serves 70 million daily visits from humans and agents on a decade-old single-box architecture. Compute markets face a similar constraint: Movva says GPUs are not fungible because contiguous cluster size has nonlinear value and SLA quality is hard to standardize, while OpenRouter data he cites shows open-source models taking about 70% of token volume but frontier labs still capturing 70% of revenue.

## X / Twitter

### Swyx

In a quote post about the infrastructure behind Hacker News, Swyx highlights that its single-box architecture has not changed in a decade while now handling 70 million visits per day from humans and agents. He notes the setup uses an Intel Xeon E5-2637 v4 CPU, FreeBSD SMP with two packages of four cores and two hardware threads, mirrored SSDs for data, and mirrored magnetic disks for logs.

[Source](https://x.com/swyx/status/2137315027711643712)

### Peter Yang

Peter Yang argues that Claude Projects works well for coding apps and games because it lets him work on multiple features at once, but it is less compelling for knowledge work where he prefers to go deep on a single thread. He also pushed back on gamers on Reddit who claim AI cannot create anything good, describing that skepticism as denial.

[Source 1](https://x.com/petergyang/status/2137393998381953215) | [Source 2](https://x.com/petergyang/status/2137339572547883505)

### Box CEO Aaron Levie

Aaron Levie argues that the agent bitter lesson is real: the half-life of scaffolding built to make agents effective is unlike anything tech has seen, and agent architectures are likely to change fundamentally every 3 to 6 months as new model capabilities erase old workarounds. He says teams should expand what agents can do safely rather than over-constraining them, drop prior designs as soon as models make them unnecessary, and avoid sentimentality about work they may have spent quarters or years building.

[Source](https://x.com/levie/status/2137398295471509893)

## Podcast

### Unsupervised Learning: Ep 100: The State of Compute With Sail CEO Neil Movva

**The Takeaway:** The next phase of AI compute belongs to operators who can turn constrained power, heterogeneous chips, and unreliable infrastructure into cheap tokens, not to whoever captures the highest revenue per megawatt.

Sail CEO Neil Movva, whose company is focused on efficiency and distributed compute, argues that compute markets are far less commoditized than the hype suggests. Data-center approvals are getting harder, especially for large facilities near population centers, so developers are shifting toward modular sites and locations with more abundant power. Even after a large class of NVIDIA buyers disappeared, Movva says asking rates for new three-year data-center contracts have not fallen, and prices are still rising. The bigger market signal is NVIDIA's decision to allocate meaningful supply to small neoclouds: it keeps the ecosystem diverse and buys time for AMD, Intel, Trainium, TPU, and other alternatives to mature.

That diversification matters most in inference. Movva expects non-NVIDIA chips to handle the majority of inference workloads by 2028, because inference can be disaggregated across specialized chips that win on FLOPS, memory bandwidth, or scale-up networking. Training is different: he thinks NVIDIA's performance lead and cultural momentum will persist because a failed training run is binary and hard to price or insure. He also sees post-training services as a treadmill, warning that enterprises should expect a model's useful life to be only about two to three months.

The operational bottleneck is reliability. Rack power density has jumped from roughly 20 kilowatts five years ago to around 200 kilowatts for new Rubin systems, making liquid cooling and failure handling central. Movva says reliable distributed systems remain hard to verify, so senior engineers with production scars still matter, even as he expects formal verification to become more systematic. Compute marketplaces also remain immature because contiguous clusters are non-fungible and SLA quality is hard to standardize.

His strategy follows the economics rather than the headlines. He cites OpenRouter data showing open-source models now account for roughly 70% of token volume while frontier labs still capture 70% of revenue, and argues that Sail can compete by buying cheap, long-tail supply and selling tokens rather than dedicated GPUs. "Efficiency is moral good. We are the efficiency company. We don't let GPUs go to waste."

[Episode link](https://www.youtube.com/@RedpointAI)

## Blog

The validated blog feed contained no new qualifying items for this digest.

Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders
