---
title: "Summary of METR's predeployment evaluation of Claude Mythos 5"
lab:
  - "METR"
date: 2026-06-09
source: "METR Blog"
url: https://metr.org/blog/2026-06-09-claude-mythos-5
star: false
tags:
  - 危险能力评估
---

# Summary of METR's predeployment evaluation of Claude Mythos 5

**来源**：METR Blog · 2026-06-09 · [原文](https://metr.org/blog/2026-06-09-claude-mythos-5)

## 简读

这是 METR 对 Claude Mythos 5 上线前评估的摘要（来自其 system card）。评估依据三方面：METR 自己的能力测试、以往模型的趋势和能力背景（主要来自 METR 的 Frontier Risk Report），以及 Anthropic 提供的少量补充信息。能力测试用的是一组尽量精简、旨在快速给出能力上限的任务：在 38 个最难的软件任务（包括以研发为核心的任务）上，Mythos 5 总体优于 Claude Mythos Preview 的早期 checkpoint，还解决了一些此前没有任何公开模型解决过的任务；但它在困难任务中偶尔会误解细微的指令，在另一个更开放的研究任务中，对该关注哪些成功指标、该重视哪些信息的选择也不好。METR 承认无法用这些任务给 Mythos 5 的能力设出上限，需要开发更多困难且接近真实生产的任务才能单靠能力测试做到这一点；不过结果与"大致符合趋势的能力进步"一致，Anthropic 提供的少量额外证据也支持这一判断。结论是 Mythos 5 很可能无法完全、可靠地自动化跨越数周的前沿研发项目，更有把握的评估需要更多时间、评估和来自开发者的信息。
