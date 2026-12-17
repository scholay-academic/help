# 功能说明的格式

一个功能一个文件：`features/<栏目>/<功能短名>.md`。栏目：`account`、`library`、`writing`、`assistant`。

```markdown
---
title: 功能名（照界面上的叫法）
column: account | library | writing | assistant
basis: 前端版本或提交
updated: YYYY-MM-DD
---

## 这个功能做什么
一两句话。

## 入口
从哪里打开，照界面文字写路径，例如“文献库 → 导入”。

## 适用条件
平台（网页、桌面、手机）、账号或会员要求、文件格式和大小限制。

## 操作步骤
1. ……（每一步写界面上点的文字）

## 怎样检查结果
做完以后在哪里看到什么。

## 界面演示
- demos/<文件名>：图上是什么

## 读过的前端文件
- 仓库内的相对路径
```
