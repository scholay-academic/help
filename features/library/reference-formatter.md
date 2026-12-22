---
title: 参考文献格式转换
column: library
basis: Scholay 前端 ff1a42388（2026-12-21 的 main）
updated: 2026-12-22
---

## 这个功能做什么
把一份参考文献列表批量转成 GB/T 7714、BibTeX、APA、MLA 或 Chicago。

## 入口
“首页 › 在线工具 › 参考文献格式转换”，网址 `/reference-formatter`。

## 适用条件
- 不用登录。一次最多 200 条，上传文件 2 MB 以内，支持 .bib、.ris、.enw、.txt。
- BibTeX、RIS、EndNote 导出格式在浏览器里解析，马上出结果；DOI 列表逐个到 Crossref 查询；参考文献文字逐条到本站论文库匹配，不登录每天 20 条（与参考文献核对共用），登录后不限条数。
- 只排期刊论文和会议论文，其他类型会标出来，要自己改写。

## 操作步骤
1. 粘贴到“粘贴参考文献”，或点“上传文件”；“用示例试试”载入 4 条 BibTeX。
2. 看框下的“识别为 BibTeX,4 条”；认错时在“按什么读”里指定。
3. DOI 列表和参考文献文字要点“开始转换”，中途可以“停止”。
4. 在“转换成”里选格式。GB/T 7714 按原来的顺序编号；APA、MLA、Chicago 可在“顺序”里选“按作者字母排序”或“保持原来的顺序”。
5. 点“复制全部”（纯文本）、“复制到 Word”（保留斜体）或“下载 .txt”（BibTeX 是“下载 .bib”）。

## 怎样检查结果
- 结果上方写“共 4 条:转换了 4 条;1 条不是期刊或会议论文,要按它的类型改写”，总数应与原列表一致。
- 每条下面有来源标签和“原条目”，黄色标签的条目带提醒。
- 缺作者、年份、刊名的条目提示缺了什么；没有匹配到的原样保留。
- 题名大小写照原样输出；GB/T 7714 的结果不带 DOI。

## 界面演示
- demos/help-reference-formatter.json：空白页、示例转成 GB/T 7714、改选 APA，共 3 张。

## 读过的前端文件
- frontend-user/src/features/toolkit/pages/ReferenceFormatterPage.tsx
- frontend-user/src/features/toolkit/refformat/（detect.ts、model.ts、record.ts、sample.ts、OutputList.tsx）
- frontend-user/src/shared/site/toolpages.json
- frontend-user/src/shared/site/tools.json
