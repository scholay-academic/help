---
title: 撤销项目的分享链接
column: library
basis: Scholay 前端 06de6a541
updated: 2026-12-29
---

## 这个功能做什么
列出一个项目仍有效的文献分享链接，可以逐条撤销，让链接和提取码立刻失效。

## 入口
- “我的资源”→ 项目 →“文献集”→“分享”→“已生成的分享”。
- 手机在项目页点“分享项目”图标。

## 适用条件
- 需要登录，只能撤销自己生成的链接。
- 列表只含这个项目还有效的链接；过期的、单篇文献的分享不在里面。没有有效链接时不显示这一块。
- 每个账号最多 200 条有效分享。一条链接最多含 500 篇，超过时只含最新加入的 500 篇。

## 操作步骤
1. 点“分享”，在“已生成的分享”里按链接、日期和提取码找到那条。
2. 点右端的垃圾桶图标（“撤销”），在“撤销这条分享?”里点“撤销”。
3. 需要新链接时，选好提取码、是否允许保存和有效期，点“生成分享链接”。

## 怎样检查结果
- 这一条从列表里消失，条数减 1。
- 打开旧链接显示“分享已被撤销”；到期的链接显示“分享链接已过期”。
- 已经保存到别人“我的资源”里的文献不受影响。撤销后不能恢复。
- 链接里的篇目在生成时固定，之后项目里增减文献不影响已有链接。

## 界面演示
- demos/help-revoke-share.json：文献集、“分享项目”面板，共 2 张。
- demos/help-revoke-share-done.json：撤销后的列表，1 张。
- demos/help-revoked-link.json：打开已撤销的链接，1 张。

## 读过的前端文件
- frontend-user/src/shared/components/share/ShareSheet.tsx
- frontend-user/src/shared/api/library-share.ts
- frontend-user/src/features/library/pages/LibraryPapersView.tsx
- frontend-user/src/features/library/pages/SharedReceivePage.tsx
- frontend-user/src/features/library/pages/mobile/MobileFolderPage.tsx
