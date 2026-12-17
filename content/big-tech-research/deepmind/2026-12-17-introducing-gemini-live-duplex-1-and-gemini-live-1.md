---
title: "Pushing the frontier of natural conversations with Gemini Live 1 and Gemini Live Duplex 1"
date: 2026-12-17
draft: false
tags: ["big-tech-research", "deepmind"]
---

**[Pushing the frontier of natural conversations with Gemini Live 1 and Gemini Live Duplex 1](https://deepmind.google/blog/introducing-gemini-live-duplex-1-and-gemini-live-1/)** — _Google DeepMind · Dec 17_

**Main takeaway:** Two new real-time audio-video dialogue models. Gemini Live Duplex 1 is DeepMind's first full-duplex model, able to see, listen, and talk at once, and debuts at #1 overall on the Artificial Analysis Speech-to-Speech Index; Gemini Live 1 is the production engine for voice agents at global scale and climbs to #3.

**Main methods:**
- **Shared foundation, two roles.** Both models build on an upgraded version of Gemini 4 Live, with warmer and more expressive voices plus real-time video and screen understanding, then split: Live 1 for production scale, Duplex 1 as a real-time collaborator that actively listens, chimes in, and reacts to what you show it.
- **Full duplex instead of turn-taking.** Duplex 1 drops the wait-your-turn pattern, so you can brainstorm out loud, show the camera what you're looking at, and interrupt mid-sentence.
- **Coverage split between the two.** Live 1 covers 70+ languages with 2000+ voices and was upgraded for stronger multilingual task completion and smoother narration while it thinks and runs multi-step tool calls; Duplex 1 is primarily optimized for English, also with 2000+ voices.
- **Benchmark placement.** The Artificial Analysis Speech-to-Speech Index scores audio dialogue models on task completion, reasoning, and human preference. Duplex 1 also sets a new Pareto frontier on conversational quality versus task completion, and both models lead Hume's overall Real World VoiceEQ leaderboard, which stresses naturalness under adversarial conditions.
- **Cost lever for long sessions.** Implicit context caching is supported on both models with a 95% discount on cached input tokens, aimed at long multi-turn voice agent sessions.
- **Availability.** Both are in Google AI Studio today and buildable via the Live Interactions API; Gemini Live 1 also ships in Gemini Live on mobile in the Gemini app. The naming follows the new scheme introduced with Gemini Transcribe 1.

**[Gemini Live 1 和 Live Duplex 1：对话不用再排队了](https://deepmind.google/blog/introducing-gemini-live-duplex-1-and-gemini-live-1/)** — _Google DeepMind · 12月17日_

**Main takeaway:** 两个新的实时音视频对话模型。Gemini Live Duplex 1 是 DeepMind 第一个 full-duplex 模型，能同时看、听、说，一上来就在 Artificial Analysis Speech-to-Speech Index 上拿了总分第一；Gemini Live 1 则是撑全球规模 voice agent 的生产版本，排到第三。

**Main methods:**
- **同一个底座，分两个角色。** 两个模型都从升级过的 Gemini 4 Live 长出来，声音更暖更有表情，还带实时视频和屏幕理解，然后分工：Live 1 管生产规模，Duplex 1 当实时协作者，会主动听、会插话、会对你举到镜头前的东西当场反应。
- **把轮流说话这件事直接去掉。** Duplex 1 不用等对方说完，你可以一边想一边说出来，一边把摄像头对着要问的东西，随时打断它。
- **覆盖面两边不一样。** Live 1 支持 70 多种语言、2000 多个声音，这次专门加强了多语言任务完成度，还有一边 thinking、一边跑多步 tool call 时的叙述流畅度；Duplex 1 主要针对英语调，声音同样有 2000 多个。
- **benchmark 上的位置。** Artificial Analysis Speech-to-Speech Index 考的是任务完成、reasoning 和人类偏好三块。Duplex 1 还在对话质量和任务完成度的 Pareto frontier 上推了一格，两个模型在 Hume 的 Real World VoiceEQ 总榜上也都排在最前面，那个榜专门压测对抗条件下说话还自不自然。
- **长会话的成本抓手。** 两个模型都支持 implicit context caching，cached input token 打 95% 折，针对的就是 voice agent 那种动辄几十轮的长会话。
- **怎么用上。** 今天就能在 Google AI Studio 里试，开发走 Live Interactions API；Gemini Live 1 同时也上了 Gemini app 手机端的 Gemini Live。命名沿用 Gemini Transcribe 1 那一套新规则。
