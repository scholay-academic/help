---
title: 科研助手（聚类热图）
column: assistant
basis: Scholay 前端 06de6a541
updated: 2026-12-29
---

## 这个功能做什么
在科研助手里上传数据表，画带行、列树状图的聚类热图，切出分组，并写出方法描述和可重跑的代码。

## 入口
左侧导航“科研助手”，网址 `/claw`。

## 适用条件
- 需要登录，对话计入 AI 用量。
- 数据第一列是行名，其余各列是数值。
- 指标单位不同时先标准化；表达矩阵一行一个基因时按行标准化。

## 操作步骤
1. 点输入框左下的“+”，选“上传文件”，上传数据表。
2. 写清一行是什么、每列的含义，按 Enter 发送，请助手先核对数据再作图。
3. 请助手单独画出树状图，标出合并高度，切成几组并比较各组的平均数。
4. 追问换合并方法、不标准化时分组变不变，以及方法描述和可重跑的代码。
5. 也可以从绘图模板“聚类热图”（`/templates/figures/cluster-heatmap`）开始。

## 怎样检查结果
- 最早合并的一对，合并高度应等于两行标准分的欧氏距离。
- 换一种合并方法再切同样的组数，看哪些行换了组。

## 界面演示
- demos/help-cluster-heatmap.json：用 mtcars 的 6 个指标做的三轮对话，共 6 张。

## 读过的前端文件
- frontend-user/src/shared/components/chat/ComposerPlusMenu.tsx
- frontend-user/src/features/templates/routes.tsx
- frontend-user/src/shared/site/templates-figures.json
