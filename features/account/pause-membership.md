---
title: 暂停会员
column: account
basis: Scholay 前端 06de6a541
updated: 2026-12-27
---

## 这个功能做什么
快到期的付费会员暂停 30 天，剩余时长原样保留，恢复后接着算。

## 入口
“账号设置”→“会员与经费”→“当前套餐”右侧的“暂时用不上”→“最近用得少”→“确认暂停”。只在电脑网页上有；手机“我的”的会员卡只有暂停后的“恢复会员”。

## 适用条件
- 付费会员在有效期内，离到期不超过 15 天，剩余至少 1 天。
- 365 天内没有暂停过；没有还能付款的会员订单。不满足时点“最近用得少”出现的是“也可以用经费继续”。

## 操作步骤
1. 点“暂时用不上”，选“最近用得少”。
2. 看“暂停会员 30 天”的说明，点“确认暂停”，当场生效。
3. 提前恢复：点“恢复会员”，在“立即恢复会员”里点“恢复”。这次暂停照样计入次数。

## 怎样检查结果
- 会员名旁边是“暂停中”，下面写着剩余天数和自动恢复的日子；暂停期间按免费档使用，不能续费或升级。
- 新到期时刻 = 恢复那一刻 + 暂停时剩下的时长。自动恢复后有站内信“会员已恢复”，写明到期时间。

## 界面演示
- demos/help-pause-membership.json：会员卡、四个原因、暂停说明，共 3 张。
- demos/help-pause-membership-done.json：暂停中的会员卡、恢复确认框，共 2 张。

## 读过的前端文件
- frontend-user/src/features/settings/pages/MembershipPage.tsx
- frontend-user/src/features/settings/components/membership/PlanCard.tsx
- frontend-user/src/features/settings/components/membership/RetentionDialog.tsx
- frontend-user/src/features/settings/components/membership/use-resume-membership.ts
- frontend-user/src/features/settings/lib/membership-retention.ts
- frontend-user/src/features/settings/api/membership-retention.ts
- frontend-user/src/features/settings/components/mobile/MobileAssetsCard.tsx
- 条件和时长的算法另核对了同一提交的后端代码
