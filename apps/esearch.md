# eSearch

- 项目主页：https://github.com/xushengfeng/eSearch（GPL-3.0 许可）
- 官网文档：https://esearch-app.netlify.app/
- 作用：跨平台开源截屏与离线 OCR 工具，集成了框选截屏美化、离线 11 类文字脚本识别（基于 PaddleOCR）、横竖万向滚动长截屏、屏幕定时翻译贴图、桌面置顶透明贴图、以图搜图与鼠标自动运镜超级录屏。
- 支持系统：Windows 10 / 11（x64 / ARM64）、macOS（Apple Silicon / Intel）、Linux（x64 / ARM64）

## 下载渠道（按优先级）

1. GitHub Releases（推荐）：https://github.com/xushengfeng/eSearch/releases/latest
   - Windows 64 位安装版：`eSearch-*-win32-x64.exe`；便携版：`eSearch-*-win32-x64.zip`
   - macOS（Apple Silicon）：`eSearch-*-darwin-arm64.dmg`；Intel：`eSearch-*-darwin-x64.dmg`
   - Linux：`eSearch-*-linux-x64.AppImage` / `.deb` / `.rpm`
2. 包管理器：
   - Windows：`winget install esearch`
   - Arch Linux (AUR)：`e-search`

## 安装步骤

- **Windows：**
  1. 推荐下载 `eSearch-*-win32-x64.zip` 解压到固定目录（或运行 `.exe` 安装包），双击 `eSearch.exe` 即可驻留系统托盘。
  2. 部分精简系统若提示缺少运行库，按界面提示补装微软官方运行库即可。
- **macOS：**
  1. 下载对应芯片的 `.dmg` 打开，将 `eSearch.app` 拖入「应用程序」。
  2. 首次启动需在「系统设置 → 隐私与安全性」授予录屏与辅助功能权限（如遇未签名提示，征得用户同意后在隐私与安全性点「仍要打开」）。
- **首次使用配置：**
  1. 默认截屏快捷键为 `Alt + C`（可在设置里改成习惯的按键），框选文字后按回车即可用自带离线 PP-OCR 模型识别。
  2. 如需断网翻译，可在「设置 → 翻译」里下载火狐 Bergamot 离线翻译包，或添加百度/腾讯/大模型翻译接口。

## 验证方法

- 启动 eSearch 后按下 `Alt + C` 框选屏幕上的一段文字，点击 OCR 图标（或按回车），能正常打开识别编辑主页面并输出文字，即说明安装与离线 OCR 引擎工作正常。

## 常见问题

- **长截屏拼接提示“滚动过快”：** 尽量框选特征明显且宽度适中的页面区域，使用滚轮或方向键缓慢滚动，让软件逐帧对齐拼接。
- **屏幕翻译如何使用：** 框选需要翻译的外文视频字幕或游戏区域，点击屏幕翻译按钮，软件默认每 3 秒抓屏识别并把译文覆盖在原区域上。
