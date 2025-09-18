[⬅ Back to README](../README.md)

## Authentication, Cognito, and JWT Sessions (Go + Lambda)

### Overview
- User management is handled by Amazon Cognito. Application sessions are maintained using a signed JWT stored in an HTTP-only `token` cookie (or sent via `Authorization: Bearer <token>`).
- Go-based Lambda handlers validate JWT either via an API Gateway Lambda Authorizer (JWT/custom) or in-handler middleware parsing the cookie/header and injecting user context.

### Key Components (Go backend)
- Cognito user pool and app client (signup, confirm, signin, user attributes)
- Lambda (Go) functions: `/signup`, `/confirm`, `/signin`, `/logout`, `/profile/*`
- JWT verification using Cognito JWKS or app-signed `JWT_SECRET`

### Flows
1) Sign Up
   - Client calls `POST /signup` with email, password
   - Cognito user created with email attribute

2) Confirm Sign Up
   - Client calls `POST /confirm` with email, code
   - Backend confirms in Cognito, creates `UserProfiles` record if missing, and issues app JWT cookie so user can immediately set a username

3) Sign In
   - Client calls `POST /signin` with email, password
   - Backend authenticates against Cognito, resolves attributes, merges stored `userName` if present, signs app JWT, and sets `token` cookie (or returns Bearer token)

4) Logout
   - `GET /logout` clears the cookie and may redirect to Cognito logout URL

5) Social Identity Providers (optional)
   - Configure Google/Apple/GitHub as Cognito IdPs; Cognito handles redirects and token issuance

6) Profile Social Links
   - Protected:
     - `GET /profile/social-links`
     - `PUT /profile/social-links` (update per-user social links and visibility)

### JWT Details
- Cookie name: `token` (HTTP-only, `SameSite=Lax`, Secure in production)
- Secret: `JWT_SECRET` env (defaults to `secret` in dev)
- Payload: includes `sub` (Cognito username/subject) and selected attributes; may include `userName`

### Environment Variables (backend)
- `AWS_REGION`
- `COGNITO_USER_POOL_ID`
- `COGNITO_CLIENT_ID`
- `COGNITO_CLIENT_SECRET`
- `COGNITO_DOMAIN`
- `FRONTEND_URL`
- `SESSION_SECRET`
- `JWT_SECRET`


