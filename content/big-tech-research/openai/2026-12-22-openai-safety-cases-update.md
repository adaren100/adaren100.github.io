---
title: "An update on OpenAI's approach to safety cases"
date: 2026-12-22
draft: false
tags: ["big-tech-research", "openai"]
---

**[An update on OpenAI's approach to safety cases](https://openai.com/index/openai-safety-cases-update)** — _OpenAI · Dec 22_

**Main takeaway:** Process/governance update: every research job at OpenAI involving inference must now be covered by an approved safety case before it can run, automatically enforced by an internal system called Control Room. OpenAI is also publishing a redacted safety case for one of its recent frontier reinforcement learning training runs.

**Main methods:**
- **Three questions every case must answer.** How aligned are the model checkpoints used in the workload; is the workload's perimeter protected well enough to limit model egress for containment; and can the model be monitored during the workload to detect undesired behavior.
- **Control Room as the enforcement point.** A central system that tracks model workloads across OpenAI's research infrastructure and automatically blocks jobs not covered by an approved case. Researchers first check whether an existing case covers their proposed work, and otherwise need an amendment or a new case.
- **Evidence and review chain.** Workload owners back their case with red-teaming campaigns, evaluations, and other due diligence; cases are reviewed by research and safety leads, and where required the internal Safety Advisory Group (SAG) and the Safety and Security Committee (SSC) of the OpenAI Foundation's board. For frontier runs the SAG examines the evidence and advises leadership on whether to proceed; the SSC reviewed frontier RL cases before kickoff.
- **It cost real research speed.** Early on, researchers sometimes had to wait for multiple safety cases to be approved before running a single experiment. As evidence accumulated about how well the safeguards actually work, OpenAI has been able to judge more precisely which experiments need extra review.
- **Trigger and lineage.** The requirement for novel research workloads dates from what the post calls the Hugging Face incident, and extends the safety-case approach OpenAI introduced in September.
- **What the redacted case shows.** It documents what the team changed before training began and how they determined in advance what would trigger a stop to the run. The post also covers pausing experiments involving large teams of agents, plus future work and recommendations.

**[OpenAI 的 safety case 制度跑了一段时间之后](https://openai.com/index/openai-safety-cases-update)** — _OpenAI · 12月22日_

**Main takeaway:** 这是一篇流程和治理层面的更新：现在 OpenAI 内部任何涉及 inference 的研究任务，开跑之前都必须有一份批过的 safety case，而且由一个叫 Control Room 的内部系统自动卡住。他们同时放出了一份脱敏版的 safety case，对应最近一次 frontier reinforcement learning 训练。

**Main methods:**
- **每份 case 都要回答三个问题。** 这次任务里用到的 model checkpoint 对齐程度如何；任务的边界是否守得住、能不能限制模型 egress 做到 containment；以及跑的过程中能不能监控模型、及时发现不该出现的行为。
- **Control Room 负责真正卡住。** 它是一个横跨整个研究基础设施、统一追踪模型 workload 的系统，没有批过的 case 就直接跑不起来。研究员要先看现有 case 覆不覆盖自己想做的事，不覆盖就得申请修订或新开一份。
- **证据和评审链条。** 提任务的人要拿 red-teaming、eval 和其他尽调结果来支撑自己的 case，再由研究和安全负责人评审，必要时还要过内部的 Safety Advisory Group（SAG）和 OpenAI Foundation 董事会下面的 Safety and Security Committee（SSC）。frontier 级别的训练由 SAG 看完证据再向管理层给建议，frontier RL 那几份 case 开跑前 SSC 也看过。
- **代价是研究速度真的被拖慢了。** 刚推行那阵子，研究员有时候要等好几份 safety case 都批下来，才能跑成一个实验。后来关于 safeguard 到底管不管用的证据攒多了，他们才能更准地判断哪些实验需要额外评审。
- **起因和前情。** 对新型研究任务强制要求 safety case，是从文章里说的 Hugging Face incident 之后开始的，接着的是九月那篇里提出的那套做法。
- **脱敏版 case 里能看到什么。** 它记录了团队在开训之前改了哪些东西，以及事先是怎么定下"什么情况就停训"的触发条件。文章还讲了涉及大批 agent 的实验要怎么叫停，以及后续计划和他们给出的建议。
