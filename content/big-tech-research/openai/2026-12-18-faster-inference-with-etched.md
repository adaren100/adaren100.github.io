---
title: "From better models to faster inference with Etched"
date: 2026-12-18
draft: false
tags: ["big-tech-research", "openai"]
---

**[From better models to faster inference with Etched](https://openai.com/index/faster-inference-with-etched)** — _OpenAI · Dec 18_

**Main takeaway:** OpenAI and Etched show OpenAI's models writing and tuning inference kernels for hardware that was absent from their training data: given only Etched's programming-model and architecture docs, the models built a numerically accurate Kimi-K3 Gated MLA kernel and optimized it to 97% of roofline in 28 hours. They also beat already-optimized baselines on both prefill and decode.

**Main methods:**
- **From-scratch kernel against the roofline bound.** Roofline estimates a workload's performance ceiling from the hardware's compute and memory-bandwidth limits; the model-written Gated MLA kernel reached 97% of it in 28 hours, with cosine similarity above 0.999 against the reference.
- **Hardware genuinely out of distribution.** Etched's architecture and programming environment were not in the models' training data, so the only inputs were documentation plus measured feedback from runs.
- **Prefill gains over an expert-plus-AI baseline.** Starting from a Kimi-K3 implementation already optimized by both expert kernel engineers and AI agents, the models raised prefill throughput per chip by 14.2% in 30 hours, with outputs scoring above 0.999 cosine similarity.
- **Decode gains scale with concurrency.** On DeepSeek-V3.1 671B, decode improved 27% at C=1, 49% at C=16, and 116% at C=256, with KL divergence ≤ 0.015 at each point.
- **Generalizes across kernel classes.** The same approach lifted the Kimi KDA decode kernel at concurrency 8 by 21.25% over the engineer-optimized baseline, so the wins aren't confined to one kernel shape.
- **The framing OpenAI puts on it.** Measured feedback is what lets the models discover which changes actually work, and generalizing across heterogeneous compute platforms is pitched as an important new model skill — Etched's first-gen system is still scaling into mass production.

**[OpenAI 的模型替 Etched 写 kernel，28 小时摸到 97% roofline](https://openai.com/index/faster-inference-with-etched)** — _OpenAI · 12月18日_

**Main takeaway:** OpenAI 和 Etched 一起做了个演示：让 OpenAI 的模型给训练数据里压根没出现过的硬件写和调 inference kernel。只给了 Etched 的 programming model 和架构文档，模型就写出了数值正确的 Kimi-K3 Gated MLA kernel，并在 28 小时内把它优化到 roofline 的 97%。另外在 prefill 和 decode 两头，它都把已经优化过的 baseline 又往上推了一截。

**Main methods:**
- **从零写，直接拿 roofline 当尺子。** roofline 是根据硬件的算力和显存带宽上限推出来的性能天花板。模型写的 Gated MLA kernel 28 小时跑到了 97%，跟参考实现对比 cosine similarity 在 0.999 以上。
- **这硬件是真的 OOD。** Etched 的架构和编程环境都不在模型 training data 里，模型手上只有文档，外加每次实测跑出来的反馈。
- **prefill 这头，赢的是"专家 + AI"调过的版本。** 起点是一份已经被资深 kernel 工程师和 AI agent 双重优化过的 Kimi-K3 实现，模型又花 30 小时把单芯片 prefill throughput 提了 14.2%，输出的 cosine similarity 同样在 0.999 以上。
- **decode 的收益随并发往上走。** 在 DeepSeek-V3.1 671B 上，C=1 提 27%，C=16 提 49%，C=256 直接提 116%，三个点的 KL divergence 都不超过 0.015。
- **换一类 kernel 也成立。** 同样的做法放到 Kimi KDA decode kernel、并发为 8 的情况下，比工程师优化过的 baseline 又快 21.25%，说明不是只在某一种 kernel 形态上灵。
- **OpenAI 自己的说法。** 关键在于用实测反馈去试出哪些改动真有效；他们把"在异构算力平台之间迁移泛化"当成模型的一项新能力来讲。Etched 这套一代系统还在往量产爬。
