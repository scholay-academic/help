---
title: 退出所有设备
column: account
basis: Scholay 前端 3d441fed6（2026-12-19 的 main）
updated: 2026-12-21
---

## 这个功能做什么
在“账户安全与登录”页的“登录设备”一栏查看最近登录时间，并一次让这个账号在所有设备上的登录失效（包括正在用的这台）。修改密码成功后同样会让所有设备上的登录失效。

## 入口
“账号设置”页左侧“账户安全与登录”（网址 `/settings/security`），页面中部“登录设备”一栏。

## 适用条件
- 网页端，需要已登录。手机端“我的”里的账户安全页没有这一项（前端 mobile 页面里没有“退出所有设备”）。
- 不区分会员档次。
- 目前没有设备列表，也不能单独让某一台设备下线；页面只显示“最近登录”一个时间（为空时这一行不显示）。

## 操作步骤
1. 打开“账户安全与登录”。页头一行写着“{n} 种登录方式 · 最近登录 YYYY-MM-DD HH:mm”。
2. 在“登录设备”一栏核对“最近登录”的时间是不是自己。
3. 点该行右侧的“退出所有设备”，确认框标题“退出所有设备?”，说明“所有设备上的登录将立即失效,包括当前设备。”，点“退出”（不退出点“取消”）。
4. 成功后提示“已退出所有设备,请重新登录”，并就地打开登录框；失败时提示“退出失败”。
5. 怀疑密码泄露时，再到同页“邮箱、手机与密码”的“密码”行点“修改”：弹窗说明“修改成功后,所有设备上的登录会失效,需用新密码重新登录。”，填“当前密码”“新密码”（至少 8 位）“确认新密码”，点“修改密码”。忘记当前密码点“忘记当前密码”。

## 怎样检查结果
- 当前设备立即回到登录框；其他设备上再操作时需要重新登录。
- 重新登录后回到“账户安全与登录”，“最近登录”更新为这次登录的时间。
- 同页“第三方账号”“已授权的应用”可以顺带检查有没有不认识的绑定或授权（已授权的应用一个都没有时这一块不显示）。

## 界面演示
- demos/help-logout-all.json：账户安全与登录页全貌（含登录设备一栏）、修改密码弹窗，共 2 张。示例账户“林屿”，邮箱 demo@example.invalid。

## 读过的前端文件
- frontend-user/src/features/settings/routes.tsx
- frontend-user/src/features/settings/pages/SecurityPage.tsx
- frontend-user/src/features/settings/components/security/SignInDevicesSection.tsx
- frontend-user/src/features/settings/components/security/ChangePasswordDialog.tsx
- frontend-user/src/features/settings/api/security.ts
- frontend-user/src/features/settings/components/shell/SettingsNav.tsx
