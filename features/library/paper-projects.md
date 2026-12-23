---
title: 加入我的资源与调整所在项目
column: library
basis: Scholay 前端 0bd9ae7ca
updated: 2026-12-23
---

## 这个功能做什么
把搜到的论文收进“我的资源”，同时放进一个或几个项目；以后可以调整它所在的项目。

## 入口
- 搜索结果、论文详情页的“加入我的资源”；已加入的显示“已加入”，点它打开“调整所在项目”。
- “我的资源”→ 项目 →“文献集”→ 文献行的“…”→“所在项目…”（默认文件夹里是“加入项目…”）；勾选多篇后，上方有“加入项目…”。

## 适用条件
- 搜索不用登录，加入需要登录。
- 一篇文献可以同时在几个项目里。不在任何项目里的文献放在“默认文件夹”，加入项目后自动从那里移走。

## 操作步骤
1. 点“加入我的资源”，勾选项目；需要时点“新建项目”，填名称后点“新建并勾选”。
2. 点“加入”。一个都没勾时按钮是“放进默认文件夹”。
3. 调整时改勾选，点“保存”；都不选就放回“默认文件夹”。
4. “移出本项目”只影响当前项目；“删除”从所有项目里删掉，上传的 PDF 一并删除，无法恢复。

## 怎样检查结果
- 提示“已加入 N 个项目”，或“已加入我的资源”“放在「默认文件夹」”；按钮变成“已加入”。
- 项目文献集里这一行末尾显示它所在的其他项目，最多两个，其余写成“+N”。
- 移出后提示“已移出本项目”；不在别的项目里的，写明已移到“默认文件夹”。
- 稿件引用过时，移出或删除前提醒“稿件里还有 N 处引用这篇文献”。

## 界面演示
- demos/help-paper-two-projects.json：搜索结果、选择项目（未勾、勾一个、勾两个）、加入后的提示，共 5 张。
- demos/help-project-papers.json：加入后的项目文献集，1 张。

## 读过的前端文件
- frontend-user/src/shared/components/FavoritePaperButton.tsx
- frontend-user/src/shared/components/PaperResultCard/DefaultCard.tsx
- frontend-user/src/shared/lib/library-folders.ts
- frontend-user/src/shared/lib/confirm-cited.ts
- frontend-user/src/features/library/components/CollectProjectPicker.tsx
- frontend-user/src/features/library/components/LibraryBulkToolbar.tsx
- frontend-user/src/features/library/components/paper-row/RowActionsMenu.tsx
- frontend-user/src/features/library/components/paper-row/LibraryPaperRow.tsx
- frontend-user/src/features/library/lib/add-to-projects.ts
