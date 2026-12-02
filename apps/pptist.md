# PPTist

- 项目主页：https://github.com/pipipi-pikachu/PPTist（AGPL-3.0 开源许可）
- 官方在线演示：https://pipipi-pikachu.github.io/PPTist/
- 作用：基于 Vue3 + TypeScript 开发的开源在线幻灯片制作与演示工具，还原了大部分 PowerPoint 常用编辑功能，支持文字、图片、形状、线条、9 类 ECharts 图表、表格、音视频与 LaTeX 公式；支持导入本地 PPTX/JSON 与导出 PPTX、图片、JSON、PDF，支持模板式 AI 生成 PPT，数据保存在浏览器本地 IndexedDB。
- 支持系统：浏览器在线访问，或本地源码部署运行（Windows / macOS / Linux，需 Node.js >= 20）。

## 使用与部署渠道（按优先级）

1. 在线演示体验（开浏览器即用）：https://pipipi-pikachu.github.io/PPTist/
2. GitHub 源码本地部署（适合离线私密制稿或二次开发）：https://github.com/pipipi-pikachu/PPTist

## 本地安装步骤

1. 确认本机已安装 Node.js 20 及以上版本，以及 Git。
2. 克隆官方仓库到本地合适目录：
   ```bash
   git clone --depth 1 https://github.com/pipipi-pikachu/PPTist.git
   cd PPTist
   ```
3. 安装依赖并启动本地服务：
   ```bash
   npm install
   npm run dev
   ```
4. 启动成功后，在浏览器打开 `http://127.0.0.1:5173/` 即可开始编辑和导出（构建静态版本可执行 `npm run build`）。

## 验证方法

- 在浏览器打开 `https://pipipi-pikachu.github.io/PPTist/` 或本地 `http://127.0.0.1:5173/`，切换左侧幻灯片页，点击顶栏「AI」按钮可查看模板生成窗口，点击导出图标可弹出 PPTX / 图片 / JSON / PDF 导出面板即表示部署成功。

## 常见问题

- **本地为什么打不开或依赖报错：** 请运行 `node -v` 确认版本不低于 `20.0.0`。
- **导入外部 PPTX 还原度：** README 说明导入 PPTX 综合还原度约 85%+、导出 PPTX 约 95%+，复杂动画或特殊嵌套元素可能略有差异，建议导出后复核一遍版面。
