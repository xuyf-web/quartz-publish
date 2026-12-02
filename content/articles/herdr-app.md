---
title: 电脑上开的终端，手机也能接着用？试试 Herdr App！
description: 在电脑和手机上连接同一个 Herdr Core，从手机查看 Agent 状态，接着操作服务器上的终端。
permalink: herdr-app
date: 2026-12-02
collection: 科研工作流与工具链
tags:
  - Herdr
  - 终端工具
  - 远程开发
---

上一篇聊 [[herdr-tui|Herdr TUI]]，我最喜欢的是左边那栏 agent：工作进度扫一眼就知道了。可要是我已经离开办公室了呢？比如出门吃饭前，让 Agent 改个画图脚本。等回来时才发现，它早就停在了一个小问题上：旧图片要覆盖吗？

要是能在手机上收到提示，看一眼它准备改哪个文件，回一句“可以”，这活儿就能接着往下干了，节省更多时间。

Herdr 团队近期正式推出了 **Herdr App** 和与之关联的 **Herdr-core**，就是相比 Herdr-TUI 更进一步的新时代 AI 终端，可以实现这个功能。

# Herdr App 有什么不同

说起来，Herdr app 相比 tui 版本并没有什么本质的改动，它依然是一个运行在服务器上的终端复用器。

区别在于，tui 仅仅是提供了后端，前端界面仍然需要我们自己选择 terminal，而 terminal 本身很影响使用体验，如果因为前端界面不够美丽（比如缺少字体），导致用户对 herdr 也评价不佳，那就不好了。

除此以外，现在从 CLI 转向 App 也是大势所趋，人们在 vibe coding 时也不想被一个命令行固定在电脑前。虽然本身 Herdr 作为复用器是不怕切换设备的，但终归是和用户直接隔了一层纱。

所以这次介绍的 Herdr App，就是把前后端一起打通的产品。深度体验后，我已经从 tui 完全转向了 app 版本。

![](<../assets/电脑上开的终端，手机也能接着用？试试 Herdr App！-20261130-1.png>)

# 使用体验

之前介绍的 Herdr-TUI 要先打开终端，再输入 `herdr` 命令打开。这次可以少一步。以前点 Windows Terminal 或 macOS 的 iterm2 图标，现在直接点 **Herdr App**，就能在里面用熟悉的 shell。

比如改画图脚本，可以在本机建一个叫“画图”的 space，把项目目录打开。一边启动 Codex，另一边留给自己跑脚本。偶尔只想查一下仓库状态，也完全可以只开一个终端，敲完 `git status` 就走。到这里，Herdr App 已经能当日常的本地终端用了。

那为什么还要提 **herdr-core**？因为真正运行 shell、Python 和 Codex 的是它。装桌面 App 时会一并配好本机的 core，在连接服务器时也会在服务器上装 core，这样 app 只作为前端界面，不影响 core 在后台持续工作。

[Herdr App 项目](https://github.com/herdrdev/herdr-app)

[Herdr-core 项目](https://github.com/herdrdev/herdr-core)

![](<../assets/电脑上开的终端，手机也能接着用？试试 Herdr App！-20261130.png>)

# 当我离开电脑桌

接下来是我觉得最有意思的用法。

Herdr App 支持多端设备，除电脑的 Windows、macOS 和 Linux 外，也支持手机的 iPhone 和 Android，甚至还支持 iPad。

当我们用手机的 Herdr 也连接到服务器时，就能随时随地让 Agent 干活了。有了灵感、有想法，可以随时随地让 Agent 去推进，不必等回到电脑前

可以看到手机端看到的内容和电脑是完全一致的，而且适配了手机显示界面，不会在竖屏上显示出电脑的横屏来。

![](<../assets/电脑上开的终端，手机也能接着用？试试 Herdr App！-20261130.jpeg>)

下面是官方示例界面，在 Inbox 中能看到每个 agent 的工作状态，点击即可进入对话；它也不是完全依赖 Agent，在 Spaces 中能打开命令行窗口进行直接操作。

![](<../assets/电脑上开的终端，手机也能接着用？试试 Herdr App！-20261130-2.png>)

需要注意的是，本文介绍的 Herdr-core 中运行的终端并非继承自 Herdr-tui，在命令行中它们分别被命名为 hc 与 herdr，在 tui 中开启的终端在 hc 中是看不到的。

如果你也想当自己出门在外时，仍能方便地管控 Agent 继续干活，Herdr App 是非常值得尝试的一个工具。
