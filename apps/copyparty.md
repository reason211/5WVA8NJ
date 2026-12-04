# Copyparty

- 项目主页：https://github.com/9001/copyparty（MIT 开源许可）
- 发布页（下载）：https://github.com/9001/copyparty/releases/latest
- 作用：只用一个文件就能把电脑或服务器变成支持断点续传、同名去重、边传边下、压缩包打包下载和在线音乐视频播放的私人网页网盘，手机电脑不用装客户端、打开浏览器即可高速互传，并内置 HTTP(S)、WebDAV、SMB、FTP、SFTP、TFTP 六种文件协议。
- 支持系统：Windows、macOS、Linux（服务端单文件 `copyparty.exe` 或 Python 脚本运行；手机与电脑端通过任意浏览器即可上传下载）。

## 官方安装步骤

1. 打开官方最新发布页下载对应版本：
   https://github.com/9001/copyparty/releases/latest
   - **Windows 用户**：直接下载 `copyparty.exe`（64 位）或 `copyparty32.exe`（32 位），放到你想分享的文件夹或独立程序目录。
   - **跨平台通用推荐（Windows / macOS / Linux）**：下载 `copyparty-sfx.py`（只需系统装有 Python 3 即可运行）。
   - **pip 安装（命令行）**：
     `python3 -m pip install --user -U copyparty`
2. 在终端进入你想共享的文件夹（或用参数指定目录），执行启动命令：
   - Windows 使用单文件版：`copyparty.exe -v D:\Share::rw -e2d`
   - 跨平台通用：`python3 copyparty-sfx.py -v ./share::rw -e2d`（启用 `-e2d` 可同时开启断点续传数据库与 12 小时内防撤回功能；按需添加 `--qr` 在终端打印局域网访问二维码）。

## 验证方法

- 程序运行后，终端会打印本机局域网地址（例如 `http://127.0.0.1:3923/` 和 `http://192.168.x.x:3923/`）；用电脑或同局域网手机浏览器打开该地址，能够看到文件列表、拖入上传进度条以及打包下载界面即表示安装成功。

## 常见问题

- **同一个网络下的手机怎么访问：** 在电脑终端启动时加上 `--qr` 参数，或直接用手机浏览器输入终端打印出来的局域网 IP 和端口 `3923` 即可访问，无需在手机安装任何 App。
- **传了一半断网或关闭浏览器怎么办：** Copyparty 的 `up2k` 引擎会把文件分块校验，重新打开网页并把同一个文件拖进上传区，就会自动跳过已传完的分块从断点继续上传。
- **内网打不开或需要登录密码怎么办：** 建议启动时加上 `-a 用户名:密码` 设置访问密码，并按系统防火墙提示允许该程序在“专用网络”下监听端口。
