# ELAV8 Voice MCP Plugin

AI you simply talk to; it responds with actions, not just answers. Connect your **ELAV8 Voice** account to Cursor (and any MCP-compatible client) over remote Streamable HTTP MCP with OAuth 2.1 + PKCE to manage your tasks, checklists, calendar events, and goals directly from your editor.

## Remote MCP Server

- **Server URL:** `https://mcp-voice.elav8.ai`
- **Transport:** Stateless Streamable HTTP (`POST /`)
- **Authentication:** OAuth 2.1 + PKCE (`S256`) with CIMD and Dynamic Client Registration (Personal Access Tokens are also available in `https://voice.elav8.ai` under **Settings > Connected Apps & MCP**)
- **OAuth Discovery:**
  - `https://mcp-voice.elav8.ai/.well-known/oauth-protected-resource`
  - `https://mcp-voice.elav8.ai/.well-known/oauth-authorization-server`

## Manual MCP Configuration

```json
{
  "mcpServers": {
    "elav8-voice": {
      "type": "http",
      "url": "https://mcp-voice.elav8.ai"
    }
  }
}
```

## Available Tools (16 Non-Destructive Tools)

- **Account:** `get_account_context`
- **Tasks & Checklists:** `list_tasks`, `get_task`, `create_task`, `update_task`, `update_task_checklist`, `complete_task`, `reopen_task`
- **Events:** `get_schedule`, `get_event`, `create_event`, `update_event`
- **Goals:** `list_goals`, `get_goal`, `create_goal`, `update_goal`

## Links

- Website: https://elav8.ai
- Web App: https://voice.elav8.ai
- Privacy Policy: https://elav8.ai/privacy-policy/
- Terms of Service: https://elav8.ai/terms-of-service/
- Support: https://elav8.ai/contact/ (`support@elav8.ai`)
