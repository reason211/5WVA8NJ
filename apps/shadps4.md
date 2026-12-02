# shadPS4

- 项目主页：https://github.com/shadps4-emu/shadPS4（GPL-2.0 开源许可）
- 官网：https://shadps4.net/
- 图形启动器仓库：https://github.com/shadps4-emu/shadps4-qtlauncher
- 游戏兼容列表：https://github.com/shadps4-compatibility/shadps4-game-compatibility
- 作用：跨平台开源 PlayStation 4 模拟器（C++23 + Vulkan），支持在普通电脑上运行自备的 PS4 独占游戏备份与自制程序，支持全屏、F10 帧率显示及 Xbox / DualShock 手柄即插即用。
- 支持系统：Windows（x64）、Linux、macOS（需 macOS 26.0 及以上，不支持 Intel Mac）。

## 官方安装步骤

1. 前往官方图形启动器发布页（普通用户首选，含桌面界面）：
   https://github.com/shadps4-emu/shadps4-qtlauncher/releases
   （纯命令行核心可前往主仓库发布页：https://github.com/shadps4-emu/shadPS4/releases/latest ）
2. 根据系统选择对应压缩包下载（Windows 选 `win64-qt`、Linux 选 `linux-qt`、Apple Silicon Mac 选 `macos-qt`），解压到非系统受保护目录。
3. 启动 QtLauncher，在设置中选择或添加你自己的合法 PS4 游戏备份目录即可识别与启动。

## 验证方法

- 打开解压后的 `shadPS4QtLauncher` 程序（或命令行执行 `shadPS4 --help`），能正常弹出图形主界面或打印参数列表即安装成功。运行具体游戏前请先在官方兼容仓库查询该游戏当前支持状态，并在运行时按 `F10` 查看帧率统计。

## 常见问题

- **项目本身是否带游戏：** 不带任何游戏文件与系统固件，请只运行自己拥有正版光盘或数字授权的个人备份。
- **主仓库和 QtLauncher 选哪个：** README 明确提示普通玩家请优先下载 `shadps4-qtlauncher`，主仓库压缩包为纯核心命令行程序，不含桌面图形管理界面。
- **macOS 提示系统版本不够：** 官方 README 注明 macOS 端需 macOS 26.0 及以上且仅支持 Apple Silicon 芯片。
