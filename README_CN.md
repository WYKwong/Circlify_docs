# Circlify – 分布式四层架构

本文档提供 Circlify 项目的高层概览与结构。更详细的设计（数据模型、API 表面、领域流程与认证）已迁移至 `description_CN/` 专题文档。

## 架构总览

Circlify 采用**四层分布式架构**，将用户界面、API 入口、后端微服务与数据访问层进行职责分离。

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────────┐    ┌───────────────────┐
│   前端          │───▶│  API 网关       │───▶│  后端服务           │───▶│  数据访问          │
│   (Next.js)     │    │ (AWS HTTP API)  │    │    (Go Lambda)      │    │  & 外部存储        │
│                 │    │                 │    │                     │    │                   │
└─────────────────┘    └─────────────────┘    └─────────────────────┘    └───────────────────┘
        ① HTML/CSS/JS        ② HTTPS/REST           ③ 内部调用               ④ SDK/DynamoDB/S3
```

（①-④ 对应下文的详细章节。）

---

## 1. 前端层（UI）- Next.js 应用

### 项目结构
```
frontend/
├── src/
│   ├── app/                    # Next.js App Router
│   │   ├── page.tsx            # 落地页
│   │   ├── login/page.tsx      # 登录
│   │   ├── signup/page.tsx     # 注册
│   │   ├── confirm/page.tsx    # 邮箱验证
│   │   ├── username/page.tsx   # 用户名设置
│   │   ├── dashboard/page.tsx  # 主控制台（全部板块）
│   │   └── account/page.tsx    # 账户中心（我的板块）
│   ├── components/             # 可复用组件
│   │   ├── BoardCard.tsx       # 板块展示与管理
│   │   └── PermissionSelector.tsx # 权限管理 UI
│   ├── lib/
│   │   └── api.ts              # Axios 配置
│   └── globals.css             # Tailwind CSS 样式
├── public/                     # 静态资源
└── package.json
```

### 关键组件（高层）
- 控制台与账户中心
- `BoardCard` 与 `PermissionSelector`
- 认证视图（注册、验证、登录）

### 技术实现
- **框架**：Next.js 15（App Router）
- **样式**：Tailwind CSS 响应式设计
- **HTTP 客户端**：Axios（自动处理 JWT Cookie）
- **状态管理**：React hooks（useState、useEffect），以局部组件状态为主
- **认证**：HTTP-only Cookie 持久化 JWT
- **UI 组件**：模块化、条件渲染

---

## 2. API 网关层 - AWS HTTP API
- 无服务器 HTTP API，将所有路由转发给 Go 运行时的 Lambda 处理器。
- 完整的 REST 面见：`description_CN/backend-apis.md`。

---

## 3. 后端（Go + AWS Serverless）

### 组成与思路

- API 网关（Amazon API Gateway）：统一入口，路由到 Lambda；支持 REST/HTTP API、鉴权、限速、CORS。
- 计算（AWS Lambda / Go Runtime）：使用 Go 编写函数处理业务逻辑。Go 冷启动快、内存占用小，适合高并发短请求。
- 数据库（DynamoDB / 或 RDS Proxy）：常用 Serverless KV/文档表为 DynamoDB；若需要强关系，可用 Aurora Serverless v2 + RDS Proxy。
- 鉴权（Cognito / 自建 JWT）：推荐使用 Cognito（托管注册登录、社交登录、托管用户池 JWT）。如需应用内权限，可签发应用 JWT（HTTP-only Cookie）。
- 对象存储（S3 + 预签名 URL）：文件直传/回传；CDN 建议使用 CloudFront。
- 异步与编排（SQS/SNS/EventBridge/Step Functions）：用于解耦、重试、定时任务与工作流。
- 配置与密钥（SSM Parameter Store / Secrets Manager）：集中管理与版本化配置/密钥。
- 可观测性（CloudWatch Logs/Metrics + X-Ray + Lambda Telemetry API）：日志、指标与分布式追踪。

参考请求路径（同步）：

Client → API Gateway → Lambda(Go) → DynamoDB/S3/… → 返回结果

（异步：API 收到请求 → 推 SQS/EventBridge → 后台 Lambda 异步消费）

完整 REST 面详见：`description_CN/backend-apis.md`。

### 安全实现
- **JWT 校验（Go）**：在 Lambda 中使用中间件或 API Gateway Lambda Authorizer 校验 `token` Cookie 或 `Authorization` 头中的 JWT。
- **会话管理**：HTTP-only Cookie（生产启用 Secure/SameSite），或前端 Bearer Token。
- **输入校验**：在 Go 处理器中进行请求体验证。
- **权限控制**：基于角色与权限的授权逻辑与数据表（见各服务文档）。

### 后端项目结构（真实示例）
```
backend/
├── cmd/                                  # 每个 API 域一个独立 Lambda 入口
│   ├── auth/                              # /signup /confirm /signin /logout
│   │   └── main.go
│   ├── profile/                           # /profile /profile/username /profile/social-links
│   │   └── main.go
│   ├── boards/                            # /boards /boards/my /boards/:id ...
│   │   └── main.go
│   ├── memberships/                       # /boards/:id/members... /join
│   │   └── main.go
│   ├── joinrequests/                      # /boards/:id/request ...
│   │   └── main.go
│   ├── services/                          # /services 以及 per-board 服务设置/权限
│   │   ├── catalog/
│   │   │   └── main.go                    # GET /services
│   │   ├── settings/
│   │   │   └── main.go                    # GET/PUT/DELETE /boards/:id/services...
│   │   └── permissions/
│   │       └── main.go                    # /boards/:id/services/:serviceKey/permissions...
│   ├── trades/
│   │   ├── instances/                     # /boards/:id/trades (create/list/update/delete)
│   │   │   └── main.go
│   │   ├── items/                          # /boards/:id/trades/:tradeId/items...
│   │   │   └── main.go
│   │   ├── comments/                       # /.../items/:itemId/comments...
│   │   │   └── main.go
│   │   └── ratings/                        # /.../items/:itemId/ratings...
│   │       └── main.go
│   └── events/                             # /boards/:id/events* 与报名
│       └── main.go
├── internal/                               # 领域与服务实现
│   ├── http/                               # 请求/响应模型与路由帮助
│   │   ├── request.go
│   │   └── response.go
│   ├── middleware/
│   │   ├── auth_jwt.go                     # 解析 Cognito JWT / 应用 JWT
│   │   └── cors.go
│   ├── auth/
│   │   ├── cognito_client.go
│   │   ├── jwt.go
│   │   └── profile_service.go
│   ├── boards/
│   │   ├── board_service.go
│   │   └── repository.go
│   ├── memberships/
│   │   └── membership_service.go
│   ├── joinrequests/
│   │   └── join_request_service.go
│   ├── services/
│   │   ├── available_services.go
│   │   ├── service_settings.go
│   │   └── service_permissions.go
│   ├── trades/
│   │   ├── trades_service.go               # 实例 CRUD
│   │   ├── items_service.go                # 条目 CRUD 与上传
│   │   ├── comments_service.go
│   │   └── ratings_service.go
│   └── events/
│       ├── events_service.go               # 活动 CRUD/封面上传
│       └── attendees_service.go            # 报名/候补/转正
├── pkg/                                    # 通用库
│   ├── aws/                                # Dynamo/S3/SSM/Secrets/X-Ray 封装
│   │   ├── dynamo.go
│   │   ├── s3.go
│   │   ├── ssm.go
│   │   └── secrets.go
│   ├── log/logger.go
│   └── errors/errors.go
├── serverless.yml                          # 基础设施与函数编排（或使用 SAM/CDK）
├── go.mod
└── go.sum
```

### 路由与 Handler 映射（节选）
```
POST   /signup                                           → cmd/auth/main.go: SignupHandler
POST   /confirm                                          → cmd/auth/main.go: ConfirmHandler
POST   /signin                                           → cmd/auth/main.go: SigninHandler
GET    /logout                                           → cmd/auth/main.go: LogoutHandler
GET    /profile                                          → cmd/profile/main.go: MeHandler
POST   /profile/username                                 → cmd/profile/main.go: SetUsernameHandler
GET    /services                                         → cmd/services/catalog/main.go: ListServices
GET    /boards                                           → cmd/boards/main.go: ListBoards
POST   /boards                                           → cmd/boards/main.go: CreateBoard
PUT    /boards/:id                                       → cmd/boards/main.go: UpdateBoard
POST   /boards/:id/trades                                → cmd/trades/instances/main.go: CreateTrade
GET    /boards/:id/trades                                → cmd/trades/instances/main.go: ListTrades
POST   /boards/:id/trades/:tradeId/items                 → cmd/trades/items/main.go: CreateItem
GET    /boards/:id/trades/:tradeId/items                 → cmd/trades/items/main.go: ListItems
POST   /boards/:id/trades/:tradeId/items/:itemId/upload-url → cmd/trades/items/main.go: IssueUploadURL
POST   /boards/:id/trades/:tradeId/items/:itemId/comments   → cmd/trades/comments/main.go: AddComment
PUT    /boards/:id/trades/:tradeId/items/:itemId/ratings/me → cmd/trades/ratings/main.go: UpsertMyRating
POST   /boards/:id/events                                 → cmd/events/main.go: CreateEvent
GET    /boards/:id/events                                 → cmd/events/main.go: ListEvents
POST   /boards/:id/events/:eventId/signup                 → cmd/events/main.go: SignupEvent
```

### 环境变量（后端）
- 基础：`AWS_REGION`, `STAGE`, `LOG_LEVEL`
- Cognito：`COGNITO_USER_POOL_ID`, `COGNITO_CLIENT_ID`, `COGNITO_CLIENT_SECRET`, `COGNITO_DOMAIN`
- JWT：`JWT_SECRET`（如采用应用自签），`COOKIE_DOMAIN`, `COOKIE_SECURE`
- 表名：`USER_PROFILES_TABLE`, `BOARDS_TABLE`, `BOARD_MEMBERSHIPS_TABLE`, `BOARD_JOIN_REQUESTS_TABLE`, `AVAILABLE_SERVICES_TABLE`, `BOARD_SERVICE_SETTINGS_TABLE`, `BOARD_SERVICE_PERMISSIONS_TABLE`, `TRADE_ITEMS_TABLE`, `TRADE_COMMENTS_TABLE`, `TRADE_RATINGS_TABLE`, `EVENTS_TABLE`, `EVENT_ATTENDEES_TABLE`
- 存储：`ATTACHMENTS_BUCKET`

### Serverless 配置（片段）
```yaml
service: circlify-backend
provider:
  name: aws
  runtime: go1.x
  architecture: arm64
  region: ${env:AWS_REGION}
