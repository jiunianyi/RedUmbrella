<div align="center">
<img src="./assets/umbrella.png" alt="红伞图标" width="84">

# 红伞 · Red Umbrella

给 Windows 版 ChatGPT 换一张背景。可以是照片、循环动图，也可以是静音视频。

**[下载 Windows x64 安装包](https://github.com/jiunianyi/RedUmbrella/releases/download/v1.0.0/RedUmbrella-1.0.0-Windows-x64-Setup.exe)**　·　[版本说明与校验文件](https://github.com/jiunianyi/RedUmbrella/releases/tag/v1.0.0)

v1.0.0 · 4.57 MiB · 简体中文 / English

<img src="./assets/panel.png" alt="红伞设置面板，包含更换背景、恢复红伞和不透明度滑块" width="372">
</div>

## 第一次使用

适用于 **Windows 10 1809 及以上或 Windows 11 x64**。请单独安装 [ChatGPT 桌面版](https://chatgpt.com/download/)。红伞是独立的本地工具，与 OpenAI 无隶属关系，不会修改 ChatGPT 的程序文件。网页版、手机和 macOS 不适用。

1. 从 [Releases](https://github.com/jiunianyi/RedUmbrella/releases/latest) 下载以 `Setup.exe` 结尾的文件。安装包内含红伞雨景和使用说明。GitHub 自动生成的 Source code 压缩包不能安装软件。
2. 双击安装包，按向导完成安装。如需随 Windows 登录自动运行，勾选相应选项。首次打开默认显示红伞雨景，不透明度为 36%。
3. 单击任务栏右侧的红伞图标。找不到时展开 **∧**。点 **更换背景**、按 `Ctrl + O`，或将一个本地文件拖到面板上。
4. 拖动 **不透明度**，向右加深，向左变淡。点击 **完成** 收起面板，红伞留在托盘里。下次启动会记住文件、显示方式和不透明度。

可先打开红伞再启动 ChatGPT。此时面板可以预览背景，聊天窗口打开后会自动显示。

## 支持的文件

| 类型 | 格式 | 播放方式 |
| --- | --- | --- |
| 图片 | JPG / JPEG、PNG、BMP、静态 WebP | 保留透明通道 |
| 动图 | GIF、动态 WebP | 按帧时长循环 |
| 视频 | 推荐 H.264 编码的 MP4 | 静音循环，最长边限制为 1920 像素 |

也可选择 MOV、M4V、WMV、MKV、AVI 和 WebM，能否播放取决于 Windows 媒体组件和解码器。图片和动图单文件最大 256 MiB，单边不超过 16384 像素，总像素不超过 33554432。

## 常用操作

- **铺满 / 完整**　在自选背景上切换。铺满时居中裁剪，完整时保留全图，边缘可能留空。
- **不透明度**　范围为 0%–100%。方向键每次调 1 个百分点，Page Up 和 Page Down 每次调 10 个百分点。文字区域会更淡，便于阅读。
- **恢复红伞**　切回内置雨景，保留当前不透明度。**重置为 36%** 只调整不透明度。
- **暂时隐藏或退出**　右键单击托盘图标。退出后可从开始菜单再次打开。

## 常见问题

**为什么看不到背景？**  
确认已打开 ChatGPT 的桌面主窗口，不透明度大于 0%，并检查托盘菜单中是否需要点「恢复显示」。如果旧版红伞还在运行，先右键旧图标选择「停用背景」，再打开独立版。

**切换应用后，雨景会挡住其他软件吗？**  
背景随聊天窗口移动，鼠标点击可穿透。其他应用可以遮挡聊天窗口，露出的区域继续显示雨景。最小化后背景跟着隐藏，还原后恢复。

**为什么重启后回到了默认背景？**  
红伞只记录本地路径，不复制或上传你的素材。如果文件被移动、改名或所在磁盘未连接，请重新选择。视频无法播放时，可以试用 H.264 编码的 MP4。

**如何卸载？**  
右键托盘图标选择「退出红伞」，再到 Windows 设置的应用列表中卸载。原始素材会保留。配置与运行日志位于 `%LOCALAPPDATA%\RedUmbrella`，卸载后个人设置仍会保留。

## 核对下载文件

此版本未使用代码签名证书。请核对来源，按系统提示判断是否运行。可以在下载目录打开 PowerShell，计算文件的 SHA-256 并与下方数值及发布页的 `.sha256` 文件对照。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\RedUmbrella-1.0.0-Windows-x64-Setup.exe'
```

```text
365b8227d7057b9e2f23f1db92aa5786d19abf383b764a59efe3cbe75f805d47
```

## English quick start

Install the [ChatGPT desktop app](https://chatgpt.com/download/) on Windows 10 (1809+) or Windows 11 x64. Download the unsigned `Setup.exe` from [Releases](https://github.com/jiunianyi/RedUmbrella/releases/latest), verify the checksum above and run the installer. Click the umbrella in the system tray. Drop a local file onto the panel or click **Choose file**, then adjust **Opacity** and choose **Fill** or **Fit**. Videos loop silently. Keep the original file in place.

Red Umbrella is an independent desktop overlay and is not affiliated with OpenAI. This repository distributes the Windows installer and documentation. The installer includes the license and patent notices for libwebp.
