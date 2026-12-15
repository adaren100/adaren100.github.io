---
title: "Lyria 4: Evolving music generation into co-production"
date: 2026-12-16
draft: false
tags: ["big-tech-research", "deepmind"]
---

**[Lyria 4: Evolving music generation into co-production](https://deepmind.google/blog/lyria-4-evolving-music-generation-into-co-production/)** — _Google DeepMind · Dec 16_

**Main takeaway:** Lyria 4 is DeepMind's new music model, and the pitch is that editing is now native to the model rather than bolted on: it writes a structured, timestamped song plan before generating any audio, so you can rewrite one section or swap a single instrument stem without regenerating the track. It is rolling out in Google Flow Music, the Gemini API, Google AI Studio, and the Gemini app for eligible Google AI Ultra subscribers, plus private preview in Gemini for business.

**Main methods:**
- **Plan before the first note.** Lyria 4 maps out a structured outline — intro, build-up, verse, chorus, bridge, outro — with BPM, instrumentation, styling, transitions, and lyrics per section, for tracks from 45 seconds up to five minutes.
- **Music understanding as the enabler.** When it analyzes audio it decomposes the track into timestamped sections and identifies the instruments, transitions, tempo, styling, and lyrics in each part; that representation is what makes targeted edits possible.
- **Audio references as the starting point.** Upload a single stem (drum pattern, guitar loop, synth line, vocal take) and layer instruments around it one at a time, or anchor a whole track to a 5-to-20-second style clip or a hummed melody.
- **Voice and melody transforms.** A hummed melody or vocal riff can be turned into an instrument, and a voice recording can seed an original song in that vocal style.
- **Section editing, stem editing, genre swap.** Because the plan stays structured and timestamped, edits are conversational — revise a section, instrument, or lyric after listening, and the parts that already work stay put. DeepMind says this came out of working closely with musicians.

**[Lyria 4：音乐生成往"联合制作"那一步走](https://deepmind.google/blog/lyria-4-evolving-music-generation-into-co-production/)** — _Google DeepMind · 12月16日_

**Main takeaway:** Lyria 4 是 DeepMind 新的音乐模型，最大的变化是"改歌"这件事直接做进模型里了：它在出声音之前先写一份带时间戳的结构化歌曲方案，所以你想重写某一段、或者只换掉一个 instrument stem，不用整首重跑。现在在 Google Flow Music、Gemini API、Google AI Studio 和 Gemini app 里向符合条件的 Google AI Ultra 订阅用户推送，Gemini for business 那边走 API 私测。

**Main methods:**
- **先出方案再出声。** Lyria 4 会先排一份结构大纲，intro、build-up、verse、chorus、bridge、outro 一节一节列清楚，每节的 BPM、配器、风格、转场和歌词都定好，支持 45 秒到 5 分钟的曲子。
- **底层靠的是音乐理解。** 它分析音频时会把整首切成带时间戳的段落，把每段用了什么乐器、怎么转场、速度多少、什么风格、歌词是什么都标出来，有这套表示才谈得上精准改某一处。
- **可以拿你自己的录音当起点。** 丢一条 stem 进去（鼓组、吉他 loop、synth 线、人声），然后一层层往上叠乐器；也可以用 5 到 20 秒的风格片段或者一段哼唱当锚点，直接长出一首完整的歌。
- **人声和旋律还能转换。** 哼的旋律或者一段 vocal riff 可以变成某个乐器，一段语音录音也能拿来生成一首用那个嗓音风格唱的原创歌。
- **分段改、分轨改、换曲风。** 因为那份方案一直是结构化带时间戳的，改起来就是聊天式的：听完说哪段不行就改哪段、改哪个乐器、改哪句词，已经做对的部分不动。DeepMind 说这套是跟音乐人一起磨出来的。
