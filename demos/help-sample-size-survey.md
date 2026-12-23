# help-sample-size-survey

- 功能说明：features/assistant/sample-size-calculator.md
- 生成方式：rssd 的界面演示（`stage:` 场景，场景文件即同目录的 help-sample-size-survey.json）。打开本机构建的前端，依次点“估计一个率或均数”“相对误差”，再滚动到页面说明里的对照表，共 4 张。
- 示例数据：页面自带的默认参数（预计的率 0.5、误差 0.05、置信水平 95%），计算由前端在浏览器里完成，没有录入接口应答。385、1537 和有限总体校正的 323 已用 R 按公式另行复算，与界面一致。
- 前端：0bd9ae7ca，不连线上。
