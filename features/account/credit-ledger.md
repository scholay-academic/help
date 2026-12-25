---
title: 经费明细
column: account
basis: Scholay 前端 06de6a541
updated: 2026-12-25
---

## 这个功能做什么
按时间列出科研经费的每笔进出和记账后的结余，用来查经费是哪天、因为什么变动的。

## 入口
- “账号设置”→“会员与经费”→“经费”标题右侧的“经费明细”。
- “账号设置”→“账单与发票”→“经费明细”页签（`/settings/billing?records=ledger`）。
- 手机在“我的”→“账单与发票”→“经费流水”，只显示最近 50 条，没有结余和类型筛选。

## 适用条件
- 需要登录。每页 20 条，新的在前；可以按类型筛选，没有月份筛选和导出。
- “用经费继续”开着、AI 用量用完后才按实际用量扣经费。

## 操作步骤
1. 打开“经费明细”，看每行的名称、时间、金额和“结余”。
2. 右上角“全部类型”可以只看一种，例如“用经费继续(当天合计)”“充值到账”“兑换码”“退款”“邀请奖励”。

## 怎样检查结果
- 最上面一行的“结余”等于“会员与经费”页的余额；每行结余等于下面一行的结余加上本行金额。
- 本月各行“用经费继续(当天合计)”相加，等于“每月上限”一行的“本月已用”（该处向上取整；按北京时间的自然月算）。
- “用经费继续”的扣费按天合并，时间是这一段第一笔扣费的时刻，金额会随当天使用增加。当天中途有充值、兑换码等其他进出时，之后的扣费另起一行。明细不写是哪次对话扣的。
- “充值到账”对得上“充值”页签里“已支付”订单的“到账经费”。

## 界面演示
- demos/help-credit-ledger.json：经费余额与每月上限、经费明细、充值订单，共 3 张。

## 读过的前端文件
- frontend-user/src/features/settings/components/billing/CreditLedger.tsx
- frontend-user/src/features/settings/components/billing/BalanceCard.tsx
- frontend-user/src/features/settings/lib/billing-labels.ts
- frontend-user/src/features/settings/pages/BillingPage.tsx
- frontend-user/src/features/settings/pages/MembershipPage.tsx
- frontend-user/src/features/settings/pages/mobile/MobileBillingPage.tsx
- frontend-user/src/features/settings/api/membership.ts
- frontend-user/src/shared/lib/payg-cap.ts
- frontend-user/src/shared/lib/quota-display.ts
- 扣费合并与分行的规则另按同一提交的后端代码核对过
