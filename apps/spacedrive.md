# Spacedrive

- 项目主页：https://github.com/spacedriveapp/spacedrive（Apache-2.0 许可）
- 作用：Rust 编写的跨平台开源文件管理器与跨设备数字图书馆。把多台电脑、移动硬盘和网盘里的文件统一建库索引，支持极速全文搜索、空格一键预览文档图片视频、照片分类打标签、重复文件安全查重留一份、空间大小气泡分析与批量重命名。
- 支持系统：Windows 10 / 11（64 位）；macOS（Apple Silicon 与 Intel）；Linux（`.deb` / `.tar.xz`）。

## 下载渠道（按优先级）

1. GitHub Releases：https://github.com/spacedriveapp/spacedrive/releases/latest
2. 官网：https://spacedrive.com

## 安装步骤

- Windows：下载 `Spacedrive-windows-x86_64.msi`，双击运行按提示完成安装。
- macOS：Apple Silicon 芯片下载 `Spacedrive-darwin-aarch64.dmg`，Intel 芯片下载 `Spacedrive-darwin-x86_64.dmg`，打开后将 `Spacedrive` 拖入「应用程序」。
- Linux：下载 `Spacedrive-linux-x86_64.deb` 使用包管理器安装，或解压 `.tar.xz` 后运行。

## 验证方法

- 打开 `Spacedrive` 能正常进入主界面，新建或选择本地文件库后，可浏览目录并按空格键预览文件。

## 常见问题

- **Windows 提示“Windows 已保护你的电脑”：** 确认安装包来自上面的官方渠道后，点「更多信息 → 仍要运行」。执行前先告诉用户原因。
- **macOS 提示无法验证开发者：** 到「系统设置 → 隐私与安全性」点击「仍要打开」。执行前先告诉用户原因。
- **重复文件清理提示：** 使用重复文件清理功能时，建议先预览并核对保留项后再确认删除。
