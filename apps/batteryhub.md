# BatteryHub

- 项目主页：https://github.com/krisgfx9/Wireless-Device-Battery-Monitor（GPL-3.0 许可）
- 作用：轻量级 Windows 无线外设电量托盘监控工具（原名 Wireless Battery），本体仅约 350 KB、内存占用约 2 MB。无需安装罗技 G HUB、雷蛇雷云、海盗船或赛睿等厂商全家桶驱动，就能在任务栏直接显示无线鼠标、耳机、键盘和游戏手柄的电量百分比，支持 20% 以下红字提醒、24 小时/7 天/30 天续航曲线、按应用独立调节音量、闲置蓝牙手柄 10–60 分钟自动断连省电，内置简体中文界面。
- 支持系统：Windows 10 / Windows 11（支持单用户免管理员权限安装，也提供解压即用的便携版 ZIP 与 Scoop 安装）

## 下载渠道（按优先级）

1. GitHub Releases：https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/releases/latest
2. Scoop（官方 Bucket）：`scoop bucket add batteryhub https://git.krisgfx.com/krisgfx/Wireless-Device-Battery-Monitor && scoop install batteryhub`

按需求选择版本（以 Releases 最新版 `v1.1.4` 为例）：

| 类型 | 参考文件名 | 说明 |
|---|---|---|
| 安装版 | `BatteryHub-Setup-1.1.4.exe` | 默认按当前用户安装，无需管理员权限，自动添加开机自启与卸载项 |
| 便携版 | `BatteryHub-1.1.4-portable.zip` | 解压即用，无需安装 |

## 安装步骤

1. **安装版**：从 GitHub Releases 下载并运行 `BatteryHub-Setup-1.1.4.exe`，默认选择当前用户安装（无需管理员权限）即可常驻系统托盘。
2. **便携版**：下载 `BatteryHub-1.1.4-portable.zip`，解压到本地固定文件夹（如 `D:\Tools\BatteryHub`），双击 `BatteryHub.exe` 运行。

## 验证方法

1. 启动后检查 Windows 任务栏通知区域旁是否出现外设图标与实时电量百分比（如鼠标、耳机、手柄）。
2. 右键点击托盘或电量数字，依次确认「Language → 简体中文」「App volumes...（应用音量）」「Battery history...（电量历史）」与「Disconnect idle Bluetooth controllers（闲置蓝牙手柄断开）」可正常打开配置。

## 常见问题

- **Windows SmartScreen 提示未签名警告：** 核对下载包来自 GitHub Releases 官方页后，点击「更多信息 → 仍要运行」；执行前先向用户说明。
- **部分未知小众 2.4G 设备未立即显示：** 可在右键菜单勾选实验性开关「Try to read unknown devices (experimental)」，或注意是否已开启厂商官方软件导致接收器通道占用，按 README 说明关闭冲突软件后刷新。
