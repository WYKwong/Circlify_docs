# 交易条目 UI 与上传流程（Trades Items UI & Upload Flow）

本文描述在某个 trades 实例下创建条目与上传图片的端到端流程，并与模块化服务模型保持一致。

## 后端（Go + Serverless）

表与键：参见 `description_CN/dynamodb-tables.md`（`TradeItems` 表）与 `services-modular.md` 的多实例服务说明。

接口（Owner 写、成员读）：
- 列表：`GET /boards/:boardId/trades/:tradeId/items`
- 创建：`POST /boards/:boardId/trades/:tradeId/items`（`{ itemId, title, price, currency, desc? }`）
- 更新：`PUT /boards/:boardId/trades/:tradeId/items/:itemId`
- 删除：`DELETE /boards/:boardId/trades/:tradeId/items/:itemId`
- 获取上传 URL（S3 预签名）：`POST /boards/:boardId/trades/:tradeId/items/:itemId/upload-url`（`{ fileName, contentType }`）→ `{ url, key }`
- 追加图片元数据：`POST /boards/:boardId/trades/:tradeId/items/:itemId/images`（`{ key, width?, height? }`）

Serverless：
- 需要环境变量 `ATTACHMENTS_BUCKET`，并为 `${ATTACHMENTS_BUCKET}/*` 授予 `s3:PutObject/GetObject/DeleteObject/AbortMultipartUpload` 权限。
- Go 使用 AWS SDK v2 生成 S3 预签名 URL；建议服务端仅返回 `url` 与 `key`，前端直传。

删除：
- 删除 `trades` 实例时，后端会：
  - 枚举该实例的所有 `TradeItems` 并删除其 DynamoDB 记录
  - 对每个条目的 `images[].key` 执行 S3 DeleteObject
  - 最后删除该实例的 `BoardServiceSettings` 配置

## 前端

路由：`app/boards/[id]/trades/page.tsx`
- 顶部 Tabs 显示所有 trades 实例（按 `config.sortOrder` 升序）。
- 对当前激活实例：
  - 「新建条目」按钮打开居中的模态窗组件 `TradeItemFormModal`。
  - 表单字段：title、price（分/整数）、desc、images（多选）。隐藏 currency 字段，前端提交时默认 `CNY`。
  - 模态样式：视口居中、白底、圆角、黑色描边、半透明遮罩；点击遮罩或“关闭”可关闭。
  - 样式实现：使用 CSS Modules `src/components/trade-modal.module.css`，通过类名实现居中、白底、圆角、黑边与遮罩，无外部依赖。
  - 提交为原子操作：在模态内采集基本信息与图片，提交后创建条目并上传图片。若任一步失败，回滚已创建条目并在模态内提示错误，不自动关闭，用户可修正后重试。
  - 列表采用 `ProductCard` 组件（替代原 `TradeItemCard`）；移除每项内联上传；仅在创建时上传图片。
  - 卡片布局与样式：
    - 组件：`ProductCard` + `ProductCard.module.css`
    - 上图下文：上方 1:1 图片（object-fit: cover），下方标题、价格、描述；圆角、黑色描边、阴影
    - 列表布局：`product-grid.module.css` 控制每项 `max-width: 400px`，`flex: 1 1 clamp(180px, 25%, 400px)`；宽屏多列，自适应至窄屏至少两列（极窄为一列）

### 评论与评分 UI
- 在 `ProductCard` 详情抽屉或独立详情页展示评论流与评分：
  - 评论区：
    - 列表使用虚拟滚动与分页加载（基于 `GET /.../comments?cursor=`），显示作者头像、用户名、时间与内容。
    - 输入框与提交按钮固定在评论区域底部；提交成功后乐观更新列表；删除本人评论展示“删除”按钮。
  - 评分区：
    - 使用 5 星选择组件，支持半透明 hover 高亮；提交调用 `PUT /.../ratings/me`，同时刷新 `ratings/summary`。
    - 展示平均分（保留 1 位小数）与总评分数。

### 社交帐号展示
- 在条目作者信息区域，按可见性显示其社交链接图标（微信、Telegram、Discord、X）：
  - 交互：点击图标复制 ID/跳转链接；私密或仅成员可见时按规则显示或隐藏。
  - 数据来自 `GET /profile/social-links` 或条目详情响应中的作者公开字段。

Account Center 的 Board 卡片样式重构：
- 使用新的 CSS Modules：`frontend/src/components/board-card.module.css`
- 在 `frontend/src/components/BoardCard.tsx` 引入样式类（卡片边框、阴影、按钮、弹窗容器等），不改变逻辑与 API 调用

图片处理：
- 创建条目时支持预览，并提供 `ImageCropperModal` 将图片裁剪为 1:1 比例（可缩放、拖拽）。
- 裁剪后将产物加入表单队列，与基础信息一并提交。
- 展示：卡片使用 1:1 占位图；如需真实展示，可新增后端 `POST /boards/:id/trades/:tradeId/items/:itemId/image-url` 获取 GET 预签名 URL。

UI 优化：
- 标题区：顶部淡化副标题（Board），主标题加粗 2xl；右侧“返回板块”为黑边白底按钮。
- Tabs：圆角胶囊按钮；激活为黑底白字，非激活为白底黑边；悬停浅灰底。
- 「新建条目」按钮：右上角黑底白字，带黑色描边；hover 轻微透明变化。
- 卡片：使用 `TradeItemCard` 渲染标题、价格徽章、描述与图片占位/缩略格。

删除交互：
- 在 `Account Center → Edit Settings` 的多实例区块，实例行带「Delete」按钮。
- 点击后弹出确认框，需输入实例名称确认，随后调用 `DELETE /boards/:id/trades/:tradeId` 完成清理。

注意：
- 价格以整数存储（分）；如需展示，可在 UI 中换算。
- 前端请求默认 `currency = CNY`，字段不在表单中暴露。
- 图片仅保存 S3 key；不持久化公开 URL。缩略图可用 GET 预签名 URL 或后续接入 CDN。


