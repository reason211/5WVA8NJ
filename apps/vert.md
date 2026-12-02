# VERT

- 项目主页：https://github.com/VERT-sh/VERT（AGPL-3.0 开源许可）
- 官网在线版：https://vert.sh
- 作用：新一代纯本地开源文件格式转换器。支持图片、音频、文档、视频等超过 250 种格式互转，无文件大小限制、无广告；图片、音频和文档全部通过 WebAssembly 与浏览器本地引擎在本机处理，不上传服务器；视频支持使用官方加速服务或自建守护进程 `vertd` 本地处理。
- 支持系统：浏览器直接打开 `https://vert.sh` 即可使用（Windows / macOS / Linux / 手机浏览器），也支持 Docker 或源码本地部署。

## 使用与部署渠道（按优先级）

1. 官方在线版（打开即用，无需安装客户端）：https://vert.sh
2. GitHub 源码与自建部署（本地运行前端与可选本地视频转换服务 `vertd`）：https://github.com/VERT-sh/VERT

## 本地安装步骤

1. 确保电脑已安装 `git` 与 `bun`（或安装 Docker 以便一键运行容器版）。
2. 克隆仓库并安装依赖：
   ```bash
   git clone https://github.com/VERT-sh/VERT.git
   cd VERT
   bun install
   ```
3. 启动本地服务并在浏览器打开：
   ```bash
   bun run dev
   ```
4. 若需把大体积视频转换也完全留在本地电脑处理，可配合官方配套项目 `VERT-sh/vertd` 在本机启动守护进程后在 Settings 里指向本机地址。

## 验证方法

- 打开 `https://vert.sh` 或本地访问地址，点击主界面的「Drop or click to convert」拖入任意图片（如 `.webp` / `.png`）、音频（`.flac` / `.mp3`）或文档（`.md` / `.docx`），选择目标格式后点击「Convert」，确认能直接在本机完成转换并下载或打包导出 `.zip`。

## 常见问题

- **为什么有的视频转换会走服务器：** README 说明图片、音频、文档均在本地通过 WebAssembly（ImageMagick、FFmpeg、Pandoc 等）处理，部分视频转换会调用官方处理节点；如需纯内网或全本地处理视频，可在 Settings 中配置自建的 `vertd` 地址。
- **是否支持批量转换与打包：** 支持一次拖入多个文件，用顶栏「Set all to」统一指定目标格式或分别设置后一键「Convert all」，并可点「Download all as .zip」打包下载。
