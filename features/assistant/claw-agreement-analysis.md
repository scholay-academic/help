---
title: 科研助手（两种测量方法的一致性分析）
column: assistant
basis: Scholay 前端 ff1a42388
updated: 2026-12-22
---

## 这个功能做什么
在科研助手里上传同一批对象用两种方法测得的数据，做 Bland-Altman 分析：平均差、95% 一致性界限、置信区间和差值图。

## 入口
左侧导航“科研助手”，网址 `/claw`。科研绘图模板里有“Bland–Altman”（`/templates/figures/bland-altman`），数据分析模板里有“诊断试验与一致性”（`/templates/analysis/agreement-diagnostic`）。

## 适用条件
- 需要登录，对话计入 AI 用量。
- 数据文件收 .csv、.tsv、.xlsx、.xls、.txt，以及 SPSS .sav/.zsav、Stata .dta；单个文件不超过 30 MB，一条消息最多 10 个附件。
- 数据一行一个对象，两种方法各一列，单位相同。

## 操作步骤
1. 点输入框左下的“+”，选“上传文件”，上传数据表。
2. 写清两列各是哪种方法、单位和每个对象测了几次，按 Enter 发送。
3. 说明差值用哪一列减哪一列，请助手给出平均差、95% 一致性界限和置信区间，并画差值对平均值的图。
4. 告诉助手事先定好的可接受差值，请它写结论。

## 怎样检查结果
- 平均差的正负号与所说的相减方向一致；界限等于平均差 ± 1.96 × 差值的标准差，可在 Excel 里复算。
- 看差值图上的散布是否随平均值变大而变大。

## 界面演示
- demos/help-bland-altman.json：用 Bland 与 Altman 1986 年论文表 1 的数据做的三轮对话，共 6 张。

## 读过的前端文件
- frontend-user/src/features/claw/components/chat/ChatComposer.tsx
- frontend-user/src/shared/components/chat/ComposerPlusMenu.tsx
- frontend-user/src/shared/site/templates-figures.json
- frontend-user/src/shared/site/templates-analysis.json
