---
title: "Joint statement from OpenAI and Anthropic on recent advances in cryptography"
date: 2026-12-05
draft: false
tags: ["big-tech-research", "openai"]
---

**[Joint statement from OpenAI and Anthropic on recent advances in cryptography](https://openai.com/index/joint-statement-recent-advances-cryptography)** — _OpenAI · Dec 5_

**Main takeaway:** A joint disclosure statement: while testing unreleased models, researchers at OpenAI and Anthropic each separately found weaknesses in some of the cryptography protecting the internet. The weaknesses sit in the underlying mathematics and have always been there, do not affect NIST's post-quantum standards, and are not described as an immediate threat to the public.

**Main methods:**
- **Found during pre-release capability testing.** Both labs test their models' cryptographic abilities before release, on the argument that finding weaknesses early buys defenders time. The two findings were arrived at independently.
- **Reported to the US government first.** Both companies notified the US government promptly and have been consulting with it since on what to disclose and when; the government referenced the discoveries in its December 2 announcement.
- **Post-quantum migration is the recommended fix.** Both labs back the government's call to accelerate the move to post-quantum cryptography, since the new standards rest on different mathematical principles and don't share these weaknesses. The post also states these findings are unrelated to Anthropic's recent lattice cryptography papers.
- **Their own migrations pulled forward.** OpenAI and Anthropic are moving their own systems off the affected cryptography from "several years out" to the first half of 2027, with critical systems finishing earlier.
- **Deliberately incomplete disclosure.** Access to the findings has been restricted, security around the most capable models tightened, and neither methods nor exact discovery timelines are being published. Both labs are also adding safeguards to commercial and internal models to stop them helping develop new attacks on widely used cryptography.
- **The argument against clamping down on research.** Citing Turing Award winner Shafi Goldwasser, the post holds that slowing legitimate research won't stop adversaries from making the same discoveries, and notes American labs are not the only ones doing this work.

**[OpenAI 和 Anthropic 联合发声：他们各自在模型测试里摸到了现行密码学的弱点](https://openai.com/index/joint-statement-recent-advances-cryptography)** — _OpenAI · 12月5日_

**Main takeaway:** 一份联合披露声明。OpenAI 和 Anthropic 在测试还没发布的模型时，两边各自独立发现了保护互联网的部分密码学存在弱点。问题出在底层数学上，本来就一直存在，不影响 NIST 的 post-quantum 标准，两家也都说这不构成对公众的即时威胁。

**Main methods:**
- **是在发布前的能力测试中撞出来的。** 两家都会在模型发布前测它的密码学能力，理由是早一点找到弱点，防守方就多一点时间。这次两边的发现是各自独立做出来的。
- **先通知的是美国政府。** 两家第一时间上报，之后一直在跟政府那边密切沟通，包括披露什么、什么时候披露。政府 12 月 2 日的公告里提到了这些发现。
- **解法就是赶紧迁到 post-quantum。** 两家都支持政府加速迁移的号召，因为新标准建立在不一样的数学原理上，不带这些弱点。文章还特别说了一句，这些发现跟 Anthropic 最近那几篇 lattice cryptography 的论文没关系。
- **自家系统的迁移时间表直接提前。** OpenAI 和 Anthropic 把自己系统的迁移从原本"还有好几年"提到了 2027 年上半年，关键系统还要更早收尾。
- **这次是故意只说一半。** findings 的访问权限被收紧了，最强模型周边的安全也加码了，方法和具体的发现时间线都不公开。两家还在给商用和内部模型加 safeguard，防止模型被用来对常用密码学开发新攻击。
- **不赞成因此收紧研究。** 文章引了图灵奖得主 Shafi Goldwasser 这周的说法：把正当研究按慢了，也挡不住对手做出同样的发现。顺带提醒一句，做这类研究的并不只有美国的实验室。
