---
title: "How Mazda and OpenAI are rethinking automotive design with Astra"
date: 2026-12-10
draft: false
tags: ["big-tech-research", "openai"]
---

**[How Mazda and OpenAI are rethinking automotive design with Astra](https://openai.com/index/mazda-openai-automotive-design-astra)** — _OpenAI · Dec 10_

**Main takeaway:** OpenAI's Forward Deployed Engineers put Astra inside Mazda's crash safety and aerodynamics workflows, where it autonomously designed, meshed, and simulated parts. In simulation it found a crash can absorbing nearly twice the energy of the rectangular starting blank at lower weight and the same peak transmitted force, and in about 24 hours found a front-end panel with a 12.8% lower local pressure deficit than the production part, though higher-fidelity whole-car simulation showed total vehicle drag went up.

**Main methods:**
- **Mazda's guidelines encoded as Codex skills.** The team first turned Mazda's design and simulation guidelines into Codex skills, which Astra then used to drive the commercial toolchain rather than being prompted step by step.
- **A closed design-mesh-simulate loop.** Astra explored crash can shapes in Siemens NX, meshed them in HyperMesh, ran crash simulations, then analyzed how the part folded to decide where and how to change the 3D shape for the next iteration. The result came after dozens of iterations.
- **Crash can result.** Starting from a simple rectangular blank, the objective was maximum energy absorption with peak transmitted force held under a specified limit; the final shape absorbed nearly 2× the energy while weighing less and transmitting the same peak force, all in simulation.
- **Aerodynamics loop on the face upper.** Targeting the panel between grille and hood, Astra reshaped it, ran OpenFOAM simulations of the front of the car, and used local total-pressure deficit as the proxy for energy lost over the nose. Dozens of designs in roughly 24 hours produced one 12.8% better than production, plus visualizations and reports explaining why some shapes won.
- **The honest negative result.** Mazda re-ran the winning panel in STAR-CCM+ with higher-fidelity, time-resolved simulation of the whole car: the nose improvement held, but total drag increased because the airflow coming off the nose retained more energy and was redirected. A local objective win did not transfer to the vehicle-level metric.

**[Mazda 和 OpenAI 拿 Astra 重做汽车设计](https://openai.com/index/mazda-openai-automotive-design-astra)** — _OpenAI · 12月10日_

**Main takeaway:** OpenAI 的 Forward Deployed Engineer 把 Astra 直接塞进了 Mazda 的碰撞安全和空气动力学流程，让它自己建模、划网格、跑仿真。碰撞吸能盒那边，仿真里找到的方案比最初的矩形毛坯多吸收了将近一倍的能量，还更轻、传给车身的峰值力不变；气动那边 24 小时左右就找到一个比量产件局部压力损失低 12.8% 的前脸板件。不过 Mazda 自己用更高精度的全车仿真一验，整车阻力反而上去了。

**Main methods:**
- **先把 Mazda 的规范写成 Codex skill。** 他们没有一步步喂 prompt，而是把 Mazda 的设计和仿真规范做成 Codex skill，Astra 再靠这些 skill 去操作那一整套商用软件。
- **设计、划网格、跑仿真的闭环。** Astra 在 Siemens NX 里改吸能盒的形状，用 HyperMesh 划网格，跑碰撞仿真，再从"这个件是怎么折叠的"反推下一轮该在哪儿、怎么改三维形状，这么迭代了几十轮。
- **吸能盒的结果。** 起点就是一块简单的矩形毛坯，目标是能量吸收最大化，同时把传给车身其余部分的峰值力压在给定上限以下。最后那个形状在仿真里吸能接近两倍，重量还更轻，峰值力持平。
- **气动那一轮换了另一套工具。** 对象是连接格栅和引擎盖的 face upper 面板，Astra 自己改形、跑 OpenFOAM 的前端流场仿真，拿 local total-pressure deficit 当"气流过车头损失了多少能量"的指标。大概 24 小时试了几十个方案，最好的比量产件低 12.8%，而且顺手出了可视化和报告，解释为什么有些形状更好。
- **结果里有个很实在的反面例子。** Mazda 拿 STAR-CCM+ 做了精度更高、带时间演化的全车仿真：车头那段改善是真的，但整车阻力反而增加了。他们工程师的分析是，气流离开车头时保留了更多能量，流向也被改了，所以局部指标赢了不等于整车指标赢。
