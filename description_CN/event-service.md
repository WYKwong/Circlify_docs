[⬅ 返回 README](../README_CN.md)

## 模块化服务：events（单例）— Go + AWS Serverless 设计

本服务允许板块发起活动（约玩、约饭、演出等），提供报名窗口、人数上限、候补队列与封面图上传能力。

### 服务注册（Service Catalog）
- `AvailableServices` 中新增：
  - `PK=SERVICETYPE#events`, `SK=META`, `{ serviceType: 'events', displayName: '板块活动', description: '创建与管理板块活动', isDefault: true }`
- 因为 `isDefault=true`，该服务为单例，`serviceId = 'events'`。

### 配置（BoardServiceSettings）
```json
{
  "PK": "BOARD#<boardId>",
  "SK": "SERVICE#events",
  "boardId": "<boardId>",
  "serviceId": "events",
  "serviceType": "events",
  "isDefault": true,
  "config": {
    "registration": { "waitlistEnabled": true },
    "visibility": "public|members|private"
  }
}
```

### 数据模型（DynamoDB + S3）
- 表：见 `description_CN/dynamodb-tables.md` 中 `Events` 与 `EventAttendees`
- S3：封面图 `coverKey = boards/<boardId>/events/<eventId>/cover.jpg`

### API（API Gateway + Go Lambda）
- 管理（Owner/授权管理员）：
  - `POST /boards/:id/events`（创建）
  - `GET /boards/:id/events`（分页查询，支持 `status` 过滤）
  - `GET /boards/:id/events/:eventId`（详情）
  - `PUT /boards/:id/events/:eventId`（更新字段：`title`, `startAt`, `endAt`, `signupOpenAt`, `signupCloseAt`, `capacity`, `waitlistEnabled`, `desc`）
  - `DELETE /boards/:id/events/:eventId`（删除活动并级联删除报名）
  - `POST /boards/:id/events/:eventId/cover/upload-url`（返回 `{ url, key }` 供前端直传）
- 报名（成员）：
  - `POST /boards/:id/events/:eventId/signup`
  - `DELETE /boards/:id/events/:eventId/signup`
  - `GET /boards/:id/events/:eventId/attendees`（成员仅见计数与自己的状态；Owner/管理员可见完整名单）

### 业务规则
- 报名窗口：仅在 `signupOpenAt ≤ now ≤ signupCloseAt` 允许报名。
- 容量控制：
  - 若 `confirmed < capacity` → 直接 confirmed。
  - 否则：若 `waitlistEnabled=true` → 进入 waitlist；否则返回容量已满错误。
- 取消报名：
  - confirmed → 释放名额并触发候补转正流程。
  - waitlist → 直接移除。
- 候补转正：
  - 使用 EventBridge 规则在取消或定时任务时触发 Lambda，按 `signedUpAt` 升序将首位 waitlist 转为 confirmed。

### Go 实现要点（示例命名）
- 包结构：
  - `internal/events`（服务层与校验）
  - `internal/events/store`（DynamoDB 访问）
  - `internal/events/http`（handlers）
- 数据访问：AWS SDK for Go v2 的 DynamoDB `TransactWriteItems` 或条件更新确保容量与状态原子变更：
  - 条件：`attribute_not_exists(PK,SK)` 插入报名；更新时 `confirmedCount < capacity`。
- 上传：使用 `s3.NewPresignClient` 生成预签名 URL。
- 授权：在 handler 前解析 JWT，注入 `userId`、`roles`。

### 前端（简述）
- 列表页：按时间排序展示活动卡片（封面+标题+时间+状态+报名人数）。
- 详情页：展示详情与报名按钮，显示「报名剩余/候补人数」。
- 报名按钮状态：根据报名窗口与自身状态（未报名/候补/已确认）进行切换。
- 样式：CSS Modules（如 `event-card.module.css`, `event-detail.module.css`）。

### 监控与告警
- CloudWatch Logs + Metrics：报名成功率、候补转正次数、活动创建/删除。
- X-Ray：关键 handler 分布式追踪。
- 告警：容量达到上限、候补转正失败重试告警（SNS）。


