# Sioyek

- 项目主页：https://github.com/ahrm/sioyek （GPL-3.0 开源许可）
- 官网：https://sioyek.info
- 作用：专为学术论文、技术手册与大部头教材打造的开源 PDF 阅读器。支持无超链接图表/公式/文献智能跳转（Smart Jump）、右键原地悬浮预览被引图表（Overview）、双屏联动传送门（Portals）、26 种字母颜色分类高亮与全局搜索、单键字母书签定位（Marks）及自定义快捷键。
- 支持系统：Windows（含绿色便携版） / macOS / Linux

## 下载与安装渠道（按优先级）

1. GitHub Releases（推荐）：https://github.com/ahrm/sioyek/releases/latest
2. 官网下载页：https://sioyek.info

按系统选择安装包：
- **Windows**：下载便携压缩包 `sioyek-release-windows-portable.zip` 或安装版 `sioyek-release-windows.zip`。
- **macOS**：下载 `sioyek-release-mac.zip`，或通过 Homebrew 运行 `brew install --cask sioyek`。
- **Linux**：下载 `sioyek-release-linux-portable.zip` / `sioyek-release-linux.zip`，也可使用 Flathub 安装。

## 安装步骤

- **Windows**：将 `sioyek-release-windows-portable.zip` 解压到英文目录后，直接双击 `sioyek.exe` 即可使用（便携版自带独立配置）。
- **macOS**：解压 `sioyek-release-mac.zip` 并将 `sioyek.app` 拖入「应用程序」；若系统提示“已损坏或无法打开”，打开终端执行 `xattr -dr com.apple.quarantine /Applications/sioyek.app` 后再打开（参见官方 README 常见问答）。
- **Linux**：解压便携包并赋予 `sioyek` 主程序可执行权限，或直接通过包管理器安装后运行。

## 验证方法

- 打开 Sioyek，拖入一份带多张图片与公式的 PDF 学术论文或厚教材。
- 鼠标右键点击正文中的“Figure X / 图 X”或参考文献编号，应能直接原地弹出悬浮预览框显示对应图表；按下对应字母键可设置局部/全局高亮或跳转标记，打开辅助窗口可开启双屏 Portal 联动。

## 常见问题

- **macOS 打开时提示“文件已损坏，无法打开”**：这是 macOS 隔离属性导致（官方 FAQ 已说明），运行 `xattr -dr com.apple.quarantine /Applications/sioyek.app` 即可正常启动。
- **如何自定义颜色和快捷键**：按软件说明编辑配置文件 `prefs_user.config` 与 `keys_user.config`，默认高亮已预置 `a`–`z` 共 26 种字母分类色彩。
