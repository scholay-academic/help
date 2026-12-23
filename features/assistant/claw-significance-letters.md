---
title: 科研助手（多组比较与显著性字母）
column: assistant
basis: Scholay 前端 0bd9ae7ca
updated: 2026-12-23
---

## 这个功能做什么
在科研助手里上传分组数据，做方差分析和两两比较，标出显著性字母，画柱状图，并写出图注和可重跑的代码。

## 入口
左侧导航“科研助手”，网址 `/claw`。数据分析模板里有“多组比较与字母标记”（`/templates/analysis/multi-group`）。

## 适用条件
- 需要登录，对话计入 AI 用量。
- 数据一行一个样本，至少有分组和指标两列。

## 操作步骤
1. 点输入框左下的“+”，选“上传文件”，上传数据表。
2. 写清分组和指标两列的含义，请助手先核对数据和方差分析的前提，按 Enter 发送。
3. 写明两两比较的方法和字母从哪一组开始标，请助手标字母、画图。
4. 追问图注和可重跑的代码。

## 怎样检查结果
- 各组例数和平均数与原表一致。
- 差异显著的一对没有相同字母，差异不显著的一对至少有一个相同字母。

## 界面演示
- demos/help-significance-letters.json：用 R 自带的 PlantGrowth 数据做的三轮对话，共 6 张。

## 读过的前端文件
- frontend-user/src/features/claw/components/chat/ChatComposer.tsx
- frontend-user/src/shared/components/chat/ComposerPlusMenu.tsx
- frontend-user/src/shared/site/templates-analysis.json
