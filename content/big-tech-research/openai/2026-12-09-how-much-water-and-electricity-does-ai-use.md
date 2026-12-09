---
title: "How much water and electricity does AI use?"
date: 2026-12-09
draft: false
tags: ["big-tech-research", "openai"]
---

**[How much water and electricity does AI use?](https://openai.com/index/how-much-water-and-electricity-does-ai-use)** — _OpenAI · Dec 9_

**Main takeaway:** OpenAI published per-query resource estimates built from real ChatGPT and Codex requests served in July 2026, claiming it is the first industry study to report both the water consumed at the data center and the water consumed generating the electricity. The median query came to 0.33 watt-hours, 0.002 mL of on-site water, 0.91 mL of water for electricity generation, and 0.15 g CO₂e.

**Main methods:**
- **Why public estimates diverge so wildly.** Some studies count only direct use (running and cooling the data center), others add indirect use such as the water power plants consume to generate electricity, and each uses different assumptions, locations, and energy sources. Earlier claims ranged from a bottle of water per 100-word email down to five drops per prompt.
- **Measured against real traffic, not a model of it.** The estimate uses actual ChatGPT and Codex requests from July 2026 plus records from the data centers that handled them, and a full technical report accompanies the post.
- **What counts as one query.** One request and everything needed to answer it, including multiple steps, web searches, images, and audio, plus cooling and spare equipment needed to serve it.
- **Three numbers per measure, and they don't add up.** Because cost depends heavily on the query (overhauling code versus asking for recipe advice), each measure is reported as median, average, and 90th percentile. The medians are computed separately per measure, so OpenAI warns they should not be summed.
- **Electricity and water figures.** Electricity: median 0.33 Wh (about 15 seconds of a TV), average 2.9 Wh, 90th percentile 2.7 Wh. Water at the data center: median 0.002 mL, average 0.97 mL, 90th percentile 1.0 mL. Water to generate the electricity (U.S. sites only): median 0.91 mL, average 11 mL, 90th percentile 11 mL.
- **Emissions and caveats.** U.S. sites only: median 0.15 g CO₂e (roughly two feet of driving in a gas car), average 1.5 g, 90th percentile 1.5 g. Note that the reported averages sit at or above the 90th percentile for electricity and emissions, and the post has its own sections on what remains unknown and where OpenAI expects the numbers to go.

**[一次 AI 提问到底耗多少水和电](https://openai.com/index/how-much-water-and-electricity-does-ai-use)** — _OpenAI · 12月9日_

**Main takeaway:** OpenAI 把 2026 年 7 月真实跑过的 ChatGPT 和 Codex 请求拉出来，算了一次提问到底耗多少水电，并且说这是业界第一份同时报告"数据中心耗水"和"发这些电本身耗的水"的研究。中位数那一档是 0.33 Wh 电、数据中心耗水 0.002 mL、发电耗水 0.91 mL、0.15 克 CO₂e。

**Main methods:**
- **为什么外面的数字能差出几个量级。** 有的研究只算直接消耗，也就是跑和冷却数据中心那部分；有的还把间接的算进去，比如发电厂发这些电要耗的水。再加上各家的假设、地点、能源结构都不一样，于是从"写一封 100 词邮件耗一瓶水"到"一次 prompt 就五滴水"，什么说法都有。
- **这次是拿真实流量算的。** 用的是 2026 年 7 月实际的 ChatGPT 和 Codex 请求，加上处理这些请求的数据中心的实际记录，另外还放了一份完整的技术报告。
- **一次"query"怎么界定。** 一个请求，加上回答它所需要的全部东西：多步执行、web search、图片、音频，再加上为了服务它而需要的冷却和冗余设备。
- **每个指标给三个数，而且不能相加。** 因为耗多少高度取决于你问什么，重构一大段代码和问个菜谱完全不是一个量级，所以中位数、平均值、90 分位都给。几个中位数是各自单独算的，不是同一次 query 的不同部分，OpenAI 特意提醒别把它们加起来。
- **电和水的具体数字。** 电：中位数 0.33 Wh（约等于电视开 15 秒），平均 2.9 Wh，90 分位 2.7 Wh。数据中心耗水：中位数 0.002 mL，平均 0.97 mL，90 分位 1.0 mL。发电耗水（只统计美国站点）：中位数 0.91 mL，平均 11 mL，90 分位 11 mL。
- **排放和需要注意的点。** 同样只算美国站点：中位数 0.15 克 CO₂e（差不多燃油车开两英尺），平均 1.5 克，90 分位 1.5 克。值得注意的是电和排放这两项，报告里的平均值反而不低于 90 分位。文章自己也专门留了两节讲"还有哪些没搞清楚"和后续怎么改进。
