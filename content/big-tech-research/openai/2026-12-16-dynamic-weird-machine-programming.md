---
title: "Dynamic Weird Machine Programming"
date: 2026-12-16
draft: false
tags: ["big-tech-research", "openai"]
---

**[Dynamic Weird Machine Programming](https://openai.com/index/dynamic-weird-machine-programming)** — _OpenAI · Dec 16_

**Main takeaway:** OpenAI describes a new exploitation technique it calls dynamic weird machine programming, where the model customizes its payload and technique against the live target as it goes. Against an NGINX HTTP/2 vulnerability, GPT‑6 Cyber achieved code execution in every trial under conditions where a conventional exploit consistently failed — the point being that bugs defenders wrote off as too hard to exploit may be reliably exploitable now.

**Main methods:**
- **Model-in-the-loop instead of one universal exploit.** Historically a reliable exploit had to account for application and library versions, configurations, language runtime and OS, front-end proxies, and heap layout that shifts with traffic — weeks to months of expert time, or impossible. A model can instead branch on runtime state, e.g. taking different actions based on disclosed heap memory contents.
- **The NGINX HTTP/2 test.** Live heap corruption driven by a reasoning model: code execution in every trial, versus a conventional exploit that consistently failed under the same conditions.
- **Exploitability is the metric, not bug count.** OpenAI's rough rubric is impact ≈ reliability of exploitation × number of vulnerable systems on the internet × importance of those systems; measuring the first term increasingly means having a capable model attempt the exploit with an experienced researcher guiding it.
- **Lineage from Aardvark.** Building Aardvark taught them that finding bugs was much easier than validating them — a defender needs to know whether a finding is real, what an attacker can do with it, and how urgently to act. Aardvark became Codex Security, now part of Daybreak.
- **Concrete ask of defenders.** Fold AI-assisted testing into vulnerability triage and revise CVSS scores upward where the evidence shows higher exploitability; OpenAI says it is working out how to share this exploitability context.
- **What they measure per exploit.** How reliably it succeeds, what side effects it causes, how much work writing the exploit took, and which targets it can handle.

**[Dynamic Weird Machine Programming：让 reasoning 模型现场驱动堆破坏](https://openai.com/index/dynamic-weird-machine-programming)** — _OpenAI · 12月16日_

**Main takeaway:** OpenAI 提了个新的利用手法，叫 dynamic weird machine programming，核心是模型一边打一边根据活靶机的状态改自己的 payload 和手法。在一个 NGINX HTTP/2 漏洞上，GPT‑6 Cyber 每一轮都拿到了 code execution，而同样条件下传统 exploit 次次失败。想说的事很直接：以前被安全团队判成"太难利用、先放着"的漏洞，现在可能是稳定可利用的。

**Main methods:**
- **不再追求一个通吃的 exploit，而是把模型放进回路。** 以前要写一个可靠的 exploit，得照顾到应用和库的各种版本、各种配置、底下的语言 runtime 和操作系统、前面挂的 proxy、还有随流量变化的 heap 布局，专家动辄几周几个月，有时候根本做不出来。模型可以直接按运行时状态分叉，比如根据泄露出来的 heap 内存内容决定下一步怎么走。
- **NGINX HTTP/2 那一组实测。** reasoning 模型现场驱动 heap corruption，每一轮都拿到 code execution；同样条件下传统 exploit 一次都没成。
- **要量的是可利用性，不是漏洞数量。** OpenAI 用的粗略公式是 impact ≈ 利用的可靠性 × 互联网上有多少台脆弱系统 × 这些系统有多重要。想量第一项，越来越只能让一个够强的模型真的去打，旁边配一个有经验的研究员带着。
- **这条线是从 Aardvark 延下来的。** 做 Aardvark 的时候他们就发现，找 bug 比验 bug 容易得多：防守方真正要知道的是这条 finding 是不是真的、攻击者拿它能干什么、多急着修。Aardvark 后来变成 Codex Security，现在归进 Daybreak。
- **给防守方的具体建议。** 把 AI 辅助测试加进 vulnerability triage 流程，证据显示可利用性更高的就把 CVSS 分数调上去。OpenAI 说还在想怎么把这类可利用性信息更好地共享出去。
- **每个 exploit 他们看哪几项。** 成功率有多稳、会造成什么 side effect、写出来花了多少工、能覆盖哪些目标。
