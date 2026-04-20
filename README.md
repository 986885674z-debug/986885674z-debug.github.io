# my-site

简约个人主页，基于 Jekyll + GitHub Pages。

## 部署到 GitHub Pages

1. 在 GitHub 新建仓库，命名为 `yourusername.github.io`
2. 推送代码：
   ```bash
   git init
   git add .
   git commit -m "init"
   git remote add origin https://github.com/yourusername/yourusername.github.io.git
   git push -u origin main
   ```
3. 进入仓库 → Settings → Pages → Source 选 `main` 分支，保存
4. 稍等约 1 分钟，访问 `https://yourusername.github.io`

## 写新文章

在 `_posts/` 目录下新建文件，命名格式：

```
YYYY-MM-DD-title.md
```

文件头部：

```yaml
---
layout: post
title: "文章标题"
date: 2026-04-03
---

正文内容，支持 Markdown。
```

## 修改个人信息

编辑 `_config.yml` 中的 `title`、`description`、`author.name`，
以及 `about.md` 中的自我介绍。

## 本地预览（可选）

需要先安装 Ruby + Bundler：

```bash
bundle install
bundle exec jekyll serve
```

访问 `http://localhost:4000`
