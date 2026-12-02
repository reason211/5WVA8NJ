# TypeWords

- 项目主页：https://github.com/zyronon/TypeWords（GPL-3.0 开源许可）
- 官网在线版：https://typewords.cc
- 作用：开源英语单词与文章打字练习工具。支持跟写、听写、自测、默写等 7 种练习模式与 FSRS 记忆曲线自动复习，内置音标、美音/英音发音、例句、短语、同根词、词源与自动错词本，并支持新概念英语等文章的逐句跟打、听写与双语对照；支持导入自定义单词本和文章，数据保存在本地浏览器中。
- 支持系统：浏览器（https://typewords.cc 打开即用），或本地源码运行（Windows / macOS / Linux，需 Node.js 与 pnpm）。

## 使用与部署渠道（按优先级）

1. 官方在线版（推荐，内置 50+ 完整词库含四六级、考研、雅思、托福、专四专八等）：https://typewords.cc
2. GitHub 仓库本地部署（仅带基础示例词库，支持自定义导入 `txt/json/xlsx`）：https://github.com/zyronon/TypeWords

## 本地安装步骤

1. 确保电脑已安装 Node.js 与 `pnpm`（如未安装 pnpm，可通过 `npm install -g pnpm` 安装）。
2. 在本地合适目录执行浅克隆（官方提示项目较大，不建议直接下载 GitHub ZIP）：
   ```bash
   git clone --depth 1 https://github.com/zyronon/TypeWords.git
   cd TypeWords
   ```
3. 安装依赖并启动本地服务：
   ```bash
   pnpm install
   pnpm run dev
   ```
4. 服务默认监听 `http://localhost:5567`，在浏览器打开即可开始练习（如需生成静态文件可执行 `pnpm run generate`）。

## 验证方法

- 打开 `https://typewords.cc` 或本地 `http://localhost:5567`，进入「单词」页面选择词库（如 CET-4）并点击「开始学习」，确认敲击字母时正常发出键盘音效、显示音标与发音且学习进度保存在本地；再切换到「文章」页面确认英文与中文译文对照显示正常。

## 常见问题

- **本地部署版词库和官网不一样：** 仓库 README 注明完整 50+ 内置词库仅在官网 `typewords.cc` 提供，本地源码仓库自带基础示例词库，可通过页面里的「导入自己的单词 / 文章」导入 `txt`、`json` 或 `xlsx` 文件。
- **更换设备数据如何迁移：** 学习进度与自定义词库保存在本地浏览器缓存（IndexedDB）中，换电脑使用前在设置里导出备份文件再导入即可。
