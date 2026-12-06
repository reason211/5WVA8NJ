# PeaZip

- 项目主页：https://github.com/peazip/PeaZip（LGPL-3.0 开源），官网：https://peazip.github.io
- 作用：免费、无广告、无捆绑的跨平台文件压缩与归档管理器。由 Lazarus/FreePascal 编写前端并集成 7-Zip、Zstd、Brotli、PAQ/ZPAQ、PEA、UPX 等多个开源引擎，支持 200 多种格式解压/转换、分卷压缩、强加密及密码+密钥文件双因素防护、哈希校验、重复文件查找与导出命令行脚本。
- 支持系统：Windows（安装版 & 免安装便携版）、macOS（Apple Silicon `aarch64` / Intel `x86_64` DMG）、Linux（`.deb` / `.rpm` / 便携 `.tar.gz`）、BSD（便携 `.tar.gz`）

## 下载渠道（按优先级）

1. GitHub Releases（最新版官方安装包与便携包）：https://github.com/peazip/PeaZip/releases/latest
   - Windows 64 位安装版：`peazip-<版本>.WIN64.exe`
   - Windows 64 位免安装便携版：`peazip_portable-<版本>.WIN64.zip`
   - macOS Apple Silicon（M 系列芯片）：`peazip-<版本>.DARWIN.aarch64.dmg`
   - macOS Intel：`peazip-<版本>.DARWIN.x86_64.dmg`
   - Linux：Debian/Ubuntu 选 `peazip_<版本>.LINUX.Qt6-1_amd64.deb` 或 `GTK2` 版，便携版选 `peazip_portable-<版本>.LINUX.Qt6.x86_64.tar.gz`
2. 官网总览与下载页：https://peazip.github.io

## 安装步骤

- **Windows（推荐便携版或标准安装版）：** 下载 `peazip_portable-*.WIN64.zip` 解压后直接双击 `peazip.exe` 运行；或运行 `peazip-*.WIN64.exe` 安装包完成安装（全程无广告及第三方捆绑，首次若见 Windows Defender 提示请确认官方来源后由用户决定运行）。
- **macOS：** 下载对应芯片的 `.dmg` 镜像打开，将 `PeaZip.app` 拖入「应用程序」文件夹；若系统提示未知开发者，需由用户前往「系统设置 → 隐私与安全性」点击仍要打开。
- **Linux：** 下载 `.deb` / `.rpm` 安装包按发行版安装，或直接解压 `.tar.gz` 便携包运行。
- **BSD：** 在 GitHub Releases 获取 `peazip_portable-*.BSD.GTK2.x86_64.tar.gz`，解压后直接运行（如需 GTK2 依赖请由用户自行确认系统库）。

## 验证方法

- 打开 `PeaZip`，顶部主工具栏可看到「Add（添加）」「Convert（转换）」「Extract（提取）」「Test（测试）」图标，右下角可见加密小锁图标，左侧包含书签与文件系统浏览面板。
- 在「Options → Localization」内可切换界面语言（包含简体中文 `chs` 等多语言翻译包）。

## 常见问题

- **需要处理 RAR5 等特殊格式怎么办：** 基础安装包和便携包已自带通用解压能力；如需特定附加编解码插件（如 UNRAR5、UNACE），可参考官网附加组件说明页 `https://peazip.github.io/peazip-add-ons.html` 按需获取。
- **如何设置密码加密钥文件双重加密：** 点击工具栏加密设置或添加压缩界面中的密码图标，即可同时指定密码文本与本地 Keyfile 密钥文件（两者缺一不可解开）。
