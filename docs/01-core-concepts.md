# 第 1 章：先把概念弄明白

## 1. Git、GitHub、Gitee 分别是什么

### Git

Git 是安装在电脑里的**版本管理工具**。它负责：

- 记录文件每次改了什么；
- 给每次修改拍一个快照；
- 查看、比较、恢复历史版本；
- 把本地历史同步到远程网站。

Git 不需要一直联网，本地就能提交存档。

### GitHub

GitHub 是一个存放 Git 仓库的云端网站。它负责：

- 在线展示代码和 README；
- 备份本地提交；
- 让别人复制或下载项目；
- 提供 Actions 自动编译、测试和生成结果；
- 查看提交历史和协作记录。

### Gitee

Gitee 是国内的代码托管网站，工作方式和 GitHub 很像。本项目最终要在 Gitee 上提交作业链接，所以同一份本地项目可以同时连接 GitHub 和 Gitee。

可以用一句话区分：

```text
Git 是工具，GitHub 和 Gitee 是存放仓库的网站。
```

## 2. 本地仓库、远程仓库和文件夹

一个装了 Git 的项目文件夹通常包含：

```text
qidian-hw4-rebuild/
├── .git/            隐藏文件夹，保存提交历史和远程地址
├── README.md
├── apps/
├── src/
└── ...
```

`.git` 是仓库的“大脑”。复制项目时如果只是想复制代码，不要复制 `.git`；如果要用 Git 历史，应该用 `git clone`。

“本地仓库”和“远程仓库”的关系：

```text
本地仓库（你的电脑）
        │ git push
        ▼
远程仓库（GitHub / Gitee）
```

本地提交和远程同步是两回事。只执行 `git commit`，GitHub/Gitee 网页不会变化，必须再执行 `git push`。

## 3. 四个核心区域

| 区域 | 作用 | 可以理解成 |
|---|---|---|
| 工作区 | 你实际编辑文件的地方，可以试错、保存草稿 | 书桌 |
| 暂存区 | 挑选这次准备提交哪些改动 | 打包区 |
| 本地提交历史 | 把选好的修改封成一次完整存档 | 本地档案柜 |
| 远程仓库 | 把本地存档上传到云端，方便备份和分享 | 云端档案室 |

完整流程：

```text
在工作区改文件
  → git add 选进暂存区
  → git commit 封成本地存档
  → git push 上传到远程仓库
```

### 为什么不改完就直接上传

- 改到一半、还有错误的内容可能被上传；
- 一次改了五个文件，但只想提交其中两个时，可以只 `add` 两个；
- 每次提交都有说明，知道改了什么、出错后容易回退；
- 断网时仍然可以在本地提交；
- 推送有明确的检查点，不会把无关文件混进去。

它解决的是四个问题：**编辑自由、提交可控、历史可查、云端可共享**。

## 4. 提交、分支和远程

### 提交 commit

一次 `commit` 是项目在某一个时刻的完整快照，并附带：

- 唯一编号，例如 `f63a030`；
- 作者姓名和邮箱；
- 提交说明，例如 `docs: rewrite beginner-friendly run guide`；
- 相对于上一个版本的修改内容。

查看最近提交：

```powershell
git log -3 --oneline
```

### 分支 branch

分支可以理解成工作路线。本项目主分支叫 `main`。

查看当前分支：

```powershell
git branch
```

正常会看到星号在 `main` 前：

```text
* main
```

### 远程 remote

远程地址是仓库在网站上的 URL。一个本地仓库可以同时有多个远程：

```text
origin   → 自己 GitHub 上的仓库
gitee    → 自己 Gitee 上的仓库
upstream → 代码最初来自的开源项目
```

查看所有远程：

```powershell
git remote -v
```

`fetch` 和 `push` 两行通常是同一个地址：前者负责取回，后者负责上传。

## 5. 仓库状态怎么读

最常用的状态命令：

```powershell
git status
```

更短的形式：

```powershell
git status --short --branch
```

常见符号：

| 符号 | 含义 |
|---|---|
| `??` | 新文件，还没被 Git 跟踪 |
| `M` | 已跟踪的文件被修改了 |
| `A` | 新文件已经放进暂存区 |
| `MM` | 暂存后又在工作区继续修改了 |
| 没有文件行 | 工作区干净，所有修改都已提交 |

例子：

```text
## main...origin/main
 M README.md
?? docs/new-note.md
```

含义：

- 当前在 `main` 分支；
- 本地 `main` 和 `origin/main` 跟踪关系正常；
- `README.md` 被修改但还没暂存；
- `docs/new-note.md` 是新文件，还没加入 Git。

## 6. Git 第一次使用要设置姓名和邮箱

Git 每次提交都要记录作者，否则会报：

```text
Author identity unknown
fatal: unable to auto-detect email address
```

在项目目录里设置：

```powershell
git config user.name "Wz-2007"
git config user.email "Wz-2007@users.noreply.github.com"
```

这是只对当前仓库生效的设置。把姓名和邮箱换成你自己的 GitHub 用户名和 GitHub 匿名邮箱即可。

查看是否设置成功：

```powershell
git config user.name
git config user.email
```

如果忘记 `user.name/user.email`，`git commit` 会失败；没有提交成功时，`git push` 往往会显示 `Everything up-to-date`，因为确实没有新存档可以上传。

## 7. 最小记忆法

每次操作前问自己四个问题：

1. 我现在在哪个目录？→ `pwd`
2. 当前仓库是什么状态？→ `git status`
3. 修改要保存到哪个本地分支？→ `git add`、`git commit`
4. 要上传到哪个网站？→ `git push gitee main` 或 `git push origin main`
