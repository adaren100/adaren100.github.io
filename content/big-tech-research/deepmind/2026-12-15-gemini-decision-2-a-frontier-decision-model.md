---
title: "Gemini Decision 2: A frontier decision model"
date: 2026-12-15
draft: false
tags: ["big-tech-research", "deepmind"]
---

**[Gemini Decision 2: A frontier decision model](https://deepmind.google/blog/gemini-decision-2-a-frontier-decision-model/)** — _Google DeepMind · Dec 15_

**Main takeaway:** Gemini Decision 2 ties for the top spot on the Artificial Analysis Decision Index with a score of 79 (up 13 points), while cutting end-to-end API latency to 120–170 ms at the same $0.10 per 1M input tokens and $0 output tokens. It is available now through the Gemini Decisions API in Google AI Studio and in public preview in Gemini for business.

**Main methods:**
- **What a decision model is.** Instead of writing text token by token, it takes an input (text, image, audio, video, or PDF) plus fixed questions and returns probability scores for each option in one step — hundreds of yes/no, multiple-choice, or rubric questions against one shared input in milliseconds, with no output-token fees.
- **Where the gains landed.** Largest improvements on multi-step reasoning, 256K long-context evaluation, rubric scoring, multilingual understanding, and native multimodal tasks.
- **Long-context compliance checks.** Dozens of rubric and compliance checks over contracts, PDFs, and multi-turn agent histories, up to 256K tokens in a single request.
- **Image and video judgment.** Stronger visual grounding lets agents verify screen state before clicking and score video frames directly.
- **Agentic routing and retrieval.** Better tool-use judgment for deciding when to call a tool, route to a faster Gemini model, or escalate to deeper reasoning; stronger in-context ranking for reranking candidates in search and RAG pipelines in one request.
- **Adoption number.** Since the Gemini Decisions API launched last month, Google teams and external developers have scored more than 30 billion decisions through it. Benchmarks cited include AA-Omniscience-Decision and MMLU-Pro.

**[Gemini Decision 2：决策模型这一支也到前沿了](https://deepmind.google/blog/gemini-decision-2-a-frontier-decision-model/)** — _Google DeepMind · 12月15日_

**Main takeaway:** Gemini Decision 2 在 Artificial Analysis Decision Index 上拿了 79 分并列第一，比上一代涨了 13 分，同时把端到端 API latency 压到 120–170 ms，价格没动，还是每百万 input token 一毛钱、output token 不收费。现在能通过 Google AI Studio 里的 Gemini Decisions API 用上，Gemini for business 那边是公测。

**Main methods:**
- **先说清楚什么叫 decision model。** 它不像生成模型那样一个词一个词往外写，而是你给一份输入（文本、图、音频、视频或 PDF）加上一组固定问题，它一步就把每个选项的概率打出来。一次可以拿几百个是非题、选择题或者 rubric 打分题去问同一份输入，毫秒级返回，而且不收 output token 的钱。
- **提升主要在哪。** 多步 reasoning、256K 长上下文评估、rubric 打分、多语种理解和原生多模态这几块涨得最多。
- **长文档合规审查。** 合同、PDF、多轮 agent 对话记录，最长 256K token，一次请求里就能跑几十条 rubric 和合规检查。
- **看图看视频也能判。** 视觉 grounding 更稳之后，agent 可以在点击之前先确认一下屏幕状态，也能直接给视频帧打分。
- **Agent 路由和检索。** tool-use 的判断力变好，agent 更会决定什么时候该调工具、什么时候甩给更快的 Gemini 模型、什么时候升级到更深的 reasoning；in-context ranking 也更准，search 和 RAG pipeline 里重排候选一次请求就够。
- **用量。** Gemini Decisions API 上个月才上线，Google 内部团队加外部开发者已经通过它打了 300 多亿次决策。文中提到的 benchmark 还有 AA-Omniscience-Decision 和 MMLU-Pro。
