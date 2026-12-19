---
title: "How we built Intelligent UI in ChatGPT"
date: 2026-12-18
draft: false
tags: ["big-tech-research", "openai"]
---

**[How we built Intelligent UI in ChatGPT](https://openai.com/index/how-we-built-intelligent-ui)** — _OpenAI · Dec 18_

**Main takeaway:** An engineering write-up by Andrew Chen and Ethan Kay on Intelligent UI, the system that lets ChatGPT answer with a purpose-built interface instead of plain Markdown. Shipping it meant a new response format plus a server-side compiler, a client runtime, and platform-native renderers — described as one of the largest changes to ChatGPT's response stack since launch.

**Main methods:**
- **Markdown was the binding constraint.** Markdown was compact, token-efficient, well represented in pretraining data, and syntactically simple enough to render progressively while streaming — but it caps answers at text with basic tables and headings.
- **A new, more expressive response format.** The format determines both what the user sees and how they can interact with it, enabling answers like a star-trail diagram, a diffed draft, a timezone overlap chart, or a plotted series of 5K times with a selectable run.
- **Familiar syntax to keep training focused.** Because the syntax is familiar to the model, training effort goes into judgment — deciding when and how to use rich UI — rather than teaching a new language from scratch.
- **Good defaults shrink the model's decision surface.** The system supplies sensible defaults so there are fewer choices the model has to get right, and rich answers stay token-efficient rather than ballooning.
- **Partial answers still have to be useful.** The format is designed so an incomplete, still-streaming response is already useful, with raw HTML available as an escape hatch when the structured format doesn't cover a case.
- **Three new pieces in the render path.** A server-side compiler builds a program per response, a client runtime manages execution, state, and interaction, and platform-native renderers adapt the same answer to each platform.

**[ChatGPT 的 Intelligent UI 是怎么搭出来的](https://openai.com/index/how-we-built-intelligent-ui)** — _OpenAI · 12月18日_

**Main takeaway:** 这是 Andrew Chen 和 Ethan Kay 写的一篇工程复盘，讲 Intelligent UI 这套东西：让 ChatGPT 不再只吐 Markdown，而是针对每个回答现场生成一套界面。为了上这个，他们重做了 response format，还新加了 server-side compiler、client runtime 和各平台的 native renderer，文里说这是 ChatGPT 上线以来对回答链路动过的最大一次手术之一。

**Main methods:**
- **卡住他们的其实是 Markdown。** Markdown 当初好用是有道理的：紧凑、省 token、pretraining data 里到处都是，语法又简单到可以边 stream 边往外渲染。问题是它只能表达纯文本加表格标题这点花样。
- **换一套表达力更强的 response format。** 这个格式同时决定用户看到什么、以及能怎么跟它互动，于是有了星轨成因的示意图、草稿改动的 diff、两地作息重叠的时间条、把最近八次 5K 成绩画成可点选的折线这些答案形态。
- **语法尽量沿用熟悉的那套。** 因为模型本来就认得这种语法，训练的力气可以全砸在 judgment 上，也就是"什么时候该上富交互、该上到什么程度"，而不是从头教一门新语言。
- **把默认值做好，模型要拿的主意就少了。** 系统给足合理默认，模型需要判断对的地方就变少；同时富交互的回答也没把 token 吃爆。
- **没写完的回答也得能用。** 格式设计上保证答案还在 stream、只出了一半时就已经有用；结构化格式覆盖不到的情况，直接留了写 HTML 这个后门。
- **渲染链路上多了三块。** server-side compiler 给每个 response 编译出一个小程序，client runtime 管执行、状态和交互，platform-native renderer 再把同一个答案适配到各端。
