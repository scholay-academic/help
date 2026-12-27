---
title: 交叉引用
column: writing
basis: Scholay 前端 06de6a541
updated: 2026-12-27
---

## 这个功能做什么
在智能写作的正文里插入对章节、图、表、公式的引用，号随稿件自动更新。

## 入口
左侧导航“智能写作”→ 打开项目 → 右侧“稿件集”→“论文”页签 → 工具条“交叉引用”。

## 适用条件
- 需要登录，稿件在智能写作的项目里。
- 光标要在正文段落里；在标题、表格、题目、摘要、关键词里时按钮不可用。
- 右侧较窄时按钮只留图标，更窄时收进“⋯”菜单。

## 操作步骤
1. 把光标放在要写“见表 X”的位置，点“交叉引用”。
2. 面板按“章节”“图”“表”“公式”分组，可在“搜索章节、图、表、公式”里查找，点一项插入。
3. 中文稿一并写进“图 / 表 / 式 / 第…节”，英文稿写 Figure / Table / Eq. / Section；光标前已写了就不再补。
4. 插入新表：工具条“表格”，填“表题”，选行数和列数，新表插在光标所在段落后面。

## 怎样检查结果
- 前面加了表或图以后，插入的引用自动换成新号；手打的号不变，要逐处改成交叉引用。
- 没有题注也没有锚的图表在面板里写“未编号”。
- 引用的对象删掉后，正文里显示“?”。
- 导出 PDF 或 Word 后再对一遍（前端注释写明两种导出与编辑器用同一套号，没有实际导出核对）。

## 界面演示
- demos/help-cross-reference.json：稿件、可点的按钮、“交叉引用”面板，共 3 张。
- demos/help-cross-reference-done.json：前面加了一张表以后的稿件和面板，共 2 张。

## 读过的前端文件
- frontend-user/src/features/prism/components/StructEditorToolbar.tsx
- frontend-user/src/features/prism/components/PrismInsertPanels.tsx
- frontend-user/src/features/prism/components/PrismExportMenu.tsx
- frontend-user/src/features/prism/lib/editor-insert.ts
- frontend-user/src/features/prism/lib/cite-render.ts
- frontend-user/src/features/prism/lib/struct-tiptap.ts
- frontend-user/src/features/prism/api/prism.ts
