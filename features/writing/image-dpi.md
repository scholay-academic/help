---
title: 论文图片改 DPI
column: writing
basis: Scholay 前端 06de6a541
updated: 2026-12-29
---

## 这个功能做什么
把 PNG、JPEG 图片里记录的 DPI 改成目标值，不改像素，并按期刊栏宽检查像素够不够。

## 入口
“首页 › 在线工具 › 论文图片改 DPI”，网址 `/image-dpi`。

## 适用条件
- 不用登录，图片不上传，在浏览器里处理；刷新页面后列表清空。
- PNG 或 JPEG，一次最多 20 张，每张不超过 50 MB。不处理 TIFF，也不转换格式。

## 操作步骤
1. 点“选择图片”或把图片拖进来；“用示例试试”加入示例图。
2. 在“目标 DPI”选“300”“600”“1200”，或选“自定义”填 1 到 65535 的整数。
3. 在“按栏宽检查”选“单栏”（90 mm）、“1.5 栏”（140 mm）、“双栏”（190 mm），或选“自定义”填 10 到 500 的整数（毫米）。
4. 点图片旁的“下载”，或“全部下载(ZIP)”。文件名加“-300dpi”这样的后缀，压缩包名为“论文图片-300dpi.zip”。

## 怎样检查结果
- 每张图列出像素、“文件里记录”的 DPI、按原记录和按目标 DPI 各能印多大。
- 栏宽检查写明需要多少像素宽；不够时写出差多少、最宽能排多少毫米、排满时的实际 dpi。
- 把下载的文件再加进来，“文件里记录”应是目标 DPI，像素与原图相同。

## 界面演示
- demos/help-image-dpi.json：空白页、载入示例（单栏够）、换成双栏（不够）、指南里的像素表，共 4 张。

## 读过的前端文件
- frontend-user/src/features/toolkit/pages/ImageDpiPage.tsx
- frontend-user/src/features/toolkit/imagedpi/（DpiImageCard.tsx、ImageDropzone.tsx、columns.ts、dpi.ts、sample.ts、useImageFiles.ts）
- frontend-user/src/shared/site/toolpages.json
- frontend-user/src/shared/site/tools.json
