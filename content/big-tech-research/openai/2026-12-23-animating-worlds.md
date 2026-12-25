---
title: "Animating worlds"
date: 2026-12-23
draft: false
tags: ["big-tech-research", "openai"]
---

**[Animating worlds](https://openai.com/index/animating-worlds)** — _OpenAI · Dec 23_

**Main takeaway:** A preview of GPT-Ada, one of the first models in the OpenAI Voyager program, writing code and driving professional 3D tools to build fully editable animated films — characters, environments, lighting, and camera moves all stay as separate elements an artist can go back and change.

**Main methods:**
- **Code as the animation substrate.** Rather than generating pixels directly, GPT-Ada writes code against professional 3D tools; the published studies show the actual source lines behind a shot, such as `scarf/costume.py` for cloth drape and `shot.py` for the camera's boom, heading, and focal length.
- **Editability is the point.** Because each element exists independently, artists can revisit creative decisions mid-production, try different directions, and keep the details of a scene they already like — the thing single-shot video generation does not give you.
- **Physics instead of keyframes.** For the "carry a red scarf to a mountain goat's horns" direction, GPT-Ada choreographed the forces acting on the scarf and let a physics simulation resolve the fabric's response, including the moment it catches on the horns, all inside one continuous simulation.
- **Reasoning about scene interactions.** OpenAI frames the hard part as reasoning over how objects move, how light meets different materials, and how a change in one part of a scene propagates to everything around it, with code as the way to simulate those interactions.
- **The same world reused as a game.** OpenAI used GPT-Ada to turn the world of an animated film into a playable game, letting players explore environments and interact with characters beyond the original story.
- **Access is gated.** These capabilities go out through OpenAI Voyager, which gives select companies and research organizations earlier access; the opening film and studies are presented as made by humans using the model, not by the model alone.

**[Animating worlds：让 AI 写代码做可反复修改的动画](https://openai.com/index/animating-worlds)** — _OpenAI · 12月23日_

**Main takeaway:** 这是 GPT-Ada 做动画的一次深度预览。它是 OpenAI Voyager 里最早放出来的模型之一，靠写代码去驱动专业 3D 工具，把角色、场景、灯光、运镜全都做成彼此独立、随时能改的元素，而不是一次性生成一段没法动的视频。

**Main methods:**
- **底层是代码，不是像素。** GPT-Ada 不直接生成画面，而是写代码调专业 3D 工具；公开的几个 study 直接把镜头背后的源码摊出来，比如布料下垂那段在 `scarf/costume.py`，运镜的 boom、朝向、焦距在 `shot.py`。
- **可编辑才是重点。** 每个元素都是独立的，所以制作中途还能回头改创作决定、换个方向试试，已经满意的细节也能原样保留。这正是一次性视频生成给不了的东西。
- **用物理，不用一帧帧 keyframe。** "把红围巾从市集摊位带到山羊角上"这条指令，GPT-Ada 编排的是作用在围巾上的力，布料怎么反应交给 physics simulation 算，连最后挂到羊角上那一下也在同一段连续模拟里完成。
- **难点在于推理场景之间的牵连。** OpenAI 把难的地方归结为：物体怎么动、光打在不同材质上是什么效果、改了场景一处会怎样波及周围一片，而模型用代码来模拟这些相互作用。
- **同一个世界顺手改成游戏。** 他们拿 GPT-Ada 把一部动画片的世界直接变成了能玩的游戏，玩家可以在场景里自由逛、跟角色互动，走出原来故事的范围。
- **门槛还在。** 这些能力目前通过 OpenAI Voyager 发放，只有挑中的公司和研究机构能提前用；开篇那部片子和几个 study 也都写明是人用模型做出来的，不是模型自己跑出来的。