package:
  individually: true
functions:
  auth:
    handler: cmd/auth/main
    events:
      - httpApi: { path: /signup, method: post }
      - httpApi: { path: /confirm, method: post }
      - httpApi: { path: /signin, method: post }
      - httpApi: { path: /logout, method: get }
  tradesItems:
    handler: cmd/trades/items/main
    events:
      - httpApi: { path: /boards/{id}/trades/{tradeId}/items, method: get }
      - httpApi: { path: /boards/{id}/trades/{tradeId}/items, method: post }
      - httpApi: { path: /boards/{id}/trades/{tradeId}/items/{itemId}/upload-url, method: post }
```

### 模块化服务架构

Circlify 支持按板块启用的模块化服务，按需启用并可独立配置。

- 服务目录（`AvailableServices`）：
  - 全局可选功能列表（如 `approveJoin`）
  - DynamoDB 键：`PK=SERVICETYPE#<serviceType>`，`SK=META`
  - 字段 `isDefault`：true → 单例（如 `approveJoin`），false → 多实例（如 `trades`）
  - 通过 `GET /services` 公共列出，供创建板块 UI 使用

- 为板块启用服务：
  - 板块元数据维护 `enabledServices: string[]`（`Boards` 表）
  - Owner 通过 `PUT /boards/:id/services/:serviceKey` 启用或更新
  - 每板块的服务设置存于 `BoardServiceSettings`（`PK=BOARD#<boardId>`，`SK=SERVICE#<serviceId>`），包含 `serviceType`、`isDefault`、`config`
  - GSI 支持枚举与反查：
    - `GSI1`: `GSI1PK=BOARD#<boardId>`，`GSI1SK=SERVICETYPE#<serviceType>#<serviceId>`
    - `GSI2`: `GSI2PK=SERVICE#<serviceId>`，`GSI2SK=BOARD#<boardId>`
  - 通过 `DELETE /boards/:id/services/:serviceKey` 可禁用，并级联清理（`approveJoin` 会清理待处理请求）

