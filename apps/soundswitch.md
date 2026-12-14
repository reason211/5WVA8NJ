# SoundSwitch

- 项目主页：https://github.com/Belphemur/SoundSwitch（GPL-3.0 开源许可）
- 官网：https://soundswitch.aaflalo.me/
- 作用：Windows 免费开源音频设备切换与规则工具，按下全局快捷键即可一键切换耳机与音箱（可同步切换默认语音通信设备），支持打开指定软件自动切到对应耳机并在退出后自动还原原音量与设备、给单个软件单独指定音频输出与输入设备、一键静音全部麦克风并显示屏幕常驻防漏音横幅，原生内置简体中文。
- 支持系统：Windows 10 / Windows 11（x64 / ARM64，开箱即用，无需额外运行环境）

## 下载渠道（按优先级）

1. **官网下载**：https://soundswitch.aaflalo.me/
2. **GitHub Releases（安装版与便携版）**：https://github.com/Belphemur/SoundSwitch/releases/latest
3. **winget 命令行安装**：`winget install --id AntoineAflalo.SoundSwitch -e`

参考官方发行版（以 Releases 最新版为准，例如 `v7.5.0`）：

| 版本 | 文件名 | 适用场景 |
|---|---|---|
| x64 安装包（推荐） | `SoundSwitch_v7.5.0.0_Release_Installer.exe` | 绝大多数 Windows 10/11 电脑一键安装 |
| ARM64 安装包 | `SoundSwitch_v7.5.0.0_Release_Installer_arm64.exe` | Windows ARM 设备安装 |
| 免安装便携版 | `SoundSwitch-v7.5.0.zip` | 解压到固定目录直接运行 `SoundSwitch.exe` |

## 安装步骤

- **安装版**：从官网或 GitHub Releases 下载安装包并运行，按向导完成安装后即可常驻系统托盘（执行前说明来源并请用户确认安装）。
- **命令行一键安装**：在终端运行 `winget install --id AntoineAflalo.SoundSwitch -e`，按提示完成安装。
- **便携版**：下载 `SoundSwitch-v7.5.0.zip` 解压到本地固定目录，双击 `SoundSwitch.exe` 启动，可在设置 → 通用（General）中将语言设为「简体中文」。

## 验证方法

1. 启动 SoundSwitch，右键点击系统托盘图标进入「设置」，在「播放（Playback）」标签页勾选要切换的耳机与音箱设备。
2. 按下默认快捷键 `Ctrl+Alt+F11`（或双击托盘图标），观察屏幕悬浮横幅或托盘提示确认当前播放设备已成功切换；按下 `Ctrl+Alt+M` 确认麦克风静音状态与横幅正常切换。

## 常见问题

- **切换耳机后游戏语音或连麦软件还是走音箱：** 打开设置 →「通用（General）」，确认已勾选「同时切换默认通信设备（Switch Default Communication Device）」。
- **只想让特定软件走耳机、其他软件继续走音箱怎么办：** 打开设置 →「应用规则（App Rules）」点击新增，选择目标程序并单独指定其播放/录音设备即可。
- **Windows 弹出未知发布者保护提示：** 确认文件来自上述官网或 GitHub Releases 后，点击「更多信息 → 仍要运行」，执行前先告诉用户原因。
