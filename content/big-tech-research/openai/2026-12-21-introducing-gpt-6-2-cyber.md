---
title: "Introducing GPT-6.2 Cyber and cyber-critical models in Daybreak"
date: 2026-12-21
draft: false
tags: ["big-tech-research", "openai"]
---

**[Introducing GPT-6.2 Cyber and cyber-critical models in Daybreak](https://openai.com/index/introducing-gpt-6-2-cyber)** — _OpenAI · Dec 21_

**Main takeaway:** GPT-6.2 Cyber is OpenAI's strongest model yet for finding exploits, patching the underlying bugs, and red-teaming its own patches — it hit arbitrary code execution in 82.7% of ExploitBench Plus cases, against 63.5% for Gemini Titanium and 36.5% for Mythos 5.2, while using more than 5× fewer output tokens than the Gemini model. OpenAI is also loosening refusals on three general-purpose models for cybersecurity work in its Daybreak program.

**Main methods:**
- **ExploitBench Plus as the headline eval.** The benchmark tests whether a model can turn a known vulnerability into arbitrary code execution inside Chrome's renderer; the token-efficiency gap matters as much as the score for agentic use.
- **Works on binaries, not just source.** GPT-6.2 Cyber identifies vulnerabilities in compiled software and firmware, patches binaries directly, and tests its fixes on physical devices or in emulators it builds itself — OpenAI's framing is "scan what you ship."
- **Very little human guidance needed.** What struck OpenAI in qualitative testing was that the model found critical vulnerabilities and produced working patches given little more than a threat model description and a high-level objective.
- **Internal findings from a few weeks of testing.** Greg Brockman used it to find exploitable vulnerability chains in a popular operating system and a hardware security device, plus remotely exploitable bugs in a router and a current-software mobile phone; the model patched the router firmware directly.
- **More examples across enterprise gear.** Vulnerabilities letting guest Wi-Fi users get root on enterprise wireless access points; unauthenticated remote root command execution on enterprise firewalls; and, via an earlier precursor model, bugs in a major mobile OS letting ordinary apps run code in one of its most privileged processes.
- **Tiered Daybreak access.** Daybreak Red customers get GPT-6.2 Cyber (select customers, including via Amazon Bedrock) plus GPT-6.3 Astra with fewer refusals, though Astra keeps restrictions on certain offensive tasks; Daybreak Blue is opening GPT-6 Astra and GPT-6.1 Sol with fewer refusals to a wider test group.

**[GPT-6.2 Cyber 发布：从找洞到打补丁一条龙，没源码也能干](https://openai.com/index/introducing-gpt-6-2-cyber)** — _OpenAI · 12月21日_

**Main takeaway:** GPT-6.2 Cyber 是 OpenAI 目前最强的安全模型，能找 exploit、补掉对应的 bug，还会回头 red-team 自己打的补丁。在 ExploitBench Plus 上它有 82.7% 的 case 拿到了 arbitrary code execution，Gemini Titanium 是 63.5%、Mythos 5.2 是 36.5%，而且 output token 用量比 Gemini 那个模型少 5 倍还多。同时 OpenAI 在 Daybreak 项目里给三个通用模型松了安全类任务的 refusal 限制。

**Main methods:**
- **主打的 eval 是 ExploitBench Plus。** 这个 benchmark 考的是模型能不能拿一个已知 vulnerability 在 Chrome renderer 里做到 arbitrary code execution；对 agent 式用法来说，那个 token 效率差距和分数一样关键。
- **没源码也能做，直接啃 binary。** 它能在编译好的软件和固件里找洞，直接给 binary 打 patch，再把修好的东西放到真机或者它自己搭的 emulator 上验一遍。OpenAI 管这叫"scan what you ship"。
- **几乎不用人盯着。** OpenAI 说定性测试里最意外的是它需要的人工指引特别少：基本只给一段 threat model 描述加一个大方向的目标，它就能挖出严重 vulnerability 并给出能用的 patch。
- **内部几周测下来的战绩。** Greg Brockman 用它在一个主流操作系统和一台硬件安全设备上串出了可利用的漏洞链，还在一台路由器和一部装着最新系统的主流手机上找到可远程利用的洞，路由器固件是模型直接补的。
- **企业设备这边的例子更多。** 连上 guest Wi-Fi 就能拿到企业无线 AP 的 root；企业防火墙上不用任何凭据就能远程以 root 执行命令；还有用更早的前代模型在一个主流手机系统里找到的洞，普通 app 借此能在它最高权限的进程之一里执行代码。
- **Daybreak 按层开放。** Daybreak Red 这边部分客户能拿到 GPT-6.2 Cyber（含走 Amazon Bedrock 的通道），所有 Red 客户都能用上放松了 refusal 的 GPT-6.3 Astra，不过 Astra 在某些进攻性任务上仍然有限制；Daybreak Blue 则把放松后的 GPT-6 Astra 和 GPT-6.1 Sol 开给更大一批人试用。
