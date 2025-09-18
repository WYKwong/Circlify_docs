[⬅ 返回 README](../README_CN.md)

## 认证、Cognito 与 JWT 会话（Go + Lambda）

### 概述
- 用户管理由 Amazon Cognito 负责。应用会话通过签名的 JWT 保存在 HTTP-only 的 `token` Cookie 中（或使用 `Authorization: Bearer <token>`）。
- 后端使用 Go 在 Lambda 中校验 JWT，可选：
  - 在 API Gateway 使用 Lambda Authorizer（JWT 或自定义）
  - 在函数内中间件解析并验证 `token`/`Authorization` 头，将用户上下文注入 handler。

- 社交登录（可选）：配置 Cognito 联合身份提供商（IdP），如 Google、Apple、GitHub；跳转授权后由 Cognito 完成回调与令牌签发。

### 关键组件（后端，Go）
- Cognito 用户池与 App Client（注册、确认、登录、获取用户属性）
- Lambda（Go）函数：`/signup`、`/confirm`、`/signin`、`/logout`、`/profile` 等 API 入口
- JWT 校验：基于 Cognito JWKS 或自签密钥（`JWT_SECRET`）进行签名验证

### 流程
1) 注册（Sign Up）
   - 客户端调用 `POST /signup`（email、password）
   - 在 Cognito 中创建用户，并设置邮箱属性

2) 确认注册（Confirm Sign Up）
   - 客户端调用 `POST /confirm`（email、code）
   - 后端在 Cognito 完成确认，若缺失则创建 `UserProfiles` 记录，并签发应用 JWT Cookie，用户可立即设置用户名

3) 登录（Sign In）
   - 客户端调用 `POST /signin`（email、password）
   - 后端在 Cognito 认证，合并持久化的 `userName`（若存在），签发应用 JWT，并设置 `token` Cookie（或返回 Bearer Token）

4) 登出（Logout）
   - `GET /logout` 清除 Cookie，并根据需要重定向至 Cognito 登出 URL

5) 绑定社交帐号（Profile Social Links）
   - 受保护：
     - `GET /profile/social-links`
     - `PUT /profile/social-links`（更新个人社交信息与可见性）

### JWT 细节
- Cookie 名：`token`（HTTP-only，`SameSite=Lax`，生产环境开启 Secure）
- 密钥：环境变量 `JWT_SECRET`（开发默认 `secret`），或使用 Cognito 用户池公钥校验
- 负载：包含 `sub`（Cognito username/subject）与必要属性；可能包含 `userName`

### 环境变量（后端）
- `AWS_REGION`
- `COGNITO_USER_POOL_ID`
- `COGNITO_CLIENT_ID`
- `COGNITO_CLIENT_SECRET`
- `COGNITO_DOMAIN`
- `FRONTEND_URL`
- `SESSION_SECRET`
- `JWT_SECRET`


