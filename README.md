# AIVAS Calendar

**Plan. Share. Meet.**

The free, open-source alternative to Outlook Calendar and Google Calendar — built for teams, mail, and AI agents.

Part of **Aimlake Developer**: https://developer.aimlake.com/calendar/  
Client Space (managed): https://app.aimlake.com/aivas-calendar/home  
Inside **AIVAS Mail**: https://app.aimlake.com/aivas-mail/calendar  

Apache 2.0 · Free forever self-hosted · Optional Aimlake Cloud · Agentic features via AIVAS Agent ($49 CAD/month)

## Mission

Ship genuinely useful open-source business infrastructure that runs independently and integrates natively with AIVAS Agent, REST APIs and MCP — without locking core features behind a paywall.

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
| `packages/` | calendar-engine, recurrence-engine, shared-types |
| `sdk/` | javascript, python |
| `infrastructure/` | docker, aws |
| `tests/` | unit + integration |

Stack: FastAPI · PostgreSQL · Celery · Valkey · Next.js · Docker Compose · OpenAPI 3.1. Modular monolith first.

## Core features

- Personal and shared calendars
- Month, week, day and agenda views (Outlook-style time grid in Client Space today)
- Events, reminders, locations, all-day entries
- Time-zone aware scheduling and DST-safe rules
- Free/busy and scheduling assistant hooks (with AIVAS Bookings and Mail)
- iCal import/export (roadmap)
- REST API, webhooks and MCP server
- Mobile app: [`../aivas-calendar-mobile`](../aivas-calendar-mobile) (under **products/** in the Aimlake AWS monorepo)

## License

Apache License 2.0 — see [`LICENSE`](LICENSE).

GitHub: https://github.com/Aimlake-Inc/aivas-calendar