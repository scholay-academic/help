---
title: 科研助手（Kruskal-Wallis 检验与两两比较）
column: assistant
basis: Scholay 前端 06de6a541
updated: 2026-12-27
---

## 这个功能做什么
在科研助手里上传多组数据，用 Kruskal-Wallis 检验比较各组，再用 Dunn 检验做两两比较，并写出结论和可重跑的代码。

## 入口
左侧导航“科研助手”，网址 `/claw`。

## 适用条件
- 需要登录，对话计入 AI 用量。
- 数据一行一个样本：分组一列，指标一列；各组是互不相关的对象。

## 操作步骤
1. 点输入框左下的“+”，选“上传文件”，上传数据表。
2. 写清每列的含义和各组是什么，按 Enter 发送，先请助手看每组的分布。
3. 请助手画出名次并写出计算步骤。
4. 追问两两比较，写明检验和 P 值的校正方法，再要结论的写法和可重跑的代码。
5. 一次比较多个指标时，可从数据分析模板“多组比较与字母标记”（`/templates/analysis/multi-group`）开始。

## 怎样检查结果
- 各组名次之和相加应等于 n(n+1)/2。
- 用 Excel 的 RANK.AVG 和 CHISQ.DIST.RT 复算 H 和 P 值。

## 界面演示
- demos/help-kruskal-wallis.json：用 MASS 包的 Cushings 数据做的三轮对话，共 6 张。

## 读过的前端文件
- frontend-user/src/features/claw/components/chat/ChatComposer.tsx
- frontend-user/src/shared/components/chat/ComposerPlusMenu.tsx
- frontend-user/src/features/claw/lib/analysis-templates.generated.ts
- frontend-user/src/shared/engines/analysis/methods.ts
- frontend-user/src/shared/site/templates-analysis.json
