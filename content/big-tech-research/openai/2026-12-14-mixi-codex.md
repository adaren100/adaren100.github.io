---
title: "How teams across MIXI build software with Codex"
date: 2026-12-14
draft: false
tags: ["big-tech-research", "openai"]
---

**[How teams across MIXI build software with Codex](https://openai.com/business/customer-stories/mixi-codex)** — _OpenAI · Dec 14_

**Main takeaway:** A customer story on MIXI, the Japanese company behind the game Monster Strike, the FamilyAlbum app, and the Romi conversational robot. Two threads: QA testers now have Codex play mobile games on real devices via MCP, and an employee who had never coded got Romi's sensor setup ready to test in about a week — the prototype itself in a day.

**Main methods:**
- **Codex plays the game on real hardware.** The QA team connected Codex to physical Android and iOS devices through the MCP, so it reads the screen and plays. It initially struggled to pinpoint where to tap; now that it can execute the intended actions, the team is looking at parallel tests across multiple devices and sessions.
- **The failures are the signal.** "When the AI gets stuck during a game, it's often in the same places where people who don't play many games get stuck," says chief AI officer Tatsuma Murase — so beyond bug-finding, it surfaces friction a scripted test pass would walk straight past.
- **Non-engineers shipping tools.** Murase says Codex fits in "much like a colleague," drawing on past conversations and even failed attempts when building the next version; people in the president's office, legal, IP, and HR now build tools for their own work and share them companywide.
- **Rollout sequencing.** ChatGPT Enterprise went companywide in March 2025 and employees used it for everyday tasks first; Codex adoption spread quickly in spring 2026, and prior ChatGPT familiarity is credited for making the step feel natural.
- **Governance came first.** MIXI set rules for security and handling confidential information so employees could use AI with confidence before the wider rollout.
- **The robot prototype.** Because some older adults have trouble sensing when a room is getting too hot, MIXI is running a senior-housing heatstroke-prevention trial with Yokohama City University associate professor Koji Hara and Gakken Cocofump — the context for the first-time coder connecting Romi to a sensor.

**[MIXI 各个团队是怎么用 Codex 做东西的](https://openai.com/business/customer-stories/mixi-codex)** — _OpenAI · 12月14日_

**Main takeaway:** 一篇讲日本公司 MIXI 的客户案例，他们家有手游 Monster Strike、相册应用 FamilyAlbum，还有对话机器人 Romi。两条线比较有意思：QA 现在让 Codex 通过 MCP 在真机上自己打游戏来测；另外一位完全没写过代码的员工，大概一周就把 Romi 的传感器方案做到可以上手测的程度，原型本身一天就出来了。

**Main methods:**
- **让 Codex 在真机上打游戏。** QA 团队用 MCP 把 Codex 连到实体 Android 和 iOS 设备上，它看屏幕、自己操作。一开始它老是点不准位置，现在动作能按意图执行了，团队开始琢磨怎么多设备多 session 并行跑测试。
- **它卡住的地方才是重点。** chief AI officer Tatsuma Murase 说："AI 在游戏里卡住的位置，往往就是平时不怎么打游戏的人会卡住的地方。"所以除了抓 bug，它还能暴露出那种照着测试步骤走绝对发现不了的体验摩擦。
- **非工程岗也在自己做工具。** Murase 形容 Codex 融进工作方式里"就跟同事一样"，能顺着之前的对话、甚至之前试过没成的那些路子接着往下做下一版。现在社长办公室、法务、知识产权、HR 的人都在给自己的活做工具，做完还在公司内部分享。
- **推进的节奏。** ChatGPT Enterprise 是 2025 年 3 月全公司铺开的，大家先拿它处理日常杂事；Codex 是 2026 年春天开始在各团队里迅速扩散的。他们认为之前用熟了 ChatGPT，是这一步走得顺的原因。
- **规矩是先立的。** 在大范围铺开之前，MIXI 先把安全和机密信息处理的规则定下来，让员工用得踏实。
- **机器人那个原型的背景。** 有些老人对"屋里是不是太热了"不太敏感，MIXI 正跟横滨市立大学的 Koji Hara 副教授以及 Gakken Cocofump 一起在养老住宅里做防中暑的试点，那位头一回写代码的员工做的就是这件事里把 Romi 接上传感器的部分。
