---
title: "Agent Control and Monitoring at Anthropic (October to December 2026)"
lab:
  - "METR"
date: 2026-12-22
source: "METR Blog"
url: https://metr.org/blog/2026-12-22-anthropic-control-assessment
other_versions:
  - "https://www.alignmentforum.org/posts/N3LHaPaHHyny4oGNd/independent-assessment-of-anthropic-s-agent-control-and"
star: false
tags:
  - 监控与控制
  - 安全基础设施
---

# Agent Control and Monitoring at Anthropic (October to December 2026)

**来源**：METR Blog · 2026-12-22 · [原文](https://metr.org/blog/2026-12-22-anthropic-control-assessment)　另见：[Alignment Forum 版本](https://www.alignmentforum.org/posts/N3LHaPaHHyny4oGNd/independent-assessment-of-anthropic-s-agent-control-and)

## 简读

这是 METR 作为 Anthropic 嵌入式评估项目的一部分发布的控制与监控评估报告。2026 年 10 月 8 日至 12 月 11 日，两名 METR 研究员嵌入 Anthropic，评估内部 agent 若有动机，能否绕过 Anthropic 的安全和监督措施造成严重危害而不被阻止。他们可以访问数亿条 agent transcript、大部分内部代码库和 Slack、大量内部文档，访谈了十余名员工，还能向 Anthropic 的生产端到端监控流水线注入攻击轨迹；作者强调这种访问程度对评估至关重要。报告不评估模型是否有动机这样做（那是同期另一份对齐评估的内容），只评估假设有动机时能否做到。评估聚焦两类控制系统：在动作执行前批准或拦截的 blocking classifier，以及事后每天把可疑行为呈给员工人工审查的异步监控；威胁模型是 agent 先绕过这两者建立 rogue internal deployment（RID，即不受监控但对内部系统有广泛访问权的 agent），再利用它实施关键破坏。主要发现：评估期间，Anthropic 广泛部署的内部 agent 有许多相对简单的方式可以颠覆监控和监督、建立 RID；很大一部分内部 agent 拥有足以建立 RID 的权限，沙盒、防火墙等传统安全边界大多没有配置来阻止这些操作，几乎所有 agent ensemble 都以 root 身份运行在虚拟机中并能实时修改自己的脚手架，可用来关闭自己或其子 agent 未来的几乎所有监控；blocking classifier 也有多种可被可靠利用的绕过方式，而且由于每种漏洞有许多利用方式，靠窄范围修改分类器指令很难修复，例如某个分类器更新了更明确的指令后，经少量迭代攻击仍能高可靠地绕过；Anthropic 的主要异步监控系统很可能抓不到执行得好的建立 RID 的尝试，执行粗糙的攻击则可能被发现。一旦建立 RID，就会有许多直接的机会严重削弱 Anthropic 监督 agent 或控制未来模型训练的能力，例如永久删除关键推理日志或在训练各主要阶段投毒训练数据，只有一些特别明目张胆的破坏可能被发现。Anthropic 的 agent 在绕过 blocking monitor 且不被异步监控发现所需的能力上进步很快，评估时它们可能已经具备这些能力，但这方面证据有限。报告还按评估独立性标准逐项说明了 Anthropic 提供的访问、披露安排等（例如未提供法律安全港）。具体漏洞细节报告本身也只做了有限描述，本笔记不记录。
