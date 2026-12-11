# FluentCleaner

- 项目主页：https://github.com/builtbybel/FluentCleaner（MIT 开源许可）
- 官网：https://builtbybel.github.io/FluentCleaner/
- 作用：Windows 开源系统与软件垃圾清理工具，0 广告、0 遥测、没有 Pro 付费弹窗，内置 4,126 条 Winapp2 社区规则，0.3 秒加载完成；清理前可展开查看每一条要删的完整文件路径，系统更新残留与 `Windows.old` 直接调用 Windows 存储感知底层处理器核算到 KB；另提供系统微调（98 条可还原规则）、预装软件卸载与自定义规则实验室，支持简体中文界面和 `/AUTO` 静默定时清理。
- 支持系统：
  - 现代版（WinUI 3）：Windows 10 2004（Build 19041）及以上 / Windows 11（x64 / ARM64）
  - 经典版（Classic WinForms）：约 1 MB，仅需系统自带 .NET Framework 4.8，老电脑可直接运行

## 下载渠道（按优先级）

1. **Microsoft Store（最省心，自动更新）**：https://apps.microsoft.com/detail/9N7FRSWZ400T
2. **GitHub Releases（便携版，含完整 Windows 更新清理与 Classic 经典版）**：https://github.com/builtbybel/FluentCleaner/releases/latest
3. **winget 命令行安装（现代版）**：`winget install --id Builtbybel.FluentCleaner -e`

> 安全提醒：作者明确提示网上的第三方域名（如旧 `fluentcleaner.org`）均非官方，请只从上述官方仓库、Microsoft Store、官网或 winget 获取。

参考官方发行版（以 Releases 最新版为准，例如 `26.12.08`）：

| 版本 | 文件名 / 渠道 | 适用场景 |
|---|---|---|
| 现代便携版（WinUI 3） | `FluentCleaner-win-x64.zip`（约 6.4 MB） | 解压即用，包含全部功能与 Windows 更新清理 |
| 经典便携版（WinForms） | `FluentCleaner-Classic-net48.zip`（约 1 MB） | 老电脑、低配机或受限环境免装直接跑 |
| 微软商店版 | Microsoft Store (`9N7FRSWZ400T`) | 一键安装并自动更新（商店机制限制不含 Windows 更新清理） |

## 安装步骤

- **便携版（推荐，支持完整清理）**：下载 `FluentCleaner-win-x64.zip`（老电脑选 `FluentCleaner-Classic-net48.zip`），解压到本地固定文件夹，双击 `FluentCleaner.exe` 即可打开使用（可在设置中切换简体中文界面）。
- **命令行一键安装**：在终端运行 `winget install --id Builtbybel.FluentCleaner -e`，按提示完成安装。
- **商店一键安装**：打开微软商店搜索并安装 `FluentCleaner`（需清理 `Windows.old` 等系统级文件时，右键程序图标选「以管理员身份运行」）。

## 验证方法

1. 启动 FluentCleaner，确认主界面正常打开且左侧出现 `Windows`、`Microsoft Edge` 等清理分类。
2. 点击右下角 `Analyze`（分析）按钮，确认列表在数秒内扫描出可清理文件体积，且**不会自动删除任何文件**；点击任意条目，可在右侧看到具体的待删文件路径明细。
3. （可选）按需在设置中将界面语言切换为简体中文，并确认可正常开启自动规则更新或 `/AUTO` 静默模式（日志记录于 `%AppData%\FluentCleaner\auto.log`）。

## 常见问题

- **启动现代版提示缺少 Windows App SDK Runtime 或 Unknown Hard Error：** 官方说明便携版首次运行需安装一次微软官方的 Windows App SDK 2.0.1 x64 运行时，或者改用微软商店版（已内置运行库）及仅 1 MB 的 `Classic` 经典版。
- **清理 `Windows.old` 或系统更新残留时未显示条目：** 这类系统目录属于 TrustedInstaller 保护范围，必须右键 FluentCleaner 选择「以管理员身份运行」，`Winsys.ini` 才会调用系统底层处理器扫描；微软商店版受沙盒限制无法访问更新组件存储，需要该项请用 GitHub 便携 ZIP 版。
- **误删重要缓存怎么办：** FluentCleaner 默认只在点 `Analyze` 后列出明细，绝不未经确认自动删除；对不想清理的项目可右键添加排除（Exclusions），也可在清理前点击具体条目核对文件列表。
- **Windows 弹出未知发布者保护提示：** 确认压缩包来自官方 GitHub Releases 后，点击「更多信息 → 仍要运行」即可；执行前向用户说明原因。
