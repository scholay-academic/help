---
title: 修改记录
column: writing
basis: Scholay 前端 0bd9ae7ca
updated: 2026-12-22
---

## 这个功能做什么
在智能写作里按时间列出稿件的每一次修改，可以只看某一次改了什么，也可以和当前稿件比较，给版本加标签，并让助手恢复某一处。

## 入口
左侧导航“智能写作”→ 打开写作项目 → 右侧“稿件集”→ 页签栏右端的“修改记录”。

## 适用条件
- 需要登录，项目里要有稿件。
- 打开修改记录时稿件只读，对话照常可用。
- 没有整篇还原按钮。恢复某一处要在对话里交给助手，计入 AI 用量；自己复制旧内容再粘贴不计入。

## 操作步骤
1. 点“修改记录”。右边是时间线，由新到旧：AI 的修改一轮一条，标题是当时的要求；自己连续的编辑合并成一条，写“编辑了 N 处”；第一版写“新建稿件”。更早的点“更早的记录”。
2. 点一条记录。左边显示那一版稿件，上方写“这一次改了 N 处 · 点页边的线看每一处”。新字带下划线，删掉的字划线，删掉的段落留在原处划线。
3. 切到“与当前稿件比较”，看从那一版到现在的全部变化，上方写“从这一版到现在共有 N 处不同”。最新的一条没有这个切换。
4. 点页边的线打开卡片，点“让助手恢复这一处”。修改记录关闭，这一处的原文带进左边的对话输入框，占位文字是“说明要怎样恢复,例如「恢复成引用的样子」(Enter 发送)”。写一句要求，按 Enter 发送。
5. 选中一条记录，点“加标签”，输入“初稿 / 投稿版 / 返修版”等名称，最多 20 个字，按 Enter 保存；已有标签时按钮是“改标签”。
6. 点“返回稿件”继续编辑。

## 怎样检查结果
- 恢复之后，时间线最上面多一条 AI 的记录，点开看只改了要恢复的那一处。
- 回到稿件，确认那一段的位置、引用编号和数字。

## 界面演示
- demos/help-prism-history.json：稿件页、时间线、选中 AI 的一条记录、加标签，共 4 张。

## 读过的前端文件
- frontend-user/src/features/prism/components/PrismHistoryView.tsx
- frontend-user/src/features/prism/components/PrismWorkspaceV2.tsx
- frontend-user/src/features/prism/components/PrismChangeCard.tsx
- frontend-user/src/features/prism/components/PrismReviewBars.tsx
- frontend-user/src/features/prism/components/PrismChatPanel.tsx
- frontend-user/src/features/prism/lib/history-records.ts
- frontend-user/src/features/prism/lib/review-changes.ts
- frontend-user/src/features/prism/api/prism.ts
- frontend-user/src/shared/site/features.json
