# 第 7 章：命令速查表

## 1. 我在哪、仓库是什么状态

```powershell
pwd
git status
git status --short --branch
```

## 2. 克隆并进入仓库

```powershell
git clone https://gitee.com/你的用户名/仓库名.git
cd 仓库名
```

## 3. 查看改了什么

```powershell
git --no-pager diff
git --no-pager diff --cached
git log -5 --oneline
```

## 4. 保存一次修改

```powershell
git status
git add .
git commit -m "docs: update README"
git push origin main
```

## 5. 第一次推送到 GitHub / Gitee

```powershell
git push -u origin main
git push -u gitee main
```

以后：

```powershell
git push origin main
git push gitee main
```

同时更新两个平台：

```powershell
git push gitee main
git push origin main
```

## 6. 管理远程

```powershell
git remote -v
git remote add gitee https://gitee.com/你的用户名/仓库名.git
git remote set-url gitee https://gitee.com/你的用户名/仓库名.git
```

## 7. 配置提交者身份

```powershell
git config user.name "你的名字"
git config user.email "你的GitHub匿名邮箱"
```

## 8. 查看分支

```powershell
git branch
git status --short --branch
```

## 9. 取消暂存但保留修改

```powershell
git restore --staged 文件名
```

## 10. Ubuntu 运行作业

```bash
sudo apt update
sudo apt install -y git build-essential cmake libopencv-dev ffmpeg
git clone https://gitee.com/TMB2018-wz/qidian-hw4-rebuild.git
cd qidian-hw4-rebuild
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j2
./build/qidian_effect_demo video/target.mp4 \
  --snapshot-frame 172 \
  --snapshot docs/preview.png \
  --out docs/demo.avi
ffmpeg -y -i docs/demo.avi \
  -c:v libx264 -preset medium -crf 20 \
  -pix_fmt yuv420p -movflags +faststart \
  docs/demo.mp4
ls -lh docs/demo.avi docs/demo.mp4 docs/preview.png
vlc --avcodec-hw=none docs/demo.mp4
```

## 11. 提交链接格式

仓库首页：

```text
https://gitee.com/TMB2018-wz/qidian-hw4-rebuild
```

视频文件：

```text
https://gitee.com/TMB2018-wz/qidian-hw4-rebuild/blob/main/docs/demo.mp4
```

预览图：

```text
https://gitee.com/TMB2018-wz/qidian-hw4-rebuild/blob/main/docs/preview.png
```

## 12. 三条安全规则

1. 不确定时先看 `git status`，不要乱删文件。
2. 不要删除 `.git`，不要复制旧仓库的 `.git`。
3. 不要泄露密码和访问令牌。
