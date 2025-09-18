# Trades Items UI & Upload Flow

This document describes the end-to-end flow for creating items under a trades instance and uploading images, aligned with the modular services model.

## Backend

Tables and keys: see `description/dynamodb-tables.md` (TradeItems table), and multi-instance services in `services-modular.md`.

APIs (owner write, members read):
- List items: `GET /boards/:boardId/trades/:tradeId/items`
- Create item: `POST /boards/:boardId/trades/:tradeId/items` with `{ itemId, title, price, currency, desc? }`
- Update item: `PUT /boards/:boardId/trades/:tradeId/items/:itemId`
- Delete item: `DELETE /boards/:boardId/trades/:tradeId/items/:itemId`
- Issue upload URL (S3 presign): `POST /boards/:boardId/trades/:tradeId/items/:itemId/upload-url` with `{ fileName, contentType }` → `{ url, key }`
- Append image metadata: `POST /boards/:boardId/trades/:tradeId/items/:itemId/images` with `{ key, width?, height? }`

Serverless
- Requires env `ATTACHMENTS_BUCKET` and IAM permissions for `s3:PutObject/GetObject/DeleteObject/AbortMultipartUpload` to `${ATTACHMENTS_BUCKET}/*`.
- Go uses AWS SDK v2 presign clients to generate S3 upload URLs; only `{ url, key }` is returned for direct browser upload.

Deletion
- When deleting a `trades` instance, the backend will:
  - Enumerate all `TradeItems` under `TRADE#<tradeId>` and delete them in DynamoDB
  - Issue S3 DeleteObject for each `images[].key`
  - Finally remove the instance config in `BoardServiceSettings`

## Frontend

Route: `app/boards/[id]/trades/page.tsx`
- Tabs show all trades instances (sorted by `config.sortOrder`).
- For the active instance:
  - A "新建条目" button opens a centered modal form component `TradeItemFormModal`.
  - Modal form fields: title, price (cents), desc, images (multiple). Currency field removed; frontend defaults to `CNY` when submitting to backend.
  - Modal UI: centered by viewport, white background, rounded corners, black border, backdrop overlay; closes on outside click or "关闭"。
  - Styling: 使用 CSS Modules 文件 `src/components/trade-modal.module.css`，通过类名实现白底、圆角、黑色边缘描边、居中和遮罩层，无外部依赖。
  - Submission behavior is atomic: collect basic info and images in the modal, then on submit create the item and upload images. If any step fails, rollback the created item and surface the error inside the modal without closing it; user can correct and retry.
  - Items grid lists existing items using `ProductCard` component（替代原 `TradeItemCard`）；per-item inline upload is removed; images are uploaded only during creation in this iteration。
  - 卡片布局与样式：
    - 组件：`ProductCard` + `ProductCard.module.css`
    - 上图下文：上方 1:1 图片（object-fit: cover），下方标题、价格、描述；圆角、黑色描边、阴影
    - 列表布局：`product-grid.module.css` 控制每项 `max-width: 400px`，`flex: 1 1 clamp(180px, 25%, 400px)`，可在宽屏一行显示多卡片，窄屏自适应缩减宽度，通常可保持至少两列（极窄屏会降至一列）
    
  - Account Center 的 Board 卡片样式重构：
    - 使用新的 CSS Modules：`frontend/src/components/board-card.module.css`
    - 修改组件：`frontend/src/components/BoardCard.tsx` 引入样式类（卡片边框、阴影、按钮样式、弹窗容器等），不改变既有逻辑与 API 调用
  - Image handling:
    - 创建条目时支持前端预览，并在弹窗中提供 `ImageCropperModal` 将图片裁剪为 1:1 比例（可缩放、拖拽定位）。
    - 裁剪完成后将裁剪后的文件加入表单队列，最终与基础信息一并提交。
    - 显示图片：卡片中采用 1:1 的占位框；后续若需要真实展示，可通过后端接口 `POST /boards/:id/trades/:tradeId/items/:itemId/image-url` 获取 GET 签名 URL。

### UI Polish
- 标题区：增加上方淡化标识行（Board），主标题加粗 2xl；右侧“返回板块”为黑边白底按钮。
- Tabs：改用圆角胶囊按钮；激活态为黑底白字，非激活态为白底黑边，悬停加浅灰底。
- “新建条目”按钮：右上角黑底白字，带黑色描边，hover 轻微透明变化。
- 卡片：使用 `TradeItemCard` 组件渲染每个条目，包含标题、价格徽章、描述与图片占位/缩略格。

Deletion UX
- 在 `Account Center → Edit Settings` 的多实例区块，已存在的实例行有「Delete」按钮。
- 点击后弹出确认框，需输入该实例名称以确认，提交后调用 `DELETE /boards/:id/trades/:tradeId`。

Notes
- Price is stored as integer (e.g., cents). UI divides by 100 for display if desired.
- Currency defaults to `CNY` in frontend requests while the field is hidden.
- Images are kept as S3 keys; do not persist public URLs.
- To render thumbnails, consider a `GET`-presigned URL flow or a CDN/public policy as a future extension.


