---
title: "Hello World"
date: 2026-06-15T00:00:00+08:00
draft: false
tags:
  - Hugo
  - GitHub Pages
  - PaperMod
categories:
  - 建站
summary: "记录这个博客的首版搭建方案。"
ShowToc: true
TocOpen: false
---

这是这个博客的第一篇文章，用来验证 Hugo、PaperMod 和 GitHub Pages 的完整发布链路。

## 技术选择

- Hugo 负责生成静态站点。
- PaperMod 提供简洁的博客主题。
- GitHub Pages 负责免费托管公开站点。
- GitHub Actions 在每次推送到 `main` 时自动构建和发布。

## 本地预览

```bash
hugo server -D
```

## 生产构建

```bash
hugo --gc --minify
```

后续文章会放在 `content/posts/` 目录中，并通过标签和分类组织。
