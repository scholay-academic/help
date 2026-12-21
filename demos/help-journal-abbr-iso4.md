# help-journal-abbr-iso4

- 生成方式：页面场景 `/journal-abbreviation`，未登录，用本机构建的 Scholay 前端 3d441fed6 渲染，不连线上。`scene.mjs help-journal-abbr-iso4` 出 4 张：空白页；点示例“Frontiers in Psychology”；点示例“Proc Natl Acad Sci U S A”；滚到指南表格里的“GB/T 7714—2025”。
- 录入接口（按请求体区分）：
  - POST /public/journals/search，name “Frontiers in Psychology”：3 个候选 Frontiers in Psychology（ISSN 1664-1078）、Frontiers in Psychiatry（1664-0640）、Frontiers in Human Neuroscience（1662-5161）。
  - POST /public/journals/search，name “proc national acad sci united states america”（前端把 Natl、U S A 换成全称后的检索词）：1 个候选 Proceedings of the National Academy of Sciences of the United States of America（0027-8424、1091-6490）。
  - POST /public/journals/abbreviations：Front. Psychol. / Front Psychol；Front. Psychiatry / Front Psychiatry；Front. Hum. Neurosci. / Front Hum Neurosci；Proc. Natl. Acad. Sci. U.S.A. / Proc Natl Acad Sci U S A。nlm_basis 都是 recorded。
- 刊名、ISSN 和缩写按公开的 NLM 目录与 ISSN 登记写成；期刊 id 和 seo_slug 是虚构的内部编号。这是界面演示，不是线上服务实际查询得到的。
- 未应答的只剩 config/code-snippets、config/system、config/promo/summary、invite/campaign、usage-events。
