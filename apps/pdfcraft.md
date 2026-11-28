# PdfCraft

- 项目主页：https://github.com/storytold/pdfcraft（MIT OR Apache-2.0 双许可）
- 官网：https://getartcraft.com/apps/pdfcraft
- 作用：基于纯 Rust 从零打造的离线开源 PDF 阅读与编辑工作台。不用注册账号、不传云端，即可完成多份 PDF 合并拆分、缩略图页面拖拽排序、扫描件 OCR 识别并高亮核对低置信度字词、填写与签署交互式表单、密级页面涂黑脱敏与 AES-256 加密，自带命令行 `pdfcraft-cli` 与绿色免装便携版。
- 支持系统：Windows（x64 / ARM64 / x86 安装版或便携 zip）、macOS（Apple Silicon + Intel 通用 DMG）、Linux（AppImage / Flatpak / `.deb` / `.rpm` / tarball）、FreeBSD 与 Web 版。

## 下载渠道（按优先级）

1. 官网下载（推荐，自动匹配系统）：https://getartcraft.com/apps/pdfcraft
2. GitHub Releases（最新完整签名包与校验值）：https://github.com/storytold/pdfcraft/releases/latest
   - Windows 64 位安装版：`pdfcraft-<ver>-windows-x64.msi`（绿色免装：`pdfcraft-<ver>-windows-x64-portable.zip`）
   - Windows ARM64 版：`pdfcraft-<ver>-windows-arm64.msi` / `pdfcraft-<ver>-windows-arm64-portable.zip`
   - macOS 通用版：`pdfcraft-<ver>-macos-universal.dmg`
   - Linux 版：`pdfcraft-<ver>-linux-x86_64.AppImage`、`.deb`、`.rpm` 或 `.flatpak`

## 安装步骤

- **Windows：**
  1. 双击下载的 `.msi` 安装包按提示安装（默认安装到当前用户，或按向导选择所有用户）；如不想写入系统注册表，直接解压 `-portable.zip` 到任意文件夹并双击 `pdfcraft.exe` 即可使用（内置 `portable.txt` 会将数据隔离存放在同级 `PdfCraftData` 文件夹中）。
- **macOS：**
  1. 打开 `.dmg` 镜像文件，将 `PdfCraft.app` 拖入「应用程序」目录后启动（首次打开若系统提示，请在「隐私与安全性」中点击允许打开）。
- **Linux：**
  1. Ubuntu/Debian 使用 `sudo apt install ./pdfcraft-*-linux-x86_64.deb`，或直接给 `.AppImage` 赋执行权限运行。

## 验证方法

- 打开 PdfCraft，点击主界面「Open file」任意打开一份本地 PDF，确认页面能顺畅渲染且左侧「All tools」工具栏中的合并（Combine files）、页面整理（Organize pages）及导出（Export a PDF）等功能可正常打开。

## 常见问题

- **绿色便携版如何恢复或改回普通安装模式：** 便携 zip 解压目录下的 `portable.txt` 文件负责将数据保存在同级目录；若删除 `portable.txt`，则改为读写系统常规用户目录。
- **使用 OCR 识别扫描件需要额外操作：** 安装包内已包含离线 OCR 模型；如需结合系统已有的 Tesseract 引擎联合识别，可在 OCR 界面选项里直接勾选切换。
