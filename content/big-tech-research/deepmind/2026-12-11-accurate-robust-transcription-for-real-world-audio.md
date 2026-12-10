---
title: "Accurate, robust transcription for real-world audio"
date: 2026-12-11
draft: false
tags: ["big-tech-research", "deepmind"]
---

**[Accurate, robust transcription for real-world audio](https://deepmind.google/blog/accurate-robust-transcription-for-real-world-audio/)** — _Google DeepMind · Dec 11_

**Main takeaway:** Google DeepMind launched two speech-to-text models, Gemini Transcribe Live 1 for real-time streaming and Gemini Transcribe 1 for long-form batch audio. On Voice Arena, Transcribe Live 1 ranks #1 for streaming on both word error rate and entity accuracy, and on Artificial Analysis it hits 2.6% streaming WER while Transcribe 1 reaches 2.2% non-streaming WER, down from 2.6% for its predecessor.

**Main methods:**
- **Split by workflow, not by size.** Transcribe Live 1 targets real-time streaming cascaded voice agents and live phone calls, including 8kHz telephony, with stronger recognition of short, noisy spoken replies and alphanumerics. Transcribe 1 handles batch audio up to 8 hours with word-level timestamps and up to 8 speakers on recordings under 15 minutes.
- **Custom term lists up to 1,000 entries.** Both models let you inject domain vocabulary so things like pharmaceutical drug names or account numbers come out spelled and ordered correctly.
- **Benchmark positioning.** Transcribe Live 1 is #1 on Voice Arena for streaming WER and entity accuracy and #3 for pre-recorded audio; on Artificial Analysis both models post large gains over Gemini 3.5 Transcribe Live and Gemini 3.5 Transcribe.
- **Language coverage.** Transcribe Live 1 streams across 88 languages, and both models claim higher accuracy across dozens of languages with background noise on phone calls.
- **New naming era for audio.** These are the first Gemini Audio models under the new naming system, which DeepMind frames as a marker of how fast its audio research is moving.
- **Availability today.** Both are live in Google AI Studio and the Gemini API, with the improvements also rolling out in the Gemini app and on YouTube.

**[Gemini Transcribe 两款新语音转写模型，流式 WER 2.6%](https://deepmind.google/blog/accurate-robust-transcription-for-real-world-audio/)** — _Google DeepMind · 12月11日_

**Main takeaway:** Google DeepMind 一次放出两个 speech-to-text 模型，Gemini Transcribe Live 1 做实时流式，Gemini Transcribe 1 做长音频批量转写。Voice Arena 上 Transcribe Live 1 的流式 WER 和 entity accuracy 都排第一，Artificial Analysis 上流式 WER 做到 2.6%，Transcribe 1 的非流式 WER 从上一代的 2.6% 降到 2.2%。

**Main methods:**
- **两个模型按场景拆，不是按大小拆。** Transcribe Live 1 专门伺候实时 cascaded voice agent 和打电话场景，连 8kHz 电话线路都算进去了，对又短又吵的口头回复和字母数字串识别更稳。Transcribe 1 则管最长 8 小时的批量音频，给到 word-level timestamp，15 分钟以内的录音最多能分 8 个说话人。
- **自定义词表能塞 1,000 条。** 两个模型都支持，专门用来保证药名、账号这类专有词写对、顺序也不乱。
- **benchmark 位置。** Transcribe Live 1 在 Voice Arena 流式榜上 WER 和 entity accuracy 双第一，预录音频那档排第三；Artificial Analysis 上两个模型相比 Gemini 3.5 Transcribe Live 和 Gemini 3.5 Transcribe 都提了一大截。
- **语言覆盖。** Transcribe Live 1 实时流式支持 88 种语言，两个模型都说在几十种语言上精度都有提升，电话里有背景噪音也扛得住。
- **音频模型换了新命名。** 这是 Gemini Audio 系列第一次用新的命名体系，DeepMind 自己的说法是音频这块研究跑得太快，得换个档位标记一下。
- **今天就能用。** Google AI Studio 和 Gemini API 里都已经上线，Gemini app 和 YouTube 那边也在陆续推。
