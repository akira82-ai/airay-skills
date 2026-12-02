---
name: airay-project-init
version: 1.0.0
description: |
  项目规范和项目骨架的引导式配置工具。在一个空项目或已有内容的项目里运行一次，搭好这个项目的规则底座：目录骨架、带版本号的文档、项目规范 AGENTS.md（内含 4 个口令：提交、开始#xx、新待办、待办事项），并建好两个固定对话（主对话 0000、提交对话 0001）。
  当用户说"初始化项目""规范这个项目""搭项目骨架""项目初始化""project init""设置项目规范"时使用。
  只写入当前项目：它的规范、文档、项目记忆，以及它自己的对话。不改全局配置，不碰别的项目。
author: 磊叔
---

# airay-project-init

把一个项目的规范和骨架压成一次引导式初始化。本文件只写流程；模板和细则都在 references/ 和 templates/ 里，是能直接打开修改的普通文件。

## 写入范围

| 序号 | 做 | 不做 |
|---|---|---|
| 1 | 写当前项目的 AGENTS.md、README.md、docs/、.gitignore 和代码层骨架 | 不写、不读 `~/.codex/AGENTS.md` 和 `~/.zcode/AGENTS.md`；有没有全局配置都不影响生成的结果 |
| 2 | 写当前项目的项目记忆 | 不碰别的项目的文件和记忆 |
| 3 | 建当前项目的两个固定对话 | 已有项目不改代码结构；结构调整走待办 |

## 两种入口

| 序号 | 入口 | 做法 |
|---|---|---|
| 1 | 空项目 | 项目背景靠问；骨架从零建；需求文档只放框架 |
| 2 | 已有项目 | 先读代码、README、构建配置和 git 历史，把读到的事实复述给用户确认；已有的文件合并、不覆盖，改之前把旧版存进 docs/archive/ |

## 流程

1. 读三份参考文件：guided-questions.md（问什么）、skeletons.md（骨架）、norms-master.md（规范母本）。
2. 引导问答：按 guided-questions.md 一次问完；能从项目里检测到的先检测，把检测结果给用户确认。
3. 出「将要做的事」清单，等用户确认。清单格式见下一节。
4. 用户确认后按顺序执行：
   1. 建目录骨架和 .gitignore。用不到的目录不建。
   2. 用 templates/ 生成文档，第一版的文件名都带 `-v1.0.0`：project-brief、product-requirements、development-reference、docs/README.md、README.md。
   3. 生成 AGENTS.md：用 norms-master.md，把 `{{> next-step-prompt}}` 这一行换成 next-step-prompt.md 的全文；把其余 `{{…}}` 换成问答的答案；不适用的小节和填不上的行删掉。
   4. 写项目记忆：把 project-brief 里的事实写进当前项目的记忆。ZCode 写当前会话的记忆目录；Codex 没有项目记忆，跳过。
   5. 建两个固定对话：按 conversations.md。
5. 汇报。

## 「将要做的事」清单

| 序号 | 类别 | 文件或对话 | 说明 |
|---|---|---|---|
| 1 | 新建 | 路径 | 一句话说明 |
| 2 | 已存在：合并 | 路径 | 会并入什么 |
| 3 | 已存在：不动 | 路径 | 为什么不动 |
| 4 | 将删去 | 母本里的小节或行 | 哪个占位符填不上 |
| 5 | 对话 | 标题 | 主对话还是提交对话 |

## 汇报

| 序号 | 项 | 内容 |
|---|---|---|
| 1 | 建了什么 | 文件和目录清单 |
| 2 | 改了什么 | 已有项目里合并过的文件，以及旧版存到了哪 |
| 3 | 规范 | AGENTS.md 的版本号、小节数、删去了哪些行 |
| 4 | 对话 | 两个固定对话的标题 |
| 5 | 没做的 | 跳过的步骤和原因 |
| 6 | 下一步 | 按 AGENTS.md 里「回复末尾的下一步」给 3 条 |

## 参考文件

| 文件 | 用途 |
|---|---|
| references/guided-questions.md | 引导问答：问什么、怎么先检测、默认值 |
| references/skeletons.md | 各项目类型的目录骨架 |
| references/norms-master.md | 项目规范母本，生成 AGENTS.md 用 |
| references/next-step-prompt.md | 「回复末尾的下一步」提示词，并入 AGENTS.md |
| references/doc-versioning.md | 文档版本号规则，修订记录和文档清单的写法 |
| references/conversations.md | 两个固定对话和待办对话怎么建：ZCode、Codex |
| references/reference-sites.md | 参考站点，生成时只带相关的几组 |
| templates/ | 六个模板：project-brief、product-requirements、development-reference、docs-readme、README、gitignore |
