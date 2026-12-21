# help-logout-all

- 生成方式：页面场景 `/settings/security`，带一个只为登录态存在的最小 session（claw-demo-security），用本机构建的 Scholay 前端 3d441fed6 渲染，不连线上。`scene.mjs help-logout-all` 出 2 张：页面全貌（1280 宽视口一屏装下“登录设备”）、点“修改”后的修改密码弹窗。
- 示例数据（虚构）：用户“林屿”，demo@example.invalid，已设密码，未绑手机号，绑定微信（绑定于 2026-03-02），最近登录 2026-12-20 21:40（北京时间）；已授权的应用、分享出去的图均为空。
- 录入接口：/user/profile、/user/connections、/config/system（只开微信登录）、/user/oauth/apps、/user/result-shares。未应答的只剩 config/code-snippets、invite/campaign。
- 没有截“退出所有设备?”确认框：按钮与行标题同为“退出所有设备”，按文字点击会点到行标题。确认框的文字见功能说明。
