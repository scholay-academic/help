---
title: 森林图在线制作
column: assistant
basis: Scholay 前端 ff1a42388
updated: 2026-12-22
---

## 这个功能做什么
由各研究的效应量与 95% 置信区间画森林图，可按随机效应或固定效应合并，并给出异质性、预测区间和亚组结果。

## 入口
“首页 › 在线工具 › 森林图在线制作”，网址 `/forest-plot-maker`。

## 适用条件
- 不用登录，数据只在浏览器里处理；草稿存在当前标签页，关掉就清空。
- 一行一项研究，最多 100 项。效应量可选 OR、RR、HR、MD、SMD。
- 标准误按 95% 置信区间反推，90% 或 99% 的区间要先换算。

## 操作步骤
1. 粘贴到“粘贴表格”：研究名称、效应量、下限、上限，可再加权重与分组两列；“用示例试试”载入 13 项卡介苗试验。
2. 选“效应量”，再在“合并”里选“不合并”“随机效应”或“固定效应”。
3. 按需要改“图上文字”“样式”“小数位”、横轴范围、左右侧标注和“横轴标题”。
4. 点“下载 PNG”或“下载 SVG”；“结果写法”旁的“复制这段话”复制结果段落。

## 怎样检查结果
- 输入框下写“认出 13 项研究,3 个分组。”，应与原表一致；没有画进图或没有合并的行在下面逐行说明原因。
- “合并结果”同时列出图上画的模型和对照模型，切换模型后两行互换，Q、I²、τ² 和预测区间不变。
- 固定效应用逆方差法，随机效应用 DerSimonian–Laird 法。RevMan、Stata 和 metafor 默认用 REML，对照时要改成同一方法。

## 界面演示
- demos/help-forest-plot-models.json：空白页、随机效应的图与结果、固定效应的图与结果，共 5 张。

## 读过的前端文件
- frontend-user/src/features/toolkit/pages/ForestPlotPage.tsx
- frontend-user/src/features/toolkit/forest/（meta.ts、model.ts、report.ts、sample.ts、parse.ts）
- frontend-user/src/shared/site/toolpages.json
- frontend-user/src/shared/site/tools.json