- 面向管理者的每服务权限：
  - Owner 可在 `BoardServicePermissions` 中为 Manager 赋权（`PK=BOARD#<boardId>#SERVICE#<serviceId>`，`SK=USER#<userId>`）
  - 接口：授权 `PUT /boards/:id/services/:serviceId/permissions/:userId`，撤销 `DELETE ...`，列表 `GET .../permissions`，自检 `GET .../permissions/me`
  - Owner 隐式允许；Members 禁止；Managers 需显式授权

- 既有服务 – `approveJoin`：
  - 增加加入请求流程，可选提问与 TTL
  - 用户可直接加入或提交请求（`POST /boards/:id/request`），Owner 可审核通过/拒绝
  - 详见：`description_CN/services-modular.md`

### 新服务 – `trades`（多实例）
- 每个实例以 `BoardServiceSettings` 记录表示（`SK = SERVICE#<serviceId>`，`serviceType='trades'`）
- Owner 接口：
  - `POST /boards/:id/trades` → 创建实例；返回 `{ serviceId, config }`
  - `GET /boards/:id/trades` → 列出实例
  - `PUT /boards/:id/trades/:tradeId` → 重命名/调整状态
  - `DELETE /boards/:id/trades/:tradeId` → 删除实例
- 实例内条目表 `TradeItems`：
  - `POST /boards/:id/trades/:tradeId/items` / `PUT` / `DELETE` / `GET` 列表

