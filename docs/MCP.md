# AIVAS Agentic Forms — MCP

MCP server: `apps/mcp-server`  
Same authenticated service layer as the REST API.

## Defaults

- Read-only by default
- Explicit auth for writes, deletes, exports, and sensitive actions
- Structured JSON tool results

## Tools (initial)

| Tool | Risk | Description |
|---|---|---|
| `aivas.forms.list_forms` | read | List forms in the workspace |
| `aivas.forms.get_form` | read | Get form definition and status |
| `aivas.forms.create_form` | write | Create a form from a brief or template |
| `aivas.forms.publish_form` | high | Publish a form publicly |
| `aivas.forms.list_submissions` | read | List or filter form submissions |
| `aivas.forms.analyse_submissions` | read | Summarise submission analytics |
| `aivas.forms.export_submissions` | high | Export submissions (CSV/JSON) |

## Aimlake Cloud + AIVAS Agent

On Aimlake Cloud, these tools are registered for **AIVAS Agent**.

- Using the Agent chat / MCP gateway requires an active **AIVAS Agent** subscription ($49 CAD/month).
- The Forms / Tasks / Bookings applications themselves remain free (fair-use) on Aimlake Cloud.
- Self-hosted deployments may attach any MCP client with bring-your-own AI keys — no Aimlake Agent required.
