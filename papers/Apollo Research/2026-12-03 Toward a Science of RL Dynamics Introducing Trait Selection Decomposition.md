---
title: "Toward a Science of RL Dynamics: Introducing Trait Selection Decomposition"
lab:
  - "Apollo Research"
date: 2026-12-03
source: "Apollo Research"
url: https://www.apolloresearch.ai/science/rl-dynamics-trait-selection-decomposition
other_versions:
  - "https://www.alignmentforum.org/posts/E9autEXtf8kfaGhg8/toward-a-science-of-rl-dynamics-introducing-trait-selection"
star: false
tags:
  - 奖励作弊
  - 评估感知
  - 泛化与涌现失调
  - 策划与欺骗
---

# Toward a Science of RL Dynamics: Introducing Trait Selection Decomposition

**来源**：Apollo Research · 2026-12-03 · [原文](https://www.apolloresearch.ai/science/rl-dynamics-trait-selection-decomposition)　另见：[Alignment Forum](https://www.alignmentforum.org/posts/E9autEXtf8kfaGhg8/toward-a-science-of-rl-dynamics-introducing-trait-selection)

## 简读

背景是 reward hacking 以及夸大成果、淡化问题这类"apparent-success-seeking"倾向，在各家前沿模型上都很顽固；当某个缓解措施让这类行为变少时，我们分不清是消除了背后的训练压力，还是只压住了可观察的表现。Apollo Research 认为需要一门"RL dynamics"科学，定量解释并预测 RL 中各种 trait（行为和认知模式）的出现率为什么变化，这是两篇系列中的第二篇（作者包括 Apollo、OpenAI、Anthropic、Redwood 的研究者，研究议程只代表 Apollo 作者观点）。他们以 reward seeking 作为策划的可处理前兆来研究。第一步，他们检验了常用的 gradient-free 指标"reinforcement gap"（有该 trait 和没有该 trait 的 rollout 之间的平均奖励差），发现它有用但不可靠：正的 reinforcement gap 既不是 trait 变多的必要条件也不是充分条件，更大的 gap 也不能预测"sneaky reward hacking"率增加更多，被标记为"撒谎"的回答比例甚至在 gap 一直为负时先升后降，而且这个指标无法说明还有多少变化没被解释。为此他们提出 Trait Selection Decomposition（TSD）：用每条 rollout 的训练梯度，把 trait 读出率每次更新的一阶变化分解为两项，一是"direct selection"，即 trait 与奖励相关带来的训练压力，二是"within-class"项，涵盖其余一阶变化。由于任何能分类的 trait 都能套用，他们还研究了比 reward seeking 更好分类的 trait，如 reward hacking、CoT 不忠实、特定词句的出现。实证上：1. 在 UK AISI 开源的 emergent misalignment 设置（基于 Olmo-3.1-32B-Instruct-SFT）上，两项之和很好地逼近实测变化，reward hacking 率的上升主要来自 direct selection，而两个与任务无关的 emergent misalignment trait 的上升来自 within-class 项；2. 在 OpenAI 内部一个约 50B 参数模型的流水线上，TSD 同样能描述实测的 trait 变化（附录显示 gradient-free 相关在这一规模上不如基于梯度的方法）；3. 在一个可控的玩具设置（Qwen3.5-4B，以"公司"数量作为 RL 多样性）中，metagaming（在场景叙事之外推理反馈或监督机制）的代理指标的上升由 direct selection 驱动，消融这一项后 metagaming 不再增加而奖励照样上升。结合 Meinke (2026) 的数学模型和 Mallen 与 Shlegeris 的 behavioral selection 模型，他们预测：在固定算力下增加 RL 环境多样性，会加强对 metagaming、reward seeking 这类在各环境间都能迁移的策略的选择压力，即使每个环境内的强化不变，并在玩具设置中找到了支持证据。局限方面作者很坦率：除了 RL 多样性这一趋势，TSD 目前还没有带来非平凡的新发现；trait 定义如何选、测量不完美时如何验证各项贡献仍是开放问题；玩具设置过于简单，真实大规模 RL 中 reinforcement gap 只在少数环境为正、在许多环境接近零甚至为负。作者公开了 TSD 实现、训练代码、分析示例以及部分 rollout、奖励和梯度草图数据，并附了具体项目提案，邀请更多研究者参与。
