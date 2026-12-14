# rustyfiles

- 项目主页：https://github.com/gelenmedya/rustyfiles（MIT 许可）
- 作用：Rust 编写的高性能桌面文件管理器。支持多标签页、双窗格、压缩包当文件夹打开、按空格秒预览、局域网设备互传（Ferry），大文件夹与小文件批量复制不卡顿。
- 支持系统：Windows 11（x64 / ARM64）；macOS 26（Apple 芯片 / Intel，测试版）。

## 下载渠道（按优先级）

1. 官网：https://rustyfiles.com
2. GitHub Releases：https://github.com/gelenmedya/rustyfiles/releases/latest
3. SourceForge 镜像：https://sourceforge.net/projects/rustyfiles/

## 安装步骤

- Windows：从官网或 GitHub Releases 下载安装程序 `rustyfiles-win-Setup.exe`（或 ARM64 版 / 免安装便携版 `rustyfiles-win-Portable.zip`），运行后按提示完成安装，无需管理员权限。
- macOS：下载 `rustyfiles-mac.dmg`（或 `rustyfiles-mac-arm64.dmg`），打开后将 `rustyfiles` 拖入「应用程序」。

## 验证方法

- 打开 `rustyfiles` 能正常进入主界面并浏览本地文件夹；选中任意图片或文本文件按空格键可呼出预览。

## 常见问题

- **Windows 提示“Windows 已保护你的电脑”或杀软误报：** 因安装包尚未完成代码签名，部分版本可能触发 SmartScreen 或机器学习误报（每个官方 Release 页面末尾均附有 VirusTotal 扫描报告及 SHA-256）。确认文件来自上面的官方渠道且校验无误后，再决定是否点「更多信息 → 仍要运行」；执行前先告诉用户原因。
- **Ferry 局域网互传被防火墙拦截：** 首次开启「设置 → Ferry」时，Windows 防火墙可能弹出专用网络通信询问，请用户本人确认允许在专用网络中通信。
