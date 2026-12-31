---
title: 科研助手（比较 Pearson 和 Spearman 相关）
column: assistant
basis: Scholay 前端 b821a592e
updated: 2026-12-31
---

## 这个功能做什么
在科研助手里上传两列数值，画散点图，对照 Pearson 和 Spearman 相关，并写出计算过程、结论和可重跑的代码。

## 入口
左侧导航“科研助手”，网址 `/claw`。

## 适用条件
- 需要登录，对话计入 AI 用量。
- 数据一行一个样本，两个变量各占一列，各行互相独立。

## 操作步骤
1. 点输入框左下的“+”，选“上传文件”，上传数据表。
2. 写清每列的含义和单位，按 Enter 发送，请助手画散点图并算相关系数。
3. 请助手算 Spearman 相关，写出排名次的过程。
4. 追问取对数、去掉极端值后的结果，再要结论写法和可重跑的代码。
5. 变量多时，可从数据分析模板“相关与线性回归”（`/templates/analysis/correlation-regression`）开始。

## 怎样检查结果
- 用 Excel 的 RANK.AVG 排名次，再用 CORREL 复算 ρ。
- 核对相同数值是否取平均名次，删除数据前后的结果是否都报告了。

## 界面演示
- demos/help-spearman.json：用 MASS 包的 Animals 数据做的三轮对话，共 6 张。

## 读过的前端文件
- frontend-user/src/shared/components/chat/ComposerPlusMenu.tsx
- frontend-user/src/shared/api/drafts.ts
- frontend-user/src/shared/site/templates-analysis.json
