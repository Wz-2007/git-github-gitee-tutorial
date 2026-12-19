# Git / GitHub / Gitee 零基础实操手册

这是一套根据真实作业操作整理出来的 Git 入门教程。它不先讲抽象命令，而是回答下面这些问题：

- 本地仓库、工作区、暂存区、提交历史到底有什么区别？
- GitHub 仓库怎么创建，怎么克隆到电脑？
- 修改文件后，为什么不能直接上传，还要 `add`、`commit`、`push`？
- `origin`、`upstream`、`gitee` 三个远程地址分别是什么？
- 怎样把同一个项目同时推送到 GitHub 和 Gitee？
- 怎样在 Ubuntu 虚拟机里安装依赖、编译、运行、生成视频并检查结果？
- 遇到 `Author identity unknown`、`Everything up-to-date`、`Authentication failed`、`xdg-open` 找不到播放器时怎么办？

这套教程里的例子，来自下面这个已经实际跑通的作业仓库：

- 提交仓库（Gitee）：<https://gitee.com/TMB2018-wz/qidian-hw4-rebuild>
- 同步镜像（GitHub）：<https://github.com/Wz-2007/qidian-hw4-rebuild>
- 上游开源项目：<https://github.com/Kisketch/rm-autoaim>

## 适合谁

- 没系统用过 Git 和 GitHub；
- 能复制命令，但看到英文反馈会紧张；
- 想把本地项目上传到 Gitee 交作业；
- 想在 Ubuntu 里照着 README 从零复现项目；
- 想弄明白“点到哪里、发生什么、为什么成功或失败”。

## 学习路线

建议严格按顺序读。每一章都有“操作步骤”和“你应该看到什么”。

| 顺序 | 章节 | 学完能做到什么 |
|---|---|---|
| 1 | [核心概念](docs/01-core-concepts.md) | 说清 Git、GitHub、Gitee、工作区、暂存区、本地提交和远程仓库 |
| 2 | [创建仓库与克隆](docs/02-create-and-clone.md) | 在 GitHub 新建仓库，并克隆到 Windows 或 Ubuntu |
| 3 | [修改、提交、推送](docs/03-edit-commit-push.md) | 完成一次标准的本地修改到 GitHub 上传 |
| 4 | [多远程与 Gitee](docs/04-remotes-and-gitee.md) | 理解 `origin/upstream/gitee`，把代码推送到 Gitee 并提交链接 |
| 5 | [Ubuntu 运行与测试](docs/05-ubuntu-run-test.md) | 在 Ubuntu 安装依赖、编译、运行、转 MP4、验证结果 |
| 6 | [报错排查](docs/06-troubleshooting.md) | 处理今天实际遇到过的报错 |
| 7 | [命令速查表](docs/07-cheatsheet.md) | 不翻长文也能查命令 |
| 8 | [独立练习清单](docs/08-practice-checklist.md) | 脱离教程，自己完整走一遍流程 |

## 先记住一张图

```text
电脑里的项目目录（工作区）
        │
        │ git add
        ▼
暂存区（挑选这次准备提交的改动）
        │
        │ git commit
        ▼
本地提交历史（电脑里的存档）
        │
        │ git push
        ├──────────────► GitHub 远程仓库
        └──────────────► Gitee 远程仓库
```

一句话：

> `git add` 是挑选，`git commit` 是封存档，`git push` 才上传到网站。

## 每天只需要记住的最短流程

```powershell
git status
git add .
git commit -m "docs: update README"
git push origin main
```

如果有 Gitee 远程：

```powershell
git push gitee main
```

但不要死背命令，先读第 1～4 章，明白每一步在干什么。

## 安全提醒

- 不要把密码、私人访问令牌、验证码发到聊天或写进 README。
- 不要手动删除项目里的 `.git` 文件夹，它保存着全部历史记录和远程配置。
- 执行 `git add .` 前先看 `git status`，避免把密码、密钥、临时垃圾文件一起提交。
- `git push` 前先确认远程名称，例如 `git push gitee main` 和 `git push origin main` 去向不同。
- 如果不确定，先只读检查：`git status`、`git remote -v`、`git log` 都不会破坏文件。

## 配套示例命令

本教程中用到的示例项目本地路径：

```text
D:\奇点练习场\qidian-hw4-rebuild
```

在 Ubuntu 中的测试路径：

```text
~/hw4-readme-test
```

你的路径可以不同，只要进入自己实际的项目目录即可。
