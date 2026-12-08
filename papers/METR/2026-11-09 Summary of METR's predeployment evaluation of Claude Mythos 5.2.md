---
title: "Summary of METR's predeployment evaluation of Claude Mythos 5.2"
lab:
  - "METR"
date: 2026-11-09
source: "METR Blog"
url: https://metr.org/blog/2026-11-09-claude-mythos-5-2
star: false
tags:
  - 危险能力评估
---

# Summary of METR's predeployment evaluation of Claude Mythos 5.2

**来源**：METR Blog · 2026-11-09 · [原文](https://metr.org/blog/2026-11-09-claude-mythos-5-2)

## 简读

这是 METR 对 Claude Mythos 5.2 AI R&D 相关能力的上线前评估摘要（来自其 system card，基于 9 月 23 日的观察，早于 METR 10 月发布的 Anthropic AI R&D 加速独立评估，后者中该 snapshot 被称为"Model 3 Early"；在无偿协议下进行，Anthropic 有权审阅修改，最终文本经 METR 签字认可）。依据包括 10 个工作日的 API 测试（Budget NanoGPT Speedrun、LMCA、Train a Program、Gaming Bot、Sunlight 五个任务）、以往模型趋势，以及 Anthropic 的问卷答复和研究员访谈。主要结论有两点。1. 在可验证任务上，Mythos 5.2 比 Fable 5.1 有实质性进步：它在 Budget NanoGPT Speedrun 上大幅超过 Fable 5.1 和 Opus 5.5，主要方式是更好地优化 profiler 给出的可验证信号；Anthropic 报告它解决了一个内部 benchmark 中多数"相当于约一个月未发表学术工作"的研究任务，几乎饱和了一个此前模型只能解决一半到四分之三的长程内部任务，还在评估之外完成了几次多日、完全自主、自我验证良好的软件构建。METR 也指出训练可能专门针对这类反馈清晰的任务做过优化。2. 在更模糊、开放、难验证的任务上进步多少不清楚：受访研究员认为它在部分写作和信息整合任务上更好，在 LMCA 上比 Fable 5.1 和 Opus 5.5 略有提升但没有趋势断点；但 Sunlight 报告极其冗长，没说清它认为哪些考虑最重要，也和 Opus 5.5 一样缺少对首选方案与替代方案的严谨公平比较；在 Gaming Bot 上没有达到比 Opus 5.5 更高的里程碑，只是更高效；它与 Opus 5.5 有类似弱点，如不建立高效反馈回路、在该战略转向时花太多时间做小修小补；在 NanoGPT 速通上几乎所有改进都是借助 profiler 爬坡优化 kernel，而人类方案往往包含全新思路，所以不代表构思能力或研究品味在进步。问卷也显示研究品味仍然不足，例如它"在一个第一性原理计算就够的地方发起大规模研究，漏掉明显的合理性检查"，擅长朝精确目标推进，但不擅长发现新的科学事实；Anthropic 研究员有时会换回旧模型做开放式研究，不过 Mythos 5.2 仍是内部使用最多的模型。总体上 METR 不确定，但认为 Mythos 5.2 不太可能完全自动化 Anthropic 的 AI R&D 流程。
