---
title: “用经费继续”每月上限
column: account
basis: Scholay 前端 06de6a541
updated: 2026-12-29
---

## 这个功能做什么
限制“用经费继续”每个自然月最多扣多少科研经费。

## 入口
- “账号设置”→“会员与经费”→“经费”→“每月上限”→“设置”（`/settings/membership`）。
- 对话里到了上限时，提示上的“调整上限”。
- 手机在“我的”→“用经费继续”下面的“每月上限”→“设置”。

## 适用条件
- 需要登录，并且“用经费继续”开着；关着时没有这一行。
- 可选“不设上限”、500、1,000、2,000、5,000 经费或“自定义”（0 到 10,000,000 的整数，0 = 不设上限）。默认不设上限。

## 操作步骤
1. 点“每月上限”右侧的“设置”。
2. 选一个金额，或点“自定义”填写。
3. 点“保存”。

## 怎样检查结果
- 提示“已保存每月上限”，这一行变成“1,000 经费 · 本月已用 820 经费”；取消上限时提示“已取消每月上限”。
- 到上限后出现“已达上限”，不再扣经费。能用“自动”模型的账号改用“自动”模型，其他账号在 AI 用量用完后停下。
- 按北京时间的自然月计算，设置之前本月已扣的也算在内；设得比已用的低，马上就是“已达上限”。“本月已用”向上取整。
- 越过上限的那一轮照常结算，可能略微超出。

## 界面演示
- demos/help-credit-cap.json：经费一块、上限弹窗、选中 1,000 经费，共 3 张。
- demos/help-credit-cap-saved.json：保存后，1 张。
- demos/help-credit-cap-reached.json：已达上限，1 张。

## 读过的前端文件
- frontend-user/src/features/settings/components/billing/BalanceCard.tsx
- frontend-user/src/features/settings/components/mobile/MobileAssetsCard.tsx
- frontend-user/src/shared/components/payg-cap-dialog.tsx
- frontend-user/src/shared/components/quota-recovery.tsx
- frontend-user/src/shared/components/chat/QuotaComposerStrip.tsx
- frontend-user/src/shared/lib/payg-cap.ts
- frontend-user/src/shared/lib/quota-display.ts
- frontend-user/src/shared/api/payg-cap.ts
