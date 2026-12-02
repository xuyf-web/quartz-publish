---
title: 还在用VSCode吗？是时候尝试Orca了！
description: 在 Orca 中组织多个 AI Agent，用命令行分配任务、让 Bot 接手 GitHub issue，在同一工作区查看代码改动和图片。
permalink: orca
date: 2026-12-02
collection: 科研工作流与工具链
tags:
  - AI编程
  - Agent
  - AI工作流
---

你的桌面上，是不是也已经开了一堆 AI Agent 的客户端？`Claude、ChatGPT、Grok、Antigravity、Kimi、GLM……` 越来越多的 AI 要抢占你的桌面注意力

一家 AI 的额度大概率是不足的，总会需要把不同级别的任务交给不同 Agent 分开做，或是接替做。

于是切到一个新窗口，选一遍项目，把刚才的要求再交代一遍，实在是繁琐又麻烦

前两篇写 [[herdr-tui|Herdr TUI]] 和 [[herdr-app|Herdr App]] 时，我就提过，我期望让多个 Agent 在管理下协同工作。今天介绍的 **Orca** 正适合这个用法。平时各开一个客户端的 Codex、Claude Code、Antigravity，都可以从 Orca 里启动。打开一次项目，想找谁就开谁的会话，需要两个人手的时候，也能让它们同时干。

[Orca 项目（支持 Windows、macOS 和 Linux）](https://github.com/stablyai/orca)

![](<../assets/还在用VSCode吗？是时候尝试Orca了！-20261201.png>)

# 一个项目里，组织多个 Agent

在大模型分类越来越多、越来越复杂的现在，很多厂商已经开发了官方的 Orchestrator（编排器）功能，例如 Antigravity（Google）里可以让 planner 和 executor 选择不同模型，这是新时代多智能体系统里必不可少的调度器

![](<../assets/还在用VSCode吗？是时候尝试Orca了！-20261201-2.png>)

但如果我想跳出单一厂商，结合多个大模型来用呢？

比如在一个项目里，让 Astra 思考方向架构，让 Opus 做方案执行，让 Neon 写文稿汇报。这时候 **Orca** 就派上用场了！

Orca 提供了命令行工具，让一个 Agent 开出其他工作会话、发任务、读回结果。下面的示例里，一个 Agent 把活分给两个帮手，等它们做完再汇报。之前聊 Herdr 时提到的“让英雄去查英雄”，在 Orca 里也能这么玩。

![](<../assets/orca-orchestration.jpg>)

![](<../assets/还在用VSCode吗？是时候尝试Orca了！-20261201-3.png>)

[Orca 多 Agent 协作](https://orca.dev/docs/cli/orchestration)

离开电脑也不用再分别找这几个客户端。Orca 手机端配对主机后，可以从一个列表里看几台电脑上的工作区，在手机上也能接着聊。

![](<../assets/还在用VSCode吗？是时候尝试Orca了！-20261201-1.png>)

[Orca 手机端](https://orca.dev/docs/mobile)

# 让 Bot 接活，自己看结果

Orca 也可以构建 Bots，辅助我们的工作流体系更顺畅。

当有人在 GitHub issue 里报错，连怎么复现都写好了。这时候再打开聊天窗口，把整条 issue 贴给 Agent，就有点多余。接好 **Orca Bots** 后，可以直接在 issue 里叫 Bot 来修。它用你配置好的 Agent 干活，改完把 pull request 链回来。遇到要你拿主意的问题，Orca 的 **Needs you** 里就能找到，点进去可以接手。

![Orca 官方 Bot 示例，代码改动和等候答复的问题](../assets/orca-bots.jpg)

[Orca Bots](https://orca.dev/bots)

# 成为新的工作中心

还有一个让我觉得值得和 VS Code 放在一起聊的地方：**Agent 做出来的结果，在 Orca 里就能看。** 长一点的汇报让它存成 Markdown，点文件就能读排好版的正文。换成画图任务，从文件树点开输出的 PNG 或者 PDF，图片就在旁边打开，对话也还在手边。

如果仓库里已经存过旧版图片，这次又画了同一个文件，点开 **Image Diff** 还能并排看前后两版。

在 AI Agent 大行其道的年代，VS Code 已经逐渐丧失了工作中的核心地位，毕竟直接改脚本的机会越来越少了，主要是用来查看文件。在我这里，等到再熟悉一些，Orca 已经足够代替 VS Code，成为新的工作中心了。

**Orca 开源免费**，有着活跃的开发进程并且在 X 上广受好评

![](<../assets/还在用VSCode吗？是时候尝试Orca了！-20261201-4.png>)

![](<../assets/还在用VSCode吗？是时候尝试Orca了！-20261201-5.png>)

当然，Orca 的功能远不止本文介绍的这些，期待大家使用后的评论！
