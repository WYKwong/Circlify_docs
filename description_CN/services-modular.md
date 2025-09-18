[⬅ 返回 README](../README_CN.md)

## 模块化服务：结构与运行

本文解释 Circlify 的模块化服务模型，并对已实现的 `approveJoin` 服务进行深入说明。

### 目标（Goals）
- 允许板块按需启用功能（服务），无需更改核心板块模式
- 保持每服务配置的隔离与可扩展性
- 支持面向 Manager 的细粒度权限

### 构成（Building Blocks）

1) 服务目录 – `AvailableServices`
   - 用途：全局可选功能清单，可按板块启用
   - 存储：DynamoDB（`PK=SERVICETYPE#<serviceType>`，`SK=META`）
   - 字段 `isDefault`：true 为单例（如 `approveJoin`），false 为多实例（如 `trades`）
   - API：`GET /services`（公开）供前端发现
   - 预置：通过部署脚本或手工写入（如 `approveJoin`）

   - 新增服务类型：
     - `trades`（多实例）
     - `events`（单例）

2) 在板块启用 – `Boards.enabledServices`
   - `Boards` 记录包含 `enabledServices: string[]`
   - UI 展示约定：板块详情页“Enabled Services”仅依据 `enabledServices` 渲染名称；不在此处枚举多实例。
   - 多实例（如 `trades`）：点击服务名跳转 `boards/[id]/trades`，在页面内以 Tab 展示所有实例。
   - Owner 通过 `PUT /boards/:id/services/:serviceKey` 启用/更新；`DELETE /boards/:id/services/:serviceKey` 禁用并级联清理。

3) 每板块服务设置 – `BoardServiceSettings`
   - 存储：`PK=BOARD#<boardId>`，`SK=SERVICE#<serviceId>`
   - 字段：`boardId`、`serviceId`、`serviceType`、`isDefault`、`config`
   - 索引：
     - `GSI1`：`GSI1PK=BOARD#<boardId>`，`GSI1SK=SERVICETYPE#<serviceType>#<serviceId>`
     - `GSI2`：`GSI2PK=SERVICE#<serviceId>`，`GSI2SK=BOARD#<boardId>`
   - 读接口：`GET /boards/:id/services`、`GET /boards/:id/services/:key`（兼容：单例以 `serviceType` 查）
   - 写接口（仅 Owner）：`PUT /boards/:id/services/:serviceKey`（可带 `{ config }`）
     - `isDefault` 决定 `serviceId`：true → 使用 `serviceType`；false → 生成 `<serviceType>-<random>`

4) 每服务 Manager 权限 – `BoardServicePermissions`
   - 存储：`PK=BOARD#<boardId>#SERVICE#<serviceId>`，`SK=USER#<userId>`
   - 接口（仅 Owner）：授权 `PUT`、撤销 `DELETE`、列表 `GET`
   - 自检：`GET /boards/:id/services/:serviceId/permissions/me` 实现规则：Owner → true；Member → false；Manager → 需存在授权记录

5) 禁用时的级联清理
   - `DELETE /boards/:id/services/:serviceKey`：
     - 单例：删除 `serviceId = serviceType` 对应的设置项
     - 多实例：删除该板块下该 `serviceType` 的所有实例（经 `GSI1` 枚举），再清理领域数据
     - `approveJoin`：删除全部待处理加入请求
     - 可选：撤销 `BoardServicePermissions`（视实现）

### 请求流与授权要点
- Owner：对所有服务动作隐式允许
- Member：拒绝
- Manager：需在对应服务上显式授权

---

## 服务：approveJoin

目标：通过 Owner 管理的审批机制控制成员加入；可选提问与 TTL。

### 配置（`BoardServiceSettings`）
```json
{
  "ttlDays": 3,
  "askQuestion": true,
  "questionText": "Why do you want to join?"
}
```

### 数据
- 加入请求：`BoardJoinRequests`（`PK=BOARD#<boardId>`，`SK=REQUEST#<userId>`），字段 `{ answer?, createdAt, expiresAt }`
- TTL：`expiresAt`（epoch 秒）供 DynamoDB TTL 使用

