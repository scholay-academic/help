---
title: 更换 PDF
column: library
basis: Scholay 前端 06de6a541
updated: 2026-12-25
---

## 这个功能做什么
给“我的资源”里的一篇文献换上另一份 PDF，例如用正式发表版替换预印本。文献条目、所在项目保持不变。

## 入口
“我的资源”→ 项目 →“文献集”→ 文献行上的“PDF”徽章 →“更换 PDF”。还没有上传过 PDF 时徽章是“PDF·缺失”，菜单里是“补上 PDF”。手机在文献的操作面板里点“基本信息与 PDF”。

## 适用条件
- 需要登录。只收 PDF，最大 50 MB，文件仅本人可见。
- 上传成功后旧文件不可恢复。

## 操作步骤
1. 点“PDF”徽章，核对当前文件名；拿不准时点“查看 PDF”打开看。阅读页没有下载按钮，留底用自己电脑上的文件。
2. 点“更换 PDF”，把新文件拖进上传区，或点“浏览文件”。
3. 点右下角“更换 PDF”。上传中可以点“终止”或“取消上传”。
4. 只换文件，不改文献信息。期刊、DOI 等在“基本信息”页签里另改。

## 怎样检查结果
- 提示“已更换 PDF”，徽章里显示新文件名；点“查看 PDF”看首页。
- 文献在项目里时，项目按新文件重新整理，稿件里已有的引用会尽量对应到新文件里的同一段。
- 选错文件类型时提示“这不是 PDF 文件(文件名)”，旧文件不受影响。

## 界面演示
- demos/help-replace-pdf.json：文献集、PDF 徽章菜单、更换 PDF 页签（上半和提醒），共 4 张。
- demos/help-replace-pdf-done.json：更换并改好文献信息之后，1 张。

## 读过的前端文件
- frontend-user/src/features/library/components/manage/PdfPanel.tsx
- frontend-user/src/features/library/components/manage/pdf-parts.tsx
- frontend-user/src/features/library/components/PaperWorkbenchDialog.tsx
- frontend-user/src/features/library/components/paper-row/chips/PdfChip.tsx
- frontend-user/src/features/library/components/paper-row/chips/StatusChip.tsx
- frontend-user/src/features/library/components/shared/validate-pdf.ts
- frontend-user/src/features/library/components/mobile/MobilePaperActionsSheet.tsx
- frontend-user/src/features/library/lib/paper-status.ts
- frontend-user/src/features/library/api/pdf.ts
- “只换文件、不改文献信息”另按同一提交的后端代码核对过
