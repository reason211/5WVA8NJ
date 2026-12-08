# Anx Reader

- 项目主页：https://github.com/Anxcye/anx-reader（MIT 许可）
- 作用：跨平台开源电子书阅读器，支持 EPUB / MOBI / AZW3 / FB2 / TXT / PDF 6 种格式、WebDAV 全端进度与笔记同步、划词与原文译文对照翻译、AI 总结与思维导图，以及多音色听书与阅读热力图统计。
- 支持系统：Windows、macOS、Android、iOS

## 下载渠道（按优先级）

1. GitHub Releases：https://github.com/Anxcye/anx-reader/releases/latest
2. Android F-Droid：https://f-droid.org/packages/com.anxcye.anx_reader
3. iOS / macOS App Store：https://apps.apple.com/app/anx-reader/id6743196413

按系统选择安装包（以 Releases 最新版为准，例如 v1.14.0）：

| 系统 | 参考文件名 |
|---|---|
| Windows | `Anx-Reader-windows-1.14.0.exe` / `Anx-Reader-windows-1.14.0.zip`（便携包） |
| macOS | `Anx-Reader-macos-1.14.0.dmg` / `Anx-Reader-macos-1.14.0.zip`（或 Mac App Store） |
| Android | `Anx-Reader-android-1.14.0-arm64-v8a.apk`（通用包 `Anx-Reader-android-1.14.0-universal.apk`） |
| iOS | App Store 安装（Releases 另有未签名包 `Anx-Reader-ios-1.14.0-unsigned.ipa`） |

## 安装步骤

- Windows：下载 `.exe` 安装向导完成安装，或下载 `.zip` 解压后直接运行主程序。
- macOS：打开 `.dmg` 将 `Anx Reader.app` 拖入「应用程序」文件夹后启动，或直接通过 Mac App Store 安装。
- Android：电脑下载 `.apk` 后传至手机点击安装（或直接在手机通过 F-Droid 安装）。
- iOS：直接引导用户在 iPhone/iPad 的 App Store 搜索并安装 `Anx Reader`。

## 验证方法

- 打开 Anx Reader 主界面，确认书架页面正常显示；打开一本测试电子书，检查正文排版、阅读设置栏、划词菜单以及「统计 / 笔记 / 设置」页面能正常打开。

## 常见问题

- **Windows 提示“Windows 已保护你的电脑”：** 确认安装包来自上述官方渠道后，点击「更多信息 → 仍要运行」。执行前先向用户说明原因。
- **macOS 提示无法验证开发者或已损坏：** 若从 GitHub Releases 下载未签名包且出现系统拦截，请告知用户到「系统设置 → 隐私与安全性」点击「仍要打开」（或改用 Mac App Store 官方版本）。
- **启用 AI 翻译与总结：** 软件内的 AI 对话、全文翻译与思维导图功能需要用户自行在「设置 → AI 设置」填入自己的大模型接口密钥（如 OpenAI、Claude、Gemini、DeepSeek 等）。
- **开启多设备同步：** 在「设置 → 同步」中配置自己的 WebDAV 服务器地址和账号即可同步书籍文件、阅读进度与划线笔记。
