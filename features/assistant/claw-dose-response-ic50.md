---
title: 科研助手（剂量反应曲线与 IC50）
column: assistant
basis: Scholay 前端 06de6a541
updated: 2026-12-27
---

## 这个功能做什么
在科研助手里上传浓度梯度实验的数据，拟合四参数剂量反应曲线，算 IC50 和置信区间，并写出方法描述和可重跑的代码。

## 入口
左侧导航“科研助手”，网址 `/claw`。

## 适用条件
- 需要登录，对话计入 AI 用量。
- 数据一行一次测量：浓度一列，反应值一列；多个化合物时加一列化合物。
- 浓度要覆盖上下两个平台。

## 操作步骤
1. 点输入框左下的“+”，选“上传文件”，上传数据表。
2. 写清两列的含义、单位、一行是什么、哪个浓度是对照，按 Enter 发送，先请助手核对数据再拟合。
3. 请助手给出 IC50 和 95% 置信区间，并说明“一半”的定义。
4. 追问失拟检验、去掉部分浓度后的结果、方法描述和可重跑的代码。
5. 有多个化合物时，可从数据分析模板“剂量反应与 IC50”（`/templates/analysis/dose-response`）开始。

## 怎样检查结果
- 把 IC50 代回曲线，应得到上下平台的中点。
- 置信区间不应包含负数，IC50 应落在实测浓度范围内。

## 界面演示
- demos/help-dose-response-ic50.json：用 drc 包的 ryegrass 数据做的三轮对话，共 6 张。

## 读过的前端文件
- frontend-user/src/features/claw/components/chat/ChatComposer.tsx
- frontend-user/src/shared/components/chat/ComposerPlusMenu.tsx
- frontend-user/src/features/claw/lib/analysis-templates.generated.ts
- frontend-user/src/shared/engines/analysis/methods.ts
- frontend-user/src/shared/site/templates-analysis.json
