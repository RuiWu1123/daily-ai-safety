---
title: "Neuron-Based Attention Might Just Work"
lab:
  - "Goodfire"
date: 2026-12-23
source: "Goodfire Research"
url: https://www.goodfire.com/research/neuron-based-attention-might-just-work
star: false
tags:
  - 可解释性
---

# Neuron-Based Attention Might Just Work

**来源**：Goodfire Research · 2026-12-23 · [原文](https://www.goodfire.com/research/neuron-based-attention-might-just-work)

## 简读

这篇 Goodfire 研究（Nick Cammarata、Curt Tigges 等，Tom McGrath）挑战"可解释架构必然以能力为代价"的看法：作者此前在随笔中提出，网络在普通训练下已经比想象的更"干净"，可解释性与能力之间可能没有根本取舍。注意力通常没有像 MLP 神经元那样小而离散的单元可供研究。按 Transformer Circuits 框架，注意力头可分成决定看哪里的 QK 电路和决定搬运什么信息的 OV 电路。OV 一侧，Qwen 团队出于性能原因在输出投影前加的逐元素 sigmoid 门控，已经实际上提供了 OV 神经元；作者补上 QK 一侧，为 query 和 key 训练稀疏的"注意力神经元"，从独立成分分析找到的方向出发，先逐层训练再整体在 24 亿 token 上训练以匹配原模型的下一 token 预测，并惩罚激活过于频繁的神经元，从而在注意力两侧都得到特权神经元基。代价比预期小得多：替换后与原模型的 KL 散度在 32k token 上下文的普通文本上平均约 0.05 nats/token，在留出的推理轨迹上约 0.09。由此可以逐个神经元地问：一个注意力头在找什么（Q）、匹配什么（K）、匹配后做什么（OV）。例如在 "The White Rabbit (who was already late) hurried past." 中，某个头在右括号处把 99% 的注意力放到左括号上，其中一对"右括号 query 神经元"和"左括号 key 神经元"就贡献了 54% 的匹配；移除某个 query 神经元后，特定位置的注意力从 63% 降到 9%。作者发现这些注意力神经元与 MLP 神经元非常相似，认为注意力头作为初始研究对象可能太大，拆成注意力神经元更合适；但也提醒，单个神经元的激活示例越往下看越难归纳出单一含义，标签只是最佳猜测。
