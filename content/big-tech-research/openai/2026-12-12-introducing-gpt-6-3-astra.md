---
title: "Introducing GPT‑6.3 Astra"
date: 2026-12-12
draft: false
tags: ["big-tech-research", "openai"]
---

**[Introducing GPT‑6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra)** — _OpenAI · Dec 12_

**Main takeaway:** OpenAI's new flagship model, GPT‑6.3 Astra, claims the frontier across coding, visual design, and professional work, scoring higher than both Gemini 4 Neon and Claude Fable 5.2 on Terminal-Bench 4.1 at one-tenth of Fable's cost per task. It is also the first Astra that perceives motion and sound directly rather than through transcripts or still frames.

**Main methods:**
- **Benchmark positioning at medium effort.** OpenAI argues the win is not just at max effort: at medium effort, the setting people use for day-to-day work, Astra posts the highest scores and the lowest cost per task across Vals Index v2.3, AA Intelligence Index v5.0.2, Terminal-Bench 4.1, FrontierCode-AA 2.0, Vals Code Migration v1.1, Terminal-Bench-Science 0.1, Harvey Legal Agent Benchmark-AA v1.1, Julius DeepFinance, and an internal data science eval.
- **Native motion and audio perception.** For the first time Astra takes in motion and sound directly, so it can tell how speech, audio, and action line up — picking up details that a transcript or sampled still frames would drop.
- **Code migration state of the art.** 89.6% on Vals AI Code Migration, which measures rewriting a program in another language without changing its behavior. With a single prompt, an early tester built a tool that translates shaders from DirectX and Vulkan to Metal for bringing games to Apple devices.
- **Frontend design preference test.** Across 855 website prompts, reviewers preferred the sites built by GPT‑6.3 Astra over those built by GPT‑6.2 Astra in nearly four out of five comparisons; internal designers described the output as more stylistically creative and responsive.
- **Better agentic judgment.** Astra is better at picking up how a team has built and tested similar features and following project conventions, and better at judging when to pull in a developer — if a test won't run, it is more likely to investigate and fix it itself. OpenAI also had AMD engineers run it on their day-to-day hardware engineering workflows.
- **Capacity and speed changes.** ChatGPT Plus, Pro, and Business users get 3× the usage they had on GPT‑6.2 Astra, and API serving speed for both standard and fast modes is up 25%, making this OpenAI's fastest frontier model to date.

**[GPT‑6.3 Astra 来了](https://openai.com/index/introducing-gpt-6-3-astra)** — _OpenAI · 12月12日_

**Main takeaway:** OpenAI 发布新旗舰 GPT‑6.3 Astra，在 coding、视觉设计和专业工作上都往前推了一截。Terminal-Bench 4.1 上它比 Gemini 4 Neon 和 Claude Fable 5.2 都高，单任务成本只有 Fable 的十分之一。另外这是第一代能直接感知运动和声音的 Astra，不用再靠转录文本或抽帧。

**Main methods:**
- **主打 medium effort 下的性价比。** OpenAI 强调不是只有拉满算力才赢：在大家日常更常用的 medium effort 档，Astra 在 Vals Index v2.3、AA Intelligence Index v5.0.2、Terminal-Bench 4.1、FrontierCode-AA 2.0、Vals Code Migration v1.1、Terminal-Bench-Science 0.1、Harvey Legal Agent Benchmark-AA v1.1、Julius DeepFinance 以及一个内部数据分析 eval 上，都是分数最高、单任务成本最低。
- **原生听得见、看得到运动。** 这回模型直接吃运动和声音信号，能判断说话、音频和动作之间怎么对上，那些只看转录或者静帧会漏掉的细节它能抓到。
- **代码迁移刷到新高。** Vals AI Code Migration 上 89.6%，这个 benchmark 测的是把程序换一种语言重写、行为还得保持一致。有个早期测试者一句 prompt 就让它做了个工具，把 shader 从 DirectX 和 Vulkan 翻成 Apple 的 Metal，用来把游戏搬到 Apple 设备上。
- **前端设计做了偏好实验。** 855 个建站 prompt 跑下来，评审在接近五分之四的对比里更喜欢 GPT‑6.3 Astra 做的页面，而不是 GPT‑6.2 Astra 的。内部设计师的说法是风格更有想法，响应式也做得更好。
- **agent 的分寸感更好。** 它更会顺着团队以前怎么写、怎么测同类功能来跟项目约定走，也更清楚什么时候该把人叫进来。测试跑不起来的时候，它更倾向自己查明白再修。OpenAI 还把它交给 AMD 工程师，在他们天天在跑的硬件工程流程里实测。
- **额度和速度一起上调。** ChatGPT Plus、Pro、Business 用户的 GPT‑6.3 Astra 用量是 GPT‑6.2 Astra 时的 3 倍；API 这边 standard 和 fast 两种模式的服务速度都提了 25%，是目前 OpenAI 最快的前沿模型。
