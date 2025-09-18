# Circlify – Distributed 4-Layer Architecture

This document provides a high-level overview of the Circlify project architecture and structure. Detailed designs (data model, API surface, domain flows, and auth) have been moved into focused documents under `description/`.

## Architecture Overview

Circlify follows a **4-layer distributed architecture** that separates concerns between user interface, API ingress, backend microservices, and data access layers.

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────────┐    ┌───────────────────┐
│   Frontend      │───▶│  API Gateway    │───▶│  Backend Services   │───▶│  Data Access      │
│   (Next.js)     │    │ (AWS HTTP API)  │    │     (Go Lambda)     │    │  & External      │
│                 │    │                 │    │                     │    │  Stores           │
└─────────────────┘    └─────────────────┘    └─────────────────────┘    └───────────────────┘
        ① HTML/CSS/JS        ② HTTPS/REST           ③ Internal Calls          ④ SDK/DynamoDB/S3
```

*Numbers ①-④ correspond to the detailed sections below.*

---

## 1. Frontend Layer (UI) - Next.js Application

### Project Structure
```
frontend/
├── src/
│   ├── app/                    # Next.js App Router
│   │   ├── page.tsx           # Landing page
│   │   ├── login/page.tsx     # Sign-in form
│   │   ├── signup/page.tsx    # Registration form
│   │   ├── confirm/page.tsx   # Email confirmation
│   │   ├── username/page.tsx  # Username setup
│   │   ├── dashboard/page.tsx # Main dashboard (all boards)
│   │   └── account/page.tsx   # Account center (my boards)
│   ├── components/             # Reusable UI components
│   │   ├── BoardCard.tsx      # Board display and management
│   │   └── PermissionSelector.tsx # Permission management UI
│   ├── lib/
│   │   └── api.ts             # Axios configuration
│   └── globals.css            # Tailwind CSS styles
├── public/                    # Static assets
└── package.json
```

### Key Components (high-level)
- Dashboard and Account Center
- `BoardCard` and `PermissionSelector`
- Authentication views (signup, confirm, login)

### Technical Implementation
- **Framework**: Next.js 15 with App Router
- **Styling**: Tailwind CSS for responsive design
- **HTTP Client**: Axios with automatic JWT cookie handling
- **State Management**: React hooks (useState, useEffect) with local component state
- **Authentication**: HTTP-only cookies with JWT tokens
- **UI Components**: Modular, reusable components with conditional rendering

---

## 2. API Gateway Layer - AWS HTTP API
- Serverless HTTP API routes requests to Go-based AWS Lambda handlers.
- For the complete REST surface, see: `description/backend-apis.md`.

---

## 3. Backend (Go + AWS Serverless)

### What it’s made of

- API Gateway (HTTP API): unified ingress, routing to Lambda; auth, throttling, CORS.
- Compute (AWS Lambda / Go runtime): Go handlers implement business logic; fast cold start and low memory, ideal for bursty short-lived requests.
- Database (DynamoDB / or Aurora Serverless v2 via RDS Proxy): DynamoDB for KV/document; Aurora for strongly relational needs.
- Auth (Cognito / custom JWT): use Cognito user pools and optional social IdP; app JWT stored in HTTP-only cookie or Bearer header.
- Object storage (S3 + presigned URL): direct upload/download; CDN via CloudFront.
- Async & orchestration (SQS/SNS/EventBridge/Step Functions): decoupling, retries, schedules, workflows.
- Config & secrets (SSM Parameter Store / Secrets Manager): versioned configuration and secret management.
- Observability (CloudWatch Logs/Metrics, X-Ray, Lambda Telemetry API): logs, metrics, tracing.

### Backend project layout (realistic)
```
backend/
├── cmd/                                  # One Lambda entry per domain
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
│   ├── services/                          # /services and per-board settings/permissions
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
│   └── events/                             # /boards/:id/events* and signup
│       └── main.go
├── internal/                               # Domain and services
│   ├── http/                               # Request/response helpers
│   ├── middleware/                         # JWT parsing, CORS
│   ├── auth/                               # Cognito client, JWT
│   ├── boards/
│   ├── memberships/
│   ├── joinrequests/
│   ├── services/                           # catalog, settings, permissions
│   ├── trades/                             # trades, items, comments, ratings
│   └── events/                             # events, attendees
├── pkg/                                    # AWS SDK wrappers, logging, errors
├── serverless.yml                          # IaC (or SAM/CDK)
└── go.mod
```

### Security
- JWT verification via API Gateway Lambda Authorizer or in-handler middleware.
- Session via HTTP-only cookies (Secure/SameSite in prod) or Bearer tokens.
- Input validation in Go handlers.
- Role- and permission-based authorization using DynamoDB tables (see docs).

### Modular Services Architecture

Circlify supports modular board-level services that can be enabled per board with isolated settings.

- Service Catalog (`AvailableServices`):
  - Global list of optional features (e.g., `approveJoin`, `trades`, `events`).
  - DynamoDB: `PK=SERVICETYPE#<serviceType>`, `SK=META`; `isDefault=true` → singleton; `false` → multi-instance.
  - `GET /services` for UI discovery.