### 接口
- 启用/更新（Owner）：`PUT /boards/:id/services/approveJoin`（可带 `{ config }`）
- 禁用（Owner）：`DELETE /boards/:id/services/approveJoin`（级联删除待处理请求）
- 提交请求（成员）：`POST /boards/:id/request`（可带 `{ answer }`）
- 列表（Owner）：`GET /boards/:id/requests`
- 通过（Owner）：`POST /boards/:id/requests/:uid/approve`（创建成员并删除请求）
- 拒绝（Owner）：`POST /boards/:id/requests/:uid/reject`（删除请求）

### 客户端行为
- 未启用 `approveJoin` → 直接 `POST /boards/:id/join`
- 启用且 `askQuestion` 为真且存在 `questionText` → UI 要求填写答案
- 启用但未设问题 → 直接创建一条待处理请求

### 内部实现（Go + Serverless 参考）
- 目录结构建议：以用例/领域分包，如 `internal/services/catalog`、`internal/services/settings`、`internal/services/permissions`、`internal/joinrequests`。
- 入口：API Gateway 路由至对应的 Lambda（Go handler）。
- 数据访问：使用 AWS SDK for Go v2 访问 DynamoDB、S3。
- 授权：在 handler 前进行 JWT 校验（Authorizer 或中间件），注入 `userId/roles` 到上下文。

---

## 服务：trades（多实例）

### 实例配置（`BoardServiceSettings.config`）
```json
{ "name": "自由市场", "status": "active", "createdAt": "2025-08-13T10:00:00Z", "updatedAt": "2025-08-13T10:00:00Z" }
```

### 接口
- `POST /boards/:id/trades`（Owner）→ 创建实例（请求体：`{ name, sortOrder }`）
- `GET /boards/:id/trades`（Owner）→ 列表（前端 `boards/[id]/trades` 页面按 `sortOrder` 升序渲染 Tab）
- `PUT /boards/:id/trades/:tradeId`（Owner）→ 更新（`{ name?, sortOrder?, status? }`）
- `DELETE /boards/:id/trades/:tradeId`（Owner）→ 删除实例
- 条目：
  - `POST /boards/:id/trades/:tradeId/items`
  - `GET /boards/:id/trades/:tradeId/items`
  - `PUT /boards/:id/trades/:tradeId/items/:itemId`
  - `DELETE /boards/:id/trades/:tradeId/items/:itemId`

### 内部实现（Go 参考）
- Trades：`internal/trades` 包（服务实例 CRUD 与编排）
- Trade items：`internal/trades/items` 包（条目 CRUD、S3 预签名上传）

### 删除行为与数据清理
- 当 Owner 删除某个 `trades` 实例（`DELETE /boards/:id/trades/:tradeId`）时：
  - 级联删除该实例在 `TradeItems` 表下 `PK=TRADE#<tradeId>` 的所有记录
  - 对记录中的 `images[].key` 逐一调用 S3 DeleteObject 清理
  - 删除该实例在 `BoardServiceSettings` 的配置项（`SK=SERVICE#<serviceId>`）
  - 撤销该 `serviceId` 的所有 `BoardServicePermissions`
  - 若板块下不再存在任何 `trades` 实例，从 `Boards.enabledServices` 中移除 `trades`

前端在「Account Center → Edit Settings」的多实例区块中提供删除操作：
- 弹出确认框，需输入实例 `name` 以确认
- 确认后调用删除接口，完成清理

---

## 服务：events（单例）

目的：允许在社区/板块发起活动，支持限定时间、限定人数的报名，以及候补与自动截止。

### 配置（`BoardServiceSettings`）
```json
{
  "registration": { "waitlistEnabled": true },
  "visibility": "public|members|private"
}
```

### 数据（参见数据模型文档）
- `Events`：`PK=BOARD#<boardId>`，`SK=EVENT#<eventId>`，含时间、容量、封面 `coverKey` 等
- `EventAttendees`：`PK=EVENT#<eventId>`，`SK=USER#<userId>`，记录报名状态（confirmed|waitlist|cancelled）

### 接口（Owner/管理员 + 成员）
- 管理：创建、更新、删除、上传封面、列表与详情
- 报名：报名、取消、查看名单（成员仅见自己与计数）
- 编排：EventBridge 定时触发报名开启/截止、候补转正；SQS 重试

### Go 实现要点
- 预签名 URL：封面图通过 S3 预签名上传；仅存储 `coverKey`
- 校验：报名窗口、容量与权限校验在 Lambda 内通过 DynamoDB 条件更新原子保证

