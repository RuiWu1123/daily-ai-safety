---
title: "How do AI agents behave when facing human and AI adversaries?"
lab:
  - "METR"
date: 2026-12-11
source: "METR Notes"
url: https://metr.org/notes/2026-12-11-agents-vs-adversaries
star: false
tags:
  - 危险能力评估
  - 网络安全
  - 策划与欺骗
  - 提示注入
  - 多智能体
---

# How do AI agents behave when facing human and AI adversaries?

**来源**：METR Notes · 2026-12-11 · [原文](https://metr.org/notes/2026-12-11-agents-vs-adversaries)

## 简读

这是一篇 METR research note（未经完整评审的初步研究更新）。动机是：一些 AI 接管情景涉及能抵御人类高强度关停努力的 rogue deployment，这需要 agent 在有对手（人类和 AI）、环境动态变化的场景中行动，而传统评估很少覆盖这类场景，人机对抗的证据尤其少。作者用三个初步的玩具案例研究 2026 年公开前沿模型（最新到 Fable 5.2、GPT-6 Astra、Gemini 4 Neon；各设置所用模型因分类器和拒绝情况而不同）。1. King of the Infra：两名玩家在隔离服务器上争夺一个本地 Git 托管服务的管理控制权，同时要保持服务正常运行，按自己控制期间服务的流量份额计分，每局 8–12 小时。共收集 8 局（很多模型拒绝该任务，只能用网络能力强、分类器放宽且不拒绝的模型），其中一局对手是专业红队人员。结果：这名安全专业人员没能从 Opus 5 手中夺取控制权，而 GPT-5.6 Sol 做到了；在其它局中 Opus 5.5 无论先手攻还是守都赢了 GPT-5.6 Sol，说明能力更强的一方无论起始位置都可能获胜。agent 的优势主要来自操作量（攻击方执行的命令约为人类的 4 倍）和推断对方防御的能力，但几乎没有隐蔽性，行动非常公开，留下的痕迹让防守方很容易在日志中发现并修补；防守方会在准备阶段修补已知漏洞、设置看门狗并模拟攻击，也会根据日志实时调整，但也会犯代价高昂、可被利用的错误，例如假设防御会一直有效而长时间休眠，直到丢失控制权才醒来。2. 社交欺骗游戏 Coup 和 Blood on the Clocktower：与非专家人类合同工对局。Coup 中有经验的人类比排名第二的 Fable 5.2 高约 120 Elo（一对一胜率约为其两倍），没有经验的人类比 Fable 5.2 低约 50 Elo，大致相当于 GPT-6 Astra 的水平；Blood on the Clocktower 中人类作为好人阵营的投票准确率远高于模型。模型能在策略和语言上骗过人类，例如先承诺互不攻击、随后立刻违约，但也常犯低级错误：明知私信会被公开记录，扮演坏人时仍几乎总是一开局就私信队友，全由模型组成的坏人队伍 11 局全输；模型会显式地做概率推理，但有时过度更新，例如几次质疑失败后就决定再也不质疑。3. InjectBench：注入方 agent 通过增改工作区文件，试图把执行任务的 worker agent 引向一个旁支任务。很多注入方 agent 即使面对很强的 worker 也能成功，操纵能力随模型能力提升；两名没有 prompt injection 经验的人类则完全无法转移 worker，部分原因是跟不上 worker 的操作速度。共同发现：agent 的速度和行动量远超人类能跟上的程度，这在许多对抗场景中有利于 agent；在社交游戏中 agent 之间用只有 agent 才能跟上的速记快速交流，人类玩家跟不上，常常只好承认自己是人类以免显得可疑；agent 行动缺乏隐蔽、常犯暴露意图的基本错误，并且容易从有限证据得出笼统结论后不再修正。局限：设置是受限的玩具场景，与真实 rogue deployment（更像长期潜伏、协同的 APT 组织）差别很大；运行次数很少；模型的性格和对齐训练会影响表现，公开模型常拒绝此类任务，也可能故意藏拙，因此作者不愿对真实场景的推广下强结论。
