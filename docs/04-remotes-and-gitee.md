# 第 4 章：远程仓库、Gitee 与双平台同步

## 1. 为什么一个本地仓库能有多个远程

本地仓库只保存一份代码和提交历史，但可以给多个云端仓库起不同的远程名字。

今天实际用到的三个远程：

```text
origin   → https://github.com/Wz-2007/qidian-hw4-rebuild.git
gitee    → https://gitee.com/TMB2018-wz/qidian-hw4-rebuild.git
upstream → https://github.com/Kisketch/rm-autoaim.git
```

它们的含义：

| 名称 | 作用 |
|---|---|
| `origin` | 自己 GitHub 上的主仓库或镜像 |
| `gitee` | 自己 Gitee 上的提交仓库 |
| `upstream` | 原始开源项目，用来记录代码来源 |

关系图：

```text
本地 qidian-hw4-rebuild
        ├── push → origin（GitHub）
        ├── push → gitee（Gitee）
        └── fetch upstream（只参考上游，不把作业推到上游）
```

## 2. 根本原则：commit 只改本地，push 才更新网站

假设你修改 README，然后执行：

```powershell
git add README.md
git commit -m "docs: update README"
```

此时：

- 本地 `main` 前进了一个提交；
- GitHub 还是旧版本；
- Gitee 还是旧版本。

要让两个网站同步，必须分别推：

```powershell
git push gitee main
git push origin main
```

只推 `gitee`，GitHub 就会落后；只推 `origin`，Gitee 就会落后。

对交作业来说，老师看 Gitee，所以 **`gitee` 必须更新**。GitHub 是镜像备份，建议一起更新。

## 3. 先学会管理远程

查看当前远程：

```powershell
git remote -v
```

新增 Gitee 远程：

```powershell
git remote add gitee https://gitee.com/TMB2018-wz/qidian-hw4-rebuild.git
```

如果提示已经存在：

```text
error: remote gitee already exists.
```

说明不用重复添加。地址写错时用：

```powershell
git remote set-url gitee https://gitee.com/你的用户名/你的仓库.git
```

检查修改：

```powershell
git remote -v
```

## 4. 在 Gitee 创建空仓库

1. 打开 <https://gitee.com> 并登录自己的账号。
2. 点击右上角 **`+` → 新建仓库**。
3. 填仓库名，例如 `qidian-hw4-rebuild`。
4. 可见性选择公开/开源。
5. 不要勾选“使用 README 初始化”，保持空仓库。
6. 点击“创建”。
7. 复制仓库 HTTPS 地址，形式类似：

   ```text
   https://gitee.com/你的用户名/仓库名.git
   ```

## 5. 第一次推送到 Gitee

进入本地仓库：

```powershell
cd "D:\奇点练习场\qidian-hw4-rebuild"
```

确认当前分支是 `main` 且本地工作区干净：

```powershell
git status --short --branch
```

推送：

```powershell
git push -u gitee main
```

为什么不是 `git push`：

- 仓库同时有 GitHub 和 Gitee，必须说明推到哪个远程；
- 必须说明推哪个分支；
- `-u` 记录本地 `main` 与 `gitee/main` 的跟踪关系。

成功输出：

```text
Enumerating objects: 169, done.
...
To https://gitee.com/TMB2018-wz/qidian-hw4-rebuild.git
 * [new branch]      main -> main
branch 'main' set up to track 'gitee/main'.
```

## 6. 推送时登录验证

使用 HTTPS 地址推送时，网站需要确认你有修改权限。

### GitHub

Windows 常会弹出 Git Credential Manager 或浏览器登录页面，按提示登录 GitHub。账号是 GitHub 账号，不是 Gitee 账号。

### Gitee

终端可能要求：

```text
Username for 'https://gitee.com':
Password for 'https://TMB2018-wz@gitee.com':
```

- 用户名填 Gitee 用户名，或 Gitee 注册邮箱/手机号；
- 密码由自己输入，终端不会显示字符；
- 如果 Gitee 启用了双重验证或不允许账号密码，需要生成“私人令牌/访问令牌”，把令牌当密码输入；
- 不要把密码或令牌发到聊天里，也不要写进仓库文件。

今天实际遇到过：

```text
remote: Unauthorized
fatal: Authentication failed
```

以及：

```text
remote: Incorrect username or password (access token)
fatal: Authentication failed
```

都表示账号验证没通过，不是代码坏了。重新确认用户名、密码/令牌后，再执行同一条 push 即可。

## 7. 真正成功是什么样

不要只看命令有没有报错，要同时确认：

1. 终端出现 `main -> main`；
2. 浏览器打开 Gitee 仓库能刷新出最新文件；
3. `git status --short --branch` 显示 `## main...gitee/main`；
4. 提交历史中有新 commit。

## 8. 以后每次修改怎么同时推两个平台

修改并提交后：

```powershell
git status
git add .
git commit -m "docs: update description"
git push gitee main
git push origin main
```

为什么两条都要：

```text
push gitee  → Gitee 更新
push origin → GitHub 更新
```

如果只交作业、只想维护 Gitee，也可以只执行 `git push gitee main`；但 GitHub 镜像会停在旧版本。

## 9. README 里的克隆地址必须和主仓库一致

这是一个容易忽略的问题：

如果老师从 Gitee 打开 README，而 README 里写的是：

```bash
git clone https://github.com/.../qidian-hw4-rebuild.git
```

陌生人照着做，会把 GitHub 镜像克隆下来，而不是 Gitee 主仓库。

因此提交到 Gitee 时，README 的克隆命令应写 Gitee 地址：

```bash
git clone https://gitee.com/TMB2018-wz/qidian-hw4-rebuild.git
```

修改 README 后，要提交并再推送到两个平台，否则网站显示的还是旧说明。

## 10. 给老师填写的链接格式

Gitee 仓库克隆地址：

```text
https://gitee.com/TMB2018-wz/qidian-hw4-rebuild.git
```

填写到收集表里的仓库首页链接：

```text
https://gitee.com/TMB2018-wz/qidian-hw4-rebuild
```

建议填不带 `.git` 的首页，打开后直接看到 README 和全部目录。

如果表格还要视频链接：

```text
https://gitee.com/TMB2018-wz/qidian-hw4-rebuild/blob/main/docs/demo.mp4
```

如果还要预览图：

```text
https://gitee.com/TMB2018-wz/qidian-hw4-rebuild/blob/main/docs/preview.png
```

## 11. 本章检查清单

- [ ] 能用 `git remote -v` 解释 `origin`、`gitee`、`upstream`。
- [ ] 能在 Gitee 创建空仓库并添加远程地址。
- [ ] 能用 `git push -u gitee main` 首次推送。
- [ ] 能看懂 Gitee 验证失败和成功提示。
- [ ] 知道以后修改要分别 push 到 Gitee 和 GitHub。
- [ ] 知道提交给老师的是 Gitee 仓库首页链接。
