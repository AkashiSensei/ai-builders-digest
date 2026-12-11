[English](./ai-digest-2026-12-10-Thu.md) | [中文](../../zh/daily/ai-digest-2026-12-10-Thu.md) | [Bilingual](../../bilingual/daily/ai-digest-2026-12-10-Thu.md)

---

# AI Builders Digest

## Reader's Briefing
AI product surfaces are getting both more public and more programmable. Anthropic's Claude introduced Explore, a page for browsing shared artifacts and remixing them, with company-specific pages for Team and Enterprise customers and a public page that anyone can browse without logging in, though it is not available in the EU or UK. Notion shipped custom views, a feature Ryo Lu prototyped in 2024 with Cursor and Claude 3.5. Vercel paired a Google AI partnership for Ultra subscriptions with a builder program that donates $300,000 in AI Gateway and v0 credits to dearcchq and gives Hack Club members free AI Gateway Token Pass subscriptions.

The bottleneck is moving from code generation to attention and editorial judgment. Peter Yang argues that product teams have over-indexed on shipping 1,000+ pull requests and software factories while leaving harder questions unanswered: why was this made, does it solve anyone's problem, does it make the product better, and how do we know. Nikunj Kothari's favorite prompt for finishing an essay asks the model to read it aloud and flag every sentence that does not sing. Dan Shipper's team ran experiments showing AI can detect both "slop chop," where polished sentences fail to follow from one another, and writing that leaks process and caveats; their Jev detector reached 84% accuracy, tied with Sonnet 5.5.

Agent-era management is being rethought around explicit scoreboards. Garry Tan proposes a quantified evaluation bench for outcomes, cost, and latency, with the losing team forfeiting headcount and token budget. He also predicts that every startup may need a skunk works AI team to disrupt its own codebase every 18 months. The common thread is that agent capacity is no longer scarce enough to be its own strategy; teams need measurable stakes and periodic self-disruption.

Infrastructure housekeeping is becoming urgent. Guillermo Rauch warned that Apple has joined Google Chrome in deprecating ECDSA P-256 keys for certificate authorities starting March 15, 2027, after which affected sites and iOS or macOS apps will refuse to connect; Vercel is rolling out P-384 certificates automatically. Matt Turck also tried to untangle the AI infrastructure name game, clarifying that Nscale is not buying Anyscale, unlike Scale, which was acquired, while Scaleway is European like Nscale.

The bubble debate is really a debate about verifiability and timing. Walleye Capital CEO Will England expects the build-out to consume 3.5% of GDP over five years, more than highways and electricity, and agrees that AI is probably in a bubble, but insists it is not evenly distributed. He argues that closed, verifiable domains such as math and code are different from markets, which are open games where participation changes the output, and from biology and the physical world, which are messy in their own ways. Being right about the real world can still mean losing money if the timing is wrong. Sequoia partner Lauren Reeder sees coding capability spilling into robotics control software and looks for founders who can create new markets rather than founders who merely fit a static terminal-value model.

Robotics and hardware still hinge on defensibility rather than novelty. Aditya Agarwal highlighted Noble Machines' Moby, a robot built for job sites that "even wears work boots," and praised the team's ability to turn dollars into shipped machines. The podcast conversation adds a useful filter: capital intensity is not automatically bad if the work is genuinely hard and differentiated, but humanoids and other physical bets still face manufacturing, liability, and economic questions that software does not.

## X / Twitter
### Swyx
Swyx used "vision banana" examples to argue that visual perception is far less settled than it looks: a reasonable observer could defend either interpretation, and the problem is as open-ended as intelligence itself. He also tracked a major Apple Podcasts ranking change that now weighs listening patterns and completion rates, retired the easily gamed "new follows" page, and cleared out obvious junk. He said the new rankings look better for broad measures of show quality and influence, even though his own show slipped a few places.

Sources: https://x.com/swyx/status/2130672517320949942 https://x.com/swyx/status/2130639720166404205

### Boris Cherny, who works on Claude at Anthropic
Boris Cherny recalled getting Sonnet 3.5 to draw a ham sandwich and a coffee in 2024 and being surprised that it worked. He wrote about that sandwich, his grandfather's punch cards, and where he thinks AI is headed for The New York Times, and said he is hopeful even though he is not sure where it all goes.

Source: https://x.com/bcherny/status/2130776914809979363

### Peter Yang, who publishes practical AI tutorials and interviews
Peter Yang argues that the bottleneck for product development is no longer code but human attention. He thinks the industry has focused too much on shipping 1,000+ pull requests and building software factories, and he praises Karri Saarinen's Orbit keynote for asking questions that have not gotten easier: Why was this made? Does it solve anyone's problem? Does it make the product better? How do we know? Yang is excited about Linear's new direction toward what actually matters.

Source: https://x.com/petergyang/status/2130828048664871185

### Vercel CEO Guillermo Rauch
Vercel CEO Guillermo Rauch flagged a hard deadline for certificate authorities: Apple has joined Google Chrome in deprecating ECDSA P-256 keys on March 15, 2027, after which affected sites and iOS or macOS apps will hit a security error and refuse to connect. Vercel is already rolling out P-384 certificates automatically. He also announced a partnership with Google AI to bring Google AI Ultra subscriptions into Vercel, and a Vercel AI program donating $300,000 in AI Gateway and v0 credits to dearcchq and distributing free AI Gateway Token Pass subscriptions to Hack Club members.

