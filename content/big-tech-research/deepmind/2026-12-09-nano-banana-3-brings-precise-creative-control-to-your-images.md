---
title: "Nano Banana 3 brings precise creative control to your images"
date: 2026-12-09
draft: false
tags: ["big-tech-research", "deepmind"]
---

**[Nano Banana 3 brings precise creative control to your images](https://deepmind.google/blog/nano-banana-3-brings-precise-creative-control-to-your-images/)** — _Google DeepMind · Dec 9_

**Main takeaway:** Nano Banana 3 is Google DeepMind's new image model, pitched less on raw generation quality than on object-level control: isolate any object by tap, doodle, or prompt and edit it while the rest of the scene stays intact, split an image into editable layers, get transparent backgrounds, and keep characters consistent across many turns. It rolls out from day one in the Gemini app, Google AI Studio and the Gemini API, Gemini for business, Google Flow, and third-party tools including Adobe and Figma.

**Main methods:**
- **Object-level spatial understanding.** The model identifies and isolates the pixel boundaries of objects, subjects, and details from a simple tap, doodle, or prompt description, so a single object can be targeted and edited while the rest of the scene is left completely untouched.
- **Layer decomposition instead of regeneration.** Because it recognizes individual objects, an image can be split into distinct editable pieces, letting you adjust colors, swap text, and remove backgrounds a piece at a time rather than starting over on every change.
- **Multi-turn edits that hold.** Google claims better subject consistency across multi-turn prompts, keeping characters, lighting, and layout stable image to image as you tweak, build, and polish step by step.
- **Production-shaped capabilities.** Named examples: swap a poster headline without breaking the layout, move a product and have lighting adjust automatically, recolor an asset with exact hex codes, export clean logos on transparent backgrounds, and upscale up to 8K.
- **Driven by last year's complaints.** The post frames the release as directly addressing top user feedback from the past year, specifically more granular controls, transparent backgrounds, reliable character consistency, and high-quality multi-turn editing.
- **Caveats on the release itself.** No benchmark numbers or architecture detail in the post, and Google notes availability and specific features vary by product.

**[Nano Banana 3：这代主打"精确改图"](https://deepmind.google/blog/nano-banana-3-brings-precise-creative-control-to-your-images/)** — _Google DeepMind · 12月9日_

**Main takeaway:** Google DeepMind 新出的图像模型 Nano Banana 3，卖点不在"生成得多好看"，而在控制粒度：点一下、涂一笔或者用一句 prompt 就能圈出画面里某个物体单独改，其余部分完全不动；还能把一张图拆成可编辑的图层，支持透明背景，多轮改下来人物也能保持一致。上线当天就铺到 Gemini app、Google AI Studio 和 Gemini API、Gemini for business、Google Flow，外部的 Adobe 和 Figma 也接了。

**Main methods:**
- **对画面里的物体有空间级的理解。** 它能认出图里一个个物体、主体和细节，你点一下、随手涂一笔或者描述一句，它就能把那个物体的像素边界抠出来，只改这一个，其余地方一点不动。
- **拆图层，而不是重新生成一张。** 正因为能认出单个物体，一张图可以拆成若干可编辑的部分，调色、换文字、去背景都能一块块来，不用每改一点就从头再生成。
- **多轮编辑能撑住。** Google 说这代在多轮 prompt 下的 subject consistency 好了不少，一步步改的过程中人物、光照、版式都能跨图保持住。
- **功能挑的都是实际干活会用到的。** 官方列的例子包括：换海报标题但版式不塌，挪动产品位置、光照自动跟着变，按精确 hex 码改配色，导出透明背景的干净 logo，以及最高放大到 8K。
- **基本是照着过去一年的用户吐槽做的。** 文章直说这次是针对过去一年反馈最多的几点：控制粒度不够、要透明背景、人物一致性不靠谱、多轮编辑质量掉。
- **有几点要说清楚。** 这篇没给任何 benchmark 数字，也没讲架构细节；而且 Google 自己提醒，不同产品里能用到的功能和开放时间不一样。
