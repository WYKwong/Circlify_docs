[⬅ 返回 README](../README_CN.md)

## DynamoDB 表设计

本文概述后端使用的 DynamoDB 模型。所有表遵循统一的 PK/SK 模式，以获得可扩展且可预测的访问路径。

### 命名与配置
- 表名通过基础设施即代码（如 Serverless Framework、AWS SAM、CDK）或环境变量进行集中配置。
- 本地/开发可通过 `*_TABLE` 环境变量覆盖，线上以部署参数为准。

### 统一主键
- 分区键（Partition Key）：`PK`
- 排序键（Sort Key）：`SK`

### 各表
#### TradeItems
```json
{
  "PK": "TRADE#<tradeId>",
  "SK": "ITEM#<itemId>",
  "boardId": "<boardId>",
  "tradeId": "<tradeId>",
  "itemId": "<itemId>",
  "title": "二手键盘",
  "price": 19900,
  "currency": "CNY",
  "desc": "自用九成新，附赠键帽",
  "images": [ { "key": "boards/<boardId>/trades/<tradeId>/items/<itemId>/img-1.jpg" } ],
  "status": "active",
  "createdBy": "<userId>",
  "createdAt": "2025-08-13T10:00:00Z",
  "updatedAt": "2025-08-13T10:00:00Z"
}
```

#### TradeComments
```json
{
  "PK": "TRADE#<tradeId>",
  "SK": "ITEM#<itemId>#COMMENT#<commentId>",
  "boardId": "<boardId>",
  "tradeId": "<tradeId>",
  "itemId": "<itemId>",
  "commentId": "<uuid>",
  "authorId": "<userId>",
  "content": "评论内容",
  "createdAt": "2025-09-18T10:00:00Z"
}
```

#### TradeRatings
```json
{
  "PK": "TRADE#<tradeId>",
  "SK": "ITEM#<itemId>#RATING#<userId>",
  "boardId": "<boardId>",
  "tradeId": "<tradeId>",
  "itemId": "<itemId>",
  "userId": "<userId>",
  "stars": 5,
  "updatedAt": "2025-09-18T10:00:00Z"
}
```

#### UserProfiles
```json
{
  "PK": "USER#<userId>",
  "SK": "PROFILE",
  "userId": "<userId>",
  "email": "user@example.com",
  "userName": "username",
  "createdAt": "2024-12-07T18:28:15.735Z",
  "socialLinks": {
    "wechat": "weixin_id",
    "telegram": "@username",
    "discord": "user#1234",
    "x": "@handle",
    "visibility": "public|members|private"
  }
}
```

#### Boards
```json
{
  "PK": "BOARD#<boardId>",
  "SK": "META",
  "boardId": "<boardId>",
  "boardName": "Project Board",
  "ownerId": "<userId>",
  "enabledServices": ["approveJoin"],
  "createdAt": "2024-12-07T21:29:54.716Z"
}
```

#### BoardMemberships
```json
{
  "PK": "BOARD#<boardId>",
  "SK": "USER#<userId>",
  "boardId": "<boardId>",
  "userId": "<userId>",
  "role": "member|manager|owner",
  "joinedAt": "2024-12-07T21:29:54.716Z"
}
```

#### BoardJoinRequests
```json
{
  "PK": "BOARD#<boardId>",
  "SK": "REQUEST#<userId>",
  "boardId": "<boardId>",
  "userId": "<userId>",
  "answer": "I want to contribute to the project",
  "expiresAt": 1728000000,
  "createdAt": "2024-12-07T21:29:54.716Z"
}
```

#### AvailableServices
```json
{
  "PK": "SERVICETYPE#approveJoin",
  "SK": "META",
  "serviceType": "approveJoin",
  "displayName": "Need approval to join",
  "description": "allow board to hanld apply request",
  "isDefault": true
}
```

说明：
- 服务目录（如 `approveJoin`）需在部署时手动写入 `AvailableServices` 表。
- `isDefault`：true 表示该服务为单例（创建 `BoardServiceSettings` 时 `serviceId = serviceType`）；false 表示允许多实例（创建时自动生成唯一 `serviceId`）。

