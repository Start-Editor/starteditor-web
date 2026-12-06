# Start Editor 网页部署包

Start Editor 的静态网页版部署包，解压/克隆后可直接作为静态站点托管（GitHub Pages、Netlify、任意 Web 服务器）。

## 使用

- 直接双击 `index.html` 可在浏览器打开编辑器
- 或把整个目录上传到任意静态托管服务
- `editor.html` 为编辑器主入口，`player.html` 为播放器，`embed.html` 用于嵌入

## 说明

本仓库由构建流水线 `builder/build.mjs` 生成，源码请在 https://github.com/stellar-3976500662/StartEditor 查看。

基于 TurboWarp / Scratch 二次开发（Bilup 分支品牌化版本）。
