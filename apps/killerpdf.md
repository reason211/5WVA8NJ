# KillerPDF

- 项目主页：https://github.com/SteveTheKiller/KillerPDF（GPL-3.0 许可）
- 官网：https://killerpdf.net
- 作用：原生开源 Windows PDF 编辑器（基于自研 KillerPDF.Engine 引擎，免账号、无订阅、完全本地处理）。支持直接编辑 PDF 原文与段落、查找替换文字、批注高亮、签名与表单填写、双版本并排对比标出改动、不可逆彻底涂黑脱敏（直接移除底层文字与图像流）、扫描件本地 OCR 识别与导出可搜索 PDF、合并/拆分/重排页面，以及导出为 Word、Excel、PowerPoint、Markdown、HTML、EPUB 等格式，并支持读写 EPUB 与 DjVu。
- 支持系统：仅 Windows 10 / Windows 11（64 位）。
- **注意：** 这款软件目前仅支持 Windows 10 及以上系统。如果用户是 macOS 或 Linux，请如实说明不支持，不要尝试安装，并可推荐清单中支持对应系统的 `PdfCraft`、`PDFsam` 或 `Stirling-PDF`。

## 下载渠道（按优先级）

1. GitHub Releases（推荐）：https://github.com/SteveTheKiller/KillerPDF/releases/latest
2. 官网下载页：https://killerpdf.net
3. 包管理器安装：
   - WinGet：`winget install SteveTheKiller.KillerPDF`
   - Chocolatey：`choco install killerpdf`

以 Releases 最新版 `v1.9.11` 为例，主要安装包如下：

| 类型 | 参考文件名 | 说明 |
|---|---|---|
| 安装版（推荐） | `KillerPDF.exe` | 标准 Windows 安装程序，支持右键菜单及资源管理器预览 |
| 绿色便携版 | `KillerPDF-Portable.exe` | 免安装单文件便携版，双击即可运行 |
| 校验文件 | `SHA256SUMS.txt` | 官方 SHA-256 校验值文件 |

## 安装步骤

1. **下载与校验**：从 GitHub Releases 或官网下载 `KillerPDF.exe`（或绿色便携版 `KillerPDF-Portable.exe`），下载后对照 `SHA256SUMS.txt` 核对 SHA-256 校验值一致。
2. **安装或运行**：
   - 使用安装版时，运行 `KillerPDF.exe` 按向导完成安装（或执行 `winget install SteveTheKiller.KillerPDF`）。
   - 使用便携版时，直接将 `KillerPDF-Portable.exe` 放到常用工具目录双击启动即可。
3. **可选中文界面与 OCR 模型**：打开后可在右下角语言图标（Language）切换为简体中文界面；如需扫描件 OCR 功能，可在软件内 OCR 菜单的 Language 中按需下载对应语言模型。

## 验证方法

1. 打开 KillerPDF 主界面，确认软件版本显示正常且可正常打开一份本地 PDF 文件。
2. 在界面顶部工具栏确认 `Text`（正文编辑）、`Compare PDFs`（文档对比）、`Redact`（涂黑脱敏）、`OCR` 等核心按钮均可正常点选使用。

## 常见问题

- **Windows 提示“Windows 已保护你的电脑”（SmartScreen 未签名警告）**：核对安装包来自 `SteveTheKiller/KillerPDF` 官方 Releases 且 SHA-256 与 `SHA256SUMS.txt` 一致后，先向用户说明原因，再点击「更多信息 → 仍要运行」。
- **扫描版 PDF 无法直接改字或复制**：扫描件整页为图片，需先在顶部工具栏点 `OCR` 将扫描件识别为可编辑/可搜索文本后再处理。
