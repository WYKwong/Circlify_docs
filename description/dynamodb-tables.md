[⬅ Back to README](../README.md)

## DynamoDB Table Design

This document summarizes the DynamoDB schema used by the backend. All tables follow a unified PK/SK pattern for scalability and predictable access paths.

### Naming and Configuration
- Table names are provided via IaC (Serverless Framework / SAM / CDK) or environment variables.
- In development you may override via `*_TABLE` env variables; production uses deployment parameters.

### Unified Keys
- Partition Key: `PK`
- Sort Key: `SK`

### Tables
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
  "content": "Nice item!",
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

Notes:
- Service catalog entries (e.g., `approveJoin`) must be seeded manually in the `AvailableServices` table during setup.
- `isDefault`: true 表示该服务为单例（创建 `BoardServiceSettings` 时 `serviceId = serviceType`）；false 表示允许多实例（创建时自动生成唯一 `serviceId`）。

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

#### Events
```json
{
  "PK": "BOARD#<boardId>",
  "SK": "EVENT#<eventId>",
  "boardId": "<boardId>",
  "eventId": "<uuid>",
  "title": "Board Game Night",
  "desc": "Euro strategy night",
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

#### EventAttendees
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

### Global Secondary Indexes (GSIs)

- `userName-index` on `UserProfiles` for username uniqueness and lookup
- `ownerId-index` on `Boards` to query by owner
- `boardName-index` on `Boards` for unique name check
- `userId-index` on `BoardMemberships` and `BoardJoinRequests` to list user-related items
- `GSI1` on `BoardServiceSettings` for per-board service enumeration
  - `GSI1PK = BOARD#<boardId>`
  - `GSI1SK = SERVICETYPE#<serviceType>#<serviceId>`
  - Use cases:
    - List all services of a board: `GSI1PK = BOARD#X`, `begins_with(GSI1SK, 'SERVICETYPE#')`
    - List a specific type (e.g., `trades`): `begins_with(GSI1SK, 'SERVICETYPE#trades')`
- `GSI2` on `BoardServiceSettings` for direct lookup by `serviceId`
  - `GSI2PK = SERVICE#<serviceId>`
  - `GSI2SK = BOARD#<boardId>`
  - Use case: given a `serviceId`, find its owning board and config in O(1)

Implementation notes:
- Prefer GSI queries; in development you may temporarily use `Scan`/PK queries if indexes are missing (avoid in production).
- Join requests include `expiresAt` (epoch seconds) to leverage DynamoDB TTL.
- Event listings use `GSI1` sorted by `startAt` for upcoming/ongoing queries.


