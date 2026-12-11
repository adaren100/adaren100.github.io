---
title: "How Mozilla used GPT-6 Cyber to find 146 Firefox bugs"
date: 2026-12-11
draft: false
tags: ["big-tech-research", "openai"]
---

**[How Mozilla used GPT-6 Cyber to find 146 Firefox bugs](https://openai.com/business/customer-stories/mozilla-firefox-security)** — _OpenAI · Dec 11_

**Main takeaway:** An OpenAI customer story: Mozilla built an agentic GPT‑6 Cyber workflow that found 146 bugs in about three weeks of testing against current Firefox code, 17 of them high-severity, in a browser it had already spent decades hardening. Mozilla's own browser engineers assess every finding and write or review the final patches before anything ships.

**Main methods:**
- **Thin wrapper, existing tools.** Orchestration is just a thin Python wrapper around the Codex SDK, driving the testing tools Mozilla's security researchers already used. The pipeline mixes scans of selected code with commit scans and searches for patterns related to known bugs.
- **Threat-model-driven target selection.** Mozilla's technical documentation and threat model pick the targets, weighted by file-level risk factors such as memory safety and exposure to web content.
- **One agent per VM, with a deterministic gate.** Each target goes to an agent in its own virtual machine with access to Firefox source and Mozilla's fuzzing tools; it forms theories about vulnerabilities and tests them, and a finding only counts if it passes a deterministic check such as producing a test case that crashes Firefox.
- **A second agent as adversarial reviewer.** A separate agent verifies the finding, explicitly checking whether the first agent altered the code to manufacture the crash, and scores severity against Mozilla's threat model. "Between those two gates, we actually have an extremely low false positive rate," says Grinstead.
- **Humans still own the patch.** The pipeline emits a suggested patch and test case, but a browser engineer checks whether it fixes the underlying problem rather than just the demonstrated crash, makes changes, and sends it for a second engineer's review covering conventions and regression testing.
- **Review comments feed back into the agent.** Mozilla mines Bugzilla, Slack, and code review for recurring problems in generated patches and reports, then folds the fixes into the agent's instructions — e.g. guidance on writing tests for a particular harness. The collaboration had already helped Mozilla ship fixes ahead of the 2026 Pwn2Own competition.

**[Mozilla 用 GPT-6 Cyber 在 Firefox 里挖出 146 个 bug](https://openai.com/business/customer-stories/mozilla-firefox-security)** — _OpenAI · 12月11日_

**Main takeaway:** 这是 OpenAI 的一篇客户案例：Mozilla 自己搭了一套基于 GPT‑6 Cyber 的 agentic workflow，三周左右在当前的 Firefox 代码上找出 146 个 bug，其中 17 个是高危。要知道 Firefox 这套代码他们已经加固了几十年。所有结果都还要 Mozilla 自己的浏览器工程师过一遍，patch 也是人来写、人来 review 之后才合进去。

**Main methods:**
- **编排层就是一层薄 Python。** 他们没另起炉灶，而是在 Codex SDK 外面套了个很薄的 Python wrapper，驱动安全研究员本来就在用的那套工具。pipeline 把指定代码的扫描、commit 扫描，以及按已知 bug 模式去搜这几件事混在一起跑。
- **选目标靠 threat model。** 扫哪儿是 Mozilla 自己的技术文档和 threat model 决定的，再叠上文件级别的风险因素，比如内存安全相关的代码、直接接触网页内容的代码。
- **一个目标一个虚拟机，外加一道硬门槛。** 每个目标交给一个跑在独立 VM 里的 agent，给它 Firefox 源码和 Mozilla 的 fuzzing 工具，让它自己提假设再去验。结果必须过一道确定性检查才算数，比如真的拿出一个能让 Firefox 崩溃的测试用例。
- **第二个 agent 专门挑刺。** 另一个 agent 负责复核，重点是查第一个 agent 有没有偷偷改代码来制造崩溃，同时按 threat model 评严重性。Grinstead 的说法是，有这两道门卡着，false positive rate 低得很。
- **patch 的责任还在人身上。** pipeline 会顺手给出建议的 patch 和测试用例，但浏览器工程师要判断这个 patch 治的是根因还是只堵住了演示出来的那次崩溃，改完再交给另一位工程师 review，顺带看代码规范和回归测试。
- **review 里的意见会回流到 agent。** 他们把 Bugzilla、Slack 和 code review 里的评论汇总起来，找出生成的 patch 和报告里反复出现的毛病，再写进 agent 的 instruction。比如工程师希望某个 harness 下的测试按特定方式写，那就直接加成一条指引。更早之前这套合作已经帮 Mozilla 赶在 2026 年 Pwn2Own 之前修掉了一批问题。
