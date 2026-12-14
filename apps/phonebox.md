# PhoneBox

- 项目主页：https://github.com/ersinkoc/phonebox（MIT 许可）
- 作用：把旧安卓手机（或浏览器设备）变成电脑的专属桌面触控副屏控制台。内置 163 个小组件、34 套预设模板、12×6 网格布局，可实时监控 CPU/GPU/内存/网络速率，控制音乐媒体播放、软件音量、OBS 与桌面快捷操作，并支持查看本地 AI 编程会话与进度，支持 USB（`adb reverse`）或局域网 Wi-Fi 直连，无需 Root、无需账号、无需云端服务器。
- 支持系统：Windows 10/11（x64/ARM64）、macOS（Apple Silicon / Intel）、Linux（x64/ARM64）桌面端；Android 5.0+ 客户端，也支持开启浏览器面板在任意平板或浏览器打开。

## 下载渠道（按优先级）

1. GitHub Releases：https://github.com/ersinkoc/phonebox/releases/latest
2. 官方一键安装脚本（从 GitHub Releases 下载并校验 SHA-256）：
   - Windows PowerShell：`irm https://raw.githubusercontent.com/ersinkoc/phonebox/main/setup.ps1 | iex`
   - macOS / Linux：`curl -fsSL https://raw.githubusercontent.com/ersinkoc/phonebox/main/setup.sh | bash`
3. Scoop（Windows）：`scoop bucket add phonebox https://github.com/ersinkoc/phonebox && scoop install main/adb phonebox/phonebox`

以 Releases 最新版 `v0.11.3` 为例，主要安装包如下：

| 平台 | 参考文件名 | 说明 |
|---|---|---|
| Windows 桌面端 | `PhoneBox-0.11.3-win-x64-setup.exe` 或 `PhoneBoxAgent-0.11.3-win-x64.zip` | 安装版或解压即用便携版 |
| macOS 桌面端 | `PhoneBox-0.11.3-osx-arm64.dmg` / `osx-x64.dmg` | Apple Silicon 与 Intel 版本 |
| Linux 桌面端 | `PhoneBoxAgent-0.11.3-linux-x64.zip` / `linux-arm64.zip` | 解压即用，支持 glibc 发行版 |
| 安卓手机端 | `PhoneBox-0.11.3.apk` | 支持 Android 5.0 及以上，无需 Root |

## 安装步骤

1. **电脑端安装**：根据操作系统从 GitHub Releases 下载对应桌面安装包（或执行官方安装脚本），运行后托盘启动后台 Agent，默认在浏览器打开 `http://127.0.0.1:8765` 配置页面。
2. **手机端连接（二选一）**：
   - **USB 有线直连**：手机开启「开发者选项 → USB 调试」后插上数据线并授权信任该电脑，在配置页「Settings → General → Phone connection」一键安装 `PhoneBox.apk` 或手动安装 APK，连接后自动拉起副屏面板。
   - **Wi-Fi 无线配对（无需开 USB 调试）**：在手机安装 `PhoneBox-0.11.3.apk`，在电脑配置页开启「General → Wi-Fi & Tailscale → Let the phone connect without the USB cable」并保存重启，选择「Pair a phone over Wi-Fi」用手机扫码配对即可。

## 验证方法

1. 在电脑浏览器访问 `http://127.0.0.1:8765` 确认进入 PhoneBox 配置与实时预览页面，在「Pages」里切换 Home / System / Control Deck 模板并选择简体中文界面。
2. 确认手机屏幕（或浏览器面板）已正常展示实时的 CPU/GPU 负载、系统时间与媒体控制卡片，点击音乐控制或快捷键按钮电脑端能即时响应。

## 常见问题

- **Windows SmartScreen 提示未签名警告**：核对安装包来自 `ersinkoc/phonebox` 官方 Releases 且 SHA-256 一致后，向用户说明再选择「更多信息 → 仍要运行」。
- **暂时没有闲置安卓手机**：在桌面配置页开启「Browser panel」模式，用旧 iPad、平板或任意设备浏览器访问局域网地址并添加到主屏幕即可体验面板。
