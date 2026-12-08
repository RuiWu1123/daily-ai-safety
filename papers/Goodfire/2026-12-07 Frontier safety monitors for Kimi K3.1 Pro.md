---
title: "Frontier safety monitors for Kimi K3.1 Pro"
lab:
  - "Goodfire"
date: 2026-12-07
source: "Goodfire Research"
url: https://www.goodfire.com/research/kimi-k3-1-monitors
star: false
tags:
  - 监控与控制
  - 越狱与鲁棒性
  - 可解释性
---

# Frontier safety monitors for Kimi K3.1 Pro

**来源**：Goodfire Research · 2026-12-07 · [原文](https://www.goodfire.com/research/kimi-k3-1-monitors)

## 简读

背景是开源模型能力快速上升，但 safeguards 明显落后于闭源前沿模型：Anthropic 两个月前分析 GLM 5.3 时认为具备 Mythos 级网络能力的开源模型已经出现，而且其 safeguards 很容易绕过；Kimi K3.1 Pro 开发网络攻击利用的能力比 GLM 5.3 更强，FAR.AI 也发现它的防护几行文字就能绕开。Goodfire 这次为 Kimi K3.1 Pro 发布了一套高效的安全监控器，以及配套的开源推理工具和优化过的 LLM judge prompt，可组成完整的级联监控系统。监控器基于 activation probe，即在模型前向传播时读取内部激活的小型专用检测器，覆盖四类行为：滥用（协助有害活动、试图绕过 safeguards）、未授权行为（超出权限、违反指令、间接 prompt injection）、错位行为（作弊、察觉测试、隐瞒失败、reward hacking）和用户安全（危机中的用户、自伤）。作者认为 probe 几乎不增加延迟、成本很低、能随模型能力扩展，而且能读到模型自己"知道"自己在撒谎或 reward hacking 的内部状态，捕捉到纯文本 monitor 漏掉的情况；适合作为级联的第一道筛查，把被标记的片段升级给更强的 judge，阈值也可以逐个调节。主要结果：在内部 benchmark 上，滥用类别中超过 95% 的违规能以高精度被标记，而 Kimi 自身的拒绝只能覆盖 49%–89%；FAR.AI 用固定的一组自动化攻击（不针对监控器做适配、不用 response prefill）做外部红队，覆盖化学、生物、核与放射、爆炸物和网络安全五个领域的 1500 个攻击变体和 360 个有害 prompt，加上监控器后通用越狱从 138 个降到 0，与排行榜上的闭源前沿模型相同，成功越狱中超过 99.9% 被标记（89,348 个中只漏了 33 个）。开销方面，在正常流量上运行包括 LLM judge 调用在内的完整滥用监控级联只增加 1.2% 的算力，比召回率相同的 LLM judge 少 40 倍；每个监控器每轮平均增加 10–100 毫秒延迟，整套 probe 对推理吞吐和延迟的影响低于 2%。发布策略上，probe 和 judge prompt 只向部署 Kimi K3.1 的机构开放，以免对手针对性规避，推理代码则开源；完整评估见 monitor card。局限是外部红队只用了固定、非自适应的攻击，对专门针对监控器的攻击效果文中没有给出。
