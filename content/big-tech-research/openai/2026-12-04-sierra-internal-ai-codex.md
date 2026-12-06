---
title: "Sierra completes 3 months of work in 2 days with Codex"
date: 2026-12-04
draft: false
tags: ["big-tech-research", "openai"]
---

**[Sierra completes 3 months of work in 2 days with Codex](https://openai.com/business/customer-stories/sierra-internal-ai-codex)** — _OpenAI · Dec 4_

**Main takeaway:** A customer story on Pinecone, the internal AI platform Sierra built on top of Codex's agent harness. Sierra got an end-to-end cloud agent running in one week, had more than 90% of the company using Pinecone three months after internal launch, and shipped role-based access control in two days against an estimated quarter of work without Codex.

**Main methods:**
- **Rent the harness, build the differentiator.** Sierra had already spent its early years building an agent harness for customers, so it knew the cost — engineer Allen Chen says it can take whole teams months. The team chose to reuse Codex's harness and spend its own engineering on Sierra-specific features instead.
- **Wired in through the Codex app server.** Pinecone leans on the app server to manage tools, MCP connections and skills, start and stop threads, create side threads, and steer work already in flight.
- **One week to end-to-end.** Sandbox infrastructure and much of the product were mapped out in a couple of days, with a working cloud agent a week in. The team then used Pinecone itself to speed up the rest of its development.
- **Sierra-specific pieces they kept in-house.** Keeping internal and customer data separate, plus custom tooling for testing and evaluating agents.
- **What the company actually uses it for.** Go-to-market, HR, finance, and agent development teams use Pinecone for open enrollment support, internal product and data questions, meeting notes and agendas, and staying on top of code reviews and Slack.
- **RBAC as the stress test.** Defining roles and permissions, enforcing them at every relevant point, adding an access-request flow, and giving admins user management touched the whole platform; Allen estimates at least a quarter without Codex, and notes the refactor plus manual verification alone could have run weeks. All figures here are Sierra's own report on its own usage.

**[Sierra 用 Codex 把三个月的活两天干完了](https://openai.com/business/customer-stories/sierra-internal-ai-codex)** — _OpenAI · 12月4日_

**Main takeaway:** 一篇客户案例，讲 Sierra 基于 Codex 的 agent harness 搭的内部 AI 平台 Pinecone。他们一周就把端到端的 cloud agent 跑通了，内部上线三个月后全公司 90% 以上的人都在用，而 role-based access control 这块两天就发了出去，按他们自己估，不用 Codex 至少得一个季度。

**Main methods:**
- **harness 直接拿现成的，力气花在自己的差异化上。** Sierra 早年就给客户做过 agent harness，很清楚这玩意儿的成本，工程师 Allen Chen 说整个团队做几个月都算正常。所以这次他们选了复用 Codex 的 harness，把自家工程资源留给 Sierra 特有的功能。
- **接入是走 Codex app server。** Pinecone 靠 app server 来管 tool、MCP 连接和 skill，开关 thread、起 side thread，还能对正在跑的任务做中途干预。
- **一周跑通端到端。** sandbox 基础设施和产品的大部分结构两天就捋清楚了，一周后 cloud agent 就能端到端跑。之后他们干脆拿 Pinecone 自己来加速后续开发。
- **留在自己手里的那几块。** 内部数据和客户数据的隔离，以及测试、评估 agent 用的自研工具。
- **公司里到底拿它干什么。** go-to-market、HR、财务、agent 开发几个团队都在用：支撑 open enrollment、回答内部的产品和数据问题、生成会议记录和议程，还帮大家盯 code review 和 Slack 消息。
- **RBAC 是真正的压力测试。** 要定义角色和权限、在每个相关的点上落实、给员工加申请入口、再给管理员一套用户管理，这一圈动的是整个平台。Allen 估不用 Codex 至少一个季度，光是重构加人工核对有没有漏，可能就要好几周。需要说一句，这里所有数字都是 Sierra 自己用、自己报的。
