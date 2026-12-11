---
title: "Easing power grid congestion"
date: 2026-12-12
draft: false
tags: ["big-tech-research", "deepmind"]
---

**[Easing power grid congestion](https://deepmind.google/blog/canos-pst-and-canos-switch-easing-power-grid-congestion/)** — _Google DeepMind · Dec 12_

**Main takeaway:** DeepMind's Energy Grids Team released two physics-constrained ML models, CANOS-PST and CANOS-Switch, that find ways to route power around congested transmission lines in milliseconds — orders of magnitude faster than conventional optimizers, and without the costly generation changes operators fall back on today. US grid congestion cost over $17 billion in 2025 and European congestion management an estimated €8.9 billion in 2024.

**Main methods:**
- **The problem is transmission, not supply.** Grids often have enough power but not enough capacity to move it where it's needed; each line can only carry so much before it overheats, and because one overloaded line endangers the whole grid, operators must act — usually by cutting or adjusting plant output.
- **Two levers, one model each.** CANOS-PST targets power flow control through phase-shifting transformers, which steer how much power goes down each line; CANOS-Switch targets topology optimization by opening and closing switches inside substations. Both exploit the fact that grids usually have headroom on lines neighboring the congested ones.
- **Graph network plus a differentiable power flow solver.** Each model takes a grid snapshot as input (overall layout, plus demand and generation at particular points) and predicts physically valid control settings by pairing a graph neural network with an embedded differentiable power flow solver, so predicted settings respect how power actually flows.
- **Why the classical approach is too slow.** A single PST or switch change ripples across the whole network; traditional optimizers can trace that, but only by solving AC physics across a vast combinatorial space of settings. That slowness is why operators pay for generator redispatch even when existing hardware could have cleared the bottleneck.
- **Result so far.** In simulations on realistic networks, both models return routing options in milliseconds. The post's evidence is simulation-based rather than from live grid operation.

**[让电网拥堵在毫秒级化解](https://deepmind.google/blog/canos-pst-and-canos-switch-easing-power-grid-congestion/)** — _Google DeepMind · 12月12日_

**Main takeaway:** DeepMind 的 Energy Grids Team 放出两个带物理约束的模型 CANOS-PST 和 CANOS-Switch，能在毫秒级算出怎么把电流绕开拥堵的线路，比传统优化器快好几个数量级，而且不用走现在那套昂贵的"调发电出力"路子。参考一下代价：2025 年美国电网拥堵成本超过 170 亿美元，2024 年欧洲的拥堵管理大概花了 89 亿欧元。

**Main methods:**
- **卡的是输电，不是发电。** 很多时候电是够的，就是送不过去。每条线路能带的功率有上限，超了就过热，而且只要有一条线过载就威胁整个电网的安全，所以调度员必须动手，通常就是把某些电厂的出力压下去或者提上来。
- **两个抓手，各配一个模型。** CANOS-PST 管 power flow control，靠 phase-shifting transformer 调每条线上走多少功率；CANOS-Switch 管 topology optimization，靠开关变电站里的连接来改网络拓扑。两者都是在利用一个事实：拥堵线路旁边往往还有不少余量。
- **图网络加上可微的潮流求解器。** 模型输入是电网的一个快照，包括整体拓扑、各节点的负荷和发电，输出则是物理上成立的控制设定（PST 的档位，或者变电站开关的开合）。做法是把 graph neural network 和一个嵌进去的 differentiable power flow solver 配在一起，所以预测出来的设定是符合潮流规律的。
- **传统方法为什么慢。** 动一个 PST 或者一个开关，影响会传遍整张网。传统优化器算得出来，但要在交流潮流的物理方程之上再去枚举海量的设定组合，慢到没法在实时调度里用，于是明明现有硬件就能解决瓶颈，调度员还是只能花钱改发电计划。
- **目前的结果。** 在贴近真实网络的仿真里，两个模型都能在毫秒级给出可行的路由方案。需要说一句，这篇给出的证据还是仿真层面的，不是真实电网上的运行数据。
