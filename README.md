# 圣经百分之一 · 网页测试版

一个单文件、零构建的抽卡图鉴网页测试版。所有内容都打包在 `index.html` 中，双击即可在现代浏览器中运行。

## 在线试玩

**https://icexue168-prog.github.io/bible-100-cards-web/**

## 打开方式

- 在线：直接访问上面的网址（手机、电脑均可）。
- 本地：直接双击 `index.html`（Chrome / Edge / Safari / 手机浏览器均可）。
- 静态托管：把 `index.html` 拖进 Netlify Drop、Vercel 或 Cloudflare Pages 也可直接部署。

## 测试者工具箱

页面左上角有「🧪 测试面板」，可一键：

- 补充 +1000 圣石
- 开启「下次必出 UR 炫彩」
- 解锁全部 100 图鉴
- 重置为初始测试账号
- 一键复制测试反馈报告

## 文件说明

- `index.html`：完整应用（HTML/CSS/JS 全部内联，含 5 张 base64 图片肖像），**无任何外部 CDN 或字体依赖**，手机弱网/断网也能直接打开。
- `bible_100_cards_web_tear.zip`：可直接分发的原始压缩包（已同步为离线版本）。
- `部署与测试说明.txt`：部署与测试说明原文。

> 样式与动效库已内联：Tailwind CSS 3.4.17（预编译）、canvas-confetti 1.9.3；字体使用系统字体栈，不再请求 Google Fonts。
