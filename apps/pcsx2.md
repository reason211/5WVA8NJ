# PCSX2

- 项目主页：https://github.com/PCSX2/pcsx2（GPL-3.0 开源许可）
- 官网：https://pcsx2.net
- 作用：PlayStation 2 开源跨平台模拟器；支持 1x–12x 硬件分辨率缩放（最高可达 4K/8K）、高清纹理包替换、手柄大屏幕模式、即插即用、即时存档与复古成就。
- 支持系统：Windows 10/11（64位）、macOS 11+（Intel / Apple Silicon）、Linux

## 下载渠道（按优先级）

1. 官网下载页：https://pcsx2.net/downloads/
2. GitHub Releases：https://github.com/PCSX2/pcsx2/releases/latest

按系统选择正式版（以 Releases 页面最新版为准，例如 v2.8.2）：

| 系统 | 类型 | 参考文件名 |
|---|---|---|
| Windows 10/11 (x64) | 安装包 | `pcsx2-v*-windows-x64-installer.exe` |
| Windows 10/11 (x64) | 绿色便携版 | `pcsx2-v*-windows-x64-Qt.7z` |
| macOS | 应用包 | `pcsx2-v*-macos-Qt.tar.xz` |
| Linux (x64) | AppImage / Flatpak | `pcsx2-v*-linux-appimage-x64-Qt.AppImage` |

## 安装步骤

- Windows 安装版：运行 `pcsx2-v*-windows-x64-installer.exe` 按向导完成安装，或在向导中选择便携模式安装到指定目录。
- Windows 便携版：将 `.7z` 压缩包解压到不含中文的目录后，直接双击 `pcsx2-qt.exe` 运行。
- macOS：解压 `.tar.xz` 后将 `PCSX2.app` 拖入 `/Applications`（应用程序）目录即可运行。
- Linux：给 `.AppImage` 添加可执行权限后双击或终端运行，或安装 `.flatpak` 包。
- **使用前准备：** 首次打开向导时，按官方说明放入从本人合法拥有的 PS2 主机导出的 BIOS 文件，并添加个人游戏镜像目录即可开始游玩（软件本体不附带 BIOS 与游戏文件）。

## 验证方法

- 能正常打开 PCSX2 主界面，在「设置 → 界面语言」中可切换为简体中文，并在图形设置中查看渲染器与内部分辨率缩放倍率。

## 常见问题

- **首次启动提示缺少 BIOS：** 属正常要求，在「设置 → BIOS」中指定存放合规 PS2 BIOS 文件的文件夹并刷新列表即可。
- **画面渲染异常或卡顿：** 在「设置 → 图像 → 渲染器」保持默认的「自动」或切换为 Vulkan / Direct3D 12，并按电脑性能调整内部分辨率倍率（如 3x 1080p 或 6x 4K）。
