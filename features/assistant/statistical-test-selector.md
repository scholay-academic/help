---
title: 统计方法选择
column: assistant
basis: Scholay 前端 3d441fed6（2026-12-19 的 main）
updated: 2026-12-21
---

## 这个功能做什么
回答研究目的、变量类型、组数与设计几个问题，给出推荐的统计方法、前提条件、前提不满足时的替代方法和结果要报告的统计量。

## 入口
网址 `/statistical-test-selector`，页面路径显示为“首页 › 在线工具 › 统计方法选择”。工具列表里的名字是“统计方法选择”，链接文字是“选择统计方法”。

## 适用条件
- 网页端，不用登录，全部在浏览器里完成。
- 覆盖五类问题：比较组间差异、看两个变量的关联、找影响因素或建立预测模型、一致性或诊断准确性、分析生存时间。
- 共 42 种推荐结果。四格表一步带一个按例数算理论频数的小工具。

## 操作步骤
1. 第一个问题“这次分析要回答什么问题?”，选一项，例如“比较组间差异”。
2. 依次回答后面的问题，例如“要比较的结局变量是什么类型?”选“连续变量,近似正态”，“要比较几组?”选“两组”，“各组数据来自不同的对象,还是同一批对象?”选“同一批对象测两次,或一一配对”。
3. 左侧“已选的条件”列出每一步的选择，每条旁边的“改”可以回到那一步；“重新开始”清空。
4. 走到底显示“推荐方法”，例如“配对 t 检验”，下面是“前提条件”“前提不满足时”“结果要报告”和“站内相关页面”。

## 怎样检查结果
- 对照“前提条件”检查自己的数据；不满足时看“前提不满足时”给的替代方法。
- “结果要报告”列出的统计量，用自己的统计软件算出并逐项写进结果。
- 结果页的“复制推荐结果”复制整段推荐；“用这个方法分析自己的数据”说明：把提问填进科研助手的输入框、不会自动发送，发送需要登录，计入 AI 用量。

## 界面演示
- 场景 `help-test-selector-paired`：从第一个问题点到“配对 t 检验”，共 6 张，用本机构建的前端渲染，不连线上。

## 读过的前端文件
- frontend-user/src/features/toolkit/pages/TestSelectorPage.tsx
- frontend-user/src/features/toolkit/testselect/tree.ts
- frontend-user/src/features/toolkit/testselect/QuestionCard.tsx
- frontend-user/src/features/toolkit/testselect/ResultCard.tsx
- frontend-user/src/shared/site/tools.json
