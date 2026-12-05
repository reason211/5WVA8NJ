# Deskreen

- 项目主页：https://github.com/pavlobu/deskreen（AGPL-3.0 开源），官网：https://deskreen.com
- 作用：把同一局域网内任何带有浏览器的手机、平板、旧电脑或智能电视变成电脑的第二块无线屏幕。接收端无需安装任何客户端软件，扫码或输入局域网地址即可连入；支持投射整个屏幕或仅投射单个软件窗口保护隐私，连接需电脑端核对设备 IP 后点击允许，并内置 6 档画质无断连切换与自动画质优化，界面自带简体中文。
- 支持系统：Windows（x64 / ARM64 / x86 安装包）、macOS（Apple Silicon / Intel DMG）、Linux（AppImage / `.deb` / `.rpm`）

## 下载渠道（按优先级）

1. GitHub Releases（推荐）：https://github.com/pavlobu/deskreen/releases/latest
   - Windows 64 位安装版：`deskreen-ce-<版本>-x64.exe`（或 `.msi`）；ARM64：`deskreen-ce-<版本>-arm64.exe`
   - macOS（Apple Silicon / Intel）：`deskreen-ce-<版本>-arm64.dmg` / `deskreen-ce-<版本>-x64.dmg`
   - Linux：`deskreen-ce_<版本>_amd64.deb` / `deskreen-ce-<版本>-x86_64.AppImage` / `.rpm`
2. 官网下载页：https://deskreen.com/download

## 安装步骤

- **Windows：** 下载 `deskreen-ce-*-x64.exe`，双击运行安装向导按提示完成安装即可（若弹出 SmartScreen 未知发布者提示，确认来自上述官方渠道后点击「更多信息 → 仍要运行」，执行前先告知用户）。
- **macOS：** 打开对应芯片架构的 `.dmg` 镜像，将 `Deskreen CE.app` 拖入「应用程序」目录后启动（首次运行若提示开发者验证，前往「系统设置 → 隐私与安全性」点击允许打开，并在需要共享屏幕时授权「屏幕录制」权限）。
- **Linux：** Ubuntu/Debian 可执行 `sudo apt install ./deskreen-ce_*_amd64.deb`，或直接赋予 `.AppImage` 可执行权限后运行（执行安装命令前先向用户确认）。

## 验证方法

- 打开 `Deskreen CE`，确认主界面正常弹出二维码与局域网访问地址（形如 `http://192.168.x.x:3131/...`）。
- 用同一 Wi-Fi 下的手机或平板浏览器扫描二维码（或输入该地址），在电脑端弹窗确认 IP 无误后点击「允许」，选择单个应用窗口或整个屏幕，确认浏览器内能实时看到电脑画面。

## 常见问题

- **没有 Wi-Fi 时怎么用：** 可用手机开启个人热点让电脑连入，再扫二维码或输入界面显示的局域网地址直连，同样只在本地局域网内传输，不消耗移动蜂窝流量。
- **需要把手机/平板当独立扩展屏而非镜像屏：** 本工具将系统识别到的显示器输出投送到浏览器；若电脑未接第二块显示器，可在电脑端插上虚拟显示器欺骗器（HDMI/DP Dummy Plug）或安装对应系统的虚拟显示器驱动后再启动 Deskreen，在「整个屏幕」步骤选择 `Screen 2` 即可拖入独立窗口。
- **使用说明边界：** 社区开源版（Deskreen CE）一次支持连接一台观看设备，仅传输画面不传输声音，也不支持在手机平板端反向触控电脑操作。
