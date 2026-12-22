---
title: "The new ChatGPT for Financial Services gets smarter with GPT-6.3 Astra"
date: 2026-12-23
draft: false
tags: ["big-tech-research", "openai"]
---

**[The new ChatGPT for Financial Services gets smarter with GPT-6.3 Astra](https://openai.com/index/chatgpt-financial-services-updates)** — _OpenAI · Dec 23_

**Main takeaway:** Product update: ChatGPT for Financial Services now runs on GPT-6.3 Astra, which scored 50.9% on OpenAI's 56-task internal investment banking eval versus 46.8% for Claude Fable 5.2, at roughly 70% lower cost per task. The release adds Company Screeners, more precise financial search, and new third-party data.

**Main methods:**
- **Internal investment banking eval.** 56 tasks, with every model handed all the information it needed, so the eval isolates financial reasoning and judgment rather than retrieval. Astra averaged 50.9% against Claude Fable 5.2's 46.8% at about 70% lower cost per task.
- **Search-tool training baked into the model.** As part of developing Astra, OpenAI trained it to use financial search tools more effectively, so it can find and synthesize information scattered across complex filings and transcripts.
- **Why reasoning matters here.** The motivating example: a company reports double-digit revenue growth, but much of it comes from a recent acquisition — separating that from underlying business growth materially changes the analyst's assessment.
- **Why search matters here.** Their example: an annual report shows $800 million in debt coming due next year, while a footnote in a later quarterly filing reveals $500 million was refinanced and pushed out five years.
- **New data partners.** Consensus estimates from LSEG and private company data from Grata Intelligence, on top of Company Screeners for filtering companies against investment criteria.
- **Built with practitioners in the loop.** OpenAI cites work with BBVA, Evercore, Millennium, Cantor Fitzgerald, and a16z, feeding financial experts' insight into how the models are trained and evaluated. The post also lists inbox-based client-conversation prep, analysis that carries across ChatGPT and Office, connectors for existing financial data and tools, and enterprise security controls.

**[ChatGPT for Financial Services 换上 GPT-6.3 Astra](https://openai.com/index/chatgpt-financial-services-updates)** — _OpenAI · 12月23日_

**Main takeaway:** 产品更新：ChatGPT for Financial Services 现在跑在 GPT-6.3 Astra 上。OpenAI 自己那套 56 道题的 investment banking eval 里，Astra 平均分 50.9%，Claude Fable 5.2 是 46.8%，而且每道题的成本还低了大概 70%。这次一起上的还有 Company Screeners、更精准的财务搜索，以及几家新接进来的数据源。

**Main methods:**
- **内部 investment banking eval 怎么设计的。** 56 道题，每个模型都先把需要的资料全给齐，这样考的就只是财务推理和判断，不掺检索能力。Astra 平均 50.9%，Claude Fable 5.2 是 46.8%，单题成本还便宜约 70%。
- **搜索工具是训进模型里的。** 做 Astra 的时候 OpenAI 顺手训练它更会用财务搜索工具，让它能在一堆复杂的 filing 和电话会议记录里把散落的信息找齐再拼起来。
- **为什么这里特别吃推理。** 举的例子是：一家公司财报上写着两位数的营收增长，但很大一块其实来自刚完成的并购。能不能把这部分剥开、看清主营业务到底长了多少，分析师的结论会完全不一样。
- **为什么这里特别吃搜索。** 另一个例子：年报上写明年有 8 亿美元债务到期，但后面某个季报的一条脚注里提到其中 5 亿已经再融资、期限又往后推了五年。
- **新接进来的数据。** LSEG 的 consensus estimates 和 Grata Intelligence 的非上市公司数据，再加上能按投资条件筛公司的 Company Screeners。
- **是拉着从业者一起做的。** OpenAI 点名了 BBVA、Evercore、Millennium、Cantor Fitzgerald 和 a16z，把金融专家的经验喂进模型训练和评测环节。文章还列了几项：在邮箱里直接准备客户会谈、分析过程在 ChatGPT 和 Office 之间接着做、把已有的财务数据和工具连进来，以及企业级的安全管控。
