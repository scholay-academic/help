---
title: 三线表
column: writing
basis: Scholay 前端 ff1a42388
updated: 2026-12-22
---

## 这个功能做什么
把粘贴的表格排成三线表，下载 Word，或复制到 Word、WPS 与 LaTeX。

## 入口
“首页 › 在线工具 › 三线表”，网址 `/three-line-table`，页面标题“三线表在线生成器”。

## 适用条件
- 免费，不用登录，数据只在浏览器里处理；草稿存在当前标签页，关掉就清空。
- 可粘贴 Excel、WPS、Word 或网页里的表格，也可粘贴制表符分隔的文字、CSV、Markdown 表格。最多读取前 300 行、30 列。
- 表头最多两层。

## 操作步骤
1. 粘贴到“粘贴表格”，第一行是表头；“用示例试试”载入示例。
2. 填“表号”“表题”“表注”。表注一行一条，没有一行以“注”或“资料来源”开头时，第一行前自动加“注:”。
3. 选“表头行数”（一层、两层）、“线的粗细”（1.5 / 0.75 磅、1 / 0.5 磅）、“表头文字”（不加粗、加粗）。
4. 点“下载 Word”“复制到 Word / WPS”或“复制 LaTeX”；“查看 LaTeX 代码”展开代码。

## 怎样检查结果
- 输入框下写“认出 15 行、6 列”，行数含表头，应与原表一致。
- 右侧预览第一列左对齐，其余居中；表号表题在顶线上方，表注在底线下方。
- 表身里的合并单元格只在第一格保留文字，其余留空，要对照原表。
- 工具只排版，不改数字、行名和小数位。

## 界面演示
- demos/help-three-line-table.json：空白页、载入示例、LaTeX 代码、页面说明里改过的表，共 4 张。

## 读过的前端文件
- frontend-user/src/features/toolkit/pages/ThreeLineTablePage.tsx
- frontend-user/src/features/toolkit/threeline/（model.ts、sample.ts）
- frontend-user/src/shared/site/toolpages.json
- frontend-user/src/shared/site/tools.json
