---
title: 科研助手（选择均值图的误差棒）
column: assistant
basis: Scholay 前端 b821a592e
updated: 2026-12-31
---

## 这个功能做什么
在科研助手里上传分组数据，用同一组均值画出标准差、标准误和 95% 置信区间三种误差棒，比较后写出图注和可重跑的代码。

## 入口
左侧导航“科研助手”，网址 `/claw`。

## 适用条件
- 需要登录，对话计入 AI 用量。
- 数据一行一个独立样本，分组列和测量值各占一列。

## 操作步骤
1. 点输入框左下的“+”，选“上传文件”，上传数据表。
2. 写清每列的含义，按 Enter 发送，请助手用同一组均值画三种误差棒。
3. 追问误差棒重叠能否说明差异，请助手用检验结果对照。
4. 请助手给出选择建议、图注写法和可重跑的代码。
5. 也可从绘图模板“柱状图叠加样本点”（`/templates/figures/bar-dots`）或“多组点线图”（`/templates/figures/line-symbol`）开始。

## 怎样检查结果
- 用 Excel 的 STDEV.S、T.INV.2T 复算标准误和置信区间，用 T.TEST 复算 P 值。
- 核对图注写明误差棒的种类、n 和 n 的单位。

## 界面演示
- demos/help-error-bars.json：用 ToothGrowth 数据做的三轮对话，共 6 张。

## 读过的前端文件
- frontend-user/src/shared/components/chat/ComposerPlusMenu.tsx
- frontend-user/src/shared/api/drafts.ts
- frontend-user/src/shared/site/templates-figures.json
