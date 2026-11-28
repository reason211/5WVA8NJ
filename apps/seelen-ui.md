# Seelen UI

- 项目主页：https://github.com/eythaann/Seelen-UI（AGPL-3.0 许可）
- 官网：https://seelen.io/apps/seelen-ui
- 作用：为 Windows 10 / 11 打造的开源全套桌面美化与平铺窗口环境。把原生任务栏替换为可深度定制的灵动顶栏与居中 Dock，支持按壁纸自动提取主题配色、自动平铺分屏管理窗口、悬浮媒体播放器控制、桌面时钟/状态小组件与键盘快捷启动器；带数字签名且不破坏系统文件，退出即可恢复原生桌面。
- 支持系统：Windows 10 / 11（x64 / ARM64，需系统已带 Edge 与 WebView2 运行环境）

## 下载渠道（按优先级）

1. Microsoft Store（微软商店，推荐）：https://www.microsoft.com/store/productId/9P67C2D4T9FB
   - 微软商店直接下载带数字签名的版本并自动更新。
2. 包管理器（WinGet）：
   - `winget install --id Seelen.SeelenUI`
3. GitHub Releases（最新完整签名包）：https://github.com/eythaann/Seelen-UI/releases/latest
   - 64 位安装版：`Seelen.UI_*_x64-setup.exe` 或 `.Msix`；ARM64 版对应 `arm64`。

## 安装步骤

- **Windows：**
  1. 优先运行 `winget install --id Seelen.SeelenUI` 或从微软商店安装（如偏好 GitHub 最新版可下载官方带签名的 `Seelen.UI_*_x64-setup.exe`）。
  2. 安装完成后从开始菜单启动 `Seelen UI`，首次进入设置向导可选择简体中文界面（支持 70+ 种语言），并按需开关顶部工具栏（Fancy Toolbar）、底部 Dock、平铺窗口管理（Tiling Window Manager）与桌面小组件。
- **还原方法：**
  - 不修改系统原生外壳文件，退出 Seelen UI 或在系统“应用和功能”卸载后，Windows 原生任务栏即立刻恢复。

## 验证方法

- 启动 Seelen UI 后，原生任务栏自动隐藏，屏幕顶部出现带时间/媒体状态的灵动顶栏、底部出现居中 Dock 栏，且打开多个窗口时可按预设布局自动平铺，即表示安装与运行正常。

## 常见问题

- **首次启动白屏或黑屏：** 按官方文档提示，确认系统已更新到最新 Windows Update 并带有 Microsoft Edge / WebView2 运行时，重启电脑后再打开即可。
- **不想用某些模块怎么办：** 打开 Seelen UI Settings 面板，每个模块（Toolbar、Dock、Window Manager、Wallpaper Manager）均可单独开关或恢复默认配置。
