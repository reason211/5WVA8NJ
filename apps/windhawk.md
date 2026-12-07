# Windhawk

- 项目主页：https://github.com/ramensoftware/windhawk（GPL-3.0 许可）
- 作用：Windows 任务栏、开始菜单、文件资源管理器随心定制；社区模组商店一键开关，源码公开可查。
- 支持系统：Windows 10（64位）、Windows 11
- **注意：** 这款软件仅支持 Windows，不支持 macOS。用户是 Mac 时，如实说明并推荐清单里支持 Mac 的软件，不要尝试安装。

## 下载渠道（按优先级）

1. 官网：https://windhawk.net
2. GitHub Releases：https://github.com/ramensoftware/windhawk/releases/latest
3. 命令行：`winget install --id RamenSoftware.Windhawk`

按需求选择文件（以 Releases 页面最新版为准，例如 v1.7.3）：

| 类型 | 参考文件名 |
|---|---|
| 在线安装版 | `windhawk_setup.exe` |
| 离线安装版（内置编译环境，安装时也可提取绿色便携版） | `windhawk_setup_offline.exe` |

## 安装步骤

- Windows 安装版：运行 `windhawk_setup.exe` 或 `windhawk_setup_offline.exe`，按向导完成安装。
- Windows 便携版：在安装向导中选择提取便携版（Portable）到指定目录，解压后直接打开主程序即可。
- 命令行安装：在终端执行 `winget install --id RamenSoftware.Windhawk`。

## 验证方法

- Windhawk 能正常打开主界面，并可切换到简体中文、浏览社区模组。

## 常见问题

- **Windows 提示“Windows 已保护你的电脑”：** 确认文件来自上述官方渠道后，点「更多信息 → 仍要运行」。执行前先向用户说明原因。
- **需要还原默认界面：** 在 Windhawk 主界面直接关闭对应模组开关，或卸载退出即可恢复。
