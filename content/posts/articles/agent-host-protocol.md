---
title: 手机上点了同意，电脑怎么知道？读懂 Agent Host Protocol
date: 2026-12-08
---

我原本想弄清楚一件事：在 VS Code 里交给 Agent 的任务，出门以后能不能用手机接着做？把手机连到电脑，可以用局域网，也可以走隧道。但即便网络通了，还有一个问题：电脑和手机同时显示「允许跑测试吗」，我在手机上点了允许，电脑上那个按钮该怎么办？

微软的 Agent Host Protocol（AHP）把这件事交给 **Host**。Host 是管理会话的程序。桌面和手机各自画界面，双方都以 Host 确认的会话状态为准。协议首页有个能动手点的例子，可以观察同一次审批怎样反映到三块屏幕上。[AHP 交互示例](https://microsoft.github.io/agent-host-protocol/)

想边读边跑，可以用两个浏览器标签页打开同一个会话：一个发消息，另一个点审批。示例用 TypeScript 实现，Host 使用本机已登录的 Codex 账号。[配套 Demo · KevinBrother/ahp-acp-demo](https://github.com/KevinBrother/ahp-acp-demo)

## 手机晚到十分钟，怎么接上当前进度

假设我在桌面发了一句「跑一下测试」，十分钟后才从手机打开会话。此时我最关心的是 Agent 已经跑完了，还是一直在等我批准。

手机可以先向 Host 请求会话列表，选中目标，再订阅这个会话和其中的聊天。协议把这些可以单独订阅的资源叫作 **channel**，每个都有自己的 URI。刚订阅时，手机拿到一份当前状态的快照，可以立即画出待审批的命令。接下来的变化由 Host 主动发过来。想看终端时，再订阅相应终端即可。[会话、频道与状态](https://microsoft.github.io/agent-host-protocol/guide/what-is-ahp.html)

这也解释了为什么光传聊天文字不够。「允许跑测试吗」这行文字可以出现在任意一条历史记录里。手机要画一个能点的按钮，还得知道它属于哪次工具调用、是否仍在等答复，以及应该把这次点击发给谁。

## 两块屏幕都点了允许，会跑两次吗

手机上的一次点击会变成发给 Host 的动作。Host 根据当前状态处理它，给发生的变化编上序号，再发给订阅了这段聊天的客户端。桌面收到确认，就能收起审批按钮。即使两个人几乎同时点了允许，Host 也只接受第一个有效决定。同一次审批只应交给底层 Agent 一次。[AHP 与 ACP 的审批示例](https://microsoft.github.io/agent-host-protocol/guide/ahp-and-acp.html)

更有意思的是另一种情况：我点完允许，手机刚好进了电梯。界面可以先显示「正在提交」，但要等 Host 确认才能显示「已批准」。重新连上时，手机带上最后看到的序号；Host 可以补发缺失的动作，也可以给它一份新快照。如果批准已经送达，手机能从恢复后的状态看到结果。[断线与恢复示例](https://microsoft.github.io/agent-host-protocol/)

## ACP 在哪一段派上用场

ACP 的全称是 Agent Client Protocol。看一次「跑测试」就能把两个协议放到正确的位置：

```text
桌面 ── AHP ──┐
              ├── Host ── ACP ── 编码 Agent
手机 ── AHP ──┘
```

从手机看过去，Host 是 AHP 服务端，负责告诉每块屏幕发生了什么。从 Agent 看回来，同一个 Host 又是 ACP 客户端，负责发送提示、接收输出、回答权限请求。下面用 ACP v1 的方法名说明一次交互。[微软的协议分层说明](https://microsoft.github.io/agent-host-protocol/guide/ahp-and-acp.html) · [ACP v1 的一轮对话](https://agentclientprotocol.com/protocol/v1/prompt-turn)

| 发生了什么 | Host 需要做什么 |
| --- | --- |
| 桌面发出「跑测试」 | 记录新的一轮，把提示通过 ACP 的 `session/prompt` 发给 Agent。 |
| Agent 开始回答 | 接收 `session/update`，将文本片段转成 AHP 状态更新，让两端逐步显示。 |
| Agent 请求权限 | 保留未决的 `session/request_permission` 请求，让两个界面显示同一次审批。 |
| 手机同意 | 把选中的权限选项回复给原来的 ACP 请求，并把已处理的状态同步给桌面。 |
| 用户中途叫停 | 将取消传给 ACP Agent，并让两个界面最终看到这一轮的结束状态。 |

桥接器需要记住 AHP 的那段聊天对应哪一个 ACP 会话，以及哪个工具调用正在等哪一个答复。只转发文本的话，两个界面都能看到「请求权限」，却没有足够的信息把点击送回正确的请求。

## 怎样判断一个桥接 Demo 做到了什么

我会开两个客户端，先在 A 发一条消息，再在 B 打开同一会话。B 应该能看到已经出现的内容，以及这一刻仍可操作的审批。在 B 点允许，A 的按钮应随之消失，Agent 只收到一次答复。然后断开 A，让 B 继续一轮，再把 A 连回来，检查它能否补上刚才错过的内容。

这是一组可以复现的验收条件。协议兼容性还要看实现支持的版本、它在握手时声明的能力，以及失败时到底返回什么。例如，如果界面允许请求取消，就值得检验「正在请求权限时点取消」会不会留下一个永远转圈的按钮。[ACP 初始化与能力协商](https://agentclientprotocol.com/protocol/v1/initialization) · [AHP 实现目录与现有桥接项目](https://microsoft.github.io/agent-host-protocol/guide/implementations.html)

## 让真正的 Codex 改一个文件

在配套 Demo 里，A、B 是两个独立浏览器客户端。启动 Host 会创建一个临时 Git 工作目录，里面的 `greet.ts` 原来返回 `"Hello, " + name`。我在 A 请 Codex 把问候改为中文，并去掉名字两端的空白。在 B 可以看到它读文件、调用工具和结束回合。重新读取磁盘，返回值用上了 `name.trim()` 和中文标点。独立调用 `greet("  小明  ")` 得到 `你好，小明！`。页面上的 diff 也取自同一目录的 Git 索引与工作文件。[配套实现](https://github.com/KevinBrother/ahp-acp-demo)

这次修改发生在已授权的工作区里，工具状态显示 `not-needed`，两个客户端都没有弹出审批。要看人工接手，我另外在 A 请 Codex 请求一次性许可，只运行打印标记的命令。B 收到了待审批工具调用。我核对命令后点允许，命令输出了 `AHP_PAIR_OK`，随后读取 Host 的会话快照，工具状态是 `completed`，确认来源是 `user-action`。这样可以分清哪些文件确实改了、哪一次操作确实经过了另一个客户端批准。

再回到开头的问题。要在手机上继续电脑里的那场对话，我会先问：哪个进程持有原会话，手机能否访问它，它会不会把待审批的工具调用完整地交给手机？这三个问题比「两边都有聊天框」更能判断一款客户端是否真的可以接手工作。
