---
title: "Accurate scientific data curation and citation verification with Google Antigravity"
date: 2026-12-02
draft: false
tags: ["big-tech-research", "deepmind"]
---

**[Accurate scientific data curation and citation verification with Google Antigravity](https://deepmind.google/blog/scientific-data-curation-citation-verification-with-google-antigravity/)** — _Google DeepMind · Dec 2_

**Main takeaway:** DeepMind shipped two new Scientific Literature customizations for Antigravity, its agentic science workbench: **Dataset Curator** and **Citation Checker**, both built around strict provenance and traceability. DeepMind says Dataset Curator condenses weeks of manual spreadsheet curation into hours while linking every extracted data point back to its source in the paper.

**Main methods:**
- **Dataset Curator.** Extracts and combines quantitative and qualitative data across PDFs, figures and supplementary materials, with each data point linked to where it came from so provenance stays checkable.
- **Citation Checker.** Audits a paper by verifying bibliography entries against authoritative databases, then checking whether the cited work's own text logically supports each in-text claim — aimed at catching hallucinated references and ungrounded attributions for authors, reviewers and readers.
- **Paper Finder retrieval cascade.** Improved agentic retrieval pulls open-access PDFs, XMLs, figures and supplements from open repositories, built as a programmatic cascade that respects rate limits so it holds up at scale.
- **The failure modes being targeted.** Out-of-the-box LLMs and ad-hoc scripts make silent schema assumptions on open-ended prompts, stop after reading only the abstract, never reach for `.xlsx` or `.cif` supplements or secondary workbook tabs, and drop rows when PDF tables span page breaks.
- **Parallel extraction with provenance verification.** The curation workflow runs extraction in parallel and then verifies provenance; measurements like viral neutralization titers or crop nutrient profiles are typically scattered across text, figures, PDF tables and multi-tab Excel supplements with inconsistent units and terminology.
- **Packaging and authorship.** Both ship inside the Scientific Literature plugin, a suite of skills and visualizers for working with papers and preprints. Post is by Anoushka Mazumdar, Lindsay Willmore, Taylan Cemgil and Johannes Welbl.

**[用 Google Antigravity 做科学数据整理和引用核查](https://deepmind.google/blog/scientific-data-curation-citation-verification-with-google-antigravity/)** — _Google DeepMind · 12月2日_

**Main takeaway:** DeepMind 给自家的 agentic 科研工作台 Antigravity 加了两个 Scientific Literature 定制能力：**Dataset Curator** 和 **Citation Checker**，两个都是围绕严格的 provenance 和可追溯性设计的。按 DeepMind 的说法，以前人工整表要花几周的 curation，现在几小时就能做完，而且每个抽出来的数据点都能点回论文里的出处。

**Main methods:**
- **Dataset Curator。** 把散在 PDF 正文、图、补充材料里的定量和定性数据一起抽出来合并，每个数据点都挂着来源链接，想查出处随时能查。
- **Citation Checker。** 先拿权威数据库核对参考文献条目是不是真的存在，再去看被引论文的原文是否在逻辑上支撑你文中的那句话，目标就是抓出 hallucinated reference 和没有依据的归因，作者、reviewer、读者都能用。
- **Paper Finder 的检索级联。** 把 agentic 检索能力加强了，能从各个开放仓库里把 open-access 的 PDF、XML、图和补充文件取下来，整个流程是程序化的 cascade，还会守着对方的 rate limit，所以大规模跑也不容易崩。
- **针对的正是那几个老毛病。** 直接拿通用 LLM 或者临时脚本来做，往往在开放式 prompt 下悄悄假定了一套 schema，读完 abstract 就停了，不会主动去翻 `.xlsx`、`.cif` 这类补充文件或者 Excel 的第二个 tab，PDF 表格跨页时还会漏行。
- **并行抽取加 provenance 验证。** curation 的工作流是并行抽取、再统一验证出处；像 viral neutralization titer、作物营养成分这些关键测量值，本来就散在正文、图、PDF 表格和多 tab 的 Excel 补充材料里，单位和术语还各写各的。
- **打包方式和作者。** 两个能力都放在 Scientific Literature plugin 里，这个 plugin 是一整套读论文和 preprint 用的 skill 加可视化工具。文章作者是 Anoushka Mazumdar、Lindsay Willmore、Taylan Cemgil 和 Johannes Welbl。
