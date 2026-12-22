---
title: 退订邮件与通知设置
column: account
basis: Scholay 前端 ff1a42388（2026-12-21 的 main）
updated: 2026-12-22
---

## 这个功能做什么
停止接收 Scholay 的某一类邮件：从邮件里的“退订”链接办理，或在“账号设置”的“通知”页拨开关。同一页还能管会员到期短信和个性化推荐。

## 入口
- 邮件里的“退订”链接，打开 `/unsubscribe`。
- “账号设置”页左侧“账号”分组下的“通知”（网址 `/settings/notifications`）。

## 适用条件
- 退订页不用登录，电脑和手机浏览器都能打开。通知页需要登录，手机打开同一个网址。
- 不区分会员档次。没有绑定邮箱或手机号时开关照常能拨，行内标“未绑定邮箱”或“未绑定手机号”，写明绑定后才会发送，并给出“去绑定”。
- 默认值：服务通知邮件开、会员到期短信开、优惠与活动邮件关、个性化推荐开。

## 操作步骤
1. 点优惠邮件里的“退订”。页面标题“不再接收优惠与活动邮件”，说明“优惠与活动邮件将不再发送。”。服务通知邮件里的链接对应“不再接收服务通知邮件”，说明“会员到期、订单未支付、AI 用量恢复这类邮件将不再发送,站内信照常。”。
2. 点“确认退订”。只打开页面不会退订。
3. 成功显示“已退订”和“可以随时在「设置 → 通知」里重新打开。”，点“打开通知设置”进入通知页。
4. 通知页分“邮件与短信”（服务通知邮件、会员到期短信；“关闭后站内信照常发送。”）和“优惠与推荐”（优惠与活动邮件、个性化推荐）两组，拨动即保存，没有保存按钮。

## 怎样检查结果
- 通知页里对应的开关是关着的，刷新后仍然关着。
- 保存失败时提示“保存失败”，开关回到原来的位置。
- 退订失败显示“退订失败”，可点“重试”；“退订链接无效”时从最近一封邮件重新打开链接，或到通知页关闭。

## 界面演示
- demos/help-unsubscribe-email.json：退订页、已退订、通知设置页，共 3 张。

## 读过的前端文件
- frontend-user/src/features/settings/routes.tsx
- frontend-user/src/features/settings/pages/UnsubscribePage.tsx
- frontend-user/src/features/settings/pages/NotificationsPage.tsx
- frontend-user/src/features/settings/api/unsubscribe.ts
- frontend-user/src/features/settings/api/notify-prefs.ts
- frontend-user/src/features/settings/lib/notify-prefs.ts
- frontend-user/src/features/settings/components/shell/SettingsNav.tsx
