---
title: 科研助手（上传数据文件做统计）
column: assistant
basis: Scholay 前端 3d441fed6（2026-12-19 的 main）
updated: 2026-12-21
---

## 这个功能做什么
在科研助手的对话里上传数据表，用文字说明变量和要比较的问题，助手运行代码做统计检验、画图，并在回复里给出结果、图和解释。

## 入口
网址 `/claw`，左侧导航“科研助手”；新对话点顶部“新对话”。输入框提示“问问科研助手 · Enter 发送 / Shift+Enter 换行 · 可直接粘贴/拖入图片文件”。

## 适用条件
- 需要登录；对话计入 AI 用量。
- 上传：输入框左下“+”菜单里“上传文件”（另一项是“从我的资源添加”）。数据文件收 .csv、.tsv、.xlsx、.xls、.txt，以及 SPSS .sav/.zsav、Stata .dta；图片不超过 5 MB，其它文件不超过 30 MB，一条消息最多 10 个附件。
- “插件”按钮可选“数据分析”插件（另有“制作 PPT”“科研绘图”等）；不选插件也可以在科研助手里直接上传数据表提问。

## 操作步骤
1. 打开科研助手，点“+”→“上传文件”，选数据表。
2. 在输入框写清数据来源、每个变量的含义和单位、要比较哪几组，按 Enter 发送。
3. 回复上方显示“已处理 N 秒 · 思考 N 段 · 处理步骤”，点开可看助手运行了哪些步骤。
4. 回复里给出图和数字后，可以继续追问（例如结论怎样写、换一种检验会不会不同）。

## 怎样检查结果
- 回复里的图可以点开看大图；数字要回到原数据核对：样本量、缺失值去掉了多少、统计量与 p 值，最好用另一种软件（如 R 的 wilcox.test、t.test）复算一遍。
- 对话保存在左侧“最近”里，可以回来继续。

## 界面演示
- demos/help-mann-whitney.json：用 R 自带 airquality 数据比较 5 月与 8 月臭氧浓度的三轮编排对话（Mann-Whitney 检验、逐对差值与 Hodges–Lehmann 估计、与 t 检验对照），共 7 张截图，回复里 3 张图由 R 实际绘制。

## 读过的前端文件
- frontend-user/src/features/claw/routes.tsx
- frontend-user/src/features/claw/components/chat/ChatComposer.tsx
- frontend-user/src/features/claw/components/chat/ConversationWorkspace.tsx
- frontend-user/src/features/claw/components/capabilities/builtin-skill-display.ts
- frontend-user/src/shared/components/chat/ComposerPlusMenu.tsx
- frontend-user/src/shared/hooks/useComposerAttachments.ts
