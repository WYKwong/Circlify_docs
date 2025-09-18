[⬅ Back to README](../README.md)

## REST API Surface (API Gateway + Go Lambda)

Endpoints are exposed via Amazon API Gateway and routed to Go Lambda handlers. All protected endpoints are guarded via JWT (Cognito/user-pool JWT or app JWT) validated by an Authorizer or in-handler middleware.

### Authentication and Profile
- Public
  - `POST /signup`
  - `POST /confirm`
  - `POST /signin`
  - `GET /logout`
- Protected
  - `GET /profile`
  - `POST /profile/username`
  - Public: `GET /profile/username-exists?username=`
  - `GET /profile/social-links`
  - `PUT /profile/social-links`

### Boards
- Public
  - `GET /boards` (optional `?ownerId=`)
- Protected
  - `GET /boards/my`
  - `POST /boards`
  - `PUT /boards/:id`
  - `GET /boards/:id/permissions`

### Memberships
- Protected
  - `POST /boards/:id/join`
  - `GET /boards/my-memberships`
  - `GET /boards/my-memberships-detailed`
  - `GET /boards/:id/members/:role`
  - `PUT /boards/:id/members/:userId/role`
  - Deprecated: `GET /boards/:id/members/:userId/permissions`

### Join Requests (approveJoin service)
- Protected
  - `POST /boards/:id/request`
  - `GET /boards/:id/requests` (owner-only)
  - `POST /boards/:id/requests/:uid/approve` (owner-only)
  - `POST /boards/:id/requests/:uid/reject` (owner-only)

### Service Catalog and Settings
- Public
  - `GET /services` → list `AvailableServices`
- Protected (owner-only actions)
  - `GET /boards/:id/services`
  - `GET /boards/:id/services/:key`
  - `PUT /boards/:id/services/:serviceKey`
  - `DELETE /boards/:id/services/:serviceKey`

### Events (singleton service)
- Manage (owner)
  - `POST /boards/:id/events` (create)
  - `GET /boards/:id/events` (paged; filter by status)
  - `GET /boards/:id/events/:eventId`
  - `PUT /boards/:id/events/:eventId` (update)
  - `DELETE /boards/:id/events/:eventId`
  - `POST /boards/:id/events/:eventId/cover/upload-url` (S3 presign)
- Signup (members)
  - `POST /boards/:id/events/:eventId/signup`
  - `DELETE /boards/:id/events/:eventId/signup`
  - `GET /boards/:id/events/:eventId/attendees` (owner full list; members counts/self)

### Per-service Permissions
- Protected
  - `PUT /boards/:id/services/:serviceKey/permissions/:userId` (owner-only)
  - `DELETE /boards/:id/services/:serviceKey/permissions/:userId` (owner-only)
  - `GET /boards/:id/services/:serviceKey/permissions` (owner-only)
  - `GET /boards/:id/services/:serviceKey/permissions/me`

### Trades Items (multi-instance service)
- Protected
  - `POST /boards/:id/trades` (owner)
  - `GET /boards/:id/trades` (owner)
  - `PUT /boards/:id/trades/:tradeId` (owner)
  - `DELETE /boards/:id/trades/:tradeId` (owner)
    - Cascade deletion: removes the `BoardServiceSettings` item for this instance, all `TradeItems` rows under `TRADE#<tradeId>`, deletes related S3 images, revokes all `BoardServicePermissions` entries for this `serviceId`, and if no trades instances remain for the board, removes `trades` from `Boards.enabledServices`.
  - Items
    - `GET /boards/:id/trades/:tradeId/items` (members can read)
    - `POST /boards/:id/trades/:tradeId/items` (owner)
    - `PUT /boards/:id/trades/:tradeId/items/:itemId` (owner)
    - `DELETE /boards/:id/trades/:tradeId/items/:itemId` (owner)
    - `POST /boards/:id/trades/:tradeId/items/:itemId/upload-url` (owner)
    - `POST /boards/:id/trades/:tradeId/items/:itemId/images` (owner)

### Trades Comments & Ratings
- Comments (members)
  - `GET /boards/:id/trades/:tradeId/items/:itemId/comments` (paged `?cursor=`)
  - `POST /boards/:id/trades/:tradeId/items/:itemId/comments` (body: `{ content }`)
  - `DELETE /boards/:id/trades/:tradeId/items/:itemId/comments/:commentId` (author or owner/manager)
- Ratings (members)
  - `GET /boards/:id/trades/:tradeId/items/:itemId/ratings/summary` (`{ average, count }`)
  - `PUT /boards/:id/trades/:tradeId/items/:itemId/ratings/me` (body: `{ stars: 1..5 }`)
  - `GET /boards/:id/trades/:tradeId/items/:itemId/ratings/me`

