---
title: 样本量计算器（生存分析）
column: assistant
basis: Scholay 前端 06de6a541
updated: 2026-12-29
---

## 这个功能做什么
按 log-rank 检验估算两组生存时间比较需要的事件数，再按事件发生比例换算成每组人数，并生成论文里的样本量说明。

## 入口
“首页 › 在线工具 › 样本量计算器”（`/sample-size-calculator`）→“生存分析”。

## 适用条件
- 不用登录，数据只在浏览器里处理。
- 两组比较；HR 填 0.05 到 20 之间、不为 1 的数。
- “由对照组生存率推算”用到比例风险假定。

## 操作步骤
1. 点“生存分析”，填“风险比 HR(试验组 ÷ 对照组)”和“分配比例 k(试验组 ÷ 对照组)”。
2. “事件数公式”选“Schoenfeld”或“Freedman”。
3. “事件比例”选“由对照组生存率推算”，填“对照组随访结束时的生存率”；或选“直接填两组事件比例”。
4. 填“检验水准 α”“检验效能 1 − β”“单双侧”“失访率”。
5. 在“论文里的写法”选“中文”或“English”，点“复制这段话”。

## 怎样检查结果
- 示例 HR 0.7、对照组生存率 0.5、双侧 0.05、效能 0.8：Schoenfeld 事件数 246.79，取 247，每组 280 例；Freedman 252.04，取 253，每组 287 例。
- 手算：D = (zα + zβ)² ÷ [πC·πE·(ln HR)²]；每组人数 = D ÷ (pC + pE)（1∶1 时）。
- 只改对照组生存率为 0.3、0.8、0.9，事件数仍是 247，每组人数为 195、717、1444。

## 界面演示
- demos/help-sample-size-survival.json：打开的页面、Schoenfeld 结果、Freedman 结果、页面说明里的对照表，共 4 张。

## 读过的前端文件
- frontend-user/src/features/toolkit/samplesize/（SampleSizeForm.tsx、SampleSizeResult.tsx、designs.ts、model.ts、report-survival.ts、report-common.ts）
- frontend-user/src/shared/site/toolpages.json
- frontend-user/src/shared/site/tools.json
