---
title: "Dedicated cryptanalysis safeguards for Gemini"
date: 2026-12-28
draft: false
tags: ["big-tech-research", "deepmind"]
---

**[Dedicated cryptanalysis safeguards for Gemini](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/)** — _Google DeepMind · Dec 28_

**Main takeaway:** Google DeepMind is updating its Generative AI Prohibited Use Policy to explicitly ban using its models to reduce the security of widely used cryptography, and has started rolling out matching safeguards on its latest Gemini models (currently Carbon and Neon). The trigger is that AI-assisted cryptanalysis is accelerating fast enough to put widespread schemes at risk sooner than expected.

**Main methods:**
- **Policy change first, then enforcement.** After extensive discussions with defenders and engagement with the U.S. government, the Prohibited Use Policy is being made more explicit, sitting alongside existing restrictions on cyberattacks and CBRN misuse.
- **What the guardrails actually block.** Three specific behaviors: breaking widely used cryptographic schemes, weakening the hardness assumptions underlying cryptography, and narrowing the gap between computational complexity classes in ways that impact cryptography.
- **Government advisory as context.** A December 2 advisory from the NSA, CISA, and the Office of the National Cyber Director urged accelerated migration to post-quantum encryption; DeepMind joined seven other AI labs and internet companies pledging to support that transition.
- **Carve-outs for defenders.** Cybersecurity teams can still use Gemini to port code to post-quantum cryptography, work with cryptographic libraries, run security reviews, rewrite components for stronger security, and carry out defensive security operations.
- **Carve-outs for research and math.** Educational and textbook study of cryptography and cryptanalysis algorithms is unaffected, as is proof generation and checking — DeepMind cites its own formal verification of the Signal protocol with AlphaProof Code.
- **Caveat the authors flag.** AI-based guardrails on dual-use work like cryptanalysis will sometimes refuse legitimate requests; they say they are continuously refining to cut false positives, and expect only a limited number of very specific requests to be affected.

**[给 Gemini 单独加一层 cryptanalysis 防护](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/)** — _Google DeepMind · 12月28日_

**Main takeaway:** Google DeepMind 要改 Generative AI Prohibited Use Policy，把"拿模型去削弱常用密码学的安全性"明确写成禁止项，同时已经开始在最新一批 Gemini（目前是 Carbon 和 Neon）上陆续开启对应的 safeguard。直接原因是 AI 辅助 cryptanalysis 进展太快，常用方案被攻破的时间点比原本预期提前了不少。

**Main methods:**
- **先改政策，再落到模型上。** 他们跟 defender 社区和美国政府做了不少沟通之后才动手，这条新规矩跟已有的 cyberattack、CBRN 限制放在同一层级。
- **guardrail 具体拦什么。** 明确列了三类：攻破广泛使用的 cryptographic scheme、削弱密码学依赖的 hardness assumption，以及以影响密码学的方式去缩小计算复杂度类之间的差距。
- **背景是那份政府 advisory。** 12月2日 NSA、CISA 和 Office of the National Cyber Director 联合发文，催大家加快迁移到 post-quantum encryption，DeepMind 跟另外七家 AI 实验室和互联网公司一起表态会配合这件事。
- **给安全团队留的口子。** 做防守的照常用：把代码迁到 post-quantum cryptography、调用加密库、跑 security review、为了更安全重写某些模块、做日常的防御性安全运维，这些都不受影响。
- **学术和数学这边也不动。** 教科书层面学 cryptography 和 cryptanalysis 算法照常支持，生成和检查数学证明也照常，他们顺手举了自己用 AlphaProof Code 形式化验证 Signal protocol 那个工作。
- **他们自己点出的 caveat。** cryptanalysis 这种 dual-use 的活儿，AI guardrail 难免会误伤正常请求，官方说会持续调优来降 false-positive rate，预计真正被挡住的只是很小一撮非常具体的请求。
