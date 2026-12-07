# Zettlr

- 项目主页：https://github.com/Zettlr/Zettlr（GPL-3.0 许可）
- 作用：面向学术写作与长文排版的跨平台 Markdown 编辑器，无缝对接 Zotero/CSL 文献引用，支持实时公式与多栏分屏，可直接导出 Word、PDF、LaTeX 等多种格式。
- 支持系统：Windows、macOS（Apple Silicon / Intel）、Linux

## 下载渠道（按优先级）

1. 官网：https://www.zettlr.com/download
2. GitHub Releases：https://github.com/Zettlr/Zettlr/releases/latest

按系统选择安装包（以 Releases 最新版为准，例如 v4.11.0）：

| 系统 | 参考文件名 |
|---|---|
| Windows | `Zettlr-4.11.0-x64.exe` |
| macOS (M 系列芯片) | `Zettlr-4.11.0-arm64.dmg` |
| macOS (Intel) | `Zettlr-4.11.0-x64.dmg` |
| Linux | `Zettlr-4.11.0-amd64.deb` / `Zettlr-4.11.0-x86_64.AppImage` / `Zettlr-4.11.0-x86_64.rpm` |

## 安装步骤

- Windows：双击运行 `.exe` 安装包，按向导安装完成后打开即可。
- macOS：打开 `.dmg`，将 `Zettlr.app` 拖入「应用程序」后启动。
- Linux：使用 `dpkg -i` 安装 `.deb`，或赋予 `.AppImage` 可执行权限后直接运行。

## 验证方法

- 打开 Zettlr 主界面，可在菜单栏或设置中切换简体中文界面，并打开示例文档测试 Markdown 编辑与实时预览。

## 常见问题

- **Windows 提示“Windows 已保护你的电脑”：** 确认安装包来自上述官方渠道后，点击「更多信息 → 仍要运行」。执行前先向用户说明原因。
- **macOS 提示无法验证开发者：** 到「系统设置 → 隐私与安全性」点击「仍要打开」。执行前先向用户说明原因。
- **需要一键导出 Word / PDF：** 如需启用完整格式转换，可按官方提示安装 Pandoc（及 LaTeX 发行版用于 TeX PDF 排版）。
