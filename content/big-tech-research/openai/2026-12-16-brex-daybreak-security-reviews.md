---
title: "How Brex is testing Daybreak to speed up security reviews"
date: 2026-12-16
draft: false
tags: ["big-tech-research", "openai"]
---

**[How Brex is testing Daybreak to speed up security reviews](https://openai.com/business/customer-stories/brex-daybreak-security-reviews)** — _OpenAI · Dec 16_

**Main takeaway:** A short customer story on Brex running early tests of Daybreak, OpenAI's suite of cybersecurity tools, in application security. Head of Trust Eileen Filmus says she was surprised by the accuracy of the findings, and that with fewer false alarms to chase, experienced engineers got more time for complex investigations.

**Main methods:**
- **Why application security first.** Filmus picked AppSec because that's where she sees the widest gap between how fast developers write code and how fast it can be reviewed, with the stakes being changes to software that moves customer money.
- **Enterprise data controls were the gate.** Her team's decision to try Daybreak rested on OpenAI meeting Brex's retention requirements and no-training-on-Brex-data controls out of the box.
- **Test design: start from a known issue.** One proposed test begins with a known issue in a single repository — an engineer uses Daybreak's findings to decide whether the code needs a fix, then verifies the fix worked. Filmus's framing: "The AI proposes, and a human decides."
- **The problem being targeted is attention, not tooling.** "Security teams have no shortage of tools, but they can only pay so much attention." The goal is catching and fixing flaws before they affect how customers pay bills or move money.

**[Brex 拿 Daybreak 试水安全审查](https://openai.com/business/customer-stories/brex-daybreak-security-reviews)** — _OpenAI · 12月16日_

**Main takeaway:** 一篇不长的客户案例，讲 Brex 在 application security 上早期试用 Daybreak（OpenAI 那套网络安全工具）。Head of Trust Eileen Filmus 说结果的准确度让她挺意外，要查的误报少了之后，有经验的工程师就能把时间匀给更复杂的调查。

**Main methods:**
- **为什么先从 AppSec 下手。** Filmus 觉得这块是"写代码的速度"和"审代码的速度"差得最远的地方，而且改的又是直接经手客户资金的软件。
- **能不能用，先看数据管控。** 她们团队愿意试 Daybreak，关键在于 OpenAI 开箱就能满足 Brex 在数据保留上的企业级要求，以及不拿 Brex 的数据去训练这一条。
- **测试怎么设计：从一个已知问题起步。** 拟定的一个测试是在单个 repo 里放一个已知问题，工程师拿 Daybreak 给的 finding 判断这段代码要不要修，修完再回头验证。Filmus 的说法是："AI 负责提议，人负责拍板。"
- **真正要解决的是注意力，不是工具数量。** 她那句"安全团队从来不缺工具，缺的是注意力"点得很准。目标是在漏洞影响到客户付账单、转钱之前就发现并修掉。
