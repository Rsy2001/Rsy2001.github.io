---
title: GitHub Pages 发布流程
date: 2026-12-04
tags: [工具]
description: 仓库命名、index.html 位置、Pages 分支设置，以及项目站和用户站地址的区别。
---

GitHub Pages 可以把仓库里的静态文件直接发布成网站，不需要自己买服务器。

## 两种地址

- 用户站：仓库名必须是 `用户名.github.io`，地址是 `https://用户名.github.io/`。
- 项目站：仓库名随意，地址是 `https://用户名.github.io/仓库名/`。

## 发布步骤

1. 创建公开仓库，并添加 `index.html`。
2. 进入仓库的 `Settings → Pages`。
3. Source 选择 `Deploy from a branch`。
4. Branch 选择 `main`，目录选择 `/(root)`。
5. 保存后等待部署完成。

## 常见 404 原因

> 访问的地址和仓库类型不匹配，是最常见的原因。

- 仓库叫 `blog`，却访问 `用户名.github.io`。
- `index.html` 不在根目录。
- Pages 分支或目录没有保存成功。

## 静态站点的限制

GitHub Pages 适合 HTML、CSS、JavaScript 和图片。它不能直接运行数据库或后端接口；如果以后需要登录、评论、存储，可以再接第三方服务或换成动态网站方案。