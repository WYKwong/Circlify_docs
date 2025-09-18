[⬅ 返回 README](../README_CN.md)

## REST API 概览（API Gateway + Lambda/Go）

端点由 Amazon API Gateway 暴露，路由到对应的 Go Lambda 函数。除标注为公开的接口，其余均由 JWT（Cognito 或应用 JWT）保护，可通过 API Gateway Authorizer 或函数内校验完成。

### 认证与档案（Authentication and Profile）
- 公开
  - `POST /signup`
  - `POST /confirm`
  - `POST /signin`
  - `GET /logout`
- 受保护
  - `GET /profile`
  - `POST /profile/username`
  - 公开：`GET /profile/username-exists?username=`

### 板块（Boards）
- 公开
  - `GET /boards`（可选 `?ownerId=`）
- 受保护
  - `GET /boards/my`
  - `POST /boards`
  - `PUT /boards/:id`
  - `GET /boards/:id/permissions`

### 成员（Memberships）
- 受保护
  - `POST /boards/:id/join`
  - `GET /boards/my-memberships`
  - `GET /boards/my-memberships-detailed`
  - `GET /boards/:id/members/:role`
  - `PUT /boards/:id/members/:userId/role`
  - 弃用：`GET /boards/:id/members/:userId/permissions`

### 加入请求（approveJoin 服务）
- 受保护
  - `POST /boards/:id/request`
  - `GET /boards/:id/requests`（仅 Owner）
  - `POST /boards/:id/requests/:uid/approve`（仅 Owner）
  - `POST /boards/:id/requests/:uid/reject`（仅 Owner）

### 服务目录与设置（Service Catalog and Settings）
- 公开
  - `GET /services` → 列出 `AvailableServices`
- 受保护（仅 Owner）
  - `GET /boards/:id/services`
  - `GET /boards/:id/services/:key`
  - `PUT /boards/:id/services/:serviceKey`
  - `DELETE /boards/:id/services/:serviceKey`

### 每服务权限（Per-service Permissions）
- 受保护
  - `PUT /boards/:id/services/:serviceKey/permissions/:userId`（仅 Owner）
  - `DELETE /boards/:id/services/:serviceKey/permissions/:userId`（仅 Owner）
  - `GET /boards/:id/services/:serviceKey/permissions`（仅 Owner）
  - `GET /boards/:id/services/:serviceKey/permissions/me`

### 交易条目（Trades Items，多实例服务）
- 受保护
  - `POST /boards/:id/trades`（Owner）
  - `GET /boards/:id/trades`（Owner）
  - `PUT /boards/:id/trades/:tradeId`（Owner）
  - `DELETE /boards/:id/trades/:tradeId`（Owner）
    - 级联删除：删除该实例在 `BoardServiceSettings` 的记录、`TradeItems` 表下 `TRADE#<tradeId>` 的所有行、相关 S3 图片、该 `serviceId` 的所有 `BoardServicePermissions`，若板块下不再有任何 trades 实例，则从 `Boards.enabledServices` 中移除 `trades`。
  - 条目
    - `GET /boards/:id/trades/:tradeId/items`（成员可读）
    - `POST /boards/:id/trades/:tradeId/items`（Owner）
    - `PUT /boards/:id/trades/:tradeId/items/:itemId`（Owner）
    - `DELETE /boards/:id/trades/:tradeId/items/:itemId`（Owner）
    - `POST /boards/:id/trades/:tradeId/items/:itemId/upload-url`（Owner）
    - `POST /boards/:id/trades/:tradeId/items/:itemId/images`（Owner）

### 交易评论与评价（Trades Comments & Ratings）
- 评论（成员）
  - `GET /boards/:id/trades/:tradeId/items/:itemId/comments`（分页 `?cursor=`）
  - `POST /boards/:id/trades/:tradeId/items/:itemId/comments`（body: `{ content }`）
  - `DELETE /boards/:id/trades/:tradeId/items/:itemId/comments/:commentId`（作者或 Owner/授权管理员）
- 评分（成员）
  - `GET /boards/:id/trades/:tradeId/items/:itemId/ratings/summary`（`{ average, count }`）
  - `PUT /boards/:id/trades/:tradeId/items/:itemId/ratings/me`（body: `{ stars: 1..5 }`）
  - `GET /boards/:id/trades/:tradeId/items/:itemId/ratings/me`

### 用户社交帐号（Profile Social Links）
- 受保护
  - `GET /profile/social-links`
  - `PUT /profile/social-links`（body: `{ wechat?, telegram?, discord?, x?, visibility: 'public'|'members'|'private' }`）
  - 在条目详情接口中联带返回作者的公开社交信息（受 visibility 限制）

### 活动服务（Events，单例服务）
- 实例（启用/禁用与设置参考服务目录部分）
- 活动管理（Owner/授权管理员）
  - `POST /boards/:id/events`（body: `{ title, startAt, endAt, signupOpenAt, signupCloseAt, capacity, waitlistEnabled, desc? }`）
  - `GET /boards/:id/events`（分页列表，支持 `status` 过滤：upcoming/ongoing/ended）
  - `GET /boards/:id/events/:eventId`
  - `PUT /boards/:id/events/:eventId`（可更新名称、时间、容量、描述、封面等）
  - `DELETE /boards/:id/events/:eventId`
  - `POST /boards/:id/events/:eventId/cover/upload-url`（S3 预签名）
- 报名（成员）
  - `POST /boards/:id/events/:eventId/signup`
  - `DELETE /boards/:id/events/:eventId/signup`（取消）
  - `GET /boards/:id/events/:eventId/attendees`（Owner/管理员可见完整名单；成员仅见计数与自己是否报名）
  - 候补转正：由系统/管理员在有人取消或容量变更时触发（EventBridge + Lambda）


