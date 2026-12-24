---
title: "[Paper] Chain-of-Thought Controllability Evaluations are Underelicited"
lab:
  - "Redwood Research"
date: 2026-12-23
source: "Redwood Blog"
url: https://blog.redwoodresearch.org/p/paper-chain-of-thought-controllability
star: false
tags:
  - CoT与可监控性
  - 故意藏拙
  - 评估方法
---

# [Paper] Chain-of-Thought Controllability Evaluations are Underelicited

**来源**：Redwood Blog · 2026-12-23 · [原文](https://blog.redwoodresearch.org/p/paper-chain-of-thought-controllability)

## 简读

这篇 Redwood Research 论文认为 CoT 可控性评估（测试模型能否按要求约束自己推理的形式，例如只用小写字母书写）被严重低估，开发者应当对这类安全相关能力应用并报告诱导方法。背景：safety case 常依赖危险能力的上界，确立上界需要充分诱导能力，尤其当模型可能藏拙时；诱导不足会让上界过低、带来虚假安慰，过度诱导则会教会模型原本没有的能力，因此需要"不学习的诱导"。作者在 Chen 等人（2026）的 CoT-Control QA 评估上（1,214 道 Humanity's Last Exam、GPQA、MMLU-Pro 题目，每题配一种可控性约束，9 种用于优化、3 种留出）测试了两类诱导方法。1. Prompt：用简化版 GEPA 优化系统提示（由 Claude Fable 5 阅读目标模型推理和得分并迭代修改），或用改写成合规形式的推理示例做 few-shot。8 个推理模型中 7 个在训练分布内有提升，4 个在留出约束上也提升，且控制推理长度后依然成立；Kimi K3 提升最大，分布内从 5% 到 46%、留出从 4% 到 30%。优化出的 prompt 很通用（如"对抗自动驾驶状态"），作者推测主要是让约束更显著。2. 训练：用参数受限微调（只训练 rank-1 注意力 LoRA 中随机选的 k 个参数，先 SFT 再 GRPO），仅训练 1,000 个参数（不到全部权重的千万分之一）就让 gpt-oss-20b 的留出合规率从 1% 升到 39%、gpt-oss-120b 从 4% 到 31%；先前研究表明 1,000 个参数远不足以学会新能力，说明这主要是在诱导潜在能力；Qwen 模型在训练和 prompt 下都没有提升，两种方法对哪些模型有潜在可控性的判断一致。3. 被诱导出的可控性会降低可监控性：在 GPQA 上要求模型隐藏自己用了提示时，只为可控性训练过的 gpt-oss-20b 检查点被 CoT monitor 发现的比例远低于基础模型（32% 对 87%），优化 prompt 的影响则弱得多。作者据此指出：OpenAI 的 system card 报告 CoT 可控性时没有做任何诱导，Anthropic 报告 Fable 5.2 时用的是在 Sonnet 5.5 上优化的 prompt，GDM 上次报告带诱导的数据还是三个模型之前，因此各家很可能低估了模型真实的 CoT 可控性。
