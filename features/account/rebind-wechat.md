---
title: 第三方账号的绑定与解绑（微信）
column: account
basis: Scholay 前端 b821a592e
updated: 2026-12-31
---

## 这个功能做什么
查看账号绑了哪些第三方登录方式，解绑旧的，绑定新的。

## 入口
- “账号设置”→“账户安全与登录”→“第三方账号”（`/settings/security`）。

## 适用条件
- 需要登录，只能在电脑网页上操作；手机的“已连接账号”只能查看，并且不列微信。
- 至少还有一种别的登录方式（邮箱、手机号或另一个第三方账号，密码不算），否则写着“当前唯一的登录方式,无法解绑”，没有“解绑”按钮。
- 未绑定的 Google 写着“暂未开放绑定”；抖音只在小程序里登录时使用，网页上不能解绑。

## 操作步骤
1. 点微信右侧的“解绑”，在“解绑微信?”里点“解绑”。
2. 点“绑定”，用新微信扫“绑定微信”弹窗里的二维码，在手机上确认。

## 怎样检查结果
- 解绑后写“未绑定”，页头的登录方式数减 1。
- 绑定后提示“已绑定微信”，写着新微信的昵称和“绑定于”日期。
- 用新微信扫码登录直接进入原账号；出现“确认微信授权”说明这个微信没有绑定账号，确认会注册新账号。
- 绑定失败时弹窗里写原因，并有“重新扫码”。

## 界面演示
- demos/help-rebind-wechat.json：账户安全页、解绑确认框，共 2 张。
- demos/help-rebind-wechat-unbound.json：解绑之后，1 张。
- demos/help-rebind-wechat-done.json：绑定新微信之后，1 张。
- demos/help-rebind-wechat-only.json：微信是唯一的登录方式，1 张。

## 读过的前端文件
- frontend-user/src/features/settings/pages/SecurityPage.tsx
- frontend-user/src/features/settings/components/security/ThirdPartySection.tsx
- frontend-user/src/features/settings/components/security/ContactCredentialDialog.tsx
- frontend-user/src/features/settings/api/connections.ts
- frontend-user/src/features/settings/pages/mobile/MobileConnectionsPage.tsx
- frontend-user/src/features/auth/components/WeChatQRDialog.tsx
- frontend-user/src/features/auth/components/WeChatQRPanel.tsx
- frontend-user/src/features/auth/components/OAuthConfirmPanel.tsx
- frontend-user/src/features/auth/components/auth-titles.ts
