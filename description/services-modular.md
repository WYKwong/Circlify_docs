[⬅ Back to README](../README.md)

## Modular Services: Structure and Operation (Go + Serverless)

This document explains the modular service model in Circlify and provides a deep dive into the implemented `approveJoin` service.

### Goals
- Allow boards to selectively enable features (services) without changing core board schema
- Keep per-service configuration isolated and extensible
- Support granular, per-service manager permissions

### Building Blocks

1) Service Catalog – `AvailableServices`
   - Purpose: Global list of optional features that can be enabled per board
   - Storage: DynamoDB with `PK=SERVICETYPE#<serviceType>`, `SK=META`
   - Field `isDefault`: true for singleton services (e.g., `approveJoin`, `events`), false for multi-instance (e.g., `trades`)
   - API: `GET /services` (public) for UI discovery
   - Provisioning: Entries are seeded manually (e.g., `approveJoin`)

2) Enabling on a Board – `Boards.enabledServices`
   - `Boards` item includes an array `enabledServices: string[]`
   - UI 展示约定：在板块详情页的“Enabled Services”仅根据 `Boards.enabledServices` 渲染，不枚举多实例服务的实例列表。
   - 多实例服务（如 `trades`）在板块详情页点击服务名跳转到 `boards/[id]/trades` 页面，在该页面内以 Tab 展示全部实例，并可切换查看内容。
   - Owner enables/updates a service via `PUT /boards/:id/services/:serviceKey`
   - Disabling via `DELETE /boards/:id/services/:serviceKey` triggers cascade cleanup (see below)

3) Per-board Service Settings – `BoardServiceSettings`
   - Storage: `PK=BOARD#<boardId>`, `SK=SERVICE#<serviceId>`
   - Fields: `boardId`, `serviceId`, `serviceType`, `isDefault`, `config`
   - Indexes:
     - `GSI1`: `GSI1PK=BOARD#<boardId>`, `GSI1SK=SERVICETYPE#<serviceType>#<serviceId>` for listing by board and type
     - `GSI2`: `GSI2PK=SERVICE#<serviceId>`, `GSI2SK=BOARD#<boardId>` for direct lookup by instance id
   - Read APIs: `GET /boards/:id/services`, `GET /boards/:id/services/:key` (compat: `:key` is `serviceType` for singletons)
   - Write API (owner only): `PUT /boards/:id/services/:serviceKey` with optional `{ config }`
     - `isDefault` 决定 `serviceId` 的生成：若为 true → 使用 `serviceType`；若为 false → 自动生成 `<serviceType>-<random>`

4) Per-service Manager Permissions – `BoardServicePermissions`
   - Storage: `PK=BOARD#<boardId>#SERVICE#<serviceId>`, `SK=USER#<userId>`
   - APIs (owner only): grant `PUT /boards/:id/services/:serviceId/permissions/:userId`, revoke `DELETE ...`, list `GET .../permissions`
   - Self-check: `GET /boards/:id/services/:serviceId/permissions/me` implements rule: owner → true, member → false, manager → must have explicit record

5) Cascade Cleanup on Disable
   - Removing a service from `enabledServices` via `DELETE /boards/:id/services/:serviceKey` cleans related data:
     - For singleton services: delete the matching `serviceId = serviceType` item in `BoardServiceSettings`
     - For multi-instance services: delete all `BoardServiceSettings` items of that `serviceType` for the board (via `GSI1`), then cascade domain data
     - For `approveJoin`: deletes all pending join requests
     - Optionally, revoke all `BoardServicePermissions` (TBD)

### Request Flow and Authz Rule of Thumb
- Owner: implicitly allowed for all service actions
- Member: denied
- Manager: must be explicitly granted in `BoardServicePermissions`

---

## Service: approveJoin

Purpose: Gate board membership via owner-managed approval with optional question prompt and TTL on requests.

### Config (`BoardServiceSettings`)
```json
{
  "ttlDays": 3,
  "askQuestion": true,
  "questionText": "Why do you want to join?"
}
```

### Data
- Join Requests: `BoardJoinRequests` with keys `PK=BOARD#<boardId>`, `SK=REQUEST#<userId>` and fields `{ answer?, createdAt, expiresAt }`
- TTL: `expiresAt` (epoch seconds) suitable for DynamoDB TTL

