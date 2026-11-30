# 色球 · 配色分析

把一张图片的颜色随机取样后映射到 **HSL 色球**，用分布观察一张图的配色规律：亮度对比、饱和度、色相跨度。

> 页面壳保持灰色单主题；只有球里的取样点使用图片原色（否则色相分析没有意义）。

![页面预览](docs/preview.png)

## 功能

- 选择或拖拽图片，自动缩放到最长边 1200px
- 直接粘贴图片（`Ctrl+V`，包含截图工具复制的图片）
- 随机取样 200–8000 点（默认 2000），跳过透明像素
- 色球：经纬线 + 明暗轴；拖动旋转、滚轮缩放；自由 / 顶视 / 正视 / 侧视
- 统计：亮度对比（5%–95% 分位）、饱和度中位数、色相跨度（360° 减最大空档）
- 纯本地处理，图片不上传服务器

## 技术栈

- Vue 3（`<script setup>`）+ Vite
- 零 UI 库、零后端、零外部请求
- 3D 用 Canvas 2D 手写正交投影

## 本地开发

```bash
npm install
npm run dev      # http://localhost:5173
npm run build    # 产物在 dist/
npm run preview  # 预览构建产物
```

> 不要双击 `index.html`：入口是 ESM，`file://` 会被浏览器拦截。

## 部署

产物是纯静态文件，放到服务器任意目录，用 Caddy 子路径托管即可（本站挂 `/colorsphere/`）：

```caddyfile
redir /colorsphere /colorsphere/ 308
handle_path /colorsphere/* {
    root * /opt/colorsphere
    try_files {path} /index.html
    file_server
}
```

`vite.config.js` 使用 `base: "./"`，所以 `dist/` 可以直接部署到任意子路径。

## 目录

```
index.html
vite.config.js
src/main.js
src/style.css              灰色单主题变量与基础排版
src/App.vue                页面：选图、取样、视图控制
src/components/ColorSphere.vue   Canvas 2D 色球
src/components/StatsPanel.vue    统计与诊断
```

## 限制

- 色球只反映颜色分布，不反映颜色面积与构图
- 随机取样会低估小面积重点色；可调大取样数或多次取样
- HSL 不是感知均匀空间，亮度/饱和度的读数只是近似
