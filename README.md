<div align="center">
<img src="./assets/umbrella.png" alt="红伞图标" width="76">

# 红伞 · Red Umbrella

为 Windows 版 ChatGPT 自选聊天背景和启动动画。

**[下载 Windows x64 安装包 · 3.80 MiB](https://github.com/jiunianyi/RedUmbrella/releases/download/v2.2.0/RedUmbrella-2.2.0-Windows-x64-Setup.exe)**　·　[使用说明](./docs/Guide.txt)　·　[版本详情](https://github.com/jiunianyi/RedUmbrella/releases/tag/v2.2.0)　·　[English](#english-quick-start)

v2.2.0　·　Windows 10 1809+ / Windows 11　·　简体中文 / English

<img src="./assets/panel.png" alt="聊天背景面板，可选择本地文件、调整不透明度和画面显示方式" width="340">　<img src="./assets/opening.png" alt="启动动画面板，可控制自动播放、视频原声，预览或切换最近使用的文件" width="340">

</div>

**首次安装时，背景和启动动画均为空且关闭。** 图中的红伞插画只在设置面板里显示。你可以单独开启一项，也可以两项一起用。

## 安装与升级

1. 先安装 [ChatGPT 桌面版](https://chatgpt.com/download/)。如果正在使用旧版红伞，先右键单击任务栏托盘里的红伞图标，选择「退出红伞」或旧版的「停用背景」。
2. 下载 [`RedUmbrella-2.2.0-Windows-x64-Setup.exe`](https://github.com/jiunianyi/RedUmbrella/releases/download/v2.2.0/RedUmbrella-2.2.0-Windows-x64-Setup.exe)。安装包未签名，建议先[核对 SHA-256](#核对安装包)。GitHub 自动生成的 Source code 压缩包无法安装软件。
3. 运行安装包，点「浏览」选择安装目录。需要自动运行时，勾选「登录 Windows 时在托盘运行红伞」。想让动画先于主窗口出现，可以在安装时勾选备份桌面图标的选项，也可稍后在托盘开启。
4. 点击任务栏右侧的红伞图标，找不到时展开 **∧**。选择「聊天背景」或「启动动画」，拖入本地文件，或按 `Ctrl + O` 选择。点「完成」收起面板，红伞会自动保存设置。

从 1.0 升级后请重新选择素材。2.x 升级保留已有设置。下载文件的保存位置可在浏览器中选择，软件的安装位置可在安装向导中选择。

## 让动画先于 ChatGPT 窗口出现

1. 在「启动动画」里选择文件，确认「自动播放启动动画」已开启。可用「窗口内预览」试播。
2. 右键单击红伞托盘图标，勾选 **「桌面图标优先播放动画」** 并确认。此功能默认关闭，需要个人桌面已有官方 `ChatGPT.lnk` 快捷方式。
3. 双击原来的 **ChatGPT 桌面图标**。红伞会先在当前屏幕工作区显示首帧，随即启动官方应用。动画播放时 ChatGPT 同步加载，点击画面或按 `Esc` 可跳过。

| 打开方式 | 动画何时出现 |
| --- | --- |
| 已开启优先播放的桌面图标 | 先显示动画，再同步启动 ChatGPT。红伞未运行时也会一同启动 |
| 官方开始菜单、任务栏固定图标、未开启优先播放的桌面图标 | 红伞在托盘运行时，检测到新的 ChatGPT 主窗口进入前台后播放 |
| 最小化后还原，或从其他应用切回 | 不重复播放 |

开启优先播放会备份并更新现有桌面快捷方式，无需新建第二个 ChatGPT 图标。**取消勾选同一菜单项即可还原**。原始备份保存在 `%LOCALAPPDATA%\RedUmbrella\ChatGPT.original.lnk`。加载时间取决于电脑和网络，动画结束时应用可能仍在加载。

## 选择素材

| 素材 | 聊天背景 | 启动动画 |
| --- | --- | --- |
| JPG、JPEG、PNG、BMP、静态 WebP | 静态显示 | 显示 3 秒 |
| GIF、动态 WebP | 循环播放 | 播放一轮 |
| MP4 视频，推荐 H.264 + AAC | 静音循环 | 播放一次，原声可选 |

- **聊天背景**　不透明度可调 0%–100%，向右加深，重置为 36%。「铺满」居中裁剪，「适应」保留完整画面。背景跟随聊天窗口，鼠标点击可穿透。
- **启动动画**　「最近使用」可切换最多 5 个文件。视频原声默认关闭。播放中移动鼠标不会显示按钮或进度条。
- **关闭与清空**　关闭开关会保留选择。「清空」会移除对应设置，原始文件仍在。清空启动动画也会清除最近使用的记录和原声设置。

图片和动图单文件最大 256 MiB。MOV、M4V、WMV、MKV、AVI 和 WebM 的播放支持取决于 Windows 媒体组件和解码器。

## 常见问题

**背景没有显示，怎么检查？**  
确认红伞正在运行、聊天背景已开启、不透明度高于 0%，且面板顶部显示「已连接 ChatGPT」。若文件被移动、重命名或所在磁盘未连接，请重新选择。

**为什么先看到 ChatGPT 窗口？**  
检查「桌面图标优先播放动画」是否已勾选，并通过个人桌面上的 ChatGPT 快捷方式打开。直接点击任务栏中固定的官方应用仍会先出现窗口。

**如何卸载？**  
如已开启桌面优先播放，建议先在托盘取消勾选并确认桌面图标已还原。再选择「退出红伞」，在 Windows 设置的应用列表卸载。卸载程序也会尝试还原由本次安装管理的快捷方式。当前版本的配置和日志会被移除，个人素材保留。

## 核对安装包

本版安装包未经代码签名。请从本仓库的 [Releases](https://github.com/jiunianyi/RedUmbrella/releases/latest) 下载，在下载目录打开 PowerShell，运行下列命令，将结果与 [校验文件](https://github.com/jiunianyi/RedUmbrella/releases/download/v2.2.0/RedUmbrella-2.2.0-Windows-x64-Setup.exe.sha256) 对照。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\RedUmbrella-2.2.0-Windows-x64-Setup.exe' | Select-Object -ExpandProperty Hash
```

```text
bf452f020fa642d7bcacca72eba92f03aa2cae3f237e81213d5d307f254a52b2
```

## English quick start

1. Install [ChatGPT for Windows](https://chatgpt.com/download/) on Windows 10 (1809+) or Windows 11 x64. Exit any older Red Umbrella tray app. [Download the installer](https://github.com/jiunianyi/RedUmbrella/releases/download/v2.2.0/RedUmbrella-2.2.0-Windows-x64-Setup.exe) and verify the unsigned file against the SHA-256 above.
2. Choose an installation folder. Click the umbrella in the system tray and open **Background** or **Opening**. Both start empty and disabled. Drop a local file into either panel, or press `Ctrl + O`. Adjust opacity, fit or sound, then click **Done**.
3. To play before the main window appears, right-click the tray icon and select **Play first via desktop shortcut**. This optional mode backs up and updates your existing official ChatGPT desktop shortcut. The first frame appears while ChatGPT loads. Click or press `Esc` to skip. Turn off the same option to restore the shortcut.
4. Official Start menu and taskbar shortcuts trigger playback after Red Umbrella detects a new window. See the [full guide](https://github.com/jiunianyi/RedUmbrella/releases/download/v2.2.0/RedUmbrella-2.2.0-Guide.txt) for formats, settings and removal.

---

红伞是独立的本地工具，与 OpenAI 无隶属关系。它使用临时窗口图层，素材只记录本地路径，不上传文件，不修改 ChatGPT 安装文件。仅适用于受支持的 Windows 桌面版。

This repository distributes the Windows installer and documentation. Red Umbrella is an independent local overlay unaffiliated with OpenAI. The installer includes the libwebp license and patent notices.
