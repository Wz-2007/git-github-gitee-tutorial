# 第 5 章：在 Ubuntu 里照 README 运行并测试

这一章用真实作业仓库 `qidian-hw4-rebuild` 做例子。目标不是只“把命令敲完”，而是能独立验证：换一台 Ubuntu 电脑，只看仓库文档也能复现结果。

## 1. 测试思路

把自己假装成一个第一次拿到仓库的人：

```text
拿仓库链接
→ 克隆
→ 安装依赖
→ 配置编译
→ 编译
→ 运行程序
→ 转换视频
→ 检查输出
→ 打开观看
```

不要依赖之前编译好的目录，也不要把旧文件复制过去。

## 2. 打开 Ubuntu 终端

在 Ubuntu 虚拟机桌面按：

```text
Ctrl + Alt + T
```

## 3. 安装依赖

```bash
sudo apt update
sudo apt install -y git build-essential cmake libopencv-dev ffmpeg
```

密码输入时屏幕不会显示字符，正常输入后按回车。

检查：

```bash
cmake --version | head -n 1
pkg-config --modversion opencv4
ffmpeg -version | head -n 1
```

三条命令都能输出版本号就合格。

## 4. 从 Gitee 克隆仓库

```bash
cd ~
git clone https://gitee.com/TMB2018-wz/qidian-hw4-rebuild.git
cd qidian-hw4-rebuild
```

检查当前位置和文件：

```bash
pwd
ls
```

应看到 `README.md`、`CMakeLists.txt`、`apps`、`src`、`docs`、`video` 等。

## 5. 配置和编译

配置：

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
```

编译：

```bash
cmake --build build -j2
```

成功标志：

```text
[100%] Built target qidian_effect_demo
```

检查程序存在：

```bash
ls -lh build/qidian_effect_demo
```

## 6. 运行程序

```bash
./build/qidian_effect_demo video/target.mp4 \
  --snapshot-frame 172 \
  --snapshot docs/preview.png \
  --out docs/demo.avi
```

各参数：

| 参数 | 作用 |
|---|---|
| `video/target.mp4` | 输入视频 |
| `--snapshot-frame 172` | 保存第 172 帧为预览图 |
| `--snapshot docs/preview.png` | 预览图输出路径 |
| `--out docs/demo.avi` | 处理后的视频输出路径 |

正常统计：

```text
processed: 272 frames, tracked: 128, temp lost: 144, max lost streak: 12, triggered hits: 1
```

## 7. 转成 MP4

```bash
ffmpeg -y -i docs/demo.avi \
  -c:v libx264 -preset medium -crf 20 \
  -pix_fmt yuv420p -movflags +faststart \
  docs/demo.mp4
```

## 8. 检查输出文件

```bash
ls -lh docs/demo.avi docs/demo.mp4 docs/preview.png
```

正确的示例：

```text
demo.avi    20M
demo.mp4    3.5M
preview.png 987K
```

三个文件都非空，说明程序运行和视频转换成功。

## 9. 在 Ubuntu 里打开视频

先试桌面默认打开：

```bash
xdg-open docs/demo.mp4
```

如果报：

```text
无法找到处理内容类型“video/mp4”的默认应用程序
```

说明 Ubuntu 没装默认视频播放器，不是视频坏了。安装 VLC：

```bash
sudo apt install -y vlc
vlc --avcodec-hw=none docs/demo.mp4
```

`--avcodec-hw=none` 让 VLC 不用显卡硬件解码，适合 VirtualBox 虚拟机。

也可以打开文件管理器，进入项目里的 `docs`，双击 `demo.mp4` 或 `preview.png`。

## 10. 虚拟机里的 VLC 红字是什么

VirtualBox 里 VLC 可能打印：

```text
libva error
glconv_vaapi_drm gl error
Failed to open VDPAU backend libvdpau_nvidia.so
libEGL warning: DRI3 error
```

它们是虚拟机缺少真实显卡加速驱动造成的提示。只要视频能正常播放，这些红字不影响项目结果，也不是 `qidian_effect_demo` 报错。

## 11. 怎样证明 README 真的合格

不是“我自己电脑能跑”就够，而是换环境也能跑：

1. 用全新目录重新克隆；
2. 只看 README，不靠聊天记录；
3. 从安装依赖做到生成结果；
4. 遇到报错把解决方法补进 README；
5. 提交并推送到 Gitee 和 GitHub；
6. 再重新拉取仓库，确认远端文档也包含更新。

完整验收证据：

- `build/qidian_effect_demo` 存在；
- 终端打印处理了 272 帧；
- `docs/demo.avi`、`docs/demo.mp4`、`docs/preview.png` 存在且非空；
- 视频能播放，画面中出现瞄准框和方块特效；
- README 中每个步骤都有人能照着执行。

## 12. 本章检查清单

- [ ] 能在 Ubuntu 打开终端并安装项目依赖。
- [ ] 能从 Gitee 克隆项目。
- [ ] 能完成 CMake 配置和编译。
- [ ] 能运行 `qidian_effect_demo` 并解释统计输出。
- [ ] 能用 FFmpeg 把 AVI 转成 MP4。
- [ ] 能用 VLC 打开视频并判断问题是否来自程序。
- [ ] 知道“程序打错”“视频没生成”“播放器缺失”是三件不同的事。
