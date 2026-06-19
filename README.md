# 南城顺康再生资源回收站 — 官网

单页静态企业介绍网站，可直接部署到任意静态托管平台。

## 一键部署

### 方式一：直接打开
双击 `index.html` 即可在浏览器中预览（需联网加载图片和字体）。

### 方式二：Vercel / Netlify
将整个文件夹拖入 [Vercel](https://vercel.com) 或 [Netlify](https://netlify.com) 即可自动部署。

### 方式三：GitHub Pages
```bash
git init
git add .
git commit -m "init: 南城顺康再生资源回收站官网"
git branch -M main
git remote add origin <你的仓库地址>
git push -u origin main
```
在 GitHub 仓库 Settings → Pages 中选择 `main` 分支即可。

### 方式四：本地预览
```bash
npx serve .
```

## 文件结构

```
├── index.html      # 主页面
├── css/style.css   # 样式
├── js/main.js      # 交互与动画
└── README.md
```

## 自定义修改

- **联系电话**：搜索 `138-2690-6688` 替换为真实号码
- **地图坐标**：修改 `index.html` 中 iframe 的 `marker` 参数为精确经纬度
- **图片**：将 Unsplash 链接替换为公司实拍照片

## 技术说明

- 纯 HTML + CSS + JavaScript，无构建步骤
- 图片使用 Unsplash CDN（需联网）
- 响应式设计，支持手机/平板/电脑
