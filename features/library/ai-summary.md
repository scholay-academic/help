---
title: AI 概要
column: library
basis: Scholay 前端 06de6a541
updated: 2026-12-27
---

## 这个功能做什么
读一篇文献的全文，整理出一句话概括、分方面的要点、关键概念和章节导读，每条要点带原文页码，点开能看到依据的原文。

## 入口
“我的资源”→ 项目 →“文献集”→ 文献行上的“已整理”徽章 →“查看整理结果”→“生成 AI 概要”。

## 适用条件
- 需要登录；文献在项目里、有 PDF、已整理。
- 点了才生成，计入 AI 用量；能估算时按钮旁写“约 N 经费”。正文太短的不生成。

## 操作步骤
1. 点“已整理”→“查看整理结果”。
2. 点“生成 AI 概要”，等“正在生成 AI 概要,长文需要几分钟”结束。
3. 点要点后面的页码，例如“第 6 页”，展开原文；长的点“展开全文”。
4. 点“在 PDF 中定位这一段”，在新标签页打开 PDF 的那一页。
5. “重新生成”再计一次用量，新的生成好之前看不到现在这份；生成后 10 分钟内不能重新生成。

## 怎样检查结果
- “已整理”徽章的清单里，“AI 概要”一行由“未生成 AI 概要”变成概括的开头。
- 要点里的数字、分母和口径能在展开的原文里找到。

## 界面演示
- demos/help-ai-summary.json：文献集、徽章清单、还没有概要的整理结果，共 3 张。
- demos/help-ai-summary-done.json：徽章清单、AI 概要、展开的原文（一截和全文）、章节导读，共 5 张。

## 读过的前端文件
- frontend-user/src/features/library/components/KbDetailDialog.tsx
- frontend-user/src/features/library/components/paper-row/chips/KbChip.tsx
- frontend-user/src/features/library/components/paper-row/LibraryPaperRow.tsx
- frontend-user/src/shared/components/kb-card/KbCardView.tsx
- frontend-user/src/shared/components/kb-card/KbSummaryState.tsx
- frontend-user/src/shared/components/kb-card/KbEvidenceRow.tsx
- frontend-user/src/shared/components/kb-card/kb-card-model.ts
- frontend-user/src/shared/lib/project-kb-status.ts
- frontend-user/src/shared/api/project-kb.ts
- 生成条件和 10 分钟间隔另核对了同一提交的后端代码
