---
title: "Staying in the loop: Measuring human oversight of agent-mediated AI research"
date: 2026-12-18
draft: false
tags: ["big-tech-research", "openai"]
---

**[Staying in the loop: Measuring human oversight of agent-mediated AI research](https://openai.com/index/human-oversight-of-ai-research)** — _OpenAI · Dec 18_

**Main takeaway:** OpenAI measured how much its own researchers actually understand about what their agents decide, and the numbers are uncomfortable: on the agent decisions researchers themselves rated as most important to get right, they picked the correct description of what Codex had done only 51% of the time, against a 33% random baseline. Meanwhile Codex made 16× more research design decisions in November than in April, outpacing the 8× growth in traffic.

**Main methods:**
- **Prompted classifier over internal traffic.** A classifier was run over 150,000 internal context windows spanning April 1 to November 30 to count agent-driven design decisions — decisions that change what an experiment tests, not just how it is implemented.
- **Design decisions are growing faster than usage.** 16× more design decisions in November vs April compared with 8× traffic growth, and among research staff 20% of all conversations contained at least one agent-driven design decision.
- **A five-level consequence taxonomy.** Each design decision was binned into one of five levels, starting at L1 "individual judgment" — a single degree of research freedom, e.g. setting a hyperparameter — and climbing from there.
- **Multiple-choice oversight quiz.** Researchers were asked what their agent did in a recent Codex session; for the decisions they personally rated most important, accuracy was 51% (random baseline 33%).
- **Tenure correlates with system understanding.** On questions about how internal research systems work, recent joiners could answer fewer than longer-tenured staff — OpenAI flags this as something to watch rather than a settled result.
- **Agents can also help oversight.** A qualitative study of staff making consequential decisions found agents let them gather relevant information while keeping accountability for the final call.

**[研究员还跟得上自己的 agent 吗：OpenAI 实测人类监督程度](https://openai.com/index/human-oversight-of-ai-research)** — _OpenAI · 12月18日_

**Main takeaway:** OpenAI 回头量了一下自家研究员到底还搞不搞得清 agent 替他们做了哪些决定，结果不太好看：在研究员自己标为"最不能出错"的那批 agent 决策上，他们只有 51% 能选对 Codex 实际做了什么，而随机瞎蒙的 baseline 是 33%。与此同时，Codex 在 11 月做出的研究设计决策数是 4 月的 16 倍，而同期 traffic 只涨了 8 倍。

**Main methods:**
- **拿 prompted classifier 扫内部流量。** 他们用一个 prompted classifier 过了 150,000 个内部 context window，时间跨度从 4 月 1 日到 11 月 30 日，专门数 agent 驱动的设计决策，也就是那些会改变"实验在测什么"的决定，而不只是实现细节。
- **设计决策涨得比用量还快。** 11 月比 4 月多 16 倍，traffic 只涨 8 倍；研究岗那边，20% 的对话里至少出现一次 agent 自己做的设计决策。
- **按后果分了五档。** 每个设计决策都归进五个级别之一，最低的 L1 叫 individual judgment，指只涉及一个自由度的选择，比如给实验定个 hyperparameter。
- **用选择题考研究员。** 问他们最近一次 Codex session 里 agent 具体干了什么；在他们自己认为最关键的那些决策上，正确率 51%，随机 baseline 33%。
- **工龄跟系统理解度是挂钩的。** 考到"内部研究系统是怎么跑的"这类题，新人答对的比老人少。OpenAI 把这条列为后续想继续观察的现象，没有下结论。
- **agent 本身也能帮上监督。** 另有一项定性研究访谈了负责重大决策的员工，他们的说法是 agent 帮忙把相关信息都搜齐了，最后拍板和担责的还是自己。
