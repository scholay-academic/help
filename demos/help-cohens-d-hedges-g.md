# help-cohens-d-hedges-g

- 功能说明：features/assistant/effect-size-calculator.md
- 生成方式：rssd 的界面演示（`stage:` 场景，场景文件即同目录的 help-cohens-d-hedges-g.json）。打开本机构建的前端，依次点“两组均数”“英文(APA)”，再滚动到页面说明里 d 与 g 的算法，共 4 张。
- 示例数据：页面自带的默认参数（Borenstein 等 2009 书中的例子），计算由前端在浏览器里完成，没有录入接口应答。d、J、g 与两个置信区间已用 R 另行复算，与界面一致；每组 10 例和误填标准误的数字也由 R 算出。
- 前端：06de6a541，用本机构建渲染，不连线上。
