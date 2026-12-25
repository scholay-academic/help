---
title: 科研助手（偏相关分析）
column: assistant
basis: Scholay 前端 06de6a541
updated: 2026-12-25
---

## 这个功能做什么
在科研助手里上传数据表，算扣除第三个变量后的偏相关系数，检查结果稳不稳，并写出结论和可重跑的代码。

## 入口
左侧导航“科研助手”，网址 `/claw`。

## 适用条件
- 需要登录，对话计入 AI 用量。
- 数据一行一个样本，要分析的两个变量和要扣除的变量各一列，都是数值。

## 操作步骤
1. 点输入框左下的“+”，选“上传文件”，上传数据表。
2. 写清每一列的含义和要回答的问题，按 Enter 发送。
3. 写明要扣除哪个变量，请助手给出偏相关系数、置信区间、P 值和残差图。
4. 追问反方向的偏相关、去掉特殊点后的结果、结论写法和可重跑的代码。

## 怎样检查结果
- 用三个两两相关系数代入偏相关公式，应得到同一个数。
- 扣除一个变量时，自由度是 n − 3。

## 界面演示
- demos/help-partial-correlation.json：用 R 自带的 state.x77 数据做的三轮对话，共 6 张。

## 读过的前端文件
- frontend-user/src/features/claw/components/chat/ChatComposer.tsx
- frontend-user/src/shared/components/chat/ComposerPlusMenu.tsx
- frontend-user/src/shared/site/templates-analysis.json
