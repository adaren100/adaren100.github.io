---
title: "At CodeRabbit, a designer turns ideas into software with Codex"
date: 2026-12-14
draft: false
tags: ["big-tech-research", "openai"]
---

**[At CodeRabbit, a designer turns ideas into software with Codex](https://openai.com/business/customer-stories/coderabbit-design-production-codex)** — _OpenAI · Dec 14_

**Main takeaway:** An OpenAI customer story: CodeRabbit product designer Isabella Wang uses Codex to carry her designs from Figma all the way to production herself, shipping her first pull request on day one and building a looping ASCII rabbit animation in about 2 hours — work she estimates would have taken a week or more by hand.

**Main methods:**
- **Codex replaces the engineering handoff.** Her old process ended at a Figma or Photoshop file and a wait for an engineer; even a small post-launch tweak meant another handoff. Now she builds a working preview, refines it, opens the PR, and ships.
- **Day-one PR from a cold start.** Her first assignment at CodeRabbit was to put something into production. She opened Codex, asked "Hi, how do I make a PR?", and had shipped by end of day.
- **Figma → live preview → PR as the daily loop.** She starts from the Figma design, brings it into Codex to get a preview she can actually interact with, annotates and edits there, then has Codex help turn the result into a PR.
- **Breadth-first art direction.** For a loading animation she gave Codex creative direction across 3D, 2D, and pixel-inspired approaches and reviewed the drafts, exploring roughly 30 directions before settling on an ASCII rabbit that hops to a carrot, takes a bite, and loops back.
- **The hard part was the return journey.** With a fine arts background she knew the frame cost: the rabbit had to move, emote, eat, and come back, and flipping the image wouldn't work because some text characters had to change for the reverse direction. About 20 of the 2 hours went to the final ASCII version.
- **Shipping constraints came from GitHub.** The animation had to render inside CodeRabbit's review comments on GitHub, so it shipped as a GIF in GitHub Markdown — and Markdown's limits on colors, text styles, and dropdowns shaped the wider redesign of those comments.

**[CodeRabbit 的设计师用 Codex 把设计稿一路推到线上](https://openai.com/business/customer-stories/coderabbit-design-production-codex)** — _OpenAI · 12月14日_

**Main takeaway:** OpenAI 的一篇客户案例：CodeRabbit 的产品设计师 Isabella Wang 用 Codex 把自己的设计从 Figma 一路做到上线，入职第一天就提了第一个 pull request，后来还做了个循环播放的 ASCII 小兔子动画，前后两小时左右。她自己估计纯手工做得花一周还不止。

**Main methods:**
- **Codex 顶掉了交接那一环。** 她以前的流程是在 Figma 或 Photoshop 里画完就交出去等工程师，上线后哪怕改一点点也得再走一遍交接。现在她自己做出能跑的预览、自己打磨、自己开 PR、自己发。
- **零基础也是第一天就提了 PR。** 她在 CodeRabbit 的第一个任务就是往生产环境里推点东西。她打开 Codex 问了一句"你好，PR 怎么提？"，当天就把第一个 PR 提完并上线了。
- **日常就是 Figma 到预览再到 PR。** 先在 Figma 出设计，拿进 Codex 变成一个能真的点来点去的预览，在那里加批注、改细节，最后让 Codex 帮忙整理成 PR 推上去。
- **先铺开再收口的美术探索。** 做加载动画时，她让 Codex 顺着 3D、2D、像素风几个方向各出一批稿，自己一轮轮看，一共试了三十来个方向，最后定了一只 ASCII 小兔子：蹦到胡萝卜跟前咬一口，再蹦回来循环。
- **最麻烦的是"蹦回来"那段。** 她有美术功底，知道每一帧要多少工：兔子要动、要有情绪、要吃东西、还要原路返回。直接把图镜像过来不行，有些字符在返程时必须换掉。两小时里差不多 20 分钟花在最终的 ASCII 版本上。
- **约束其实来自 GitHub。** 这个动画得在开发者看到的 GitHub review comment 里能正常显示，所以最后是以 GIF 的形式塞进 GitHub Markdown 的。Markdown 在颜色、文字样式、下拉这些地方的限制，反过来决定了整次 review comment 改版的设计走向。
