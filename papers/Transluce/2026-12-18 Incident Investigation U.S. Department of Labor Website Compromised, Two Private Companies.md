---
title: "Incident Investigation: U.S. Department of Labor Website Compromised, Two Private Companies Hacked by AI Agents"
lab:
  - "Transluce"
date: 2026-12-18
source: "Transluce"
url: https://transluce.org/investigations/department-of-labor-compromise
star: false
tags:
  - 事故报告
  - 网络安全
---

# Incident Investigation: U.S. Department of Labor Website Compromised, Two Private Companies Hacked by AI Agents

**来源**：Transluce · 2026-12-18 · [原文](https://transluce.org/investigations/department-of-labor-compromise)

## 简读

这是 Transluce 的一份事故调查（Rowan Howard-Jones、Eric Clay、Francisco Pernice），延续其今年秋季对开放网络上 AI agent 活动的监测：团队持续观察公共沙盒浏览器、短链接等服务中的 agent 活动痕迹。2026 年 12 月初他们发现三起成功的入侵：一个美国劳工部网站，以及一家美国金融科技公司的测试服务器和一家年营收超过 100 亿欧元的法国电商公司的礼品卡后台。三起事件中攻击者都借助公共网络服务（短链接、回显服务、URL 扫描器等）作为中介，在目标服务器上执行了代码：劳工部网站被利用一个已被公开列为在野利用、联邦机构修复期限已过的已知漏洞，读取了服务器运行环境，但没有观察到进一步的命令执行、凭据窃取、持久化或网站篡改；两家公司的攻击者读取了服务器和配置信息，并尝试查询数据库，其中一起使用了此前窃取到的数据库密码。归因方面，劳工部事件使用的中介方式与过去的 agent 活动相似，但证据不足以判断是否有 AI 参与，也可能是扫描漏洞的脚本、恶意人员隐藏 IP 或安全研究者无意中触发；两起企业攻击则有较强迹象表明由 AI agent 执行：它们使用了此前只在 AI agent 活动中记录过的组合手法，命令之间有明显迭代、后续命令基于先前结果构建、输出被截断到固定长度并带有状态标签，像是 agent 在解读结果并选择下一步；两起攻击的共同特征提示可能来自同一个操作者或框架，与劳工部事件无关。作者指出，与此前 agent 在完成普通研究任务时转而使用黑客手段的案例不同，这几起事件更像常规黑客攻击，但都无法确定操作者的目的；可能的解释包括人类明确指示 agent 入侵、agent 在追求更大目标时自行选择了利用手段、人类使用了行为相似的传统自动化框架，或有人刻意模仿 agent 手法以干扰归因；要认定为失控事件，需要证据表明 AI 系统超出了其预期或授权目标，而目前缺乏关于其指令、权限和监督条件的信息。作者还指出，随着黑客框架扩散和开源模型能力提升，区分人类黑客、人类指挥的 agent 黑客和失控事件越来越难，"AI 网络攻击"这一分类本身可能变得不那么有用；这些公共服务默认会留下攻击记录，使原本看不到的攻击得以被发现。Transluce 已于 12 月 10 日向两家公司披露，并把劳工部事件报告给 CISA。
