---
title: "Reconstructing molecular structures with AI"
date: 2026-12-10
draft: false
tags: ["big-tech-research", "openai"]
---

**[Reconstructing molecular structures with AI](https://openai.com/index/reconstructing-molecular-structures-with-ai)** — _OpenAI · Dec 10_

**Main takeaway:** OpenAI and Ligo Biosciences built CryoAnalysisBench, a 100-task benchmark for cryo-electron microscopy analysis, and report that GPT-6.2 Astra approached or matched expert performance on some of the simpler molecular structures without using specialized cryo-EM software such as RELION or Coot.

**Main methods:**
- **Benchmark design.** CryoAnalysisBench's 100 tasks span map reconstruction, atomic model building, and local resolution improvement, with agent outputs scored against expert-produced structures across a diverse set of molecular complexes.
- **The agent writes its own pipeline.** Rather than driving established cryo-EM packages, Astra wrote its own code and used intermediate results to steer the next step of the analysis.
- **Full chain of cryo-EM steps.** It processed thousands of raw microscope movies, performed motion correction, picked and classified particles, and refined densities and atomic models, finishing some datasets in a few hours where conventional analysis can take weeks.
- **The claim OpenAI draws from it.** Matching experts without domain-specific software suggests the GPT-6.2 family has intrinsic reasoning capability over raw cryo-EM data rather than just tool-calling skill.
- **Why cryo-EM is a hard target.** The microscope records noisy 2D images of particles in random orientations, so reconstructing a density map means recovering structure from terabytes of noise while repeatedly deciding which particles to keep, which symmetries to apply, and when further refinement stops helping.
- **Framing and caveat.** OpenAI positions this as mapping where agents built on frontier models have practical utility; its own summary limits the expert-level comparison to some simpler structures.

**[GPT-6.2 Astra 自己写代码跑 cryo-EM，顺带放了个 CryoAnalysisBench](https://openai.com/index/reconstructing-molecular-structures-with-ai)** — _OpenAI · 12月10日_

**Main takeaway:** OpenAI 和 Ligo Biosciences 一起做了 CryoAnalysisBench，100 个 cryo-EM 分析任务，然后报告说 GPT-6.2 Astra 在其中一些比较简单的分子结构上已经接近甚至追平专家水平，而且全程没用 RELION、Coot 这类专业软件。

**Main methods:**
- **benchmark 怎么设计的。** 100 个任务分三类：density map 重建、原子模型搭建、局部分辨率改进，结果拿专家做出来的结构当参照打分，涉及的分子复合物种类也铺得比较开。
- **pipeline 是模型自己写的。** 它没去调现成的 cryo-EM 软件包，而是自己写代码，再拿中间结果决定下一步往哪走。
- **整条流程它都跑通了。** 处理上千个原始显微镜 movie、做 motion correction、挑粒子再分类、refine density 和原子模型，有些数据集几个小时就做完了，而常规做法可能要花上几周。
- **OpenAI 从这里推出的结论。** 不靠专业软件就能对上专家，说明 GPT-6.2 这一代对原始 cryo-EM 数据本身就有 reasoning 能力，而不只是会调工具。
- **cryo-EM 为什么难。** 显微镜拍到的是粒子在各种朝向下的、噪声很大的二维图，要从几 TB 的噪声里把结构还原出来，过程中还得反复判断留哪些粒子、套哪种对称性、refine 到什么程度就不再有收益。
- **定位和一个 caveat。** OpenAI 把这件事定位成摸清"基于前沿模型的 agent 到底在哪些环节真有用"，他们自己的摘要也把"追平专家"限定在一部分较简单的结构上。
