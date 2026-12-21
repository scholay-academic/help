# help-reference-checker

- 生成方式：页面场景 `/reference-checker`，未登录，用本机构建的 Scholay 前端 3d441fed6 渲染，不连线上。`scene.mjs help-reference-checker` 出 4 张：空白页、点“填入示例”、点“开始核对”、滚到“核对完成,共 4 条”。
- 输入：页面自带的“填入示例”4 条（LeCun 等 2015 Nature；He 等 2016 CVPR；Vaswani 等，年份故意写成 2019；第 4 条是前端注明的虚构文献）。
- 录入接口 POST /public/references/check 的示例应答，按公开题录写成：
  1. 已核对：Deep learning，Nature 521(7553):436-444，2015，DOI 10.1038/nature14539；
  2. 已核对：Deep Residual Learning for Image Recognition，CVPR 2016，770-778，DOI 10.1109/CVPR.2016.90；
  3. 有出入：年份 2019 → 2017（NeurIPS 30，2017；arXiv:1706.03762），无 DOI；
  4. 没查到。
  allowance：limit 20，remaining 16。没有填 paper_id，所以不出“在本站查看这篇文献”链接。
- 这是界面演示，结论不是线上服务实际查询得到的。未应答的只剩 config/code-snippets、config/system、config/promo/summary、invite/campaign、usage-events。
