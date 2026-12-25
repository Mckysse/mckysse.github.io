# Beiduo Chen — single-page website

纯 HTML / CSS，无框架、无 JavaScript、无构建步骤。全部内容在 `index.html`，外观在 `style.css`。

字体采用本地打包的 Lato（正文 14px，论文元信息 13px），无外部字体请求。[字体来源](https://github.com/google/fonts/tree/main/ofl/lato)，许可证保留于 `assets/fonts/OFL.txt`。

布局参考 [Xinpeng Wang 的个人主页](https://xinpeng-wang.github.io/)，代码独立编写。照片和论文配图来自本人原有资料；CrossIRT 和 MuddleBench 缩略图取自各自论文 Figure 1。

## 部署

将这个文件夹**里面的文件和 assets 目录**放到 `mckysse.github.io` 仓库的发布根目录，保留隐藏文件 `.nojekyll`。GitHub Settings → Pages 选择发布分支及 /(root)。不需要运行 Python、npm 或 Jekyll。

## 修改

直接编辑 `index.html` 中的文字和论文条目；修改 `style.css` 调整字体和间距。新增配图放入 `assets/previews/`。主页展示精选论文，MuddleBench（arXiv 2026）和 CrossIRT 置于最前，其余按年份倒序排列；论文资源仅显示 paper 和已有的 code 链接。

`publications/`、`talks/`、`teaching/`、`news/` 仅保留旧地址跳转，目标都是首页对应位置，不是独立内容页。

本地预览：

```sh
python3 -m http.server 8766 --bind 127.0.0.1
```

浏览器打开 http://127.0.0.1:8766/ 。如更换域名，更新 index.html、sitemap.xml、robots.txt、404.html 中的主站地址。
