# 环穹 · Halo Meadow（静态镜像）

从 https://halo-meadow.itstianyi.chatgpt.site/ 抓取的静态站点：`index.html` + 打包资源（`world/`、`covers/`）+ 四份宣传片 `step-*.mp4`，共 113 个文件约 101 MB。

## 本地预览

```bash
python -m http.server 8080
# 打开 http://localhost:8080/
```

## 部署到 GitHub Pages

仓库 Settings → Pages → Build and deployment → Deploy from a branch → `main` / `/ (root)`。

## 文件结构

| 路径 | 说明 |
| --- | --- |
| index.html | 页面与内联加载器（WebGL 场景、资源解包、宣传片） |
| halo-66cc6c6dd06d.js | 主程序（1.09 MB） |
| world/ | 108 个打包资源（.dat/.webp/.jpg） |
| covers/ | 25 张路线封面 |
| step-wide.mp4 / step-tall.mp4 / step-*-en.mp4 | 中英文横竖版宣传片 |
| credits.html / icon.svg / across.jpg / earthrise.jpg / *.webp | 页面图片与署名页 |
