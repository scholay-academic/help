---
title: 科研助手（相关矩阵热图）
column: assistant
basis: Scholay 前端 06de6a541
updated: 2026-12-25
---

## 这个功能做什么
在科研助手里上传一张多指标的数据表，算两两相关系数，画带显著性星号的热图，并写出图注和可重跑的代码。

## 入口
左侧导航“科研助手”，网址 `/claw`。

## 适用条件
- 需要登录，对话计入 AI 用量。
- 数据一行一个样本，每个指标一列，都是数值。

## 操作步骤
1. 点输入框左下的“+”，选“上传文件”，上传数据表。
2. 写清一行是什么、每列是什么，按 Enter 发送，先请助手核对数据。
3. 写明相关系数的种类、只画下三角、颜色范围 −1 到 1、P 值的校正方法和星号的标准。
4. 追问关键格子的散点图、图注和可重跑的代码。
5. 还要做回归时，可从数据分析模板“相关与线性回归”（`/templates/analysis/correlation-regression`）开始。

## 怎样检查结果
- k 个指标有 k(k−1)/2 个相关系数，用 Excel 的 CORREL 抽查几格。
- 星号按校正后的 P 值标，图注写明校正方法和样本量。

## 界面演示
- demos/help-correlation-heatmap.json：用 R 自带的 attitude 数据做的三轮对话，共 6 张。

## 读过的前端文件
- frontend-user/src/features/claw/components/chat/ChatComposer.tsx
- frontend-user/src/shared/components/chat/ComposerPlusMenu.tsx
- frontend-user/src/shared/site/templates-analysis.json
