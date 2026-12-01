---
title: "CellGemma: Predicting cell responses to help accelerate cancer research"
date: 2026-12-02
draft: false
tags: ["big-tech-research", "deepmind"]
---

**[CellGemma: Predicting cell responses to help accelerate cancer research](https://deepmind.google/blog/cellgemma-predicting-cell-responses-to-help-accelerate-cancer-research/)** — _Google DeepMind · Dec 2_

**Main takeaway:** CellGemma is DeepMind's next-generation open foundation model for predicting how human cells respond to candidate treatments: at one-sixth the size of last year's 27B model, it captures nearly 50% more true biological signal than a simple statistical average. Working with academic partners, its predictions flagged candidate drugs that sensitize previously resistant tumor cells to human CAR T immunotherapy — a result verified at the bench.

**Main methods:**
- **Gemma 4 E4B backbone, workstation-scale.** The small footprint means no cloud cluster is needed — large-scale virtual screens of thousands of drugs and gene targets run quickly, privately and affordably on a single modern workstation GPU.
- **Trained on 564M+ cell states.** Covers four intervention families: small-molecule drugs, cytokines, CRISPR genetic perturbations, and real-world treatments drawn from patient tumor datasets.
- **Predicts deviation, not the average.** Given a baseline cell state (patient tumor, immune cell, or lab cell line) plus a drug, immune signal, or genetic edit, it predicts how that specific cell reacts differently from the typical average response, isolating the treatment-driven shifts in gene activity.
- **Combinatorial genetic perturbations.** It can model several genetic changes at once and predict how they interact, which is how researchers probe the backup pathways cancer uses to survive treatment.
- **Beating the hard baseline.** Outperforming a simple statistical average of responses is a bar existing models have struggled to clear; CellGemma clears it by ~50% while being far smaller than its 27B predecessor.
- **Wet-lab validation with academic partners.** The CAR T sensitization finding came out of predictions that were then tested experimentally, rather than from held-out benchmark scores alone.

**[CellGemma：预测细胞对药物的反应，帮癌症研究提速](https://deepmind.google/blog/cellgemma-predicting-cell-responses-to-help-accelerate-cancer-research/)** — _Google DeepMind · 12月2日_

**Main takeaway:** CellGemma 是 DeepMind 新一代开源 foundation model，专门预测人体细胞对候选药物会有什么反应。参数量只有去年那个 27B 模型的六分之一，但抓到的真实生物信号比"简单统计平均"这个 baseline 还多出近 50%。DeepMind 拉上学术合作方一起实测，用它的预测挑出了几个候选药，能让原本对 CAR T immunotherapy 耐药的肿瘤细胞重新变敏感，这个结果在实验台上已经验证过了。

**Main methods:**
- **底座是 Gemma 4 E4B，一张工作站 GPU 就能跑。** 不用上云端集群，想一次虚拟筛上千个药物和基因靶点，在本地单卡上就能跑完，又快又便宜，数据也不用外传。
- **训练数据是 5.64 亿个 cell state。** 覆盖四类干预：小分子药物、cytokine（免疫信号蛋白）、CRISPR 基因扰动，以及来自病人肿瘤数据集的真实用药情况。
- **预测的是"偏离量"，不是平均反应。** 给定一个细胞的 baseline 状态（病人肿瘤、免疫细胞或实验室细胞系）加上某个药、某个免疫信号或某个基因改动，它预测这个细胞跟"典型平均反应"差在哪，这样才能把真正由治疗引起的基因活性变化单独拎出来。
- **能同时模拟多个基因改动。** 可以一次改好几个基因并预测它们之间怎么互相作用，研究者就是靠这个去找癌细胞在治疗下靠哪条备用通路活下来。
- **难点在于打败那个朴素 baseline。** "反应的简单统计平均"这条线一直很难超，之前的模型基本都卡在这儿；CellGemma 直接高出约 50%，而且体积比上一代 27B 小得多。
- **跟学术合作方一起在湿实验室验证。** CAR T 重新敏感化这个发现是先出预测、再拿去做实验跑出来的，不是只靠留出集的 benchmark 分数。