Sources: https://x.com/rauchg/status/2130844732251324793 https://x.com/rauchg/status/2130797506183467454 https://x.com/rauchg/status/2130788550509830350

### Designer Ryo Lu
Ryo Lu announced that custom views are now live in Notion. He prototyped the feature in 2024 with Cursor and Claude 3.5 and called defining your own views with code one of the last missing Lego blocks in the Notion universe.

Source: https://x.com/ryolu_/status/2130575864945602692

### Y Combinator President and CEO Garry Tan
Garry Tan wants agent teams to compete on a quantified evaluation bench that measures outcomes, cost, and latency, with the losing team giving up headcount and token budget. He also predicts that every startup may need to spin up a skunk works AI team to disrupt its own codebase every 18 months.

Sources: https://x.com/garrytan/status/2130828544985149816 https://x.com/garrytan/status/2130828309609255196

### FirstMark Capital VC and MAD Podcast host Matt Turck
Matt Turck tried to clear up a wave of confusion in AI infrastructure names. Nscale is not buying Anyscale, unlike Scale, which was acquired, and Scaleway is European like Nscale.

Source: https://x.com/mattturck/status/2130824300663800100

### FPV Ventures partner Nikunj Kothari
Nikunj Kothari shared his favorite prompt for finishing an essay: "read it out aloud, make sure every sentence sings. tell me where it doesn't." In his limited evals, it works far better than anything else at getting the right message across, even if asking a computer to hear what "sings" feels absurd.

Source: https://x.com/nikunj/status/2130565589131477298

### Every CEO Dan Shipper
Dan Shipper's team asked whether AI can reliably detect "slop chop," the AI-writing flaw where every sentence sounds crisp and polished but the sentences do not follow from one another. The answer was yes, through a method he found surprising. In a second experiment, they asked whether AI can detect when writing leaks context, process, and irrelevant caveats instead of letting the result stand cleanly; their Jev detector hit 84% accuracy, tied with Sonnet 5.5.

Sources: https://x.com/danshipper/status/2130712074187657332 https://x.com/danshipper/status/2130750427490578507

### SPC general partner Aditya Agarwal
Aditya Agarwal highlighted Noble Machines' Moby, a robot built for job sites that "even wears work boots." He said nobody in robotics turns dollars into shipped machines like Wei and the Noble Machines team, and noted that SPC is a proud supporter.

Source: https://x.com/adityaag/status/2130778387258159545

### Anthropic's Claude
Claude introduced Explore, a new page for finding artifacts people share and making your own version. Team and Enterprise customers get their own Explore page, while anyone can browse a public page with ideas from Anthropic and other creators; it is in beta on web and desktop and is not available in the EU or UK. To show an artifact on a company's Explore page, users must turn on "Show on Explore," and on Enterprise plans Explore stays off until an owner enables it. On the Ultra plan, users can claim a username and make their profile public in supported regions.

Sources: https://x.com/claudeai/status/2130738235211129256 https://x.com/claudeai/status/2130738238063354047 https://x.com/claudeai/status/2130738241930481735

## Podcast
### Is AI a Bubble? A VC and a Hedge Fund CEO Weigh In
**The Takeaway:** The AI build-out can be both enormous and uneven, so the winning question is not whether the bubble exists but which parts of the stack can convert spending into durable, verifiable returns before the timing turns.

Will England, CEO and chief investment officer of Walleye Capital, runs an $18 billion hedge fund with about 100 strategies, and he thinks the current build-out could consume 3.5% of GDP over the next five years, more than we spent on highways and electricity. He is also comfortable saying the market is in a bubble. His qualifier is the important part: "I very much agree, but it's not evenly distributed." England, a mathematician by training, thinks in distributions of outcomes rather than spot estimates, because that is what actual prices do every day. His warning for anyone who assumes the obvious trade will work is blunt: "You can be right in terms of what's going to happen in the real world and still lose a lot of money in financial assets if you get the timing wrong."

That distinction drives his view of where AI travels next. Math and code are closed, verifiable systems, and models are getting very good there. Markets are open games where participation changes the output, while biology and the physical world are messy in ways that run into manufacturing, liability, and human immune systems. England notes that radiologists have been predicted to disappear for roughly 30 years and are still here, not because the technology is impossible but because adoption is messy.

Lauren Reeder, a Sequoia Capital partner who invests early and at seed, is more optimistic about the spillover. She argues that coding ability transfers into robotics control software: one team that once needed six months to set up a robotic arm did it in two weeks because models filled in the control parameters. She looks less at terminal value than at market opportunity and founders who can create new markets, citing Sequoia's seed investment in Nvidia 25 years ago. She also sees companies such as Harvey, Pace, Serval, and Profound building from the customer back to close the diffusion gap.

The practical synthesis is that compute may stay constrained through next year and probably into 2028, but capital intensity alone does not decide the winner. Hard, differentiated work can keep value; commoditized capacity cannot.

Source: https://www.youtube.com/watch?v=qnMXWDf4_lQ

## Blog
The validated feed contained no new qualifying blog posts for this run.

Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders
