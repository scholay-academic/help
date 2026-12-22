---
title: 科研助手（画生存曲线）
column: assistant
basis: Scholay 前端 ff1a42388
updated: 2026-12-22
---

## 这个功能做什么
在科研助手里上传随访数据，画 Kaplan-Meier 生存曲线，加风险人数表和中位生存时间，做 log-rank 检验，并写出结果段落和图注。

## 入口
左侧导航“科研助手”，网址 `/claw`。科研绘图模板里另有“生存曲线”（`/templates/figures/km-survival`）。

## 适用条件
- 需要登录，对话计入 AI 用量。
- 数据文件收 .csv、.tsv、.xlsx、.xls、.txt，以及 SPSS .sav/.zsav、Stata .dta；单个文件不超过 30 MB，一条消息最多 10 个附件。
- 数据一行一位患者，要有随访时间、结局状态和分组。“生存曲线”模板要求事件列写成 1 = 发生、0 = 删失。

## 操作步骤
1. 点输入框左下的“+”，选“上传文件”，上传数据表。
2. 写清每列含义，特别是哪个代码表示死亡、哪个表示删失，请助手先核对人数再画图，按 Enter 发送。
3. 追问加风险人数表、中位生存时间和 log-rank 检验。
4. 追问结果段落、图注和可重跑的代码。

## 怎样检查结果
- 每组的人数、死亡数和删失数与原表一致。死亡与删失的代码弄反时，曲线照样能画出来，结论可能相反。
- 用 R 的 survfit 和 survdiff 复算中位生存时间与检验结果。

## 界面演示
- demos/help-km-risk-table.json：用 R survival 包的 lung 数据做的三轮对话，共 6 张。

## 读过的前端文件
- frontend-user/src/features/claw/components/chat/ChatComposer.tsx
- frontend-user/src/shared/components/chat/ComposerPlusMenu.tsx
- frontend-user/src/shared/site/templates-figures.json
- frontend-user/src/shared/site/templates-analysis.json
