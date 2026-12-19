---
title: "Introducing GPT-Live-1.2 with full-duplex video"
date: 2026-12-18
draft: false
tags: ["big-tech-research", "openai"]
---

**[Introducing GPT-Live-1.2 with full-duplex video](https://openai.com/index/introducing-gpt-live-1-2)** — _OpenAI · Dec 18_

**Main takeaway:** GPT-Live-1.2 is OpenAI's new voice model that listens, speaks, and sees at the same time, extending GPT-Live-1's full-duplex audio architecture to live video. It is now the default voice model for Plus, Pro, Business, and Enterprise in ChatGPT, and OpenAI reports it matched or beat every other model evaluated on 4 of 5 video benchmarks.

**Main methods:**
- **Full-duplex extended from audio to video.** GPT-Live-1 introduced listening and speaking at once; 1.2 adds continuous processing of video frames from your camera or shared phone screen into the same architecture.
- **Routing to frontier models mid-conversation.** While processing speech and frames, the model decides when to speak itself and when to delegate harder reasoning to OpenAI's frontier models, which keeps real-time troubleshooting, translation, and visual feedback responsive.
- **Better instruction following and multi-speaker handling.** It is better at following instructions about response length and when to chime in, holds more consistent accents across languages, and in noisy rooms can separate speakers, track who said what, and tell when it is being addressed.
- **Camera stays user-gated.** Video is only live when the user turns it on, and screen sharing is framed around concrete cases like walking through a car insurance form or navigating an unfamiliar app.
- **Tiering and voice expansion.** GPT-Live-1.2 Quip is the default for Free and Go users with better intelligence, audio perception, and instruction following than GPT-Live-1.1; 15 new ChatGPT voices bring the total to 41 across 11 languages, and 10 new API voices bring that total to 40.
- **Available in the API, and powering more surfaces.** Developers get GPT-Live-1.2 including full-duplex video in the OpenAI API; it also powers voice in Codex and calls with your dot.

**[GPT-Live-1.2 发布：边听边说还能边看](https://openai.com/index/introducing-gpt-live-1-2)** — _OpenAI · 12月18日_

**Main takeaway:** GPT-Live-1.2 是 OpenAI 新的 voice model，能同时听、说、看，相当于把 GPT-Live-1 那套 full-duplex 音频架构延伸到了实时视频上。它现在是 ChatGPT 里 Plus、Pro、Business、Enterprise 的默认 voice model；OpenAI 说在五个视频 benchmark 里有四个它打平或超过了所有参评模型。

**Main methods:**
- **full-duplex 从音频推到视频。** GPT-Live-1 解决的是"一边听一边说"，1.2 把摄像头画面或者你共享的手机屏幕也接进同一套架构，持续吃 video frame。
- **聊着聊着就把难题转给前沿模型。** 模型一边处理语音和画面，一边判断这句该自己接，还是把复杂 reasoning 甩给 OpenAI 的前沿模型去算，所以实时排查硬件故障、翻译、给视觉反馈这些场景才跟得上。
- **指令跟随和多人场景都强了。** 回答要多详细、什么时候插话，这类要求它听得更准；各语言的口音也更稳。环境吵的时候还能分清谁是谁、记住谁说了什么，并且判断这句到底是不是在叫它。
- **摄像头的开关在用户手里。** 只有你主动打开 live video 它才看得见；共享屏幕这块举的例子都很具体，比如对着一张车险表格聊，或者在一个新 app 里找路。
- **分层发布加新音色。** Free 和 Go 用户默认用 GPT-Live-1.2 Quip，比 GPT-Live-1.1 在智能、音频感知和指令跟随上都强一些。ChatGPT 这边新增 15 个音色，覆盖英语（英/印/澳/爱）、埃及阿拉伯语、普通话、西班牙语和土耳其语，总数到 41 个、横跨 11 种语言；API 那边新增 10 个，总数到 40。
- **API 也能用，顺带铺到别的入口。** 开发者在 OpenAI API 里就能调 GPT-Live-1.2，full-duplex video 一并开放；Codex 里的语音和 calls with your dot 现在也是它在撑。
