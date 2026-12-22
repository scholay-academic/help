# help-forest-plot-models

- 功能说明：features/assistant/forest-plot-maker.md
- 生成方式：rssd 的界面演示（`stage:` 场景，场景文件即同目录的 help-forest-plot-models.json）。打开本机构建的前端，依次点“用示例试试”“固定效应”，两种模型各截森林图和“合并结果”，连同空白页共 5 张。
- 示例数据：页面自带的 13 项卡介苗试验（Colditz 等 1994，R 包 metadat 的 dat.bcg），计算由前端在浏览器里完成，没有录入接口应答。两种模型的合并值、权重、Q、I²、τ² 和预测区间已用 R 按公式另行复算，与界面一致。
- 前端：ff1a42388，不连线上。
