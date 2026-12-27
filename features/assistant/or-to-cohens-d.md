---
title: 效应量计算器（由 OR 换算 d）
column: assistant
basis: Scholay 前端 06de6a541
updated: 2026-12-27
---

## 这个功能做什么
把 OR 和它的置信区间换算成 Cohen's d、区间和标准误，供 Meta 分析与连续结局的研究合并。

## 入口
“首页 › 在线工具 › 效应量计算器”（`/effect-size-calculator`）→“由 OR 换算 d”。

## 适用条件
- 不用登录，数据只在浏览器里处理。
- OR 要大于 0，并落在置信区间里；置信区间可不填，不填就没有区间和标准误。
- 假定二分类结局背后的连续变量在两组服从方差相同的 logistic 分布。

## 操作步骤
1. 点“由 OR 换算 d”，填“OR”和置信区间的下限、上限。
2. “置信水平”选成与论文一致的“90%”“95%”或“99%”。
3. 选“小数位”和“写法”，点“复制”或“复制全部”。

## 怎样检查结果
- 示例 OR 2.35（95% CI 1.42～3.89）：ln OR = 0.8544，d = 0.4711，区间 0.1933～0.7489，SE(d) = 0.1417。
- 手算：d = ln(OR) × √3 ÷ π；SE(d) = (ln 上限 − ln 下限) ÷ (2z) × √3 ÷ π。
- 同样的上下限，置信水平误选 99% 时 SE(d) = 0.1078，误选 90% 时 0.1689，d 和区间不变。

## 界面演示
- demos/help-or-to-d.json：打开的页面、换算结果、置信水平选错、页面说明，共 4 张。

## 读过的前端文件
- frontend-user/src/features/toolkit/effectsize/（effects.ts、results.ts、EffectSizeForm.tsx、EffectSizeResult.tsx、effects.test.ts）
- frontend-user/src/shared/site/toolpages.json
- frontend-user/src/shared/site/tools.json
