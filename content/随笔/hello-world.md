---
title: Hello World
description: 博客开站第一篇，简单介绍站点架构与常用命令。
date: 2026-12-07 15:30:00
tags:
  - VitePress
---

欢迎来到我的博客！这是第一篇文章。

## 关于这个站点

- 框架：[VitePress](https://vitepress.dev/)
- 主题：默认主题 + 自定义布局
- 托管：GitHub Pages
- 部署：GitHub Actions 自动构建发布

## 常用命令

```bash
npm run dev      # 本地预览 (http://localhost:5173)
npm run build    # 生成静态文件到 docs/.vitepress/dist
npm run preview  # 预览构建产物
npm run clean    # 清理缓存
```

> `npm run dev` / `build` 会先自动执行 `posts:index`（重建文章索引）和
> `normalize:eol`（统一 LF 换行），无需手动跑。

## 写新文章

在 `docs/blog/` 下新建 `.md` 文件即可，路由由文件路径决定：

```
docs/blog/my-new-post.md   →   /blog/my-new-post
```

文件顶部写上 front-matter：

```yaml
---
title: 我的新文章
description: 一句话摘要
date: 2026-12-07 20:00:00
tags:
  - 随笔
---
```

## 在线编辑

每篇文档底部都有「在 GitHub 上编辑此页」链接，点击可直接在浏览器里修改并提交，
提交后 GitHub Actions 会自动重新构建部署。

另外还可以通过 `/admin/` 里的 Sveltia CMS 后台管理全部内容。

更多用法请参考 [VitePress 官方文档](https://vitepress.dev/)。
