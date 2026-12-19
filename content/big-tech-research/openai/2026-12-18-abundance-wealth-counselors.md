---
title: "How a small wealth firm puts ChatGPT, Codex, and dots to work"
date: 2026-12-18
draft: false
tags: ["big-tech-research", "openai"]
---

**[How a small wealth firm puts ChatGPT, Codex, and dots to work](https://openai.com/business/customer-stories/abundance-wealth-counselors)** — _OpenAI · Dec 18_

**Main takeaway:** A customer story about Abundance Wealth Counselors, a small financial-planning firm that started with administrative automation in ChatGPT and has since expanded to building internal tools with Codex and running a background dot that flags incoming items needing attention. The through-line is paperwork removal plus a human review gate, not autonomous advice.

**Main methods:**
- **Start with the dullest paperwork.** One of the team's first automations split PDFs of K-1 tax forms into separate files and renamed them to the firm's naming convention; another moved information out of retirement-plan administrators' emails into a custodian's forms, killing the copy-paste loop.
- **Graduate a workflow out of the model once it's stable.** A client-communications recordkeeping workflow pulled sent campaigns and recipient lists from Mailchimp, packaged them with Excel templates, and saved them to Box — Ryan Ohlson later used ChatGPT to turn it into a Python script that no longer calls an AI API on each run.
- **Skills as interview prep.** For the firm's market-update videos, Ohlson tells ChatGPT who he's interviewing, who the video is for, and the intended takeaway, plus guest background and topics to avoid (politics, recently covered subjects); "a team of agents springs to life to put together a comprehensive packet."
- **One input, several audience-specific outputs.** The packet includes two interview guides — a short overview to share with the guest, and a longer one with excerpts from the portfolio manager's materials and specific talking points — plus a separate packet for the video producer, who has his own ChatGPT skills for assembling the final cut.
- **Compliance is wired into the loop, not bolted on.** A person always reviews AI output, client-facing material needs a second reviewer before it goes out, the firm discloses its AI use, and the associated context is retained in client records.
- **A dot as the attention filter.** Ohlson's dot, Cayde, runs in the background watching incoming messages and surfacing what needs him — the post opens on it catching a time-sensitive item, and the firm also uses dots for schedule and task management.

**[小型财富管理公司怎么把 ChatGPT、Codex 和 dots 用起来](https://openai.com/business/customer-stories/abundance-wealth-counselors)** — _OpenAI · 12月18日_

**Main takeaway:** 这是一篇客户案例，主角 Abundance Wealth Counselors 是家做财务规划的小公司，一开始只拿 ChatGPT 处理行政杂活，后来扩到用 Codex 自己搭内部工具，还养了个常驻后台的 dot 帮忙挑出需要他过目的事。整条线讲的是怎么把文书工作抹掉，同时把人工复核卡死在流程里，而不是让 AI 去给投资建议。

**Main methods:**
- **先从最枯燥的文书下手。** 他们最早的自动化之一，是把装着一堆 K-1 税表的 PDF 拆成单独文件、再按公司内部命名规范重命名；另一个是把退休金计划管理方邮件里的信息搬进托管方的表单，省掉了来回复制粘贴。
- **流程跑稳了就把模型摘出去。** 客户沟通留痕那套流程，会从 Mailchimp 抓已发送的 campaign 和收件人名单，套上 Excel 模板打包存进 Box；后来 Ryan Ohlson 让 ChatGPT 帮他把它改写成 Python 脚本，每次跑就不用再调 AI API 了。
- **用 skills 来备访谈。** 公司要做面向客户的市场更新视频，Ohlson 的做法是先告诉 ChatGPT 这次采访谁、片子给谁看、想让观众带走什么，再补上嘉宾背景和不想碰的话题（比如政治、最近已经讲过的），然后用他的原话说，"一队 agent 就活过来，开始凑一份完整的资料包"。
- **一次输入，产出好几份给不同人看的东西。** 资料包里有两版访谈提纲，一版简短的给嘉宾过目，一版带着基金经理材料摘录和具体话术；另外还单独给视频制作同事一份，那位自己也有一套 ChatGPT skills 来剪最终成片。
- **合规是嵌在流程里的，不是事后补的。** AI 产出一律有人复核，面向客户的材料发出去之前还要第二个人过一遍；公司会主动披露自己用了 AI，相关 context 也会留在客户档案里。
- **dot 当注意力过滤器用。** Ohlson 的 dot 叫 Cayde，在后台看着进来的消息，把真需要他处理的挑出来，开篇那个例子就是它逮到一件有时效性的事；日程和任务管理他们也交给 dots。
