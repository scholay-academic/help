---
title: 科研助手（计数数据的回归）
column: assistant
basis: Scholay 前端 0bd9ae7ca
updated: 2026-12-22
---

## 这个功能做什么
在科研助手里上传计数数据，检查泊松回归是否适用，过度离散时改用负二项回归，比较两个模型，并写出结论和可重跑的代码。

## 入口
左侧导航“科研助手”，网址 `/claw`。

## 适用条件
- 需要登录，对话计入 AI 用量。
- 数据一行一个对象，有一列次数（0 或正整数）和至少一列分组或自变量。

## 操作步骤
1. 点输入框左下的“+”，选“上传文件”，上传数据表。
2. 写清哪一列是次数、哪一列是分组，请助手先检查泊松回归适不适用，按 Enter 发送。
3. 追问负二项回归，并要求画出两个模型预计的人数和实际人数。
4. 追问结论写法和可重跑的 R 代码。

## 怎样检查结果
- 各组人数、平均数和方差与原表一致。
- 离散比远大于 1 时，结论取自负二项或准泊松回归，不取泊松回归的 P 值。
- 只有一个分组变量时，几种回归的率比相同，都等于两组平均数之比。

## 界面演示
- demos/help-overdispersion.json：用 MASS 包 quine 数据做的三轮对话，共 6 张。

## 读过的前端文件
- frontend-user/src/features/claw/components/chat/ChatComposer.tsx
- frontend-user/src/shared/components/chat/ComposerPlusMenu.tsx
