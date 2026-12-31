---
title: 样本量计算器（配对设计）
column: assistant
basis: Scholay 前端 b821a592e
updated: 2026-12-31
---

## 这个功能做什么
按配对 t 检验估算前后测或配对设计需要的对数，可以由两次测量的标准差和相关系数换算差值的标准差，并生成论文里的样本量说明。

## 入口
“首页 › 在线工具 › 样本量计算器”（`/sample-size-calculator`）→“配对设计均数比较”。

## 适用条件
- 不用登录，数据只在浏览器里处理；关掉标签页后参数清空。
- 主要结局是连续变量，比较同一批人的两次测量或配成对的两组。
- 相关系数填 −1 到 1 之间的数，不含 ±1。

## 操作步骤
1. 点“配对设计均数比较”，填“预计差值的均数 δ”。
2. “差值标准差”选“直接填”，填“差值的标准差 σd”；或选“由两次测量换算”，填“第一次的标准差”“第二次的标准差”“两次的相关系数 ρ”。
3. “计算方法”选“t 检验(精确)”或“正态近似公式”。
4. 填“检验水准 α”“检验效能 1 − β”“单双侧”“失访率”。
5. 在“论文里的写法”选“中文”或“English”，点“复制这段话”。

## 怎样检查结果
- 示例 δ 2、σd 4、双侧 0.05、效能 0.8：t 检验 34 对，正态近似 32 对。
- 两次标准差 5、5，ρ 0.68：σd = 4，同样 34 对。
- 其余不变，ρ 为 0.3、0.5、0.8 时分别需要 71、52、22 对（用 R 的 power.t.test 复算）。
- 失访率按 n ÷ (1 − 失访率) 扩大：34 对、10% 时为 38 对。

## 界面演示
- demos/help-sample-size-paired.json：直接填差值标准差、由两次测量换算、正态近似公式、指南里的配对设计一节，共 4 张。

## 读过的前端文件
- frontend-user/src/features/toolkit/pages/SampleSizePage.tsx
- frontend-user/src/features/toolkit/samplesize/（SampleSizeForm.tsx、SampleSizeResult.tsx、designs.ts、model.ts、report-means.ts）
- frontend-user/src/shared/site/toolpages.json
