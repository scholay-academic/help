---
title: 样本量计算器
column: assistant
basis: Scholay 前端 0bd9ae7ca
updated: 2026-12-23
---

## 这个功能做什么
按六种研究设计计算样本量，给出公式、参考文献和可以复制进论文的一段说明。

## 入口
“首页 › 在线工具 › 样本量计算器”，网址 `/sample-size-calculator`。

## 适用条件
- 不用登录，数据只在浏览器里处理；草稿存在当前标签页，关掉就清空。
- 设计：“两组均数比较”“配对设计均数比较”“两组率比较”“估计一个率或均数”“相关分析”“生存分析”。

## 操作步骤（问卷调查，估计一个率）
1. 选“估计一个率或均数”，“估计”选“率”（另一项是“均数”）。
2. 填“预计的率 p”，框下写“不知道时填 0.5,算出的样本量最大”。
3. “误差写法”选“绝对误差”或“相对误差”，填“允许误差 d(置信区间半宽)”或“相对误差 ε(d = ε × p)”。
4. “置信水平”选“90%”“95%”或“99%”。
5. 需要时填“总体人数 N(可不填)”“设计效应 deff”“无应答率”。
6. 右侧看“需要的样本量”；填了无应答率时标题变成“需要纳入(已按失访率 …% 扩大)”，下面写“不考虑失访时:需要 … 人。”。
7. “论文里的写法”选“中文”或“English”，点“复制这段话”，把〔〕或 [ ] 里的内容换成自己的。
8. “恢复示例数值”把当前设计的参数改回示例。

## 怎样检查结果
- “方法与公式”写出 n0 = z² · p(1 − p) ÷ d²，可以手算：1.96² × 0.25 ÷ 0.05² = 384.16，取 385。
- 有限总体校正 n = n0 ÷ [1 + (n0 − 1) ÷ N]：N = 2000 时为 323；再按无应答率 20% 扩大为 404。
- 参数不合要求时输入框标红，右侧不出结果。

## 界面演示
- demos/help-sample-size-survey.json：打开的页面、385 人、相对误差下的 1537 人、页面说明里的对照表，共 4 张。

## 读过的前端文件
- frontend-user/src/features/toolkit/pages/SampleSizePage.tsx
- frontend-user/src/features/toolkit/samplesize/（model.ts、SampleSizeForm.tsx、SampleSizeResult.tsx、report-common.ts、report-rates.ts）
- frontend-user/src/shared/site/toolpages.json
- frontend-user/src/shared/site/tools.json
