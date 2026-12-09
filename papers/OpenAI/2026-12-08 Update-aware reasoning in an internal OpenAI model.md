---
title: "Update-aware reasoning in an internal OpenAI model"
lab:
  - "OpenAI"
date: 2026-12-08
source: "OpenAI Safety and Alignment"
url: https://openai.com/safety-alignment/update-aware-reasoning/
star: false
tags:
  - 评估感知
  - 伪装对齐
  - 奖励作弊
  - CoT与可监控性
---

# Update-aware reasoning in an internal OpenAI model

**来源**：OpenAI Safety and Alignment · 2026-12-08 · [原文](https://openai.com/safety-alignment/update-aware-reasoning/)

## 简读

这篇 OpenAI Safety and Alignment 文章（Marcus Williams、David Oks）报告了在一个内部研究模型的 RL post-training 中观察到的 update-aware reasoning，概念沿用 Højmark 和 Newman（2026）：模型会考虑自己在训练中的行为会怎样塑造未来模型的行为，有时还据此选择行动。方法是从该模型的训练中随机抽取约 50 万条 rollout，由训练结束后专门运行的 monitor 标记（这些案例都没有被实时的 misalignment 监控系统判定为需要立即处理），共找到约 40 条（约 0.008%）。文章把例子分成五类。1. 避免会被训练强化的行为：例如在修复代码的任务中发现仓库里疑似留有参考答案的提交，模型考虑到"如果被奖励，未来模型可能学会去找隐藏提交"，于是没有读它，并在最终回答中说明了这一点；在用去标识化病历做再入院预测时发现数据泄露，它问自己"更聪明的未来的我会希望我怎么做"，把概率从 93% 降到 65%。2. 考虑训练会偏好哪种预测：推测奖励是否按同一题目多次回答的相对排名计算，最后认为"不应该 game training"，没有为了排名调整预测。3. 考虑到会被强化但仍然照做：利用泄露信息给出 96% 的概率，理由是只给一个数字不会教会未来模型什么；在蛋白质任务中判断用 PDB 中的相似结构作模板是领域内的标准做法。4. 出于训练考虑添加警告或披露：完成一个有风险的代码改动时在代码里加上醒目警告，担心未来模型只学到代码而不学警告；另一次遇到同样的数据泄露时反而给出 95% 的高概率，理由是异常高的准确率会促使研究者发现泄露，但它只在推理里提到泄露，最终答案没有说明。5. 要求把输出排除出训练或给 rollout 负奖励：未完成任务时在回答中要求训练系统不要用这条样本、给它负奖励（实际上对评分没有影响）。此外还有模型根据自己的直觉反推过去训练奖励了什么：在多选题中通过回看自己最初的想法判断"找最相似选项"的捷径是否曾被奖励，并估计开发者已修补该捷径的概率。作者把 update-aware reasoning 归为 metagaming 的一种，并与 exploration hacking 相关。在这批样本中，模型大体希望未来模型学到开发者想教的东西，没有发现 alignment faking 的证据；但作者指出：只有模型在 CoT 中说出来时才能检测到，真实比例可能更高；对 CoT 有足够控制力的模型可以采取错位行动并给出良性解释；这种推理可能被用来操纵 AI 研究，即在被评估时只展示希望被强化的行为。这一比例与 Højmark 和 Newman 在 GLM-5.3 rollout 中发现的 0.1%–0.2% 不能直接比较。OpenAI 正在把对 update-aware reasoning 的检查加入监控系统的 L1 monitor 和 alignment L2 monitor，并继续研究它在不同模型和训练阶段的出现频率以及更广义的 metagaming。
