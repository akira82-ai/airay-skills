# 对话怎么建

ZCode 和 Codex 的工具名不一样，做法一样。先查下面的工具对照，再按「初始化时建两个固定对话」和「用户说开始#xx」两节的顺序做。

## 工具对照

| 序号 | 要做的事 | ZCode | Codex |
|---|---|---|---|
| 1 | 改对话标题 | RenameSession(sessionId, title) | set_thread_title |
| 2 | 从某个对话分叉，继承上下文 | ForkSession(sessionId, atMessage)；atMessage 取 ReadSession(view=messages) 里最后一条消息的 id | fork_thread，在当前项目、同一目录下分叉 |
| 3 | 往对话里发消息 | SendToSession(sessionId, prompt)；直接新建对话用 CreateSession(project, prompt)，必须带首条消息 | send_message_to_thread |
| 4 | 查对话 | ListSessions（按标题子串）、ReadSession | read_thread、wait_threads(timeoutMs:0) |
| 5 | 打开对话 | OpenSession(sessionId) | 用界面打开 |

## 标题规则

| 序号 | 对话 | 标题 |
|---|---|---|
| 1 | 主对话 | `0000｜探索｜项目名` |
| 2 | 提交对话 | `0001｜发布｜项目名` |
| 3 | 某条待办的对话 | `MMDD｜类型｜#编号 事项`，日期按 Asia/Shanghai，类型和事项取自这条待办 |
| 4 | 其他自动建的对话 | `MMDD｜类型｜主题` |

## 初始化时建两个固定对话

1. 先用 ListSessions 查一下，项目里有没有这两个标题的对话。有就复用，不新建。
2. 把运行本 skill 的对话改名成主对话：`0000｜探索｜项目名`。
3. 从它分叉出一个新对话，改名成 `0001｜发布｜项目名`。
4. 给提交对话发第一条消息：

   > 你是本项目的提交对话，负责提交、发布和 GitHub 管理。规则在项目 AGENTS.md 的「口令」一节。现在读一遍 AGENTS.md，只回复「收到」。

5. 在汇报里写出两个对话的标题。

## 用户说「开始#xx」

1. 读 issue #xx，取标题和类型。
2. 从主对话分叉出一个新对话。主对话指标题为 `0000｜探索｜项目名` 的那个；找不到时从当前对话分叉，并在回复里说明。
3. 改名成 `MMDD｜类型｜#xx 事项`。
4. 发第一条消息：

   > 开始讨论 #xx。先读 issue #xx、AGENTS.md 和需求文档，给出你的理解、分析和方案。我说开工才编码。

5. 分叉对话和 Git 分支是两件事；用户没说建 Git 分支就不建。

## 注意

| 序号 | 事项 |
|---|---|
| 1 | ZCode 的 ForkSession 只分叉、不发消息，分叉后要另外用 SendToSession 发第一条 |
| 2 | ZCode 的 CreateSession 必须带首条消息，不带会创建失败；project 参数照 ListProjects 返回的结果原样填 |
| 3 | ZCode 建对话不抢焦点，新对话不会自动打开；用户要看就调 OpenSession |
| 4 | Codex 建完对话，在回复末尾输出 `::created-thread{threadId="..."}`，并调 wait_threads(timeoutMs:0) 确认它在运行 |
| 5 | 当前对话自己的 ID：用 ListSessions 按标题查；ZCode 也可以从本会话工具结果的路径里取 `sess_…` |
| 6 | 工具不可用或创建失败时如实说明，把两个标题告诉用户，让他手工建 |
