---
title: 引用关系图
column: writing
basis: Scholay 前端 06de6a541
updated: 2026-12-25
---

## 这个功能做什么
在智能写作里把稿件中带引用的句子、被引的文献和被引的原文段落连起来，供作者逐句核对。它只展示关系与依据，不判断引用对不对。

## 入口
左侧导航“智能写作”→ 打开写作项目 → 右侧“稿件集”→“引用关系图”。

## 适用条件
- 需要登录，项目里要有稿件，稿件里要有引用；没有时写“稿件里还没有引用”。
- 只有带着原文依据的引用能展开原文段落；用工具条“引用”自己插入的，以及摘要、题注、表格里的引用，只有文献。
- 右侧拖窄或在小屏上，两列变成缩进列表，内容相同。

## 操作步骤
1. 点“引用关系图”。默认“缩略”：左列“原文”，右列“引用的文献”，中间连线。
2. 看线和圆点。实线带原文段落，虚线只引了文献；实心点在本项目，空心点在我的资源、不在本项目，虚线圈是我的资源里没有。
3. 点一句话或一篇文献展开，再点收起；一次只展开一项，连着的线点亮、其余变淡。
4. 文献卡片里列出被引原文，写“第 N 页 · 章节”或“摘要”；来自旧文件的标“较早版本”。点“在原文中查看”，弹窗翻到 PDF 的那一页。
5. 空心点的文献点“加入本项目”（在默认文件夹里写作时没有这个按钮）；虚线圈的点“在线搜索加入”，到学术搜索找到后点“加入我的资源”并选本项目。
6. 切到“详细”：左边铺开全文，带引用的句子有底色；右边每篇文献都展开。
7. 图下方“项目里还没被引用的文献 · N 篇”，点题名打开文献详情。

## 怎样检查结果
- 每条实线都读过原文段落，数字、对象、结论方向与句子一致。
- 每条虚线都打开过原文。
- 在“论文”页签改完句子，再看一遍引用关系图。

## 界面演示
- demos/help-citation-map.json：稿件页、缩略视图、展开的文献卡片、详细视图，共 4 张。

## 读过的前端文件
- frontend-user/src/features/prism/components/PrismCitationMap.tsx
- frontend-user/src/features/prism/components/PrismCitationMapContainer.tsx
- frontend-user/src/features/prism/components/PrismCitationMapList.tsx
- frontend-user/src/features/prism/components/PrismManuscriptBar.tsx
- frontend-user/src/features/prism/components/PrismWorkspaceV2.tsx
- frontend-user/src/features/prism/components/PrismSourceDetail.tsx
- frontend-user/src/features/prism/lib/citation-map.ts
- frontend-user/src/features/prism/lib/manuscript-views.ts
- frontend-user/src/features/prism/api/prism.ts
- frontend-user/src/shared/site/features.json
