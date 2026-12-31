---
title: 智能审稿的审稿类型
column: writing
basis: Scholay 前端 b821a592e
updated: 2026-12-31
---

## 这个功能做什么
投稿或送审前让 AI 审一遍稿件。“完整审稿”由三位审稿人分头看并做全套核查，“快速预审”由一位审稿人通读并附核查清单。

## 入口
左侧导航“智能审稿”（`/peer-review`）→“期刊投稿”或“学位论文”。会议投稿按会议要求审，步骤另有一套。

## 适用条件
- 不登录可以看页面、选类型和看示例报告；上传稿件要登录，审稿计入 AI 用量。
- 稿件一份，DOCX 或 PDF，不超过 50 MB；扫描件读不出正文。
- 补充材料选填，最多 10 份，单份 30 MB 以内，稿件传完才出现。

## 操作步骤
1. 点“期刊投稿”，在“审稿类型”选“完整审稿”（默认）或“快速预审”。
2. 点“选择文件”或把稿件拖进来，看读稿结果，点“下一步”。
3. “目标期刊”选填，搜刊名或 ISSN，或点“填写其他期刊”；核对“基本信息”，只有标题必填。点“下一步”。
4. 核对“这次审什么”，勾选“这是本人的稿件,同意交给平台接入的大模型处理”，点“开始审稿”。
5. 可以关掉页面，完成后有站内提醒；报告在左侧“审稿记录”里。
6. 改完后在报告里点“上传修改稿复审”，或点“导出”选“Word 文档”“PDF”。

## 怎样检查结果
- 完整审稿：投稿准备度、修改意见、核查结果、三位审稿人的意见；通常 5–10 分钟。
- 快速预审：投稿准备度、修改意见、核查清单；通常 1–3 分钟。
- 选了目标期刊，两种都多一项“投稿要求核对”，完整审稿另多“与目标期刊的差距”。
- 投稿准备度分“可以投”“改后再投”“需要大改”。
- 审前看读稿结果里的页数、字数、参考文献条数、图表数是否与原稿一致。

## 界面演示
- demos/help-review-kind.json：首页的两种审稿对比、向导第 1 步选完整审稿、改选快速预审、稿件怎么处理，共 4 张。

## 读过的前端文件
- frontend-user/src/features/peer-review/routes.tsx
- frontend-user/src/features/peer-review/pages/SubmissionLandingPage.tsx
- frontend-user/src/features/peer-review/components/landing/KindCompare.tsx
- frontend-user/src/features/peer-review/components/wizard/（ReviewWizard.tsx、ReviewKindPicker.tsx、UploadStep.tsx、ManuscriptReadResult.tsx、JournalPickerStep.tsx、ManuscriptMetaForm.tsx、FinalReviewStep.tsx、ReviewQuotaNotice.tsx、WizardRail.tsx）
- frontend-user/src/features/peer-review/components/record/RecordActions.tsx
- frontend-user/src/features/peer-review/lib/（review-kinds.ts、manuscript-privacy.ts、upload-rules.ts、wizard-steps.ts）
- frontend-user/src/shared/lib/peer-review/（entries.ts、review-v2.ts）
