# qBittorrent

- 项目主页：https://github.com/qbittorrent/qBittorrent（GPLv2+ / GPLv3+ 开源），官网：https://www.qbittorrent.org
- 作用：轻量、无广告、无捆绑的开源 BitTorrent 下载管理器。基于 C++ 与 Qt 编写、底层采用 libtorrent 引擎，支持 DHT/PEX、按顺序及首尾分块优先下载、内置 RSS 订阅自动匹配规则、分时段定时限速排程、多插件聚合搜索及内置 WebUI 浏览器远程管理。
- 支持系统：Windows（64 位安装包）、macOS（官方 DMG 镜像）、Linux（AppImage / 系统包管理器）

## 下载渠道（按优先级）

1. 官网下载页（含 Windows / macOS / Linux 官方链接）：https://www.qbittorrent.org/download
2. GitHub Releases（Windows x64 安装包 & Linux AppImage）：https://github.com/qbittorrent/qBittorrent/releases/latest
   - Windows 64 位标准版：`qbittorrent_<版本>_x64_setup.exe`（注：`lt12` 后缀为基于 libtorrent 1.2 分支的构建版本，普通用户优先选择不带 `lt12` 的主线版即可）
   - Linux 便携版：`qbittorrent-<版本>_x86_64.AppImage`

## 安装步骤

- **Windows：** 下载 `qbittorrent_*_x64_setup.exe`，双击按安装向导完成安装（全程无广告和额外软件捆绑；首次启动如系统防火墙提示允许网络访问，勾选专用网络允许即可，执行前先告知用户）。
- **macOS：** 从官网下载页获取官方 `.dmg` 镜像，拖入「应用程序」目录后首次打开若受开发者签名提示阻拦，前往「系统设置 → 隐私与安全性」允许打开（先告知用户）。
- **Linux：** 下载 `.AppImage` 赋予可执行权限后直接运行，或使用系统包管理器安装（`sudo apt install qbittorrent`，执行前先向用户确认）。

## 验证方法

- 打开 `qBittorrent`，进入「工具 → 选项（Preferences）」可看到界面语言支持简体中文，左侧菜单包含常规、下载、速度、RSS 及 WebUI 等完整面板。
- 可尝试添加公开合法 Linux 发行版官方种子（如 Ubuntu 官网提供的 `.torrent`），确认能够正常连接节点并显示下载速度。

## 常见问题

- **Windows 发行页里带 `lt12` 与不带 `lt12` 的版本有什么区别：** 二者底层分别链接 `libtorrent` 1.2 与 2.0 内核分支；常规桌面用户优先安装标准版 `qbittorrent_*_x64_setup.exe`，老旧系统或特定网络环境可按需选用 `lt12` 分支版本。
- **使用边界：** 本工具仅为合法文件传输客户端，不内置或提供任何受版权保护资源；请仅用于下载开源镜像、公开数据集等有权使用的文件。
