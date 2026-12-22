---
title: 科研助手（拟合标准曲线）
column: assistant
basis: Scholay 前端 0bd9ae7ca
updated: 2026-12-22
---

## 这个功能做什么
在科研助手里上传标准品读数，拟合四参数标准曲线，由光密度反算样品浓度，检查标准品回收率，并写出方法描述和可重跑的代码。

## 入口
左侧导航“科研助手”，网址 `/claw`。

## 适用条件
- 需要登录，对话计入 AI 用量。
- 数据一行一个孔，至少有标准品浓度和光密度两列。

## 操作步骤
1. 点输入框左下的“+”，选“上传文件”，上传标准品读数。
2. 写清两列的含义、浓度单位和重复孔数，请助手先核对数据再拟合，按 Enter 发送。
3. 追问样品浓度时，写明每份样品的光密度和稀释倍数，并要求给出标准品的回收率。
4. 追问方法描述和可重跑的代码。

## 怎样检查结果
- 浓度个数、重复孔数和平均光密度与原表一致。
- 样品光密度落在标准品的范围以内；超出最高标准品的样品要稀释后重测。
- 标准品的平均光密度代回曲线，反算浓度接近标示浓度。

## 界面演示
- demos/help-standard-curve.json：用 R 自带的 DNase 数据（Run 1）做的三轮对话，共 6 张。

## 读过的前端文件
- frontend-user/src/features/claw/components/chat/ChatComposer.tsx
- frontend-user/src/shared/components/chat/ComposerPlusMenu.tsx
