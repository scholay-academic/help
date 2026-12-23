---
title: 待支付订单
column: account
basis: Scholay 前端 0bd9ae7ca
updated: 2026-12-23
---

## 这个功能做什么
列出已发起支付、还没付完的订单，可以接着付或取消。会员订单和科研经费充值都在这里。

## 入口
“账号设置”页左侧“会员与账单”分组下的“会员与经费”（`/settings/membership`）最上方的“待支付订单”。手机在“我的”页。没有待支付订单时整块不显示。

## 适用条件
- 需要登录。同一时间只保留一笔待支付订单，下新单时自动取消旧单。
- 付款期限是建单后 2 小时；离期限不到 2 分钟的订单不再列出。小程序里发起的订单只能回小程序付。
- 手机网页只能用支付宝，微信订单在手机网页上不能继续。

## 操作步骤
1. 核对订单名、金额、支付方式和“… 前付款有效”。
2. 点“继续支付”：微信订单打开“微信扫码支付”窗口，支付宝订单重新打开收银台。
3. 不要了点“取消订单”，占用的优惠券退回。

## 怎样检查结果
- 充值付款后提示“支付成功,N 经费已到账”，这一行消失，“账单与发票”对应页签出现“已支付”的订单。“账单与发票”只列已支付的订单。
- 弹窗里的失效状态：“这笔订单已失效”（在别处换过或取消过）、“这笔订单已超过支付时限”。
- 取消失败提示“取消订单失败”和原因；发起支付宝失败提示“发起支付失败,未产生扣款”。

## 界面演示
- demos/help-pending-order.json：账单与发票页、待支付订单、订单已失效的弹窗，共 3 张。

## 读过的前端文件
- frontend-user/src/features/settings/components/billing/PendingOrders.tsx
- frontend-user/src/features/settings/components/billing/OrdersList.tsx
- frontend-user/src/features/settings/pages/MembershipPage.tsx
- frontend-user/src/features/settings/pages/BillingPage.tsx
- frontend-user/src/features/settings/components/coupons/MyCoupons.tsx
- frontend-user/src/features/settings/api/membership.ts
- frontend-user/src/shared/components/wechat-pay-dialog.tsx
- frontend-user/src/shared/lib/payment-environment.ts
- frontend-user/src/shared/lib/recharge-feedback.ts
