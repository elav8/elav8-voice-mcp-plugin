---
name: elav8-voice
description: Manage ELAV8 Voice tasks, checklists, calendar events, and personal or work goals through the connected ELAV8 Voice MCP server.
---

Use the `elav8-voice` MCP server (`https://mcp-voice.elav8.ai`) to read and update the user's ELAV8 Voice workspace.

## Guidelines

1. Call `get_account_context` first when resolving relative dates such as "today", "tomorrow", or the user's local timezone.
2. Manage tasks and checklists with `list_tasks`, `get_task`, `create_task`, `update_task`, `update_task_checklist`, `complete_task`, and `reopen_task`.
3. Manage calendar events with `get_schedule`, `get_event`, `create_event`, and `update_event`.
4. Manage goals and task-to-goal links with `list_goals`, `get_goal`, `create_goal`, and `update_goal`.
5. Always fetch existing IDs before updating or linking items, and report back the exact title, date, and time returned by the tool.
