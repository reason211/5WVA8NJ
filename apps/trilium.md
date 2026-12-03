# Trilium

- 项目主页：https://github.com/TriliumNext/Trilium（AGPL-3.0 许可），官网：https://triliumnotes.org
- 作用：免费开源的跨平台树形个人知识库与笔记本。支持无限层级目录树与一稿多挂克隆（同一篇笔记可放在多个分类下同步更新）、所见即所得富文本与表格数学公式、内置日历看板、交互画布（Canvas）、单篇加密保护与本地脚本扩展，内置简体中文界面。
- 支持系统：Windows（x64 / ARM64 安装版与便携版）、macOS（Apple Silicon / Intel DMG）、Linux（AppImage / `.deb` / `.rpm` / Flatpak）、Android

## 下载渠道（按优先级）

1. GitHub Releases（推荐）：https://github.com/TriliumNext/Trilium/releases/latest
   - Windows 64 位安装版：`TriliumNotes-v*-windows-x64.exe`（便携版：`TriliumNotes-v*-windows-x64.zip`）
   - Windows ARM64 版：`TriliumNotes-v*-windows-arm64.exe` / `TriliumNotes-v*-windows-arm64.zip`
   - macOS 版：`TriliumNotes-v*-macos-arm64.dmg`（Apple 芯片）/ `TriliumNotes-v*-macos-x64.dmg`（Intel）
   - Linux 版：`TriliumNotes-v*-linux-x64.AppImage` / `.deb` / `.rpm`
2. 官网下载：https://triliumnotes.org/

## 安装步骤

- **Windows：** 运行 `TriliumNotes-v*-windows-x64.exe` 按向导安装；或直接解压 `-windows-x64.zip` 便携版后运行 `trilium.exe`（若提示未签名警告，确认来自上述官方渠道后点「更多信息 → 仍要运行」，执行前先告知用户）。
- **macOS：** 打开 `.dmg` 将 `Trilium Notes.app` 拖入「应用程序」目录后启动（首次打开若系统提示，请在「系统设置 → 隐私与安全性」中点击允许打开）。
- **Linux：** 赋予 `.AppImage` 执行权限直接运行，或使用系统包管理器安装 `.deb` / `.rpm`。

## 验证方法

- 打开 Trilium Notes 主界面，确认左侧笔记目录树与右侧编辑器正常显示，尝试新建一篇笔记并拖拽或克隆到其他父目录下，验证多层级笔记组织与本地保存正常。

## 常见问题

- **切换中文界面：** 打开左侧主菜单（Menu）→ Options → General → Language 中选择简体中文后重启即可。
- **使用数据存放与备份：** 本地笔记数据库默认保存在用户应用数据目录（`trilium-data`），支持在 Options 中一键导出完整压缩包或设置定时自动备份。
