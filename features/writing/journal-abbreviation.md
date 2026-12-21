---
title: 期刊缩写查询
column: writing
basis: Scholay 前端 3d441fed6（2026-12-19 的 main）
updated: 2026-12-21
---

## 这个功能做什么
输入刊名、ISSN 或缩写，列出候选期刊和各自的“ISO 4 缩写”“NLM 风格缩写”，可以一键复制；也能由缩写反查全称。

## 入口
网址 `/journal-abbreviation`，页面路径“首页 › 在线工具 › 期刊缩写查询”，页面大标题“期刊缩写查询:ISO 4 与 NLM 缩写”。工具列表里的名字“期刊缩写查询”，链接文字“查期刊缩写”。

## 适用条件
- 网页端，不用登录。
- 输入框“刊名、ISSN 或缩写”：期刊全称或其中一部分（中英文都可以）、ISSN（带不带连字符都行）或缩写（带不带点号都行），最多 300 字。
- ISSN 校验位对不上时提示“…不是有效的 ISSN”，不去查询。
- PNAS、NEJM 这类简称多数查不到，提示换成期刊全称或 ISSN。
- 输入存在 sessionStorage：刷新、去期刊页再回来都不丢，关掉标签页就没有了。

## 操作步骤
1. 在“刊名、ISSN 或缩写”框里输入，点“查询”或按回车；或点“试试:”后面的示例（Frontiers in Psychology、J. Biol. Chem.、Proc Natl Acad Sci U S A、0031-9007）。
2. 状态行写“找到 N 本期刊”（按 ISSN 查时写“按 ISSN … 找到 N 本期刊”），候选多时写“找到 N 个候选,先列出最接近的 5 个”。
3. 每本刊一张卡片：刊名（链到站内期刊页，新标签页打开）、ISSN，下面两格“ISO 4 缩写”“NLM 风格缩写”，各有“复制”按钮。缩写与输入一致的那本排最前，标“与输入的缩写一致”。
4. NLM 风格缩写下写“由 ISO 4 缩写去掉点号换算”的是换算值，可以点“到 NLM 目录核对”。数据里没有缩写时写“没有登记”或提示按 ISO 4 的规则自己缩写。
5. 不是要找的那本，点“再看 N 个候选”，一次查询最多看 20 个候选。

## 怎样检查结果
- 对照目标期刊作者须知要求的写法：ICMJE（Vancouver）用 MEDLINE/NLM 缩写、不带点号；GB/T 7714—2025 西文刊名可按 ISO 4 缩写（不缩写也符合）；APA 第 7 版写全称。
- 医学期刊以 NLM 目录（NLM Catalog）里的正式缩写为准；同一份参考文献表只用一种写法。
- 页面下方指南“写参考文献和投稿时该用哪种缩写”“NLM 缩写是怎么来的,和 ISO 4 缩写有什么不同”列出规则与例外（限定语、U.S.A. 写作 U S A 等）。

## 界面演示
- demos/help-journal-abbr-iso4.json：空白页、点示例“Frontiers in Psychology”后的 3 个候选、点示例“Proc Natl Acad Sci U S A”后的 PNAS 卡片、页面指南里各规范的刊名写法表，共 4 张。期刊检索与缩写是录入的示例应答，不是线上实际查询。

## 读过的前端文件
- frontend-user/src/features/toolkit/pages/JournalAbbreviationPage.tsx
- frontend-user/src/features/toolkit/journalabbr/AbbrResultCard.tsx
- frontend-user/src/features/toolkit/journalabbr/api.ts
- frontend-user/src/features/toolkit/journalabbr/query.ts
- frontend-user/src/shared/api/journal-contract.ts
- frontend-user/src/shared/site/toolpages.json（journal-abbr 的说明与指南）
- frontend-user/src/shared/site/tools.json
