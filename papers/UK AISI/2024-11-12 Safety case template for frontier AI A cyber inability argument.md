---
title: "Safety case template for frontier AI: A cyber inability argument"
lab:
  - "UK AISI"
date: 2024-11-12
source: "AISI Research"
url: https://www.aisi.gov.uk/research/safety-case-template-for-frontier-ai-a-cyber-inability-argument
star: false
tags:
  - 威胁建模
  - 网络安全
  - 危险能力评估
---

# Safety case template for frontier AI: A cyber inability argument

**来源**：AISI Research · 2024-11-12 · [原文](https://www.aisi.gov.uk/research/safety-case-template-for-frontier-ai-a-cyber-inability-argument)

## 简读

背景是前沿 AI 系统风险日益增加，开发者需要对安全性给出保证，safety case 是一种做法：用结构化、基于证据的论证说明某个安全关键系统的风险为什么可以接受。这篇 UK AISI 论文（Marie Buhl、Tomek Korbak、Jessica Wang、Benjamin Hilton、Geoffrey Irving）针对进攻性网络能力提出一个 safety case 模板，演示开发者怎样论证模型不具备会带来不可接受网络风险的能力，即"无能力论证"（inability argument）。方法是用 Claims-Arguments-Evidence（CAE）框架把顶层主张逐级拆成越来越具体、每一级都有证据支撑的子主张：先由总体安全论证分出网络、CBRN、失控等各风险领域（模板只展开网络部分）；再识别若干风险模型，每个风险模型由威胁行为者、危害途径和目标组成（例如"AI 系统让技术非专家能够对关键国家基础设施发现和利用漏洞"），并优先评估覆盖面最大、最"容易"出现的风险模型；然后从风险模型推导出代理任务，例如用 CTF 任务套件衡量相关网络安全技能，并需借助专家意见或基线实验说明这些任务为什么能代表真实能力；最后为代理任务定义评估设置（全自动评估、有人监督的自动评估、人类提升实验等，也要考虑技术型威胁行为者用模型搭建 agent 的间接路径），把评估结果连回上层主张，论证模型不能让某一等级的威胁行为者达到更高一级行为者的水平，并说明评估遵循了最佳实践。作者选择定性而非定量的风险阈值，因为前沿 AI 的定量风险阈值目前还无法可靠评估，可接受风险的确定是规范性问题，不在本文范围内。他们指出现有前沿安全技术（风险模型、代理任务、能力评估）大多隐含着对整体安全的论证，这个模板把它们整合起来，使论证连贯而明确；模板只是概念验证，许多细节仍不确定，目的是推动关于 AI safety case 的讨论。
