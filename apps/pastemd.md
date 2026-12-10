# PasteMD

- 项目主页：https://github.com/RICHQAQ/PasteMD（AGPL-3.0 许可）
- 官网文档：https://pastemd.richqaq.cn/
- 作用：从 DeepSeek、ChatGPT、豆包等网页复制回答或 Markdown 后，按一次快捷键（默认 `Ctrl+Shift+B`）就能自动转换格式和数学公式，直接插进 Word、WPS 或 Excel 光标位置，还支持给语雀、Overleaf、QQ 等应用按窗口匹配专属粘贴方式，不用手动删 `###`、`*` 号或重打公式。
- 支持系统：Windows 10 / 11（提供自带 Pandoc 的一体化安装包）、macOS（Apple Silicon / Intel）

## 下载渠道（按优先级）

1. GitHub Releases：https://github.com/RICHQAQ/PasteMD/releases/latest
2. 官网下载与说明：https://pastemd.richqaq.cn/

按系统选择安装包（以 Releases 最新版为准，例如 `v0.1.7.4`）：

| 系统 | 参考文件名 | 说明 |
|---|---|---|
| Windows | `PasteMD_pandoc-Setup_v0.1.7.4.exe` | 自带 Pandoc 一体化安装程序，不用额外装环境 |
| macOS | `PasteMD-0.1.7.4.dmg` | 桌面安装包 |

## 安装步骤

- **Windows**：下载 `PasteMD_pandoc-Setup_v0.1.7.4.exe`，双击按安装向导完成，启动后程序常驻右下角系统托盘。
- **macOS**：打开 `PasteMD-0.1.7.4.dmg`，将 `PasteMD.app` 拖进「应用程序」；如使用自建/未内置 Pandoc 环境，可在配置里指定本地 Pandoc 路径（`brew install pandoc`），首次启动按系统弹窗授予辅助功能、输入监控与自动化权限。

## 验证方法

1. 打开 Word、WPS 文字或 Excel，点击正文任意空白位置。
2. 从 DeepSeek 或 ChatGPT 复制一段带加粗、数学公式或表格的回答。
3. 按下默认全局热键 `Ctrl+Shift+B`，确认托盘弹出成功提示，且内容直接以规范格式、原生公式或分格表格的形式插进文档。

## 常见问题

- **macOS 下 WPS 文字的公式显示成 `$ ... $` 原文：** 这是 macOS 版 WPS 接口差异导致的，可按官网 macOS 文档配置公式处理，或改用 Microsoft Word 获得与 Windows 一致的原生公式体验。
- **豆包网页版无法直接复制含公式的富文本：** 先点浏览器地址栏左侧图标，允许读取剪贴板权限。
- **快捷键与其他软件冲突：** 右键托盘图标 →「设置热键」，录制自己顺手的组合键后自动即时生效；配置文件 `config.json` 也可在托盘菜单中一键打开修改并重载。
- **Windows 提示未知发布者或拦截：** 确认安装包来自 GitHub Releases 官方页面后选择「更多信息 → 仍要运行」；执行前先向用户说明原因。
