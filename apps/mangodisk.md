# MangoDisk

- 项目主页：https://github.com/harry0703/MangoDisk（GPL-3.0 许可）
- 作用：跨平台开源磁盘清理与空间分析工具。支持深度缓存清理、大文件排查、按文件内容查重清理、磁盘空间分布图与扫描变化对比、隐私清理、应用卸载残留清理、启动项与系统优化维护、实时硬件监控，内置简体中文。
- 支持系统：Windows 10 / 11（64 位）；macOS 12.5 及以上；Linux（Ubuntu 22.04+ / `.deb` / AppImage）。

## 下载渠道（按优先级）

1. 官网：https://mangodisk.app/zh/download
2. GitHub Releases：https://github.com/harry0703/MangoDisk/releases/latest
3. 包管理器：Windows 可用 `winget install --id MangoDisk.MangoDisk --exact --source winget`；macOS 可用 `brew install --cask harry0703/tap/mangodisk`

## 安装步骤

- Windows：从官网或 GitHub Releases 下载 `MangoDisk-<版本>-windows.exe`（或免安装便携版 `MangoDisk-<版本>-windows-portable.exe`），运行按提示完成安装。
- macOS：下载 `MangoDisk-<版本>-macos.dmg`，打开后将 `MangoDisk` 拖入「应用程序」。
- Linux：下载 `.deb` 包或 `.AppImage`，添加执行权限后直接运行。

## 验证方法

- 打开 `MangoDisk` 能正常进入「概览」界面，并能扫描显示本地磁盘空间占用与可清理分类。

## 常见问题

- **Windows 提示“Windows 已保护你的电脑”：** 确认文件来自上面的官方渠道后，点「更多信息 → 仍要运行」。执行前先告诉用户原因。
- **macOS 提示无法验证开发者：** 到「系统设置 → 隐私与安全性」点击「仍要打开」。执行前先告诉用户原因。
- **清理前确认：** 深度清理、大文件清理和重复文件清理操作可能不可逆，执行清理前请核对勾选列表并备份重要文件。
