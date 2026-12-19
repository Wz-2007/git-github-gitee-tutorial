# 第 2 章：创建仓库并克隆到本地

这一章从“只有 GitHub 账号”开始，完成到“电脑里有一个可以操作的本地仓库”。

## 1. 在 GitHub 上创建空仓库

1. 打开 <https://github.com> 并登录。
2. 点击页面右上角 **`+`**。
3. 点击 **`New repository`**。
4. 填写 `Repository name`，例如：

   ```text
   git-practice
   ```

5. `Description` 写一句简介，可以留空。
6. 选择 `Public` 或 `Private`。交作业一般选 `Public`。
7. 如果准备把电脑里已经存在的项目推上去，**不要勾选**：

   ```text
   Add a README file
   Add .gitignore
   Choose a license
   ```

   否则远程仓库会先有一份初始提交，和本地历史合并时会多一步处理。
8. 点击 **`Create repository`**。

创建成功后，浏览器地址类似：

```text
https://github.com/Wz-2007/git-practice
```

## 2. 仓库地址的两种形式

在绿色 **`<> Code`** 按钮里可以看到 HTTPS 地址：

```text
https://github.com/Wz-2007/git-practice.git
```

Git 克隆和推送时通常使用带 `.git` 的地址。提交给老师时通常填写不带 `.git` 的仓库首页：

```text
https://github.com/Wz-2007/git-practice
```

两者打开的是同一个仓库。

## 3. 克隆是什么意思

克隆 = 把远程仓库完整下载到电脑，同时保留 Git 历史和远程地址。

```text
GitHub 远程仓库
        │ git clone
        ▼
电脑里的本地仓库
```

在 PowerShell 或 Ubuntu 终端里执行：

```powershell
cd "D:\奇点练习场"
git clone https://github.com/Wz-2007/git-practice.git
```

如果不想让文件夹名和仓库名一样，可以在末尾加目标目录：

```powershell
git clone https://github.com/Wz-2007/git-practice.git my-practice
```

进入克隆下来的目录：

```powershell
cd git-practice
```

Ubuntu 中通常是：

```bash
cd ~
git clone https://github.com/Wz-2007/git-practice.git
cd git-practice
```

## 4. 克隆后应该检查什么

### 看当前目录

Windows PowerShell：

```powershell
pwd
```

Ubuntu：

```bash
pwd
```

输出的最后一段应是仓库目录名。

### 看文件

Windows：

```powershell
ls
```

Ubuntu：

```bash
ls
```

空仓库刚克隆时可能没有普通文件，这是正常的。

### 看远程地址

```powershell
git remote -v
```

应看到：

```text
origin  https://github.com/Wz-2007/git-practice.git (fetch)
origin  https://github.com/Wz-2007/git-practice.git (push)
```

`origin` 是 Git 给“克隆来源仓库”自动起的默认名字。

### 看状态

```powershell
git status --short --branch
```

空仓库可能提示当前还没有提交；已有仓库会显示分支和跟踪状态。

## 5. clone 和 Download ZIP 的区别

| 操作 | 结果 |
|---|---|
| `git clone` | 得到完整 Git 仓库，可提交、可推送、可查看历史、可同步更新 |
| `Download ZIP` | 只是下载一份普通文件快照，没有 `.git`，不能直接 `git push` |

交作业和维护项目要用 `git clone`。

## 6. 为什么复制作业代码时不能直接复制 `.git`

如果从 A 仓库文件夹把全部内容（包括 `.git`）复制到 B 仓库，B 文件夹会以为自己是 A 仓库，远程地址和提交历史也会混在一起。

正确做法：

1. 先 `git clone` 一个全新的 B 仓库；
2. 复制业务文件，例如 `apps/`、`src/`、`docs/`、`README.md`；
3. 只复制项目内容，不要复制旧仓库的 `.git` 文件夹；
4. 在 B 仓库里重新 `git add`、`git commit`、`git push`。

## 7. 本章检查清单

- [ ] 能在 GitHub 创建空仓库。
- [ ] 能复制 HTTPS 仓库地址。
- [ ] 能用 `git clone` 下载到本地。
- [ ] 能进入仓库并运行 `git remote -v` 看到 `origin`。
- [ ] 知道提交给老师时一般用不带 `.git` 的仓库首页链接。
