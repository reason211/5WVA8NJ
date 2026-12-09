# Kando

- 项目主页：https://github.com/kando-menu/kando （MIT 开源许可）
- 官网与文档：https://kando.menu
- 作用：跨平台高颜值圆形轮盘快捷菜单。按下全局快捷键在鼠标指针处呼出游戏武器轮盘般的环形菜单，支持按住拖动或画折线盲划连招（Marking / Turbo 模式）、按当前前台软件/窗口标题/屏幕区域自动切换专属菜单、15 种动作积木拼接的多步工作流（Workflow）、内置 5 套轮盘主题与 528 条简体中文界面，支持鼠标、触控笔、触屏与游戏手柄。
- 支持系统：Windows（含绿色便携压缩包） / macOS / Linux

## 下载与安装渠道（按优先级）

1. GitHub Releases（推荐）：https://github.com/kando-menu/kando/releases/latest
2. 官方网站：https://kando.menu

按系统选择安装包（以当前最新 `v3.0.1` Releases 页面 16 个资产为例）：
- **Windows**：安装版 `Kando-3.0.1.Setup-x64.exe`（或 arm64），或免安装绿色便携版 `Kando-win32-x64-3.0.1.zip` 解压即用。
- **macOS**：`Kando-3.0.1-arm64.dmg`（Apple Silicon）或 `Kando-3.0.1-x64.dmg`（Intel），打开后拖入「应用程序」。
- **Linux**：提供 `.AppImage`、`.deb`、`.rpm` 与 `.zip` 便携压缩包。

## 安装步骤

- **Windows（安装版）**：双击运行 `Setup-x64.exe` 按向导安装；若选绿色便携版，将 `.zip` 解压到英文目录后双击 `Kando.exe` 即可运行。
- **macOS**：双击 `.dmg` 将 Kando 拖入「应用程序」；首次启动如提示需要权限，进入「系统设置 → 隐私与安全性 → 辅助功能」勾选允许 Kando，以便在全局软件里监听快捷键与模拟按键。
- **Linux**：`.deb` 包可用 `sudo apt install ./kando_*.deb` 安装，或赋予 `.AppImage` 可执行权限（`chmod +x Kando-*.AppImage`）后直接运行。

## 验证方法

- 启动 Kando 后，在任意桌面或软件窗口按下默认示例快捷键（多数平台为 `Ctrl + 空格`），光标周围应立即弹出樱花示例轮盘菜单。
- 向某个方向滑出并拐弯或点击扇区，能正常展开子菜单或执行动作；右键点击托盘图标可打开可视化菜单编辑器，在右侧「Menu Conditions」中可按软件或窗口标题绑定同一快捷键自动切换不同轮盘。

## 常见问题

- **Windows 弹出 SmartScreen 提示未识别的应用**：确认文件来自官方 Releases，点击「更多信息 → 仍要运行」即可。
- **macOS 无法呼出轮盘或触发快捷键动作失败**：在「系统设置 → 隐私与安全性 → 辅助功能」中确认已勾选 Kando，并避免与其他全局启动器占用同一组快捷键。
- **怎么给不同软件设置同一个快捷键自动切盘**：打开编辑器新建菜单，绑定同一组快捷键（如 `Control+Space`），在右侧勾选「Limit to Specific Apps」或「Limit to Specific Window Titles」选择目标应用即可。
