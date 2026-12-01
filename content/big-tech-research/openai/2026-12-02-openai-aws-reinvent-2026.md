---
title: "OpenAI and AWS expand partnership at re:Invent"
date: 2026-12-02
draft: false
tags: ["big-tech-research", "openai"]
---

**[OpenAI and AWS expand partnership at re:Invent](https://openai.com/index/openai-aws-reinvent-2026)** — _OpenAI · Dec 2_

**Main takeaway:** A partnership announcement, not a research post: OpenAI is putting its Cyber models on Amazon Bedrock, offering up to $25 million in OpenAI-funded AWS credits, and standing up a joint engineering program with AWS. OpenAI claims that in under 6 months on Bedrock, its models have grown faster than any other provider's.

**Main methods:**
- **Cyber models on Bedrock.** Eligible AWS customers can now access GPT‑6 Cyber through Daybreak Red, plus GPT‑6 Sol and GPT‑6 Luna through Daybreak Blue, to find exploitable flaws in their applications and test defenses. GPT‑6.2 Cyber is coming soon with stronger cyber performance and more efficient token use.
- **$25M in credits, $50K per customer.** The OpenAI-funded AWS credits go to eligible customers in essential services industries, $50,000 each toward qualifying Daybreak models on Bedrock, expiring March 31, 2027.
- **JPMorgan Chase as the named case.** The bank's security team is using OpenAI Cyber models on Bedrock for red teaming and penetration testing, aiming to shorten the gap between spotting a weakness and evaluating a response — OpenAI stresses the team still decides what changes to make.
- **AWS Continuum wired into Daybreak.** Continuum uses evidence from the customer's own AWS environment, including network paths and access permissions, to validate which vulnerabilities are actually exploitable before prioritizing them. A developer can pull a finding plus its evidence into Codex through Daybreak, adapt the proposed patch, and test that it closes the hole without breaking behavior before merging.
- **Jointly staffed forward deployed engineering.** OpenAI says this is the first time a cloud provider and an AI lab have jointly staffed and delivered FDEs inside a customer's own environment; engineers from AWS, OpenAI, and OpenAI Deployment Company work on customer problems in the customer's AWS account, with their data and controls.
- **Existing surface area it builds on.** ChatGPT Enterprise became buyable through AWS Marketplace last month, Codex runs on Bedrock (AWS engineering teams use it for internal tools and code review), and Amazon Bedrock Managed Agents for OpenAI is in public preview for agents that hold context across longer tasks.

**[OpenAI 和 AWS 在 re:Invent 上又把合作往前推了一步](https://openai.com/index/openai-aws-reinvent-2026)** — _OpenAI · 12月2日_

**Main takeaway:** 这是一篇合作公告，不是研究文章：OpenAI 把自家的 Cyber 系列模型搬上 Amazon Bedrock，掏出最多 2,500 万美元的 AWS credit，还跟 AWS 一起搞了个联合工程项目。OpenAI 自己说，上 Bedrock 不到半年，他们模型的增长速度已经比其他任何一家供应商都快。

**Main methods:**
- **Cyber 模型上 Bedrock。** 符合条件的 AWS 客户现在可以通过 Daybreak Red 用上 GPT‑6 Cyber，通过 Daybreak Blue 用 GPT‑6 Sol 和 GPT‑6 Luna，拿来挖自家应用里能被利用的漏洞、顺便测一下防线。GPT‑6.2 Cyber 很快也会上，cyber 任务上更强，token 也用得更省。
- **2,500 万 credit，一家 5 万。** 这笔 credit 由 OpenAI 出钱、以 AWS credit 形式发放，面向基础民生行业里符合条件的客户，每家 5 万美元，只能用在 Bedrock 上指定的 Daybreak 模型，2027 年 3 月 31 日过期。
- **点名的案例是 JPMorgan Chase。** 这家银行的安全团队已经在 Bedrock 上用 OpenAI 的 Cyber 模型做 red teaming 和 pen-testing，想把"发现一个潜在弱点"到"评估该怎么应对"之间的时间压短；OpenAI 特意强调，具体改什么还是团队自己定。
- **AWS Continuum 接到 Daybreak 上。** Continuum 会拿客户自己 AWS 环境里的证据（网络路径、访问权限这些）去验证哪些 vulnerability 真的可被利用，再排优先级，免得把精力花在隔离测试环境里压根打不到的洞上。开发者可以把一条 finding 连着证据一起带进 Codex，改一改它给的 patch，验证能堵住漏洞又不改变用户依赖的行为，然后再决定要不要 merge。
- **两家一起派 FDE 驻场。** OpenAI 说这是第一次有云厂商和 AI 实验室联合出人、把 forward deployed engineer 直接放到客户自己的环境里干活，AWS、OpenAI 和 OpenAI Deployment Company 三边的工程师在客户的 AWS 账号里、用客户的数据和管控做事。
- **这次是在已有摊子上加码。** 上个月 ChatGPT Enterprise 已经能在 AWS Marketplace 上直接买，Codex 跑在 Bedrock 上（AWS 自己的工程团队拿它写内部工具、推 code review），Amazon Bedrock Managed Agents for OpenAI 也在公测，用来做那种需要跨长任务保持上下文的 agent。
