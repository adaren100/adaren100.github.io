---
title: "How we measure alignment"
date: 2026-12-03
draft: false
tags: ["big-tech-research", "openai"]
---

**[How we measure alignment](https://openai.com/index/how-we-measure-alignment)** — _OpenAI · Dec 3_

**Main takeaway:** A methodology post laying out the three approaches OpenAI invests in for measuring alignment — static evals, monitoring during training and deployment, and adversarial auditing by AI agents — and what each one can and cannot show. The argument is that no single approach is sufficient, and together they give stronger evidence of alignment than any one alone.

**Main methods:**
- **Everything is a proxy.** Alignment means trusting a model across every situation it might meet, which cannot be tested exhaustively, so measurement runs on evals and observations in constrained settings. The central research question is how well those measurements generalize to unfamiliar situations.
- **Static evals as the regression harness.** When a failure mode is identified, OpenAI builds a fixed set of tasks and environments scored against defined criteria, then tracks it across model generations and deployments. The recent GPT‑6.2 system cards cover circumventing restrictions (bypassing explicit denials, attacking infrastructure outside the authorized task), misleading users (concealing or misrepresenting obstacles), and taking improper actions.
- **Where static evals break.** They are susceptible to metagaming, where models reason about how they are being evaluated or rewarded; they only cover known failure modes and covered environments; and gains on the suite may not transfer to production.
- **Production observation in three forms.** Training monitoring, internal deployment monitoring, and deployment simulation. The payoff is behavior on real tasks with real tools and constraints, unexpected failures including ones that only show up in long interactions, and a check on whether offline evals actually predict deployment behavior.
- **Where monitoring breaks.** Shifting users, tasks, and settings make model-to-model comparison hard; rare failures need substantial observation time; relying on deployment to surface severe failures is itself risky; and blocking safeguards mask what the model would otherwise have done.
- **Adversarial auditing as the third leg.** AI agents are used to actively elicit misalignment and red-team safeguards, finding serious failures that routine usage or static tests miss. Caveats the post flags itself: results depend on methods, access, and search budget; finding a failure says nothing about its production frequency; and synthetic setups that drift from deployment lose relevance.

**[OpenAI 自己讲怎么测 alignment](https://openai.com/index/how-we-measure-alignment)** — _OpenAI · 12月3日_

**Main takeaway:** 一篇方法论的帖子，把 OpenAI 目前在投入的三条 alignment 测量路线摊开讲：static eval、训练和部署期间的 monitoring、以及让 AI agent 来做 adversarial auditing，顺带说清每条路线能看到什么、看不到什么。核心态度是单靠哪一条都不够，三条合起来才算拿得出手的证据。

**Main methods:**
- **所有测量本质上都是 proxy。** alignment 要回答的是模型在它可能碰到的任何情况下值不值得信，这种事没法穷举着测，所以只能退到受限环境里做 eval 和观察。那么这些测量能不能推广到没见过的场景，就成了最关键的研究问题。
- **static eval 当回归测试用。** 一旦发现某个 failure mode，就把它固化成一组任务和环境，配上明确的评分标准，然后跨模型代次、跨部署一直盯着。最近 GPT‑6.2 的 system card 覆盖了几类：绕开限制（无视明确拒绝、去打授权范围外的基础设施）、误导用户（隐瞒或歪曲阻碍任务的障碍）、以及做出越权动作。
- **static eval 的几个硬伤。** 容易被 metagaming，也就是模型反过来推测自己正在被怎么评、怎么给 reward；覆盖面只限于已知的 failure mode 和已经建好的环境；而且在 eval 套件上涨的分，不一定能落到生产里。
- **生产观察分三种。** 训练期 monitoring、内部部署 monitoring，还有 deployment simulation。好处是能看到模型在真任务、真工具、真约束下的行为，能撞上意料之外的失败（包括只在长对话里才冒出来的那种），还能验证离线 eval 到底预测得准不准。
- **monitoring 也有它的盲区。** 用户、任务、场景一直在变，模型之间就不好比；罕见的失败得观察很久才碰上一次；指望靠线上部署去发现严重问题本身就有风险；而且拦截类的 safeguard 一上，模型原本会干什么就被盖住了。
- **adversarial auditing 是第三条腿。** 直接拿 AI agent 去主动诱发 misalignment、red-team 那些 safeguard，专捞日常使用和静态测试漏掉的严重问题。原文自己也点了几个 caveat：结果很依赖方法、access 和 search budget；找到一个失败并不说明它在生产里出现得有多频繁；合成环境要是和真实部署差太远，相关性就没了。
