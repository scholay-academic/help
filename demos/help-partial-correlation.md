# help-partial-correlation

- 功能说明：features/assistant/claw-partial-correlation.md
- 生成方式：科研助手会话场景，三轮编排的问答，回复里的 fig1.png、fig2.png 放在 Center 的 scenes/help-partial-correlation/。用本机构建的 Scholay 前端 06de6a541 渲染，不连线上；示例账号“林屿”是虚构用户。共 6 张：开头、第 1–3 轮对话、两张图。
- 数据：R 自带的 state.x77，50 行 8 列，另加州名一列。
- 结果：r = 0.3403、0.6199、0.5822；偏相关 −0.0324，t = −0.222，df = 47，P = 0.825，95% CI −0.311～0.251；反方向 0.503；去掉阿拉斯加 0.469、0.139（P = 0.348）；分段 r = 0.589、0.064、−0.585（14、27、9 个州）。
- 未应答的接口只有站点配置类读取。

计算和画图脚本与 help-correlation-heatmap 共用，见 demos/help-correlation-heatmap.md。
