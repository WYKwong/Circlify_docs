[⬅ Back to README](../README.md)

## Board Domain Design

### Entities
- Board: metadata and enabled services
- Membership: relation of user to board with role (`member`, `manager`, `owner`)
- JoinRequest: pending join entries when `approveJoin` is enabled
- AvailableService: global catalog of optional features (e.g., `approveJoin`)
- BoardServiceSetting: per-board configuration per service instance (SK uses `serviceId`); singleton services set `serviceId = serviceType`
- BoardServicePermission: manager-level permission for a service
 - TradeItem: listing item in trades
 - TradeComment / TradeRating: feedback on trade items
 - Event: activity entity (under singleton `events` service)
 - EventAttendee: signup/waitlist relationship for events

### Roles and Authorization
- Owner: full control; implicitly allowed for all service actions
- Manager: must have explicit per-service permission to act
- Member: basic participation; no management actions

### Key Flows
1) Board Creation
   - Owner creates with unique `boardName`, selects `enabledServices`
   - Creator is added as `owner`
   - Optional per-service settings stored under `BoardServiceSettings`

2) Joining a Board
   - If `approveJoin` disabled → direct `member` join
   - If enabled → a `JoinRequest` is created; if `askQuestion` is on and `questionText` is set, an answer is required

3) Approvals
   - Board owner reviews `JoinRequest`s
   - Approve → membership created and request deleted
   - Reject → request deleted

4) Manager Permissions
5) 前端展示与路由（约定）
- 板块详情页 `boards/[id]` 的 “Enabled Services” 区域仅依据 `Boards.enabledServices` 显示服务名。
- 对多实例服务（如 `trades`），点击服务名跳转到 `boards/[id]/trades` 页面，在该页面顶部以 Tab 显示所有实例名称，按 `sortOrder` 升序排列，切换 Tab 查看对应实例内容。
   - Owner grants or revokes per-service permissions (e.g., for `approveJoin`) to managers via `BoardServicePermissions`
   - UI checks `GET /boards/:id/services/:serviceType/permissions/me` to toggle features

6) Events flow (overview)
- Create/Publish: owner or authorized manager configures title, time windows, capacity, cover; publishing opens signup window
- Signup/Cancel: members sign up within window; overflow goes to waitlist
- Waitlist promotion: via EventBridge-triggered Lambda on cancel/capacity increase, FIFO by signup time
- End/Archive: set to ended after event; list past events with stats


