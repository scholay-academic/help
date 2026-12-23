---
title: 科研助手（Friedman 检验）
column: assistant
basis: Scholay 前端 0bd9ae7ca
updated: 2026-12-23
---

## 这个功能做什么
在科研助手里上传同一批对象在三种或更多条件下的数据，做 Friedman 检验和配对的两两比较，并写出结论和可重跑的代码。

## 入口
左侧导航“科研助手”，网址 `/claw`。

## 适用条件
- 需要登录，对话计入 AI 用量。
- 数据一行一个对象，每种条件一列，没有缺失。

## 操作步骤
1. 点输入框左下的“+”，选“上传文件”，上传数据表。
2. 写清每一列是哪种条件，说明是同一批对象重复测量，按 Enter 发送。
3. 请助手做 Friedman 检验，给出名次之和、统计量和 Kendall W。
4. 追问两两比较、结论写法和可重跑的代码。

## 怎样检查结果
- 各条件的名次之和相加，等于对象数 × k(k+1)/2，k 是条件数。
- 有并列名次时，统计量应做并列校正。

## 界面演示
- demos/help-friedman-test.json：用 R 的 friedman.test 帮助页数据做的三轮对话，共 6 张。

## 读过的前端文件
- frontend-user/src/features/claw/components/chat/ChatComposer.tsx
- frontend-user/src/shared/components/chat/ComposerPlusMenu.tsx
- frontend-user/src/shared/site/templates-analysis.json
