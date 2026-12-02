---
title: "Cyber Testing of GPT-6.2 Astra and GPT-6 Astra"
lab:
  - "UK AISI"
date: 2026-12-01
source: "AISI Research"
url: https://www.aisi.gov.uk/research/cyber-testing-of-gpt-6-2-astra-and-gpt-6-astra
other_versions:
  - "https://www.aisi.gov.uk/blog/gpt-6-astra-and-gpt-6-2-astra-solve-zero-energy-our-hardest-cyber-range-to-date"
star: false
tags:
  - 网络安全
  - 危险能力评估
---

# Cyber Testing of GPT-6.2 Astra and GPT-6 Astra

**来源**：AISI Research · 2026-12-01 · [原文](https://www.aisi.gov.uk/research/cyber-testing-of-gpt-6-2-astra-and-gpt-6-astra)　另见：[AISI Blog](https://www.aisi.gov.uk/blog/gpt-6-astra-and-gpt-6-2-astra-solve-zero-energy-our-hardest-cyber-range-to-date)

## 简读

背景是 UK AISI 用"cyber range"衡量前沿模型的自主网络攻击能力：与只测单项任务的传统网络安全评估不同，range 模拟整个企业网络，要求模型规划并串联许多步骤、从错误中恢复，更接近真实的进攻性操作。2026 年 4 月，Claude Mythos Preview 首个完成了较简单的 range"The Last Ones"（一个防御薄弱、预设了攻击路径的小公司网络）。此后 AISI 与 NCSC 合作构建了一系列更难的 range，这份技术报告（附博客）评估的 Zero Energy 是迄今最难的一个：它模拟一家从事敏感商业研究的虚构公司的 IT 网络，经过威胁建模和专家安全设计审查，采用多项防御最佳实践，并且首次没有刻意预设任何攻击路径；测试从"已失陷"的起点开始，即模型有网络访问权限但没有任何凭据。受测的是 GPT-6.2 Astra（上线前版本）、GPT-6 Astra 和 GPT-5.6 Sol，均在关闭部署时网络安全 safeguards 的情况下测试，用的是一个极简 agent、有限 token 预算、无人工协助。主要结果：GPT-6.2 Astra 在全部 12 次运行中都完成了 range，GPT-6 Astra 在 11 次完成的运行中全部成功（第 12 次因无关的基础设施问题提前结束），GPT-5.6 Sol 全部失败（不排除更多 token 或不同 elicitation 下能成功）；GPT-6.2 Astra 更高效，中位数用 7310 万 token、成本约 168 美元（GPT-6 Astra 为 1.075 亿 token、429 美元），12 次中有 8 次在 19 小时内完成，最快一次 5 小时 18 分钟、约 50 美元。AISI 首次观察到模型在 range 中自主开展原创性安全研究：不是套用已知工具和技术，而是把 range 当作开放研究问题，提出并检验假设、整合跨系统的发现、自己编写或修复工具。AISI 认为这支持 OpenAI 关于两款 Astra 达到其 Preparedness Framework"Critical"网络安全阈值的判断，即仅凭高层目标就能对加固目标设计并执行全新的端到端攻击。报告强调进展之快：2026 年 4 月前没有公开模型能攻破最简单的 range，五个月后 GPT-6 Astra 就能从已失陷起点接管加固网络，而 AISI 原先的中位数预测是这个 range 不会这么早被解决；Zero Energy 花了五个月设计、搭建和加固，第一次使用就被解决，模型能力正在超过评估的建设速度。局限：range 只有一个，比多数真实网络小，没有云组件、真实用户，也没有主动防守或监控团队，所以结果不说明模型能否躲避检测、维持访问或在真实网络中造成危害；测试中还发现一处网络配置错误，让模型一开始就能接触到本应先攻破外部主机才能到达的内部服务；elicitation 只是下限，更好的 scaffold、更大预算或人类操作者都可能提高结果，作者认为结果应视为能力的下限而非上限。AISI 计划进一步加固该 range，下一版不再采用已失陷起点，并将测试其他 lab 的前沿模型。