### APIs
- Enable/Update (owner): `PUT /boards/:id/services/approveJoin` with optional `{ config }`
- Disable (owner): `DELETE /boards/:id/services/approveJoin` (cascades delete pending requests)
- Submit request (member): `POST /boards/:id/request` with optional `{ answer }`
- List requests (owner): `GET /boards/:id/requests`
- Approve (owner): `POST /boards/:id/requests/:uid/approve` (creates membership + deletes request)
- Reject (owner): `POST /boards/:id/requests/:uid/reject` (deletes request)

### Client Behavior
- If `approveJoin` is not enabled → direct join via `POST /boards/:id/join`
- If enabled and `askQuestion` with non-empty `questionText` → UI requires answer field
- If enabled without a question → system creates a pending request directly

### Internals (Go references)
- Catalog/settings/permissions implemented as Go packages under `internal/services/*`
- API Gateway routes to dedicated Lambda entries under `cmd/services/*`

---

## Service: trades (multi-instance)

### Instance Config (`BoardServiceSettings.config`)
```json
{ "name": "自由市场", "status": "active", "createdAt": "2025-08-13T10:00:00Z", "updatedAt": "2025-08-13T10:00:00Z" }
```

### APIs
- `POST /boards/:id/trades` (owner) → create instance (body: `{ name, sortOrder }`)
- `GET /boards/:id/trades` (owner) → list instances（前端 `boards/[id]/trades` 页面使用，按 `sortOrder` 升序展示 Tab）
- `PUT /boards/:id/trades/:tradeId` (owner) → update instance（body: `{ name?, sortOrder?, status? }`）
- `DELETE /boards/:id/trades/:tradeId` (owner) → delete instance
- Items:
  - `POST /boards/:id/trades/:tradeId/items`
  - `GET /boards/:id/trades/:tradeId/items`
  - `PUT /boards/:id/trades/:tradeId/items/:itemId`
  - `DELETE /boards/:id/trades/:tradeId/items/:itemId`

### Internals (Go references)
- Trades and trade-items implemented under `internal/trades/*` with Lambda handlers under `cmd/trades/*`
---

## Service: events (singleton)

Purpose: Board activities with time-windowed signup, capacity limit, optional waitlist, and cover image upload.

### Config (`BoardServiceSettings.config`)
```json
{ "registration": { "waitlistEnabled": true }, "visibility": "public|members|private" }
```

### Data
- Events: `PK=BOARD#<boardId>`, `SK=EVENT#<eventId>` with time windows, capacity, cover `coverKey`
- Attendees: `PK=EVENT#<eventId>`, `SK=USER#<userId>` with status `confirmed|waitlist|cancelled`

### APIs
- Manage (owner): create/list/get/update/delete, presign cover upload
- Signup (members): signup/cancel, list attendees (owner sees full list; members see counts/self)

### Internals (Go references)
- `internal/events` with atomic DynamoDB updates and EventBridge triggers for waitlist promotion

### Deletion Behavior and Data Cleanup

- 当 Owner 删除某个 `trades` 实例时（`DELETE /boards/:id/trades/:tradeId`）：
  - 后端会自动级联删除该实例下的所有 TradeItems（DynamoDB `TradeItems` 表中 `PK=TRADE#<tradeId>` 的所有记录）
  - 对应每个条目上的图片键（S3 `boards/<boardId>/trades/<tradeId>/items/<itemId>/...`）将逐一发起 `DeleteObject` 删除
  - 最后删除该实例在 `BoardServiceSettings` 中的配置项（`SK=SERVICE#<serviceId>`）
  - 撤销 `BoardServicePermissions` 中该 `serviceId` 的所有授权记录
  - 若该板块已无任何 `trades` 实例，则从 `Boards.enabledServices` 中移除 `trades`

前端在 `Account Center → Edit Settings` 弹窗中，对已存在的 `trades` 实例提供「Delete」操作，并弹出确认框：

- 提示「该操作将删除该服务对应的所有数据（表项与图片）」
- 需要在文本框输入该实例的 `name` 才能确认删除
- 确认后调用后端删除接口，完成清理


