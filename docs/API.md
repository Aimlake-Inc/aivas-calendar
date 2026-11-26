# AIVAS Agentic Forms — REST API

Base path: `/v1`  
Public managed base: `https://api.aimlake.com/forms/v1`

## Platform

- `GET /health`
- `GET /ready`
- `GET /openapi.json`
- `GET /v1/version`
- `GET /v1/capabilities`

## Resources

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

## Conventions

- OpenAPI 3.1
- Cursor/offset pagination
- Scoped API keys (managed) or local auth (self-host)
- Idempotency-Key on create/cancel where relevant
- Structured error envelope
- Rate limits on managed cloud

## Webhooks

`POST /v1/webhooks` — register HTTPS endpoints. Deliveries are HMAC-signed with timestamp + replay protection.
