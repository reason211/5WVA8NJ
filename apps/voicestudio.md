# VoiceStudio

- 项目主页：https://github.com/debpalash/VoiceStudio（AGPL-3.0 开源许可）
- 官网：https://voicestudio.sh/
- 发布页（安装包下载）：https://github.com/debpalash/VoiceStudio/releases/latest
- 作用：完全本地运行的开源声音工作室（ElevenLabs 开源替代品），支持 646 种语言的声音克隆（建议 5–15 秒清晰参考人声）、文字描述捏声（含四川话等方言示例）、视频自动转写翻译与对齐配音、离线听写转写及批量有声书合成；内置 19 款语音合成引擎（默认 k2-fsa/OmniVoice，另有 CosyVoice 3、VoxCPM2、GPT-SoVITS、IndexTTS 2.5 等）与 12 款语音识别引擎，不用账号、不传云端，无独立显卡也可用纯 CPU 运行。
- 支持系统：Windows（x64 / ARM64）、macOS（Apple Silicon 13.3+ 本地原生 Metal MPS 加速；Intel Mac 仅作前端界面连接其他主机后端）、Linux（x64，支持 CUDA / Vulkan / CPU）、Android（APK）。

## 官方安装步骤

1. 打开官方最新发布页下载对应安装包：
   https://github.com/debpalash/VoiceStudio/releases/latest
   - Windows：下载 `VoiceStudio-*-win-x64.exe`（ARM 设备选 `win-arm64.exe`）双击安装。
   - macOS（Apple 芯片）：下载 `VoiceStudio-*-mac-arm64.dmg` 打开并拖入「应用程序」（首次打开若遇系统安全提示，按官方 macOS 指南右键 →「打开」一次放行）。
   - Linux：下载 `VoiceStudio-*-linux-x64.AppImage`（赋执行权限后运行）或 `.deb` 包安装。
   - 命令行快速安装脚本（macOS / Linux）：
     `curl -fsSL https://voicestudio.sh/install | sh`
2. 首次启动程序后，系统不会强行占用大量磁盘预下大模型；打开软件内的 **Settings → Models**（或 **Voice cloning** 页面提示），按需一键下载默认 OmniVoice 或其他本地语音模型即可开始使用。

## 验证方法

- 打开 VoiceStudio 桌面应用，能在左侧栏正常切换 **Voice cloning**、**Design**、**Dubbing** 等面板；可使用软件自带的 **Demo Voice** 试听或上传 5–15 秒清晰人声测试生成，在 **Settings → Performance** 中能正常识别当前设备的 GPU/MPS/CPU 信息即安装成功。

## 常见问题

- **商业授权与模型权重许可：** VoiceStudio 应用本体采用 AGPL-3.0 开源协议免费使用；但不同 AI 语音引擎对应模型权重各有独立授权协议（例如默认 OmniVoice 权重为 CC-BY-NC 非商用），可在软件 **Model Manager** 中直接查看每个模型旁的许可标签，商用前请确认对应模型授权，并仅在获得说话人授权的前提下使用声音克隆功能。
- **没有独立显卡能用吗：** 可以。官方文档说明无 GPU 时桌面端可完全依靠 CPU 运行，只是推理速度会比 CUDA / Apple Silicon Metal (MPS) / Vulkan GPU 慢一些。
- **官网提示的 VoiceStudio Pro / Cloud 是什么：** 官方为需要多机远程调度或免本地算力托管的用户提供了可选付费云端/Pro 版本；GitHub 开源桌面端全部本地核心功能完全免费且无需账号。
