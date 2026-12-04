---
title: Git 常用命令备忘
date: 2026-12-02
tags: [工具]
description: 只记录日常最常用的命令：状态、提交、日志、远程和撤销。
---

只保留日常最常用的命令，避免一开始被完整文档淹没。

## 查看状态

```bash
git status
git log --oneline -5
```

## 提交修改

```bash
git add index.html
git commit -m "update homepage"
```

## 远程仓库

```bash
git remote -v
git push origin main
```

## 撤销要谨慎

撤销类命令可能丢掉未保存的修改。执行前先确认 `git status`，不确定时先备份或提交当前进度。