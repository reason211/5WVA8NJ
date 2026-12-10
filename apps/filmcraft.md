# FilmCraft

- 项目主页：https://github.com/storytold/filmcraft（Apache-2.0 / MIT 双许可），官网 https://getartcraft.com/apps/filmcraft
- 说明：纯 Rust 从零编写的开源非线性视频剪辑工作台，无需另装 FFmpeg、不用订阅会员，即可在本地完成多轨剪辑、三点编辑与动态修剪、色轮与示波器调色、90 多种视频特效与约 30 种转场、关键帧曲线、广播级响度监控与自动闪避混音，并支持与 PR/Final Cut/达芬奇互导时间线及接入 AI 智能体命令驱动剪辑。
- 支持系统：Windows（x64 / ARM64 / x86 安装版或便携版）、macOS（Apple Silicon + Intel 通用 DMG）、Linux（AppImage / Flatpak / `.deb` / `.rpm` / tarball）、FreeBSD 与浏览器 WebAssembly 版。

## 下载渠道（按优先级）

1. 官网页面（自动匹配当前系统）：https://getartcraft.com/apps/filmcraft
2. GitHub Releases（完整签名包与校验值）：https://github.com/storytold/filmcraft/releases/latest
   - Windows 64 位安装版：`filmcraft-<ver>-windows-x64.msi`（免安装便携版：`filmcraft-<ver>-windows-x64-portable.zip`）
   - Windows ARM64 版：`filmcraft-<ver>-windows-arm64.msi` / `filmcraft-<ver>-windows-arm64-portable.zip`
   - macOS 通用版：`filmcraft-<ver>-macos-universal.dmg`（独立命令行：`filmcraft-cli-<ver>-macos-universal.zip`）
   - Linux 版：`filmcraft-<ver>-linux-x86_64.AppImage`、`.deb`、`.rpm` 或 `.flatpak`
   - 浏览器版：`filmcraft-web-<ver>.zip`

## 安装步骤

- **Windows：**
  1. 下载 `.msi` 安装包双击按向导安装；不想写入系统可直接下载 `-windows-x64-portable.zip` 解压后运行 `filmcraft.exe`。
- **macOS：**
  1. 打开 `.dmg` 镜像，将 `FilmCraft.app` 拖入「应用程序（Applications）」目录即可启动。
- **Linux：**
  1. Ubuntu / Debian 可执行 `sudo apt install ./filmcraft-*-linux-x86_64.deb`；或给 `.AppImage` 赋执行权限后直接启动。

## 验证方法

- 打开 FilmCraft 进入主编辑工作区，通过 `Import` 导入本地 MP4 / MOV 素材并拖入时间线。
- 切到 `Color` 工作区确认示波器与三色轮面板可实时响应；切到 `Export` 确认可直接导出无水印 H.264 MP4 或 Apple ProRes 文件。

## 常见问题

- **Windows 上启动时闪退或打不开窗口：**
  - 官方文档说明 Windows 版默认只启用 Vulkan 和 DirectX 12（避开部分显卡 OpenGL 驱动冲突）；若特定机器打不开，可在 PowerShell 临时设置 `$env:WGPU_BACKEND = "vulkan"`（或 `"dx12"`）后再启动 `filmcraft.exe`。
- **从 Premiere / Final Cut / DaVinci 迁移工程：**
  - 原生 `.prproj` 暂不直接打开，可先在原软件导出 FCP7 XML、FCPXML、AAF 或 OTIO 后直接导入 FilmCraft。
- **通过命令行或 AI 智能体驱动剪辑：**
  - 随附 `filmcraft-cli` 提供 650+ 条引擎命令及 MCP 服务接口，可通过 CLI 或 JSON 控制通道操控时间线、调色与截图导出。
