# Model Inspector · 站点仓库（GitHub Pages）

本仓库是 Model Inspector（3D 数字资产与模型检视器）的展示站点，部署在 GitHub Pages 并绑定自定义域名
**<https://model.vocabfan.online>**（见 `CNAME`）。应用源码与开发文档在另一个仓库：**<https://github.com/yangfanwudi/model-inspector-site>**
同名的 `3D网页` 本地工程目录（Three.js + Vite）。

> 说明：应用工程与本站点当前同仓库名。站点页面直接由工程构建产物内联生成；
> 源码修改请看下方「重新发布 /app/」。

## 📄 页面清单

| 路径 | 说明 |
| --- | --- |
| `index.html` | 项目主页：特性、适合谁、操作说明、快速开始、技术实现、已知限制 |
| `app/index.html` + `app/app.js` | 在线检视器（在线版入口，拖入 .glb / .gltf 即可检视） |
| `ai/index.html` | Model Inspector AI：3D 查看器 + 一键模型体检 |
| `feedback.html` | 反馈页（邮箱 / GitHub Issues） |
| `privacy.html` | 隐私政策（模型只在浏览器本地解析、不上传） |
| `about.html` | 关于本站 |
| `assets/` | OG 分享图（og-cover.jpg）与运行截图（screenshot.png / screenshot.webp） |
| `sitemap.xml` / `robots.txt` / `ads.txt` / `CNAME` | 站点基础设施 |

## ✍️ 修改站点内容

1. 直接编辑对应 HTML 文件（页面均为内联样式的静态页，无构建步骤）。
2. `/app/` 的脚本是 Vite 构建内联产物：改 UI 文案、样式（`app/index.html`）即可直接生效；
   若要改渲染逻辑，需要回应用工程（Three.js + Vite 源码）重新构建后再内联进 `app/index.html` 与 `app/app.js`。
3. 本地预览：在本目录起任意静态服务器，例如 `npx serve .` 或 `python -m http.server 8000`。
4. 自检：仓库外执行 `node scripts/check-site.mjs websites/model-inspector-site`（检查本地引用、双语标记、viewport / title / description）。
5. 推送 main 分支后 GitHub Pages 自动发布；确认 `CNAME` 指向 `model.vocabfan.online`。

## ⚠️ 已知限制（同应用）

- 不支持 Draco / KTX2 / Meshopt 压缩编码的 glTF
- `.gltf` 引用的外部 `.bin` / 贴图需与 `.gltf` 一起拖入

## 📄 许可

MIT License（见 `LICENSE`）。允许二创：检视自己的模型、教学演示、引用改写源码（保留版权声明）；
请勿搬运站点展示图与文档冒充原创。
