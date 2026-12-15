---
title: "How Meesho lets AI clear low-risk pull requests"
date: 2026-12-15
draft: false
tags: ["big-tech-research", "openai"]
---

**[How Meesho lets AI clear low-risk pull requests](https://openai.com/business/customer-stories/meesho-code-review-codex)** — _OpenAI · Dec 15_

**Main takeaway:** An OpenAI customer story on Meesho, the Indian e-commerce marketplace, which built an internal code review system called mReview on GPT‑6.1 Sol and the Codex SDK. The design point worth stealing: a separate verification agent must point to code supporting each finding or the finding never reaches the pull request, and mReview auto-approves only low-risk PRs with every comment resolved.

**Main methods:**
- **Recall-first detection agents.** Agents read the code around a change, not just the diff, because the hardest bugs sit outside the edited lines. One looks for logic errors, one for security issues, one for performance regressions, and they flag even when unsure — at that stage a miss costs more than a false alarm.
- **An evidence-checking agent as the filter.** A separate agent traces each finding through callers and interacting services; if it can't point to code supporting the finding, mReview drops it. Another agent merges duplicates and posts only blockers and warnings.
- **Risk scoring gates the automation.** mReview rates each PR's risk and deliberately assigns a higher level when uncertain, so an engineer looks closer; auto-approval requires low risk plus all comments resolved.
- **Trust measured directly.** Meesho tracks both the share of bugs mReview catches on its own and the share of its comments developers resolve — principal engineer Vibin Reddy treats the second as the clearest signal of whether engineers trust it.
- **The test-that-can't-fail example.** A PR added product prices to an analytics report with a test meant to check price-to-item alignment, but gave every item the same price, so swapping two items wouldn't change the result. mReview flagged it as a blocker and the engineer fixed it before merge.
- **Why the bigger model matters.** Reddy's reason for GPT‑6.1 Sol is cost-feasible reasoning over large amounts of code: "You can throw very hard problems and also lots of data at it, which previously used to be very costly and just wouldn't scale."

**[Meesho 怎么让 AI 自己放行低风险 PR](https://openai.com/business/customer-stories/meesho-code-review-codex)** — _OpenAI · 12月15日_

**Main takeaway:** OpenAI 的一篇客户案例，讲印度电商平台 Meesho 用 GPT‑6.1 Sol 加 Codex SDK 做了个内部 code review 系统 mReview。最值得抄的一条设计：有个单独的验证 agent，拿不出支撑这条 finding 的代码就不让它出现在 PR 上；而且只有低风险、且所有评论都处理完的 PR，mReview 才会自动批。

**Main methods:**
- **检测那一层先保召回。** agent 不只看 diff，还要读改动周围的代码，因为最难抓的 bug 往往就不在你改的那几行里。一个专找逻辑错误，一个找安全问题，一个找可能拖慢应用的改动，拿不准也先报，因为这个阶段漏报比误报贵。
- **再拿一个 agent 去核证据。** 它会顺着调用方和相关服务把每条 finding 追一遍，指不出支撑它的代码就直接丢掉。后面还有个 agent 合并重复项、挑出最要紧的，最终只有 blocker 和 warning 会贴到 PR 上。
- **风险分级卡住自动化的闸。** mReview 会给每个 PR 评风险等级，拿不准的时候故意往高了评，好让工程师再看一眼；自动批准的条件是低风险加上所有评论都已解决。
- **信任度是直接拿数据量的。** Meesho 同时跟两个指标：mReview 自己抓到的 bug 占比，以及开发者真的去处理了它多少条评论。principal engineer Vibin Reddy 说第二个才是工程师信不信它最清楚的信号。
- **那个"永远不会失败的测试"。** 有个 PR 往分析报表里加商品价格，顺手写了个测试说是要检查价格跟商品对得上，结果给每个商品的价格都设成一样的，于是两个商品换个位置结果也不变。mReview 把这个标成 blocker，工程师在 merge 前几秒就补上了真正的校验。
- **为什么非要上这么大的模型。** Reddy 看中 GPT‑6.1 Sol 的点是，现在让模型在大段代码上认真推一遍终于算得过账了："很难的问题、很大的数据量都可以一起丢给它，以前这么干又贵又根本扩不上去。"
