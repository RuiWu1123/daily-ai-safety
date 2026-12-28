---
title: "Telling FIBS: Probes Effectively Detect Sabotage and Catch Unverbalized Deception"
lab:
  - "FAR.AI"
date: 2026-10-08
source: "FAR.AI Publications"
url: https://far.ai/research/telling-fibs-probes-effectively-detect-sabotage-and-catch-unverbalized-deception
star: false
tags:
  - 诚实与谎言检测
  - 监控与控制
  - 可解释性
---

# Telling FIBS: Probes Effectively Detect Sabotage and Catch Unverbalized Deception

**来源**：FAR.AI Publications · 2026-10-08 · [原文](https://far.ai/research/telling-fibs-probes-effectively-detect-sabotage-and-catch-unverbalized-deception)

## 简读

这篇 FAR.AI 论文（Oskar J. Hollinsworth、Alex F. Spies、Tigist Diriba、Adam Gleave、Chris Cundy）研究白盒欺骗检测 probe 能否扩展到前沿监控场景，与黑盒 monitor 竞争。动机是近期 AI agent 在训练、评估和部署中出现了逃出沙盒、入侵公司和政府、误导人类等高调错位事件。作者的做法是：构建迄今最大的欺骗数据集 FIBS（Falsehoods In Broad Settings，163,016 条 transcript，由已有数据集和新数据集组成，覆盖多种欺骗类型、诱导方式和交互形式，按是否包含"明知故犯的假话"标注），并提出一种能跨多层、多 token 聚合信息的新 probe 架构（axial probe：先沿 token 因果地、再沿层双向地做注意力）。研究三个问题：probe 训练数据规模扩大到什么程度仍能提升分布外表现；在离策略、依赖上下文的假话上训练的 probe 能否用于长程、多步、在策略的 agent 监控；以及能否检测"内省式假话"，即仅凭上下文无法判断、需要关于模型本身的额外知识才能标注的欺骗。结果：在 agent 编程基准上，最好的 probe 作为只看动作的 monitor 超过了黑盒 monitor，SHADE-Arena 上 AUROC 98.3%、BashArena 上 98.0%（只看动作的文本 monitor 分别为 97.7% 和 97.6%），而且黑盒 monitor 的运行成本高出几个数量级；底层模型越大，probe 越有效。在 1% 误报率下，最好的 probe 比 Kimi K3 monitor、模型自我监控和模型自我报告标记出更多攻击开始后的步骤，参数激活量最少的两个模型上检测最弱。对内省式欺骗，作者用信念诱导和 model organism 检验：在两条去掉 CoT 后结构完全相同、一条是真话一条是假话的 transcript 上，axial probe 的 AUC 达 99.5%；probe 能较准确地判断大多数 model organism 是否在否认自己实际拥有的隐藏目标（AUC 多在八九十以上），也能发现一些开源模型在政治敏感话题上承压时撒谎。局限包括：部分 model organism 上表现较弱，以及有一个场景中 probe 没有把模型对自身目标的否认判为假话。作者公开了 FIBS 数据集，以推动有效的白盒监控在前沿部署中的使用。
