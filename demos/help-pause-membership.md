# help-pause-membership

- 功能说明：features/account/pause-membership.md
- 生成方式：rssd 的界面演示（`stage:` 场景，场景文件即同目录的 help-pause-membership.json）。打开“会员与经费”，依次点“暂时用不上”“最近用得少”，共 3 张。
- 示例数据：虚构账户“林屿”，Pro 月度会员，2027-01-11 到期。“还剩 N 天”按渲染当天计算；过了 2027-01-10 要把到期日往后改，否则页面上没有“暂时用不上”。
- 前端：06de6a541，用本机构建渲染，不连线上。
