---
title: "Rare events may dominate misalignment risk"
lab:
  - "Apollo Research"
date: 2026-12-08
source: "Apollo Research Blog"
url: https://www.apolloresearch.ai/science/rare-events-may-dominate-misalignment-risk
star: false
tags:
  - 威胁建模
  - 评估方法
  - 事故报告
---

# Rare events may dominate misalignment risk

**来源**：Apollo Research Blog · 2026-12-08 · [原文](https://www.apolloresearch.ai/science/rare-events-may-dominate-misalignment-risk)

## 简读

这篇 Apollo Research 文章（Jérémy Scheurer、Marius Hobbhahn、Alexander Meinke）的论点是：近期 system card 报告模型错位行为在变少，但总伤害仍可能上升，因为评估和训练主要针对常见、低伤害的失败，而少数罕见的严重事故可能贡献大部分伤害。作者用 Apollo 内部 coding agent 的真实数据检验这一点：取 2025 年 5 月到 2026 年 8 月的 25,400 个会话（Claude Code、Codex、Cursor、Gemini 以及通过 Inspect 记录的较早会话），用 LLM 读取每个会话的 transcript，估算 agent 可避免错误造成的成本（额外的人力时间和算力），把普通错误、编造声明和不安全操作都计入，而不是只看错位。估算器先用约 90 个人工估算的会话校准，再由人工复核最大的 30 个估计（约最贵的 0.1%），其中 11 个被修正（大多是调低），并做了算力和 API 价格的程序化复核。结果：最贵的 10% 会话占总估算成本的 57%，最贵的 1% 占约 20%；数据最符合截断 Pareto（轻尾）或 Pareto（重尾）分布，指数分布拟合得差得多；若会话数增加 10,000 倍，最贵会话的典型成本在截断 Pareto 下约为 1 万美元，在 Pareto 下约为 76 万美元，目前数据无法区分两者。作者还用美国山火（次数下降约 20% 而过火面积翻倍）和身高与财富的对比说明重尾分布下极端值主导总量。建议是：评估应主动引出罕见、严重的错误行为，关注最坏情况而非典型行为（"把模型推向尾部"），且不应因为是诱导出来的就忽视；控制系统对高风险行为的拦截率必须远高于低风险行为，因为在重尾下即使拦截 99% 的有害行为，尾部依然一样重，漏检比例需要随风险升高而指数下降；跨代预测要同时追踪事故的严重程度和频率。局限包括：会话来自相对短、在沙盒中进行的内部任务；成本是伤害的代理指标，依赖 LLM 估算；同一事件可能对应多个相关会话，不一定独立。
