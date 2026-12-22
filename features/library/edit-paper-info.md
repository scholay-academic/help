---
title: 文献信息（基本信息）
column: library
basis: Scholay 前端 0bd9ae7ca
updated: 2026-12-22
---

## 这个功能做什么
手动补全或改正一篇文献的标题、作者、期刊 / 会议、年份、DOI 和摘要。

## 入口
“我的资源”→ 项目 →“文献集”→ 文献行上的“基本信息”徽章 →“手动编辑”（六项全缺时叫“手动填写”）。

## 适用条件
- 需要登录。手机上用同样的保存规则，没有右侧的实时预览。
- 标题、作者、年份缺任何一项，徽章是黄色的“基本信息·待补全”；六项全缺是灰色的“基本信息·缺失”；其余是绿色的“基本信息”。
- 摘要最多 1500 字，年份最多 4 位数字。没有卷、期、页码的输入框。

## 操作步骤
1. 点徽章，看清单，例如“缺少作者 / 年份 · 建议补全”，点“手动编辑”。
2. 在“文献信息”弹窗的“基本信息”页签里修改。作者用分号分隔；没有分号时才按逗号分隔。
3. 表单右上方显示“N 处修改 · 未保存”，右侧“实时预览”同步变化。点“保存修改”；“撤销修改”回到打开时的内容。
4. 有未保存的修改时切页签或关闭，会问“有 N 处修改未保存,放弃?”，可选“放弃修改”或“继续编辑”。

## 怎样检查结果
- 提示“已保存”，徽章变绿，文献行显示新的作者、期刊和年份。
- 点“引用”，引用按改过的信息生成。
- 手动填的内容优先于在线论文的信息；已关联在线论文的文献，清空某项并保存，该项恢复为在线论文的信息。没有在线信息时标题不能为空，提示“标题不能为空”。

## 界面演示
- demos/help-edit-paper-info.json：文献集列表、基本信息清单、文献信息弹窗，共 3 张。

## 读过的前端文件
- frontend-user/src/features/library/components/PaperWorkbenchDialog.tsx
- frontend-user/src/features/library/components/manage/MetadataPanel.tsx
- frontend-user/src/features/library/components/shared/MetadataFields.tsx
- frontend-user/src/features/library/hooks/useMetadataForm.ts
- frontend-user/src/features/library/components/paper-row/LibraryPaperRow.tsx
- frontend-user/src/features/library/components/paper-row/chips/BasicInfoChip.tsx
- frontend-user/src/features/library/components/mobile/MobilePaperManageSheet.tsx
- frontend-user/src/features/library/lib/paper-status.ts
- frontend-user/src/shared/components/CitationDialog.tsx
- frontend-user/src/shared/lib/citation.ts
