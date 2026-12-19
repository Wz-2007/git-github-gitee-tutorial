# 第 3 章：修改、提交并推送到 GitHub

这一章完成最核心的日常开发闭环。

## 1. 标准四步流程

```text
修改文件 → git add → git commit → git push
```

命令版：

```powershell
git status
git add README.md
git commit -m "docs: update README"
git push origin main
```

每一条命令的作用：

| 命令 | 作用 |
|---|---|
| `git status` | 查看哪些文件被改了、哪些已暂存 |
| `git add 文件` | 把指定修改放进暂存区，准备提交 |
| `git commit -m "说明"` | 把暂存区内容封成本地提交 |
| `git push origin main` | 把本地 `main` 提交上传到 GitHub |

## 2. 先检查仓库状态

进入项目：

```powershell
cd "D:\奇点练习场\qidian-hw4-rebuild"
git status --short --branch
```

如果显示：

```text
## main...origin/main
```

且没有文件列表，说明工作区干净。

修改 README 后再次运行，可能出现：

```text
## main...origin/main
 M README.md
```

`M` 表示修改过，但还没有放进暂存区。

## 3. 查看具体改了什么

```powershell
git --no-pager diff README.md
```

为什么加 `--no-pager`：

- 普通 `git diff` 可能进入分页查看器，长内容会停在半路。
- 分页器里输入 `q` 退出，或者按 `Ctrl + C` 中止。
- 加 `--no-pager` 会一次把 diff 打印完并直接回到命令提示符。

diff 中：

- 红色减号行：删掉的内容；
- 绿色加号行：新增的内容。

## 4. 暂存：挑选要提交的文件

只暂存一个文件：

```powershell
git add README.md
```

暂存多个文件或目录：

```powershell
git add README.md docs/README.md
```

暂存当前目录所有修改：

```powershell
git add .
```

执行后查看状态：

```powershell
git status --short
```

原来的 ` M README.md` 会变成：

```text
M  README.md
```

字母位置变了：第一列 `M` 表示修改已进入暂存区。

注意：`git add .` 很方便，但执行前必须先用 `git status` 检查，避免把临时文件、密钥或乱七八糟的输出误加进去。

## 5. 提交：生成本地存档

提交前确认 Git 已经配置作者：

```powershell
git config user.name "Wz-2007"
git config user.email "Wz-2007@users.noreply.github.com"
```

提交：

```powershell
git commit -m "docs: update README"
```

提交说明建议写成“类型: 做了什么”：

| 类型 | 用途 | 示例 |
|---|---|---|
| `docs` | 修改文档 | `docs: add run instructions` |
| `feat` | 新增功能 | `feat: add armor tracker` |
| `fix` | 修复问题 | `fix: reject floor reflections` |
| `chore` | 杂项、配置、工作流 | `chore: update demo video` |

如果提交成功，会看到类似：

```text
[main 08bae04] docs: update README
 1 file changed, 20 insertions(+), 3 deletions(-)
```

查看历史：

```powershell
git log -3 --oneline
```

## 6. 第一次推送要加 `-u`

把本地 `main` 推到 GitHub：

```powershell
git push -u origin main
```

参数：

- `origin`：远程仓库名称；
- `main`：本地分支名称；
- `-u`：建立跟踪关系，以后可以直接 `git push`。

第一次成功可能出现：

```text
To https://github.com/Wz-2007/qidian-hw4-rebuild.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.
```

以后再次推送：

```powershell
git push origin main
```

推送后到 GitHub 页面刷新，确认：

- 文件内容已更新；
- Commits 中多了一条刚才的提交；
- 提交作者和说明正确。

## 7. 如果发生了错误

### `Author identity unknown`

原因：Git 不知道你是谁，提交没有成功。

解决：

```powershell
git config user.name "你的名字"
git config user.email "你的 GitHub 邮箱"
git commit -m "docs: update README"
```

### `nothing to commit, working tree clean`

原因：没有未提交的变化，或者你已经提交过了。

解决：先 `git status` 和 `git log -3 --oneline` 确认。

### `Everything up-to-date`

原因：本地没有新的、比远程更领先的提交。

常见坑：前一条 `git commit` 其实失败了（例如作者身份没配置），这时候 `git push` 自然没东西可传。先修复 commit 错误，再 push。

### `fatal: not a git repository`

原因：当前目录不是 Git 仓库。

解决：

```powershell
pwd
cd "D:\奇点练习场\qidian-hw4-rebuild"
git status
```

### 已经暂存但想撤回暂存

只取消暂存，不丢文件修改：

```powershell
git restore --staged README.md
```

## 8. 本章检查清单

- [ ] 能用 `git status` 看出 `??`、`M`、`A`。
- [ ] 能用 `git --no-pager diff` 查看修改。
- [ ] 能用 `git add` 选择要提交的文件。
- [ ] 能写出清楚的 commit 说明。
- [ ] 能推送到 GitHub 并在 Commits 页面看到记录。
- [ ] 知道 `commit` 成功和 `push` 成功是两件事。
