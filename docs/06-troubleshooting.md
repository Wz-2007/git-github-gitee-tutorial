# 第 6 章：常见报错与排查

这一章记录今天真实遇到过的问题。遇到红字时，不要慌，先看错误属于哪一类。

## 1. PowerShell 把路径或网址当成命令

错误示例：

```text
D:\奇点练习场\qidian-hw4-rebuild
无法将“D:\奇点练习场\qidian-hw4-rebuild”项识别为 cmdlet...
```

或：

```text
gitee https://gitee.com/...
gitee : 无法将“gitee”项识别为...
```

原因：把文件夹路径或网址单独粘进了命令行。

正确：

```powershell
cd "D:\奇点练习场\qidian-hw4-rebuild"
git push -u gitee main
```

先看命令的第一个词：进入目录是 `cd`，推送是 `git push`。

## 2. `git diff` 像卡住了

现象：看到很多红绿行，最下面不再出现 `PS D:\...>`。

原因：Git 进入分页查看器，等待你翻页。

解决：

- 按 `q` 退出；
- 没退出就按 `Ctrl + C`；
- 以后使用 `git --no-pager diff`。

## 3. `Author identity unknown`

完整错误类似：

```text
Author identity unknown
*** Please tell me who you are.
fatal: unable to auto-detect email address
```

原因：Git 没有配置作者姓名和邮箱，`git commit` 失败。

解决：

```powershell
git config user.name "Wz-2007"
git config user.email "Wz-2007@users.noreply.github.com"
```

然后重新 `git commit`。

## 4. commit 失败后 push 显示 `Everything up-to-date`

原因：上一次 commit 没成功，本地没有新提交，push 自然没东西可传。

解决顺序：

```powershell
git status
git log -3 --oneline
```

先把 commit 的错误修好并成功提交，再 push。

## 5. `remote gitee already exists`

原因：已经添加过名为 `gitee` 的远程。

解决：不用重复 `git remote add`，直接看配置：

```powershell
git remote -v
```

地址错了就覆盖：

```powershell
git remote set-url gitee https://gitee.com/你的用户名/仓库名.git
```

## 6. Gitee：`Unauthorized` 或 `Authentication failed`

常见输出：

```text
remote: Unauthorized
fatal: Authentication failed
```

或：

```text
remote: Incorrect username or password (access token)
fatal: Authentication failed
```

原因：

- 用户名写错；
- 密码写错；
- 把 GitHub 账号密码填到 Gitee；
- Gitee 要求使用私人令牌，而不是登录密码；
- 浏览器登录的账号与仓库所属账号不一致。

解决：

1. 确认远程地址里的用户名确实是你的 Gitee 用户名；
2. 重新执行 `git push -u gitee main`；
3. 输入正确的 Gitee 用户名、密码/令牌；
4. 不清楚时去 Gitee 设置里创建私人令牌，把它当密码使用；
5. 绝不把密码或令牌发到聊天、截图或文件里。

## 7. `git: command not found` / `git 不是可识别的命令`

原因：系统没装 Git，或环境变量异常。

Ubuntu：

```bash
sudo apt update
sudo apt install -y git
```

Windows：重新打开 PowerShell；仍不行则重新安装 Git for Windows。

## 8. `fatal: not a git repository`

原因：当前目录不在 Git 仓库里。

解决：

```powershell
pwd
cd "D:\奇点练习场\qidian-hw4-rebuild"
git status
```

如果目录里没有 `.git`，说明这里不是仓库，需要 `git clone` 或 `git init`。

## 9. `CMakeLists.txt not found`

原因：没有站在项目根目录运行 CMake。

解决：

```powershell
cd "D:\奇点练习场\qidian-hw4-rebuild"
ls CMakeLists.txt
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
```

## 10. `cannot open video: video/target.mp4`

原因：

- 不在项目根目录；
- `video/target.mp4` 没下载完整；
- 路径拼错。

解决：

```bash
cd ~/qidian-hw4-rebuild
ls -lh video/target.mp4
```

## 11. Ubuntu 里 `xdg-open` 打不开 MP4

报错：

```text
无法找到处理内容类型“video/mp4”的默认应用程序
```

原因：系统没装/没设置默认视频播放器。

解决：

```bash
sudo apt install -y vlc
vlc --avcodec-hw=none docs/demo.mp4
```

## 12. VirtualBox 里 VLC 红字很多但视频正常

常见红字：

```text
libva error
glconv_vaapi_drm gl error
VDPAU backend libvdpau_nvidia.so
libEGL warning: DRI3 error
```

原因：VirtualBox 虚拟显卡没有完整的硬件加速能力。它们是播放器/图形环境警告，不是项目代码错误。

## 13. 推送到 Gitee 成功，但 README 里的克隆地址还是 GitHub

原因：README 是文件，不会因为换了远程 push 地址就自动改文字。

解决：

1. 把 README 中 `git clone` 的地址改成 Gitee 地址；
2. 再 commit；
3. 同时 push 到 Gitee 和 GitHub。

## 14. 排错顺序

遇到任何错误都按这个顺序：

```text
1. 看当前目录：pwd
2. 看仓库状态：git status
3. 看远程地址：git remote -v
4. 看最近提交：git log -3 --oneline
5. 读错误最后 3～5 行
6. 一次只改一个问题，再重跑
```
