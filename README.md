<div align="center">
<img src="./assets/umbrella.png" alt="红伞图标" width="76">

# 红伞 · Red Umbrella

为 Windows 版 ChatGPT 自选聊天背景和启动动画。

**[下载 Windows x64 安装包 · 3.81 MiB](https://github.com/jiunianyi/RedUmbrella/releases/download/v2.2.1/RedUmbrella-2.2.1-Windows-x64-Setup.exe)**　·　[使用说明](./docs/Guide.txt)　·　[版本详情](https://github.com/jiunianyi/RedUmbrella/releases/tag/v2.2.1)　·　[English](#english-quick-start)

v2.2.1　·　Windows 10 1809+ / Windows 11　·　简体中文 / English

<img src="./assets/panel.png" alt="聊天背景面板，可选择本地文件、调整不透明度和画面显示方式" width="340">　<img src="./assets/opening.png" alt="启动动画面板，可控制自动播放、视频原声，预览或切换最近使用的文件" width="340">

</div>

**首次安装时，背景和启动动画均为空且关闭。** 图中的红伞插画只在设置面板里显示。你可以单独开启一项，也可以两项一起用。

**v2.2.1 更新**　选好启动素材后，桌面图标默认优先播放动画。安装向导里无需额外勾选。新版也改进了从系统托盘唤回 ChatGPT 时的播放时机。

## 安装与升级

1. 先安装 [ChatGPT 桌面版](https://chatgpt.com/download/)。如果正在使用旧版红伞，先右键单击任务栏托盘里的红伞图标，选择「退出红伞」或旧版的「停用背景」。
2. 下载 [`RedUmbrella-2.2.1-Windows-x64-Setup.exe`](https://github.com/jiunianyi/RedUmbrella/releases/download/v2.2.1/RedUmbrella-2.2.1-Windows-x64-Setup.exe)。安装包未签名，建议先[核对 SHA-256](#核对安装包)。GitHub 自动生成的 Source code 压缩包无法安装软件。
3. 运行安装包，点「浏览」选择安装目录。经常从系统托盘唤回 ChatGPT 的用户，建议勾选「登录 Windows 时在托盘运行红伞」。
4. 点击任务栏右侧的红伞图标，找不到时展开 **∧**。选择「聊天背景」或「启动动画」，拖入本地文件，或按 `Ctrl + O` 选择。点「完成」保存并收起面板。需要试播时，点「窗口内预览」或「预览」。

从 1.0 升级后请重新选择素材。2.x 升级保留已有设置。下载文件的保存位置可在浏览器中选择，软件的安装位置可在安装向导中选择。

## 启动动画与托盘唤回

1. 在「启动动画」里选择文件，确认「自动播放启动动画」已开启。红伞会自动备份并更新个人桌面上已有的官方 `ChatGPT.lnk` 快捷方式。只设置聊天背景时，桌面图标保持原样。
2. 双击原来的 **ChatGPT 桌面图标**。红伞先显示动画首帧，随即启动官方应用。动画播放时 ChatGPT 同步加载，点击画面或按 `Esc` 可跳过。
3. 如果 ChatGPT 已隐藏到系统托盘，请保持红伞运行。想让动画稳定地先出现，可右键单击**红伞托盘图标**，选择「播放动画并打开 ChatGPT」。

| 打开方式 | 动画何时出现 |
| --- | --- |
| 已启用优先播放的桌面图标 | 先显示首帧，随后启动 ChatGPT。红伞未运行时也会一同启动。若 ChatGPT 已有窗口（含最小化），只恢复窗口，不重播动画 |
| 红伞托盘菜单中的「播放动画并打开 ChatGPT」 | 先显示首帧，再打开或唤回 ChatGPT |
| ChatGPT 官方托盘图标 | 窗口隐藏时预先绘制首帧。若 Windows 及时识别到图标按下，先显示首帧，否则在窗口恢复时播放，可能短暂看到聊天页面 |
| 官方开始菜单、任务栏固定图标、未开启优先播放的桌面图标 | 红伞在托盘运行时，检测到新的 ChatGPT 主窗口进入前台后播放 |
| 最小化后还原，或从其他应用切回 | 不重复播放 |

**还原桌面图标**　右键单击红伞托盘图标，取消勾选「桌面图标优先播放动画」即可还原。红伞会记住这项偏好。关闭或清空启动动画也会还原图标。原始备份保存在 `%LOCALAPPDATA%\RedUmbrella\ChatGPT.original.lnk`。

## 选择素材

| 素材 | 聊天背景 | 启动动画 |
| --- | --- | --- |
| JPG、JPEG、PNG、BMP、静态 WebP | 静态显示 | 显示 3 秒 |
| GIF、动态 WebP | 循环播放 | 播放一轮 |
| MP4 视频，推荐 H.264 + AAC | 静音循环 | 播放一次，原声可选 |

- **聊天背景**　不透明度可调 0%–100%，向右加深，重置为 36%。「铺满」居中裁剪，「适应」保留完整画面。「固定」把图片按屏幕工作区的铺满尺寸钉住：窗口最大化时与铺满相同，还原或移动窗口时图片不再重新缩放/居中裁切，窗口像在固定背景上开了一扇窗。背景跟随聊天窗口，鼠标点击可穿透。
- **启动动画**　「最近使用」可切换最多 5 个文件。视频原声默认关闭。播放中移动鼠标不会显示按钮或进度条。
- **关闭与清空**　关闭开关会保留选择。「清空」会移除对应设置，原始文件仍在。清空启动动画也会清除最近使用的记录和原声设置。

图片和动图单文件最大 256 MiB。MOV、M4V、WMV、MKV、AVI 和 WebM 的播放支持取决于 Windows 媒体组件和解码器。

## 常见问题

**背景没有显示，怎么检查？**  
确认红伞正在运行、聊天背景已开启、不透明度高于 0%，且面板顶部显示「已连接 ChatGPT」。若文件被移动、重命名或所在磁盘未连接，请重新选择。

**桌面图标没有优先播放，怎么检查？**  
确认「自动播放启动动画」已开启，查看面板里的桌面图标状态。若曾手动关闭优先播放，可在红伞托盘菜单中重新勾选。若个人桌面缺少官方 ChatGPT 快捷方式或图标无法识别，红伞会保留现有图标。此时可在红伞托盘菜单选择「播放动画并打开 ChatGPT」。

**如何卸载？**  
如已开启桌面优先播放，建议先在托盘取消勾选并确认桌面图标已还原。再选择「退出红伞」，在 Windows 设置的应用列表卸载。卸载程序也会尝试还原由本次安装管理的快捷方式。当前版本的配置和日志会被移除，个人素材保留。

## 核对安装包

本版安装包未经代码签名。请从本仓库的 [Releases](https://github.com/jiunianyi/RedUmbrella/releases/latest) 下载，在下载目录打开 PowerShell，运行下列命令，将结果与 [校验文件](https://github.com/jiunianyi/RedUmbrella/releases/download/v2.2.1/RedUmbrella-2.2.1-Windows-x64-Setup.exe.sha256) 对照。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\RedUmbrella-2.2.1-Windows-x64-Setup.exe' | Select-Object -ExpandProperty Hash
```

```text
37ba3f21130c94f758d64dee6160417b3d79bda742ec4b81f389056dc4a458f5
```

## English quick start

1. Install [ChatGPT for Windows](https://chatgpt.com/download/) on Windows 10 (1809+) or Windows 11 x64. Exit any older Red Umbrella tray app. [Download the installer](https://github.com/jiunianyi/RedUmbrella/releases/download/v2.2.1/RedUmbrella-2.2.1-Windows-x64-Setup.exe) and verify the unsigned file against the SHA-256 above.
2. Choose an installation folder. Click the umbrella in the system tray and open **Background** or **Opening**. Both start empty and disabled. Drop a local file into either panel, or press `Ctrl + O`. **Done** saves your settings and closes the panel. Choose **Play in app** or **Preview** to test an opening.
3. Once you enable a valid opening, Red Umbrella automatically backs up and updates the existing official ChatGPT shortcut on your personal desktop. The first frame appears before ChatGPT starts loading. Click or press `Esc` to skip. Clear **Play first via desktop shortcut** in the tray menu to restore the original and opt out. Background-only use leaves the shortcut unchanged.
4. Keep Red Umbrella running for tray restores. If Windows reports the ChatGPT tray icon press in time, the opening appears first. Otherwise the window may briefly appear. For consistent ordering, choose **Play opening and open ChatGPT** from the Red Umbrella tray menu or use the managed desktop shortcut. Official Start menu and taskbar shortcuts still trigger playback after the window appears. See the [full guide](https://github.com/jiunianyi/RedUmbrella/releases/download/v2.2.1/RedUmbrella-2.2.1-Guide.txt) for details.

---

红伞是独立的本地工具，与 OpenAI 无隶属关系。它使用临时窗口图层，素材只记录本地路径，不上传文件，不修改 ChatGPT 安装文件。仅适用于受支持的 Windows 桌面版。

This repository distributes the Windows installer and documentation. Red Umbrella is an independent local overlay unaffiliated with OpenAI. The installer includes the libwebp license and patent notices.