#### BoardServiceSettings
```json
{
  "PK": "BOARD#<boardId>",
  "SK": "SERVICE#<serviceId>",
  "boardId": "<boardId>",
  "serviceId": "<serviceId>",
  "serviceType": "approveJoin",
  "isDefault": true,
  "GSI1PK": "BOARD#<boardId>",
  "GSI1SK": "SERVICETYPE#<serviceType>#<serviceId>",
  "GSI2PK": "SERVICE#<serviceId>",
  "GSI2SK": "BOARD#<boardId>",
  "config": {
    "ttlDays": 3,
    "askQuestion": true,
    "questionText": "Why do you want to join?"
  }
}
```

#### Events（活动）
```json
{
  "PK": "BOARD#<boardId>",
  "SK": "EVENT#<eventId>",
  "boardId": "<boardId>",
  "eventId": "<uuid>",
  "title": "桌游夜",
  "desc": "双人策略桌游体验",
  "startAt": "2025-10-01T18:00:00Z",
  "endAt": "2025-10-01T21:00:00Z",
  "signupOpenAt": "2025-09-25T00:00:00Z",
  "signupCloseAt": "2025-09-30T23:59:59Z",
  "capacity": 12,
  "waitlistEnabled": true,
  "coverKey": "boards/<boardId>/events/<eventId>/cover.jpg",
  "status": "draft|published|cancelled|ended",
  "createdBy": "<userId>",
  "createdAt": "2025-09-18T10:00:00Z",
  "updatedAt": "2025-09-18T10:00:00Z",
  "GSI1PK": "BOARD#<boardId>",
  "GSI1SK": "EVENT#<startAt>#<eventId>"
}
```

#### EventAttendees（报名/候补）
```json
{
  "PK": "EVENT#<eventId>",
  "SK": "USER#<userId>",
  "boardId": "<boardId>",
  "eventId": "<eventId>",
  "userId": "<userId>",
  "status": "confirmed|waitlist|cancelled",
  "signedUpAt": "2025-09-18T10:00:00Z"
}
```

#### BoardServicePermissions
```json
{
  "PK": "BOARD#<boardId>#SERVICE#<serviceId>",
  "SK": "USER#<userId>",
  "boardId": "<boardId>",
  "userId": "<userId>",
  "serviceId": "<serviceId>",
  "grantedAt": "2025-08-08T10:00:00Z",
  "grantedBy": "<ownerUserId>"
}
```

### 全局二级索引（GSIs）

- `userName-index`（`UserProfiles`）用于用户名唯一性与查询
- `ownerId-index`（`Boards`）用于按 Owner 查询
- `boardName-index`（`Boards`）用于板块名唯一校验
- `userId-index`（`BoardMemberships` 与 `BoardJoinRequests`）用于列出与用户相关的记录
- `GSI1`（`BoardServiceSettings`）用于按板块列举服务
  - `GSI1PK = BOARD#<boardId>`
  - `GSI1SK = SERVICETYPE#<serviceType>#<serviceId>`
  - 用途：
    - 列出某板块的全部服务：`GSI1PK = BOARD#X`，`begins_with(GSI1SK, 'SERVICETYPE#')`
    - 列出某一类型（如 `trades`）：`begins_with(GSI1SK, 'SERVICETYPE#trades')`
- `GSI2`（`BoardServiceSettings`）用于按 `serviceId` 直接定位
  - `GSI2PK = SERVICE#<serviceId>`
  - `GSI2SK = BOARD#<boardId>`
  - 用途：给定 `serviceId`，以 O(1) 查到其所属板块与配置

- `GSI1`（`Events`）用于按开始时间列出活动
  - `GSI1PK = BOARD#<boardId>`
  - `GSI1SK = EVENT#<startAt>#<eventId>`（便于时间顺序查询）

实现注记：
- 服务实现优先使用 GSI 查询；开发环境若缺 GSI，可临时回退为 `Scan` 或主键查询（不建议线上）。
- 加入请求包含 `expiresAt`（epoch 秒）以利用 DynamoDB TTL 自动清理。


