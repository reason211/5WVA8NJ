# Vibe

- 项目主页：https://github.com/thewh1teagle/vibe（MIT 许可），官网：https://thewh1teagle.github.io/vibe/
- 作用：完全离线、开源免费的音视频转文字与字幕工具。拖入录音、网课视频或本地文件夹，内置 Silero VAD 过滤静音后交由本地 Whisper、Parakeet、Nemotron 等模型识别，实时生成带时间轴的逐句文稿，支持批量队列、多语言自动检测、区分说话人，并导出 SRT、VTT、TXT、HTML、PDF、JSON、DOCX 等格式，全程不上传数据到云端。
- 支持系统：Windows（x64 安装包）、macOS（Apple Silicon / Intel DMG）、Linux（`.deb` / `.rpm`）

## 下载渠道（按优先级）

1. GitHub Releases（推荐）：https://github.com/thewh1teagle/vibe/releases/latest
   - Windows 64 位安装版：`vibe_<版本>_x64-setup.exe`
   - macOS（Apple Silicon / Intel）：`vibe_<版本>_aarch64.dmg` / `vibe_<版本>_x64.dmg`
   - Linux：`vibe_<版本>_amd64.deb` / `vibe_<版本>_arm64.deb` / `.rpm`
2. 官网下载页：https://thewh1teagle.github.io/vibe/

## 安装步骤

- **Windows：** 下载 `vibe_*_x64-setup.exe`，双击按向导安装即可（如系统弹出未签名提示，确认来自上述官方渠道后点「更多信息 → 仍要运行」，执行前先告知用户）。
- **macOS：** 打开对应芯片架构的 `.dmg` 镜像，将 `Vibe.app` 拖入「应用程序」目录后启动（首次打开若系统提示，请在「系统设置 → 隐私与安全性」中点击允许打开）。
- **Linux：** Ubuntu/Debian 执行 `sudo apt install ./vibe_*_amd64.deb`（执行前先向用户确认安装命令）。

## 验证方法

- 打开 Vibe 主界面，首次使用按引导选择并下载一个本地离线语音模型（如 `ggml-medium.bin` 或 `ggml-small.bin`），随后拖入一段本地音频或视频文件，确认能够正常开始识别并实时显示带时间轴的文字与导出格式菜单。

## 常见问题

- **首次转写需要下载模型文件：** 软件本身不含大模型权重，首次打开在设置或引导页下载所需的离线模型后即可断网使用。
- **使用录音或识别系统声音：** 如需录制麦克风或系统播放声音转写，按系统提示授权「麦克风」或「屏幕与系统音频录制」权限即可。
