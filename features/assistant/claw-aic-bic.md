---
title: 科研助手（用 AIC 和 BIC 比较回归模型）
column: assistant
basis: Scholay 前端 06de6a541
updated: 2026-12-29
---

## 这个功能做什么
在科研助手里上传数据表，拟合自变量的各种组合，用 AIC、BIC 和 AICc 比较回归模型，并写出结论和可重跑的代码。

## 入口
左侧导航“科研助手”，网址 `/claw`。

## 适用条件
- 需要登录，对话计入 AI 用量。
- 数据一行一个样本，因变量和候选自变量各占一列。
- 各模型用同一批样本、同一个因变量；有缺失值时先统一行数。

## 操作步骤
1. 点输入框左下的“+”，选“上传文件”，上传数据表。
2. 写清每列的含义和要预测的变量，按 Enter 发送，请助手拟合各种组合并比较 R²。
3. 请助手算出每个模型的 AIC 和 BIC，并用两个模型写出计算步骤。
4. 追问两个指标不一致时怎样选，再要结论的写法和可重跑的代码。
5. 要先看相关矩阵、共线性和残差，可从数据分析模板“相关与线性回归”（`/templates/analysis/correlation-regression`）开始。

## 怎样检查结果
- 用 Excel 的 LINEST 取残差平方和，按公式复算 AIC 和 BIC。
- 核对参数个数 k 是否包括误差方差，各模型的样本数是否相同。

## 界面演示
- demos/help-aic-bic.json：用 MASS 包的 cement 数据做的三轮对话，共 6 张。

## 读过的前端文件
- frontend-user/src/shared/components/chat/ComposerPlusMenu.tsx
- frontend-user/src/shared/site/templates-analysis.json
