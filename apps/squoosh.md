# Squoosh

- 项目主页：https://github.com/GoogleChromeLabs/squoosh（Apache-2.0 开源许可）
- 官网在线版：https://squoosh.app
- 作用：谷歌实验室开源的纯本地图片压缩与格式转换工具。支持在浏览器里直接运行 MozJPEG、AVIF、WebP、OxiPNG、JPEG XL 等编码器，支持实时左右拖动分割线放大对比画质与体积变化，支持修改图片尺寸（Resize）与调色板减色（Reduce palette），所有压缩全部在本地通过 WebAssembly 完成，图片不会上传到任何服务器；首次打开后可离线缓存并安装为 PWA 桌面或手机应用。
- 支持系统：浏览器打开即用（Windows / macOS / Linux / Android / iOS），也支持源码本地部署。

## 使用与部署渠道（按优先级）

1. 官方在线版（打开即用，可离线安装 PWA）：https://squoosh.app
2. GitHub 官方源码与本地构建：https://github.com/GoogleChromeLabs/squoosh

## 安装与部署步骤

### 方式一：浏览器直接使用或安装为离线桌面/手机应用（推荐）

1. 用 Chrome、Edge 或 Safari 打开 https://squoosh.app （首次加载后页面会自动缓存核心引擎，左下角提示可离线使用）。
2. 在页面右上角或浏览器地址栏点击「Install / 安装」按钮，即可将 Squoosh 固定为桌面独立应用或添加到手机主屏幕，之后断网也能随时拖入图片压缩。

### 方式二：源码本地构建并启动服务

1. 确保电脑已安装 `git` 与 Node.js（建议参照仓库 `.nvmrc` 对应版本，并备好 `npm`）。
2. 克隆仓库并安装依赖：
   ```bash
   git clone https://github.com/GoogleChromeLabs/squoosh.git
   cd squoosh
   npm install
   ```
3. 构建并启动本地服务：
   ```bash
   npm run build
   npm run dev
   ```
4. 启动后按终端输出地址（默认 `http://localhost:5000`）在浏览器打开即可离线使用。

## 验证方法

- 打开 https://squoosh.app 或本地服务地址，点击页面底部的示例图片（如 `2.8MB`）或直接拖入一张本地图片。
- 确认右侧出现「Edit」（Resize / Reduce palette）与「Compress」（MozJPEG / AVIF / WebP / OxiPNG 等编码器）面板，拖动中间分割线可以实时对比左右画质，右下角显示压缩后体积与缩小百分比，点击右下角下载按钮可正常保存压缩图片。

## 常见问题

- **图片会上传到别人服务器吗：** 不会。仓库 README 明确说明 Squoosh 不将图片发往服务器，所有编解码运算都在本地浏览器的 WebAssembly Worker 中完成。
- **为什么需要改尺寸或选不同格式：** 传证件照或表单时，若原图分辨率太大，可先开启「Resize」缩小宽高；需要透明背景的图标和截图选「OxiPNG」无损压缩，追求极致小体积可选「AVIF」或「WebP」，兼容老网站则选「MozJPEG」。
- **本地构建报错怎么办：** Squoosh 的 `codecs` 子项目依赖特定工具链，普通用户直接使用构建后的前端或官方 PWA 即可；如需自行重新编译底层 C++/Rust 编解码器，请先安装 Docker 并参考 `codecs/README.md`。
