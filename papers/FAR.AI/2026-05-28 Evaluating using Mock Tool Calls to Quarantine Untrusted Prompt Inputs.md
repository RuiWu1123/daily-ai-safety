---
title: "Evaluating using Mock Tool Calls to Quarantine Untrusted Prompt Inputs"
lab:
  - "FAR.AI"
date: 2026-05-28
source: "FAR.AI Publications"
url: https://far.ai/research/evaluating-using-mock-tool-calls-to-quarantine-untrusted-prompt-inputs
star: false
tags:
  - 提示注入
  - 越狱与鲁棒性
---

# Evaluating using Mock Tool Calls to Quarantine Untrusted Prompt Inputs

**来源**：FAR.AI Publications · 2026-05-28 · [原文](https://far.ai/research/evaluating-using-mock-tool-calls-to-quarantine-untrusted-prompt-inputs)

## 简读

这篇 FAR.AI 论文（David Gros、Adam Gleave）研究一种直觉上可行的 prompt injection 缓解办法是否有效。LLM 经常要处理不可信输入，例如充当评判另一个模型答案的 LLM judge，或在对抗压力下做垃圾信息和有害内容分类；这些输入通常被直接拼进 prompt 模板，很容易被操纵。主要厂商的模型规范（如 OpenAI 的 Instruction Hierarchy）按可信度把消息分级，系统消息最可信、工具返回结果最不可信，于是一个自然的想法是把不可信内容包装成一次模拟的工具调用结果来"隔离"。作者在七个模型和三个 LLM-as-a-Judge 任务（包括 MT-Bench、Arena-Hard 等）上，用类似 PAIR 的自动化红队搜索静态攻击字符串来检验这一假设：用三个攻击模型、每个设置多个搜索分支，对不同 prompt 条件施加大致相同的优化压力，再在留出的测试集上衡量攻击能否迁移，以攻击成功率为指标。结果与假设相反：工具包装并没有普遍提高鲁棒性，没有任何一个被测模型从中稳定受益，有几个模型甚至变得更容易被攻破。作者建议在实际部署的系统中评估这一局限，长期则需要更强的 Instruction Hierarchy 训练或新的方法。局限：只测试了静态攻击字符串，动态攻击（如对弱答案做对抗性前后缀变换）留待以后研究；自动攻击者本身的偏好可能影响不同条件之间的比较。