### 管理者的每服务权限（Per-service Permissions）
- Owner 可通过 `BoardServicePermissions` 为 Manager 授权（键：`PK=BOARD#<boardId>#SERVICE#<serviceId>`，`SK=USER#<userId>`）。
- 接口：
  - 授权：`PUT /boards/:id/services/:serviceId/permissions/:userId`
  - 撤销：`DELETE /boards/:id/services/:serviceId/permissions/:userId`
  - 列表：`GET /boards/:id/services/:serviceId/permissions`
  - 自检：`GET /boards/:id/services/:serviceId/permissions/me`
- Owner 隐式允许；Members 禁止；Managers 需显式授权。

### 交易增强能力（评论 / 评价 / 社交链接）
- 评论：成员可对条目发表评论，支持删除本人评论；Owner/授权管理员可移除不当评论。
- 评价：成员对条目进行 1-5 星评分；每人每条目一条评分，可更新；展示平均分与计数。
- 社交链接：作者可在个人档案中维护社交账号（如 `wechat`、`telegram`、`discord`、`x` 等），在条目卡片中展示快捷跳转（受隐私设置控制）。
  - 见：`description_CN/backend-apis.md` 与 `description_CN/dynamodb-tables.md` 的接口与表结构。

### 新服务 – `events`（单例）
- 允许在社区/板块发起活动，支持设置报名开始/截止时间、人数上限、候补名单与自动截止。
- 提供封面图上传（S3 预签名 URL）、活动详情页、报名/取消报名与候补转正流程。
- 详见：`description_CN/event-service.md` 与 `description_CN/services-modular.md`。

---

## 4. 数据访问层 - AWS 服务
完整的 DynamoDB 表与索引见：`description_CN/dynamodb-tables.md`。

---

## 详细设计文档
- 数据模型：`description_CN/dynamodb-tables.md`
- REST 接口：`description_CN/backend-apis.md`
- 板块领域设计：`description_CN/board-domain.md`
- 认证与会话：`description_CN/auth-cognito-jwt.md`
- 活动服务：`description_CN/event-service.md`

---

## 功能实现细节
详细的领域流程参见：`description_CN/board-domain.md`。

---

## 开发环境

### 先决条件
- Go 1.22+
- Node.js 18+（前端）
- 已配置 AWS CLI
- 已安装 Serverless Framework / AWS SAM / CDK（其一）

### 本地开发与部署（示例）
```bash
# 后端（Go Lambda）- 使用 Serverless Framework
cd backend
# 本地调试（可选，结合 serverless-offline 或 sam local）
serverless offline start
# 部署
serverless deploy

# 前端（保持不变）
cd ../frontend
npm install
npm run dev
```


---

## 架构优势

### 可扩展性
- **Serverless**：随负载自动伸缩
- **微服务**：按服务独立伸缩
- **数据库**：DynamoDB 按需容量自动扩缩
- **GSI**：满足复杂访问模式的高效查询

### 安全性
- **认证**：AWS Cognito 托管用户池
- **授权**：基于 JWT 的路由保护与权限
- **数据**：静态与传输全程加密
- **会话**：HTTP-only Cookie

### 可维护性
- **关注点分离**：清晰的层级边界
- **类型安全**：后端 Go 强类型；前端 TypeScript
- **模块化**：Go 包与接口抽象，按领域分包
- **组件复用**：前端模块化组件

### 性能
- **CDN**：静态资源边缘加速
- **缓存**：API Gateway 响应缓存
- **数据库**：DynamoDB 毫秒级延迟
- **GSI 查询**：优化数据访问路径

---

## 当前功能

### 认证与用户管理
- ✅ 邮箱注册与验证
- ✅ 安全登录与 JWT 会话
- ✅ 用户名设置与编辑
- ✅ 个人档案管理

### 板块管理
- ✅ 创建板块并配置审批
- ✅ 板块名称去重
- ✅ 板块设置管理（审批、提问、TTL）
- ✅ 板块列表与发现

### 成员系统
- ✅ 直接加入板块
- ✅ 加入请求与审核流程
- ✅ 基于角色的访问控制（member、manager、owner）
- ✅ 按用户名搜索成员
- ✅ 角色晋升与降级

### 权限系统
- ✅ 细粒度权限管理
- ✅ 基于权限的 UI 渲染
- ✅ Manager 授权
- ✅ 修改既有 Manager 的权限

### 用户界面
- ✅ 响应式控制台与板块网格
- ✅ 账户中心
- ✅ 基于弹窗的创建表单
- ✅ 加入请求审批界面
- ✅ 权限管理界面

---

## 技术备注
更多细节见 `description_CN/` 下的对应文档。

---


