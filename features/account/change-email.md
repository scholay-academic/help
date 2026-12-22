---
title: 更换邮箱
column: account
basis: Scholay 前端 0bd9ae7ca
updated: 2026-12-22
---

## 这个功能做什么
把账户的登录邮箱换成另一个邮箱。要同时验证当前邮箱和新邮箱。

## 入口
“账号设置”页左侧“账号”分组下的“账户安全与登录”（`/settings/security`）→“邮箱、手机与密码”→“邮箱”一行的“更换”。

## 适用条件
- 需要登录，在电脑端办理。手机端写着“更换邮箱 / 手机号请在电脑端「设置 → 账户安全与登录」操作”。
- 当前邮箱和新邮箱都要能收到验证码。还没有绑定邮箱时按钮是“绑定”，只验证新邮箱。手机号的绑定和更换用同一种弹窗。

## 操作步骤
1. 点“邮箱”一行的“更换”，打开“更换邮箱”弹窗，说明“更换后需使用新邮箱登录。”。
2. 在“验证当前邮箱”下点“获取验证码”，提示“验证码已发送”，按钮倒计时 60 秒；填入“6 位验证码”。
3. 在“新邮箱”填地址，点这一组的“获取验证码”，填入新邮箱收到的验证码。
4. 点“更换邮箱”。两份验证码一次提交。

## 怎样检查结果
- 弹窗关闭，提示“已更换邮箱”，“邮箱”一行显示新地址。
- 字段提示：“请先填写新邮箱”“邮箱格式不正确”“请填写 6 位验证码”。提交失败时弹窗不关，顶部显示“更换邮箱失败”和原因；验证码发不出去时提示“验证码发送失败”。

## 界面演示
- demos/help-change-email.json：账户安全与登录页、更换邮箱弹窗、验证码已发送，共 3 张。

## 读过的前端文件
- frontend-user/src/features/settings/pages/SecurityPage.tsx
- frontend-user/src/features/settings/components/security/ContactCredentialDialog.tsx
- frontend-user/src/features/settings/api/security.ts
- frontend-user/src/features/settings/pages/mobile/MobileSecurityPage.tsx
- frontend-user/src/features/auth/components/SendCodeButton.tsx
