# AIVAS Agentic Forms — Plan

Implement **as needed**. This document is the source of truth for product scope.

## Positioning

- Product on **Aimlake Developer** (not a separate company brand)
- First-class AIVAS application at `app.aimlake.com/aivas-forms`
- Independently deployable Apache 2.0 repository
- Agentic orchestration on Aimlake Cloud requires **AIVAS Agent** ($49 CAD/month)

## Repository structure

```text
aivas-forms/
├── apps/          api, worker, dashboard, mcp-server
├── packages/      form-engine, submission-engine, shared-types
├── sdk/           javascript, python
├── infrastructure/ docker, aws
├── tests/
├── docs/
├── LICENSE (Apache 2.0)
└── docker-compose.yml
```

## Core features

- Unlimited forms and submissions when self-hosted
- Drag-and-drop form builder
- Multi-step and conversational forms
- Conditional logic and custom validation
- File uploads and digital signatures
- Custom branding and website embedding
- QR code generation
- Email notifications and automated responses
- Submission analytics
- CSV, Excel and JSON exports
- REST API, webhooks and MCP server

## REST API (`/v1`)

Public base: `https://api.aimlake.com/forms/v1`

- `GET /v1/forms`
- `POST /v1/forms`
- `GET /v1/forms/{id}`
- `PATCH /v1/forms/{id}`
- `POST /v1/forms/{id}/publish`
- `GET /v1/forms/{id}/submissions`
- `POST /v1/forms/{id}/submissions`
- `GET /v1/submissions/{id}`
- `GET /v1/templates`
- `POST /v1/webhooks`

Cross-cutting: pagination, filtering, scoped auth, idempotency, structured errors, versioning, rate limits. OpenAPI 3.1 at `/openapi.json`. Platform: `/health`, `/ready`.

## Webhooks

HMAC-signed events, retries, delivery logs, dedupe, secret rotation, SSRF protection.

## MCP

Same service layer as REST. Read-only by default. Explicit elevation for writes, deletes, exports, and sensitive data.

On Aimlake Cloud, MCP tools are exposed through **AIVAS Agent** and require an active Agent subscription.

## Self-hosting

- Apache 2.0 core
- No mandatory Aimlake account, licensing server, or feature locks
- `docker compose` + `.env.example`
- Works without AWS / OpenAI

## Security

Tenant/workspace isolation · encryption in transit/rest · RBAC + API scopes · audit logs · export/deletion · configurable retention · SBOM / dependency scanning.

## OSS release quality

README · PLAN · API · MCP · SELF_HOSTING · SECURITY · CONTRIBUTING · CoC · CHANGELOG · ROADMAP · CI.
