# 第 8 章：独立练习清单

这一章不给长解释，只列任务。每条都能独立完成，才说明真的掌握了。

## A. 本地与 GitHub

- [ ] 在 GitHub 新建一个空仓库，不勾选 README。
- [ ] 复制 HTTPS 地址并用 `git clone` 下载到本地。
- [ ] 用 `git remote -v` 确认存在 `origin`。
- [ ] 新建一个 `notes.md` 文件并写三行内容。
- [ ] 用 `git status` 确认它是 `??`。
- [ ] 用 `git add notes.md` 放入暂存区。
- [ ] 用 `git commit -m "docs: add notes"` 保存提交。
- [ ] 用 `git push -u origin main` 上传。
- [ ] 刷新 GitHub，看到 `notes.md` 和提交记录。
- [ ] 再修改一次 `notes.md`，重新完成 add → commit → push。

## B. 远程、Gitee 与同步

- [ ] 在 Gitee 新建空仓库。
- [ ] 复制 Gitee HTTPS 地址。
- [ ] 用 `git remote add gitee <地址>` 添加远程。
- [ ] 用 `git remote -v` 区分 `origin` 和 `gitee`。
- [ ] 用 `git push -u gitee main` 推送到 Gitee。
- [ ] 遇到登录提示时自己完成验证，不把密码发出去。
- [ ] 修改 README 后再 commit。
- [ ] 分别执行 `git push gitee main` 和 `git push origin main`。
- [ ] 刷新两个网站，确认版本一致。

## C. 仓库结构

- [ ] 解释 `README.md`、`CMakeLists.txt`、`apps`、`src`、`config`、`docs`、`video` 各负责什么。
- [ ] 说明为什么不能把 `.git` 文件夹一起复制到新仓库。
- [ ] 在 GitHub/Gitee 新建 `docs/notes.md`，理解斜杠可以创建子目录。

## D. Ubuntu 复现

- [ ] 打开 Ubuntu 终端。
- [ ] 安装 Git、编译器、CMake、OpenCV、FFmpeg。
- [ ] 在全新目录中从 Gitee 克隆 `qidian-hw4-rebuild`。
- [ ] 完成 CMake 配置和编译。
- [ ] 运行 `qidian_effect_demo` 处理 `video/target.mp4`。
- [ ] 在终端找到 `processed: 272 frames` 和 `triggered hits: 1`。
- [ ] 生成 `docs/demo.avi`、`docs/demo.mp4`、`docs/preview.png`。
- [ ] 用 `ls -lh` 确认三个文件非空。
- [ ] 用 VLC 打开视频并看到瞄准框与方块特效。
- [ ] 遇到报错时能先判断是代码问题、仓库问题还是系统软件问题。

## E. 交作业前

- [ ] Gitee 仓库公开可见。
- [ ] README 的克隆地址是 Gitee 地址。
- [ ] 最新 README 已推送到 Gitee。
- [ ] `src`、`apps`、`video`、`docs`、`CMakeLists.txt`、`LICENSE` 都在仓库中。
- [ ] `docs/demo.mp4` 和 `docs/preview.png` 能在网页打开。
- [ ] 复制给老师的链接不带 `.git`：

  ```text
  https://gitee.com/TMB2018-wz/qidian-hw4-rebuild
  ```

## F. 口头自测

不看资料，用自己的话回答：

1. Git、GitHub、Gitee 有什么区别？
2. 工作区和暂存区分别是什么？
3. 为什么 `git commit` 后网站还没更新？
4. `origin`、`gitee`、`upstream` 分别指向哪里？
5. 为什么 commit 失败后 push 会显示 `Everything up-to-date`？
6. 克隆地址和提交给老师的首页链接有什么区别？
7. 为什么 README 的克隆地址必须和提交仓库一致？
8. `xdg-open` 找不到播放器时，怎么判断不是代码错误？
9. `.git` 保存了什么，为什么不能随便复制或删除？
10. 以后修改仓库后，要执行哪几条命令才能让 Gitee 和 GitHub 都更新？
