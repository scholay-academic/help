# help-venn-diagram

- 生成方式：页面场景 `/venn-diagram`，未登录，用本机构建的 Scholay 前端 3d441fed6 渲染，不连线上。`scene.mjs help-venn-diagram` 出 5 张：空白页；点“用示例试试”；滚到“每个区域里有什么”；点“加百分比”后滚回“用示例试试”看图；滚到页面说明里的“三组共有”表格。
- 输入：工具自带的示例（features/toolkit/venn/sample.ts），三组虚构的上调基因，前端注明“不是哪项研究的结果”。6 小时 15 个、24 小时 16 个、48 小时 15 个，并集 28 个。
- 区域（自行用 Python 集合运算复算，与页面一致）：只在 6 小时 6 个（BBC3、DUSP1、EGR1、FOS、JUN、SESN1）；只在 24 小时 3 个（POLH、XPC、ZMAT3）；只在 48 小时 5 个（APAF1、BTG2、CCNG1、PLK3、SERPINE1）；只在 6 与 24 小时 4 个（ATF3、FAS、GADD45A、IER3）；只在 24 与 48 小时 5 个（DDB2、PMAIP1、RRM2B、SESN2、TIGAR）；只在 6 与 48 小时 1 个（TNFRSF10B）；三组共有 4 个（BAX、CDKN1A、MDM2、TP53）。百分比（分母 28）：21%、11%、18%、14%、18%、3.6%、14%。
- 不需要接口数据（api 为空）。未应答的只剩 config/code-snippets、config/system、config/promo/summary、invite/campaign、usage-events。
