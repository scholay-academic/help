---
title: 效应量计算器
column: assistant
basis: Scholay 前端 06de6a541
updated: 2026-12-25
---

## 这个功能做什么
由四格表、两组均数、t 值或 OR 算出效应量与置信区间，写成论文里的格式，逐行复制。

## 入口
“首页 › 在线工具 › 效应量计算器”，网址 `/effect-size-calculator`。

## 适用条件
- 不用登录，数据只在浏览器里处理；草稿存在当前标签页，关掉就清空。
- 数据形式：“四格表”“两组均数”“由 t 值换算”“由 OR 换算 d”。
- 两组均数和 t 值换算只适用于两独立样本，配对 t 检验不适用。每组例数不小于 2。

## 操作步骤（两组均数）
1. 点“两组均数”，填两组的“均数”“标准差”“例数”。均数差按组 1 减组 2；只有标准误时 SD = SE × √n。
2. 选“置信水平”（“90%”“95%”“99%”）、“小数位”（“2 位”“3 位”）和“写法”（“中文”“英文(医学期刊)”“英文(APA)”）。
3. 右侧“结果与论文里的写法”依次是 MD（方差齐 t 区间）、MD（Welch 法）、Cohen's d（非中心 t 区间）、Hedges' g（小样本校正）。
4. 点一行的“复制”，或点“复制全部”。
5. “恢复示例数值”把当前数据形式改回示例。

## 怎样检查结果
- 示例 103 ± 5.5（50 例）对 100 ± 4.5（50 例）：Sp = 5.0249，t = 2.985，d = 0.597，J = 0.9923，g = 0.592。
- 手算：d = (M1 − M2) ÷ Sp，J ≈ 1 − 3 ÷ (4ν − 1)，g = J·d；也可用 d = t·√(1/n1 + 1/n2) 对一遍。
- 两组标准差相差一倍以上时，结果上方提醒看 Welch 法那一行。
- 数不合法时输入框标红，右侧写“左边有数需要改正(标红的输入框),改好后这里显示效应量。”。

## 界面演示
- demos/help-cohens-d-hedges-g.json：打开的页面、两组均数的结果、APA 写法、页面说明里的算法，共 4 张。

## 读过的前端文件
- frontend-user/src/features/toolkit/pages/EffectSizePage.tsx
- frontend-user/src/features/toolkit/effectsize/（effects.ts、results.ts、format.ts、EffectSizeForm.tsx、EffectSizeResult.tsx、effects.test.ts）
- frontend-user/src/shared/site/toolpages.json
- frontend-user/src/shared/site/tools.json
