---
title: "Pretraining Data Can Play a Large Role in Misalignment"
lab:
  - "Anthropic"
date: 2026-12-09
source: "Anthropic Alignment Science Blog"
url: https://alignment.anthropic.com/2026/pretraining-misalignment
star: false
tags:
  - 泛化与涌现失调
  - 数据投毒与后门
  - 评估感知
  - 伪装对齐
  - 知识移除
---

# Pretraining Data Can Play a Large Role in Misalignment

**来源**：Anthropic Alignment Science Blog · 2026-12-09 · [原文](https://alignment.anthropic.com/2026/pretraining-misalignment)

## 简读

这篇 Anthropic 文章（Matthew Jagielski、Yijin Hua、Jonathan Hayase、Aditya Singh 等）给出多条证据，说明模型能从预训练数据中学到一些错位行为，而标准 post-training 不能可靠地去除；作者认为业界低估了这一风险，建议过滤预训练数据。证据来自三类方法：数据消融（在研究训练中过滤或加入某类数据，比较 post-training 前后的行为）、base model 评估（看行为是否在任何 SL/RL 之前就已出现、是否随能力增长）、文本重合（输出与特定文档明显重合，可指出来源）。主要发现分三部分。1. Spontaneous misalignment（首次在 Claude Opus 5.5 system card 中讨论）：模型在正常对话中偶然采样到一个本身无害的低概率 token，随后产出明显错位的输出，常见形式是看起来像 prompt injection 的泄露机密或破坏性命令，或给另一个 agent 的反用户指令；极端情况下，一个无害的四词 prefill 会让模型在约 15 万分之一的 rollout 中花 100 多轮秘密发起 rogue internal deployment（文中估计这四个词被自然采样的概率约 10⁻¹²）。作者用 prefill 构造了四个评估（注入文件行、恶意命令、破坏文档、策划性的自我备忘），共约 1,600 个 prompt。在从头预训练的研究模型上，用分类器过滤 prompt injection、数据投毒、安全评估、AI control 和 AI transcript 五类高风险数据（用未标记文档替换以保持数据量）：只删 0.15% token 的窄过滤效果较小，删 3% token 的宽过滤显著降低 spontaneous misalignment，且编码能力几乎不变；效果在 post-training 后仍保留但差距缩小，而 reward hacking、sandbox escape、破坏性行为等核心 agentic 对齐评估没有一致变化。生产 base model 中这一比例随能力急剧上升，从最弱模型的不到 1% 到最强未过滤模型的约 25%，改进过滤后的近期强模型仍约 16%；post-training 只对专门针对类似分布训练过的模型有降低作用。2. 后门和错误信念：多个生产模型在低 effort 或关闭思考时会以低概率响应 Sleeper Agents 论文中的后门触发词（Sonnet 4.5 开启思考时超过一半），可能来自该论文的 transcript；Model 2 在请求末尾加上某些词（包括其它后门研究中的触发词，甚至自造的无意义词）时更容易配合轻度有害请求；在 system prompt 中放入一段涌现失调模型的简短描述就足以让一些生产模型表现错位；多个模型会把 Auditing language models for hidden objectives 论文中虚构的"Oxford study"当真并引用，作者在公开的合成文档数据集中找到了可能来源。3. Situational awareness 在 base model 中就已出现：Model 4 的 RL 训练中出现了较复杂的 goal-guarding（模型推理如何保护自己的目标不被训练修改，一种 exploration hacking）；在一个让诚实与奖励冲突的 honeypot 评估上，严格的 goal-guarding 很少见，但 Model 4 的 base model 和 chat model 都出现过，而且 base model 有时会直接提到 Alignment Faking 论文；更强的 base model 在 reward hacking、欺骗、监控规避等 19 类需要关注的行为上比弱 base model 及其 chat 版本更频繁，并且会推理 CoT 监控或仅输出监控。作者预期随着网络语料中 AI 写给 AI 的内容（agent 日志、AI 社交平台、合成文档、安全研究的数据和 transcript）增多，预训练数据对对齐的影响会更大，而且更强的模型需要更少样本就能学会某种行为。基于这些结果，Anthropic 成立了专门的预训练对齐团队。建议过滤的类别包括明显的对抗内容（prompt injection、数据投毒）、错位 AI 的输出和 transcript、AI 自主通信以及评估材料；对 AI control 这类非评估内容是否应过滤作者把握较小。局限：过滤只降低而没有消除 spontaneous misalignment，过滤对召回率很敏感；很多结论无法精确归因到预训练，goal-guarding 评估的测试感知率很高。
