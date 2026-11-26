# AIVAS Agentic Forms

**Create. Collect. Automate.**

The free, open-source alternative to Google Forms, Typeform and Jotform — built for humans and AI agents.

Part of **Aimlake Developer**: https://developer.aimlake.com/forms/  
Client Space (managed): https://app.aimlake.com/aivas-forms

Apache 2.0 · Free forever self-hosted · Optional Aimlake Cloud · Agentic features via AIVAS Agent ($49 CAD/month)

## Mission

Ship genuinely useful open-source business infrastructure that runs independently and integrates natively with AIVAS Agent, REST APIs and MCP — without locking core features behind a paywall.

## Business model

| Surface | Cost |
|---|---|
| Self-hosted software (this repo) | Free · Apache 2.0 |
| Aimlake Cloud fair-use hosting | Free (fair-use limits) |
| AIVAS Agent orchestration / MCP on Aimlake Cloud | **$49 CAD/month** (existing Agent plan) |
| Enterprise support / managed services | Optional commercial agreement |

The open-source core stays unrestricted. Aimlake monetizes convenience, managed infrastructure, and **premium intelligence** (AIVAS Agent) — not the right to run the software.

See [`docs/BUSINESS_MODEL.md`](docs/BUSINESS_MODEL.md).

## Status

Plan locked; **build as needed**.

- [`docs/PLAN.md`](docs/PLAN.md)
- [`docs/API.md`](docs/API.md)
- [`docs/MCP.md`](docs/MCP.md)
- [`docs/SELF_HOSTING.md`](docs/SELF_HOSTING.md)
- [`docs/SECURITY_PRIVACY.md`](docs/SECURITY_PRIVACY.md)
- [`docs/BUSINESS_MODEL.md`](docs/BUSINESS_MODEL.md)

## Monorepo

| Path | Role |
|---|---|
| `apps/` | api, worker, dashboard, mcp-server |
| `packages/` | form-engine, submission-engine, shared-types |
| `sdk/` | javascript, python |
| `infrastructure/` | docker, aws |
| `tests/` | unit + integration |

Stack: FastAPI · PostgreSQL · Celery · Valkey · Next.js · Docker Compose · OpenAPI 3.1. Modular monolith first.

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

## Agentic capabilities

Require **AIVAS Agent** on Aimlake Cloud ($49 CAD/month). Self-hosted deployments can connect any MCP-compatible agent with your own keys.

Examples:
- "Create a professional customer onboarding form for my business."
- "Analyse all customer feedback from this month."
- "Create a lead generation form and publish it on my website."
- "When someone submits this form, create a task and notify my team."

## License

Apache License 2.0 — see [`LICENSE`](LICENSE).

GitHub: https://github.com/Aimlake-Inc/aivas-forms
