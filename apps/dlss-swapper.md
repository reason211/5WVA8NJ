# DLSS Swapper

- 项目主页：https://github.com/beeradmoore/dlss-swapper（GPL-3.0 开源许可）
- 发布页（安装包下载）：https://github.com/beeradmoore/dlss-swapper/releases/latest
- 作用：无需重新下载或等待游戏官方更新，即可安全下载、管理与切换游戏中的 **DLSS**（含帧生成、光线重建）、**FSR 3.1**（DX12 / Vulkan）和 **XeSS**（含帧生成、XeLL）动态库版本，支持批量多游戏一键更新、自动备份原文件（`.dlsss`）与一键还原；自动扫描 Steam、Epic Games、GOG、Ubisoft Connect、Xbox App、Battle.net、EA App 七大游戏库，也支持手动添加本地游戏，内置简体中文（`zh-CN`）。
- 支持系统：Windows 10 64-bit（20H1，Build 19041）及 Windows 11。

## 官方安装步骤

1. 打开官方最新发布页下载对应安装包（或使用包管理器）：
   https://github.com/beeradmoore/dlss-swapper/releases/latest
   - **安装版**：下载 `DLSS.Swapper-*-installer.exe`（例如 `DLSS.Swapper-1.2.7.0-installer.exe`）双击按向导安装。
   - **绿色便携版**：下载 `DLSS.Swapper-*-portable.zip`（例如 `DLSS.Swapper-1.2.7.0-portable.zip`），解压到任意英文路径文件夹后直接运行 `DLSS Swapper.exe`（数据保存在同级 `StoredData\` 目录）。
   - **WinGet 一键安装**（Windows 终端执行）：
     `winget install --id=beeradmoore.dlss-swapper -e`
2. 首次打开软件后，在左侧「库 / Library」页按需下载所需的 DLSS / FSR / XeSS 官方版本；回到「游戏 / Games」页点击对应游戏卡片，即可选择新版 DLL 替换或随时点击重置还原。

## 验证方法

- 启动 **DLSS Swapper**，在「游戏」页面能自动扫描出电脑里已安装的 Steam / Epic / GOG / Xbox 等游戏卡片并显示当前 DLL 版本；在软件设置中可将界面语言切换为简体中文（`zh-CN`），点击任意已支持超分技术的游戏卡片能弹出版本列表与重置按钮即安装成功。

## 常见问题

- **能给本来不支持 DLSS 的老游戏强行加上 DLSS 吗：** 不能。软件只能在游戏本身已经包含对应 DLL 文件的前提下，将其升级或回退到其他官方版本。
- **更换后游戏进不去或效果不如原版怎么办：** 每次替换前，程序都会把游戏目录里的原始 DLL 自动备份成 `.dlsss` 后缀文件；直接在对应游戏卡片里点击重置，即可瞬间还原为原版文件。
- **下载的 DLL 安全吗：** 每次替换前，程序默认核对清单里的 MD5 哈希，并调用系统签名校验确认文件带有官方数字签名，默认阻止未受信任的文件替换。
