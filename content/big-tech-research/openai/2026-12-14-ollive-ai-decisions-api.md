---
title: "Ollive AI keeps agents in check with the Decisions API and Codex"
date: 2026-12-14
draft: false
tags: ["big-tech-research", "openai"]
---

**[Ollive AI keeps agents in check with the Decisions API and Codex](https://openai.com/business/customer-stories/ollive-ai-decisions-api)** — _OpenAI · Dec 14_

**Main takeaway:** A customer story on Ollive AI, which is building what CTO Mohit Goyal calls "the insurance layer for AI liability" — using OpenAI's Decisions API to check whether an agent session violated contract terms or regulatory requirements, and Codex to trace and test fixes. In one pilot, Ollive's system was 8% more accurate than the customer's own evaluations on the same agent.

**Main methods:**
- **Requirements compiled into questions.** For each contractual or regulatory requirement, Ollive defines a question the Decisions API can answer from the conversation — e.g. did the agent verify who was on the line before sharing the member ID, given that verifying identity later in the call wouldn't undo the disclosure.
- **A formally verified spec underneath.** Ollive runs its formally verified CARE spec through the Decisions API to check what actually happened in a session against the requirements, for US healthcare and legal customers.
- **Why the Decisions API specifically.** It lets Ollive put the rule and the relevant conversation in a single request, and Goyal's bigger point is consistency: "Something that I really like about Decisions API is that it's super consistent." Running checks on every conversation as it unfolds makes both accuracy and cost binding constraints.
- **Plugs into existing observability.** Ollive connects to tools companies already run, like Langfuse or Braintrust, to capture agent behavior, then checks it against industry rules, per-customer contract terms, and the limits the company set for its own agent.
- **Codex closes the loop.** In the healthcare demo a developer asks Codex why Ollive flagged a call; Codex retrieves the finding, identifies the privacy rule, and quotes the fourth turn where the agent read out the member ID. The developer adds an identity check, then has Codex fire three simulated calls at Ollive — all three pass.
- **Measured accuracy gain.** Translating one customer's internal evals into Ollive rules and comparing results gave an 8% accuracy edge, and it also surfaced potential regulatory issues the customer's own evals missed.

**[Ollive AI 用 Decisions API 加 Codex 给 agent 上笼头](https://openai.com/business/customer-stories/ollive-ai-decisions-api)** — _OpenAI · 12月14日_

**Main takeaway:** 一篇客户案例，Ollive AI 在做的东西被 CTO Mohit Goyal 称为"AI 责任险那一层"：用 OpenAI 的 Decisions API 去核一个 agent session 有没有越出合同条款或者踩到监管要求，再用 Codex 去追因和验修复。有一次 pilot 里，他们这套比客户自家的评估准了 8%。

**Main methods:**
- **把要求编译成一个个问题。** 每条合同或监管要求，Ollive 都定义成一个 Decisions API 能从对话里答出来的问题，比如：agent 在报出 member ID 之前有没有先核实接电话的是谁。注意这里的关键是，等报完了再去核身份，泄露已经发生了，补不回来。
- **底下压着一份形式化验证过的 spec。** 面向美国医疗和法律行业的客户，Ollive 把自己形式化验证过的 CARE spec 走 Decisions API，拿 session 里真实发生的事去对这些要求。
- **为什么偏偏用 Decisions API。** 规则和相关对话可以塞在同一个请求里，而 Goyal 更看重的是稳定性："Decisions API 我特别喜欢的一点是，它判得特别一致。"他想做到每一通对话一边进行一边就查，所以准确率和成本两头都卡得很死。
- **直接接到公司现成的 observability 上。** Langfuse、Braintrust 这些大家本来就在用的工具，Ollive 接上去抓 agent 的行为记录，然后拿行业规则、跟具体客户签的条款、以及公司给自家 agent 划的边界三套标准去对。
- **Codex 把闭环接上。** 医疗那个 demo 里，开发者直接问 Codex 这通电话为什么被 Ollive 标了；Codex 把 finding 取回来，指出是哪条隐私规则，还把第四轮里 agent 报出 member ID 那句原话引了出来。开发者补上身份核验，再让 Codex 发三通模拟电话过去测，三通全过。
- **准确率是量过的。** 他们把某个客户内部的评估翻译成 Ollive 的规则再跑一遍对比，准确率高出 8%，而且还揪出了客户自己评估没发现的潜在合规问题。
