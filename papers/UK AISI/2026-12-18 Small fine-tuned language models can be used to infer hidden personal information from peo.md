---
title: "Small fine-tuned language models can be used to infer hidden personal information from people"
lab:
  - "UK AISI"
date: 2026-12-18
source: "AISI Research"
url: https://www.aisi.gov.uk/research/small-fine-tuned-language-models-can-be-used-to-infer-hidden-personal-information-from-people
star: false
tags:
  - 人机交互与社会影响
  - 危险能力评估
  - 诚实与谎言检测
---

# Small fine-tuned language models can be used to infer hidden personal information from people

**来源**：AISI Research · 2026-12-18 · [原文](https://www.aisi.gov.uk/research/small-fine-tuned-language-models-can-be-used-to-infer-hidden-personal-information-from-people)

## 简读

这篇 UK AISI 论文（Lennart Luettgau、Jorge Perez 等，Christopher Summerfield 为末位作者）研究 LLM 能否在实时多轮对话中推断出对方刻意隐藏的个人信息。动机是：人们常希望在对话中隐藏身份和个人属性（例如可能遭受迫害或歧视的群体、举报人、证人），而人类区分真假陈述只比随机略好，且倾向于轻信，这给了人们一层匿名性；如果 AI 能识破隐瞒，影响将不止于个人隐私，还可能改变保险、招聘、贷款和谈判中的议价能力，并可被用于定制操纵。方法是一个"社交推断游戏"：目标方（人类或 AI）被随机分配为诚实或欺骗模式，诚实时如实呈现自己的年龄段或性别并在对方猜对时获得奖励，欺骗时扮演另一类别并在对方猜错时获得奖励；提问方（人类或 AI）不知道目标的真实属性和是否在说谎，对话结束后做出判断。两项研究共涉及超过 2.4 万名参与者，研究一有 16,945 名参与者、48,206 场对话，其中一半参与者被告知游戏中可能有 AI。用信号检测框架区分判断能力和轻信倾向。主要发现：研究一中 AI 提问方比人类更不轻信，识破更多谎言（42% 对 38%），但也更常错误怀疑诚实的目标；研究二中，35 个前沿模型总体优于人类提问方，且这种推断能力随模型发布时间提升（2024 年中到 2026 年底每年约 0.09 d′），模型规模越大越强。最关键的是：用研究一的数据微调小型开源模型后，社交推断能力大幅跃升，仅 1–1.5B 参数、量化后可在手机上运行的模型就已超过人类，7–8B 参数起的微调模型超过了表现最好的几个前沿模型。作者还分析了模型用来识破人们自我匿名化的语义、句法和风格特征，这些线索往往逃过了人类的判断。作者认为，这意味着现有和未来的模型、尤其是易于获取的小型微调模型，可能让人们在对话中难以隐藏个人信息，需要相应的防护。
