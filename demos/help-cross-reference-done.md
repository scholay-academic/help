# help-cross-reference-done

- 功能说明：features/writing/cross-reference.md
- 生成方式：rssd 的界面演示（`stage:` 场景，场景文件即同目录的 help-cross-reference-done.json）。直接载入已经加了新表、已插入交叉引用的稿件，点最后一段，再点“交叉引用”，共 2 张。
- 示例数据：虚构账户“林屿”和一份示例稿件。表里的数由 R 自带的 penguins 数据算出（344 行，喙长、喙深、体重各 342 个有效值）；参考文献是真实论文 Horst 等 2022。与 help-cross-reference 是同一份稿件，前面多一张“测量指标与单位”；编号由前端算出。
- 前端：06de6a541，用本机构建渲染，不连线上。