- Enabling on a Board:
  - Boards keep `enabledServices: string[]` on `Boards` metadata.
  - Owner enables/updates via `PUT /boards/:id/services/:serviceKey`.
  - Per-board settings in `BoardServiceSettings` (`PK=BOARD#<boardId>`, `SK=SERVICE#<serviceId>`; fields: `serviceType`, `isDefault`, `config`).
  - GSIs:
    - `GSI1`: `GSI1PK=BOARD#<boardId>`, `GSI1SK=SERVICETYPE#<serviceType>#<serviceId>`
    - `GSI2`: `GSI2PK=SERVICE#<serviceId>`, `GSI2SK=BOARD#<boardId>`
  - Disabling via `DELETE /boards/:id/services/:serviceKey` cascades cleanup (singleton deletes one; multi-instance deletes all of a type; `approveJoin` deletes pending requests).

- Per-service permissions for managers:
  - Use `BoardServicePermissions` (`PK=BOARD#<boardId>#SERVICE#<serviceId>`, `SK=USER#<userId>`).
  - Endpoints: grant, revoke, list, and self-check.
  - Owner implicit allow; members deny; managers require explicit grant.

- Existing service – `approveJoin`: join request workflow with optional question and TTL.

- Service – `trades` (multi-instance): per-instance settings and items; supports comments, ratings, and author social links.

- Service – `events` (singleton): board activities with time-windowed signup, capacity, waitlist, cover upload.

### Existing Service – `approveJoin`
- Adds a join-request workflow with optional question and TTL.
- Users either join directly or submit a request (`POST /boards/:id/request`), which can be listed/approved/rejected by the owner.
- See detailed design: `description/services-modular.md`.

### New Service – `trades` (multi-instance)
- Instances stored as `BoardServiceSettings` records per instance (SK = `SERVICE#<serviceId>`, `serviceType='trades'`).
- Owner endpoints:
  - `POST /boards/:id/trades` → create instance; returns `{ serviceId, config }`.
  - `GET /boards/:id/trades` → list instances.
  - `PUT /boards/:id/trades/:tradeId` → rename/change status.
  - `DELETE /boards/:id/trades/:tradeId` → delete instance.
- Items table `TradeItems` per instance:
  - `POST /boards/:id/trades/:tradeId/items` / `PUT` / `DELETE` / `GET` list

### Per-service Permissions for Managers
- Owners can grant granular capabilities to managers using `BoardServicePermissions` (keyed by `PK=BOARD#<boardId>#SERVICE#<serviceId>`, `SK=USER#<userId>`).
- Endpoints:
  - Grant: `PUT /boards/:id/services/:serviceId/permissions/:userId`
  - Revoke: `DELETE /boards/:id/services/:serviceId/permissions/:userId`
  - List: `GET /boards/:id/services/:serviceId/permissions`
  - Self-check: `GET /boards/:id/services/:serviceId/permissions/me`
- Owners are implicitly allowed; members are denied; managers must be explicitly granted per service.

---

## 4. Data Access Layer - AWS Services
See the full DynamoDB schema and indexes: `description/dynamodb-tables.md`.

---

## Detailed Design Docs
- Data model: `description/dynamodb-tables.md`
- REST APIs: `description/backend-apis.md`
- Board domain design: `description/board-domain.md`
- Authentication & sessions: `description/auth-cognito-jwt.md`

---

## Feature Implementation Details
Detailed domain flows have moved to: `description/board-domain.md`.

---

## Development Setup

### Prerequisites
- Go 1.22+
- Node.js 18+ #front end
- AWS CLI configured
- Serverless Framework installed

---

## Architecture Benefits

### Scalability
- **Serverless**: Automatic scaling based on demand
- **Microservices**: Independent service scaling
- **Database**: DynamoDB auto-scaling with on-demand capacity
- **GSI**: Efficient querying for complex access patterns

### Security
- **Authentication**: AWS Cognito managed user pools
- **Authorization**: JWT-based route protection with permission-based access
- **Data**: Encrypted at rest and in transit
- **Session Management**: Secure HTTP-only cookies

### Maintainability
- **Separation of Concerns**: Clear layer boundaries
- **Type Safety**: TypeScript throughout the stack
- **Modularity**: Nest.js dependency injection
- **Component Reusability**: Modular frontend components

### Performance
- **CDN**: Static assets served from edge locations
- **Caching**: API Gateway response caching
- **Database**: DynamoDB single-digit millisecond latency
- **GSI Queries**: Optimized data access patterns

---

## Current Features

### Authentication & User Management
- ✅ User registration with email confirmation
- ✅ Secure login with JWT session management
- ✅ Username setup and editing
- ✅ Profile management

### Board Management
- ✅ Board creation with approval settings
- ✅ Board name duplication prevention
- ✅ Board settings management (approval, questions, TTL)
- ✅ Board listing and discovery

### Membership System
- ✅ Direct board joining
- ✅ Join request workflow with approval
- ✅ Role-based access control (member, manager, owner)
- ✅ Member search by username
- ✅ Role promotion and demotion

### Permission System
- ✅ Granular permission management
- ✅ Permission-based UI rendering
- ✅ Manager permission assignment
- ✅ Permission modification for existing managers

### User Interface
- ✅ Responsive dashboard with board grid
- ✅ Account center for user management
- ✅ Modal-based forms for board creation
- ✅ Join request approval interface
- ✅ Permission management UI

---

## Technical Notes
See detailed notes in each focused doc under `description/`.

---

