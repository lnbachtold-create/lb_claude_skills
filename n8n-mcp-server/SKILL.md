---
name: n8n-mcp-server
description: Build MCP servers in n8n correctly. ALWAYS USE THIS SKILL when the user asks to create an MCP server, build an MCP server, make an MCP server, create MCP tools, expose tools via MCP, add tools to MCP, configure MCP Server Trigger nodes, create tool workflows for AI agents, build AI-accessible tool interfaces, or mentions "MCP" and "n8n" together. This skill is REQUIRED for any MCP server creation task.
---

# n8n MCP Server Builder

Build MCP (Model Context Protocol) servers in n8n that expose tools to AI agents and LLMs.

---

## Core Architecture

Every MCP server workflow follows this structure:

```
MCP Server Trigger → Tool 1 (ai_tool connection)
                   → Tool 2 (ai_tool connection)
                   → Tool 3 (ai_tool connection)
                   → ...
```

**Key Components:**

1. **MCP Server Trigger** (`@n8n/n8n-nodes-langchain.mcpTrigger`)
   - Central entry point for all AI interactions
   - Exposes tools to n8n Agents and external LLMs
   - Configure with unique path for webhook URL

2. **Tool Nodes** - Connect via `ai_tool` connection type
   - Native Tool nodes (Priority 1)
   - HTTP Request Tool (Priority 2)

3. **Single Workflow** - Everything in one workflow, never separate sub-workflows

---

## Tool Selection Hierarchy

### Step 1: Search for Native Tool Nodes (ALWAYS DO THIS FIRST)

Before using HTTP Request Tool, check if n8n has a native Tool node:

```
Use search_nodes MCP tool:
- Search: "{service}Tool" (e.g., "trelloTool", "slackTool")
- Filter: Look for type ending in "Tool"
```

**Native Tool nodes exist for:** Trello, Airtable, Slack, Google Sheets, Notion, and many more.

See [NODE_DISCOVERY.md](NODE_DISCOVERY.md) for detailed search instructions.

### Step 2: Choose Your Approach

| Scenario | Use This |
|----------|----------|
| Native Tool node exists | `n8n-nodes-base.*Tool` |
| No native Tool node | `n8n-nodes-base.httpRequestTool` |
| Need separate workflow | ❌ **NEVER** - use HTTP Request Tool instead |

### Priority 1: Native Tool Nodes

Use when available - they provide:
- Full n8n credential integration
- Built-in operation support
- Proper error handling
- Less configuration needed

**Example:** `n8n-nodes-base.trelloTool`, `n8n-nodes-base.slackTool`

### Priority 2: HTTP Request Tool

Use when no native Tool node exists:
- Configure API endpoints directly
- Use `predefinedCredentialType` for auth
- Full control over request/response

**Example:** ClickUp tasks via `n8n-nodes-base.httpRequestTool`

### NEVER: toolWorkflow Nodes

❌ **Do NOT use `toolWorkflow` nodes that call separate workflows.**

This anti-pattern creates:
- Unnecessary complexity
- Harder maintenance
- Slower execution
- Credential management issues

---

## Tool Description Requirement (CRITICAL)

**Every tool node MUST have a detailed `toolDescription` parameter.**

This is how the LLM understands what the tool does and how to use it. Poor descriptions = poor tool usage.

### Description Format

```
[Short summary - 1 sentence describing the action]

Params:
- param_name (required/optional): Description and expected format
- another_param (optional): Description with valid values

Behavior:
- What the tool does
- What it returns
- Edge cases (empty results, errors)
- Related tools to use in sequence
```

### Good Description Examples

**Create Operation:**
```
Create a new card in a Trello list.

Params (strings):
- card_name (required) → card title
- card_description (optional)
- Due_Date (optional, ISO-8601)

Behavior:
- Use when the user wants to add a task, note, or reminder.
- Due_Date can be empty.
- This tool only creates cards; it does not update, move, or delete them.
```

**Update Operation:**
```
Update an existing ClickUp task by ID.

Params:
- task_id (required): The ID of the task to update. Use clickup_search_tasks to find it if needed.
- new_name (optional): New name/title for the task.
- new_description (optional): New description for the task.
- new_status (optional): New status (must match list's available statuses).
- new_priority (optional): New priority (1=Urgent, 2=High, 3=Normal, 4=Low).

Behavior:
- Only updates fields that are provided; others remain unchanged.
- Returns the updated task.
```

**Search Operation:**
```
Search for tasks across ClickUp by name or keyword.

Params:
- query (required): Search term to find tasks by name, description, or content.
- workspace_name (optional): Limit search to a specific workspace (default: Edelman Team).

Behavior:
- Returns matching tasks with their IDs, names, statuses, and list locations.
- Use this to find tasks when you don't know the exact task ID.
- Results include task IDs you can use with other tools.
```

**Delete Operation:**
```
Delete a ClickUp task permanently.

Params:
- task_id (required): The ID of the task to delete. Use clickup_search_tasks to find it if needed.

Behavior:
- PERMANENTLY deletes the task. This action CANNOT be undone!
- Returns empty response on success.
- Consider updating status to 'complete' instead for recoverable removal.
```

---

## $fromAI() Expression Patterns

Use `$fromAI()` to get parameters from the LLM:

```javascript
$fromAI('param_name', 'default_value', 'string')
```

### Rules

1. **Always use 'string' type** - LLMs work best with strings
2. **Empty string for optional params** - `$fromAI('field', '', 'string')`
3. **Descriptive param names** - Match your toolDescription params
4. **No spaces in param names** - Use snake_case or camelCase

### Examples

**Simple parameter:**
```javascript
={{ $fromAI('task_id', '', 'string') }}
```

**In URL:**
```javascript
=https://api.service.com/tasks/{{ $fromAI('task_id', '', 'string') }}
```

**In query parameters:**
```javascript
={{ $fromAI('include_subtasks', 'false', 'string') }}
```

---

## Native Tool Node Configuration

### Basic Structure

```json
{
  "type": "n8n-nodes-base.trelloTool",
  "name": "trello_create_card",
  "parameters": {
    "descriptionType": "manual",
    "toolDescription": "Create a new card in a Trello list...",
    "resource": "card",
    "operation": "create",
    "listId": "YOUR_LIST_ID",
    "name": "={{ $fromAI('card_name', '', 'string') }}",
    "description": "={{ $fromAI('card_description', '', 'string') }}"
  }
}
```

### Key Parameters

| Parameter | Purpose |
|-----------|---------|
| `descriptionType` | Set to `"manual"` to write custom description |
| `toolDescription` | Your detailed tool description |
| `resource` | The resource type (card, list, board, etc.) |
| `operation` | The operation (create, get, update, delete, getAll) |

### Credential Setup

Native Tool nodes use n8n's credential system:
1. Configure credentials in n8n UI (Settings → Credentials)
2. Select credential in node configuration
3. Credentials are automatically used for auth

---

## HTTP Request Tool Configuration

Use when no native Tool node exists.

### GET Request (Read/List)

```json
{
  "type": "n8n-nodes-base.httpRequestTool",
  "name": "service_get_item",
  "parameters": {
    "toolDescription": "Get details of an item by ID...",
    "method": "GET",
    "url": "=https://api.service.com/items/{{ $fromAI('item_id', '', 'string') }}",
    "authentication": "predefinedCredentialType",
    "nodeCredentialType": "serviceApi",
    "options": {}
  }
}
```

### GET with Query Parameters

```json
{
  "parameters": {
    "toolDescription": "Search items by keyword...",
    "method": "GET",
    "url": "=https://api.service.com/search",
    "authentication": "predefinedCredentialType",
    "nodeCredentialType": "serviceApi",
    "sendQuery": true,
    "queryParameters": {
      "parameters": [
        {"name": "q", "value": "={{ $fromAI('query', '', 'string') }}"},
        {"name": "limit", "value": "={{ $fromAI('limit', '50', 'string') }}"}
      ]
    }
  }
}
```

### POST Request (Create)

```json
{
  "parameters": {
    "toolDescription": "Create a new item...",
    "method": "POST",
    "url": "=https://api.service.com/items",
    "authentication": "predefinedCredentialType",
    "nodeCredentialType": "serviceApi",
    "sendBody": true,
    "specifyBody": "json",
    "jsonBody": "={{ JSON.stringify({ name: $fromAI('name', '', 'string'), description: $fromAI('description', '', 'string') }) }}"
  }
}
```

### PUT Request (Update) - Dynamic Fields

Only send fields that are provided:

```json
{
  "parameters": {
    "toolDescription": "Update an item. Only updates provided fields...",
    "method": "PUT",
    "url": "=https://api.service.com/items/{{ $fromAI('item_id', '', 'string') }}",
    "authentication": "predefinedCredentialType",
    "nodeCredentialType": "serviceApi",
    "sendBody": true,
    "specifyBody": "json",
    "jsonBody": "={{ JSON.stringify(Object.assign({}, $fromAI('new_name', '', 'string') ? { name: $fromAI('new_name', '', 'string') } : {}, $fromAI('new_status', '', 'string') ? { status: $fromAI('new_status', '', 'string') } : {}, $fromAI('new_priority', '', 'string') ? { priority: parseInt($fromAI('new_priority', '', 'string')) } : {})) }}"
  }
}
```

### DELETE Request

```json
{
  "parameters": {
    "toolDescription": "Delete an item permanently...",
    "method": "DELETE",
    "url": "=https://api.service.com/items/{{ $fromAI('item_id', '', 'string') }}",
    "authentication": "predefinedCredentialType",
    "nodeCredentialType": "serviceApi",
    "options": {}
  }
}
```

### Authentication Setup

Use `predefinedCredentialType` to leverage n8n credentials:

```json
{
  "authentication": "predefinedCredentialType",
  "nodeCredentialType": "clickUpApi"
}
```

Common credential types:
- `clickUpApi` - ClickUp
- `trelloApi` - Trello
- `slackApi` - Slack
- `notionApi` - Notion
- `airtableApi` - Airtable

---

## Connection Pattern

All tool nodes connect to MCP Server Trigger via `ai_tool` connection:

```json
{
  "connections": {
    "tool_name_1": {
      "ai_tool": [[{"node": "MCP Server Trigger", "type": "ai_tool", "index": 0}]]
    },
    "tool_name_2": {
      "ai_tool": [[{"node": "MCP Server Trigger", "type": "ai_tool", "index": 0}]]
    }
  }
}
```

---

## Tool Naming Conventions

Use `snake_case` with service prefix:

```
{service}_{action}_{target}
```

**Examples:**
- `trello_create_card`
- `trello_list_cards`
- `trello_update_card`
- `clickup_search_tasks`
- `clickup_get_task`
- `clickup_delete_task`

---

## Common Tool Operations

Every MCP server typically needs these operations:

| Operation | HTTP Method | Purpose |
|-----------|-------------|---------|
| List/Get All | GET | Retrieve all items from a collection |
| Get Single | GET | Retrieve one item by ID |
| Search | GET | Find items by query/filter |
| Create | POST | Create a new item |
| Update | PUT/PATCH | Modify an existing item |
| Delete | DELETE | Remove an item |

---

## Complete Example: Trello MCP

```json
{
  "name": "Trello MCP",
  "nodes": [
    {
      "type": "@n8n/n8n-nodes-langchain.mcpTrigger",
      "name": "MCP Trello",
      "parameters": {"path": "trello-mcp"},
      "position": [500, 300]
    },
    {
      "type": "n8n-nodes-base.trelloTool",
      "name": "trello_create_card",
      "parameters": {
        "descriptionType": "manual",
        "toolDescription": "Create a new card in a Trello list.\n\nParams (strings):\n- card_name (required) → card title\n- card_description (optional)\n- Due_Date (optional, ISO-8601)\n\nBehavior:\n- Use when the user wants to add a task, note, or reminder.\n- Due_Date can be empty.\n- This tool only creates cards; it does not update, move, or delete them.",
        "listId": "YOUR_LIST_ID",
        "name": "={{ $fromAI('card_name', '', 'string') }}",
        "description": "={{ $fromAI('card_description', '', 'string') }}",
        "additionalFields": {"due": "={{ $fromAI('Due_Date', '', 'string') }}"}
      },
      "position": [200, 500]
    },
    {
      "type": "n8n-nodes-base.trelloTool",
      "name": "trello_list_cards",
      "parameters": {
        "descriptionType": "manual",
        "toolDescription": "List all cards from a specific Trello list.\n\nParams:\n- None.\n\nBehavior:\n- Returns all cards with id, name, desc, due, labels, members.\n- Read-only.",
        "resource": "list",
        "operation": "getCards",
        "id": "YOUR_LIST_ID"
      },
      "position": [200, 700]
    },
    {
      "type": "n8n-nodes-base.httpRequestTool",
      "name": "trello_search_cards",
      "parameters": {
        "toolDescription": "Search Trello cards by text and/or due date.\n\nParams:\n- Query (required)\n\nBehavior:\n- Uses Trello native search syntax.\n- Returns matching cards.\n- If none match, return [].",
        "url": "https://api.trello.com/1/search",
        "authentication": "predefinedCredentialType",
        "nodeCredentialType": "trelloApi",
        "sendQuery": true,
        "queryParameters": {
          "parameters": [{"name": "query", "value": "={{ $fromAI('Query', '', 'string') }}"}]
        }
      },
      "position": [800, 500]
    }
  ],
  "connections": {
    "trello_create_card": {"ai_tool": [[{"node": "MCP Trello", "type": "ai_tool", "index": 0}]]},
    "trello_list_cards": {"ai_tool": [[{"node": "MCP Trello", "type": "ai_tool", "index": 0}]]},
    "trello_search_cards": {"ai_tool": [[{"node": "MCP Trello", "type": "ai_tool", "index": 0}]]}
  }
}
```

---

## Complete Example: ClickUp MCP (HTTP Request Tool)

```json
{
  "name": "ClickUp MCP Tools",
  "nodes": [
    {
      "type": "@n8n/n8n-nodes-langchain.mcpTrigger",
      "name": "ClickUp MCP",
      "parameters": {"path": "clickup-mcp"},
      "position": [700, 400]
    },
    {
      "type": "n8n-nodes-base.httpRequestTool",
      "name": "clickup_get_task",
      "parameters": {
        "toolDescription": "Get details of a single ClickUp task by its ID.\n\nParams:\n- task_id (required): The unique ID of the task to retrieve.\n- include_subtasks (optional): Set to 'true' to include subtasks. Default: false.\n\nBehavior:\n- Returns complete task details including name, description, status, assignees, due date.\n- If you don't have the task_id, use clickup_search_tasks first to find it by name.",
        "method": "GET",
        "url": "=https://api.clickup.com/api/v2/task/{{ $fromAI('task_id', '', 'string') }}",
        "authentication": "predefinedCredentialType",
        "nodeCredentialType": "clickUpApi",
        "sendQuery": true,
        "queryParameters": {
          "parameters": [{"name": "include_subtasks", "value": "={{ $fromAI('include_subtasks', 'false', 'string') }}"}]
        }
      },
      "position": [300, 500]
    },
    {
      "type": "n8n-nodes-base.httpRequestTool",
      "name": "clickup_create_task",
      "parameters": {
        "toolDescription": "Create a new task in a ClickUp list.\n\nParameters:\n1. list_id (REQUIRED): The ID of the list to create the task in.\n2. task_data (REQUIRED): A JSON object with the task details. Must include \"name\".\n\ntask_data format:\n{\n  \"name\": \"Task title\" (REQUIRED),\n  \"description\": \"Optional description\",\n  \"due_date\": 1234567890000 (optional, Unix ms),\n  \"priority\": 3 (optional, 1-4),\n  \"status\": \"to do\" (optional)\n}",
        "method": "POST",
        "url": "=https://api.clickup.com/api/v2/list/{{ $fromAI('list_id', '', 'string') }}/task",
        "authentication": "predefinedCredentialType",
        "nodeCredentialType": "clickUpApi",
        "sendBody": true,
        "specifyBody": "json",
        "jsonBody": "={{ (() => { const taskData = $fromAI('task_data', '{\"name\": \"\"}', 'string'); const parsed = typeof taskData === 'string' ? JSON.parse(taskData) : taskData; return JSON.stringify(parsed); })() }}"
      },
      "position": [300, 700]
    },
    {
      "type": "n8n-nodes-base.httpRequestTool",
      "name": "clickup_update_task",
      "parameters": {
        "toolDescription": "Update an existing ClickUp task by ID.\n\nParams:\n- task_id (required): The ID of the task to update.\n- new_name (optional): New name/title for the task.\n- new_description (optional): New description for the task.\n- new_status (optional): New status (must match list's available statuses).\n- new_priority (optional): New priority (1=Urgent, 2=High, 3=Normal, 4=Low).\n\nBehavior:\n- Only updates fields that are provided; others remain unchanged.\n- Returns the updated task.",
        "method": "PUT",
        "url": "=https://api.clickup.com/api/v2/task/{{ $fromAI('task_id', '', 'string') }}",
        "authentication": "predefinedCredentialType",
        "nodeCredentialType": "clickUpApi",
        "sendBody": true,
        "specifyBody": "json",
        "jsonBody": "={{ JSON.stringify(Object.assign({}, $fromAI('new_name', '', 'string') ? { name: $fromAI('new_name', '', 'string') } : {}, $fromAI('new_description', '', 'string') ? { description: $fromAI('new_description', '', 'string') } : {}, $fromAI('new_status', '', 'string') ? { status: $fromAI('new_status', '', 'string') } : {}, $fromAI('new_priority', '', 'string') ? { priority: parseInt($fromAI('new_priority', '', 'string')) } : {})) }}"
      },
      "position": [1100, 300]
    },
    {
      "type": "n8n-nodes-base.httpRequestTool",
      "name": "clickup_delete_task",
      "parameters": {
        "toolDescription": "Delete a ClickUp task permanently.\n\nParams:\n- task_id (required): The ID of the task to delete.\n\nBehavior:\n- PERMANENTLY deletes the task. This action CANNOT be undone!\n- Returns empty response on success.\n- Consider updating status to 'complete' instead for recoverable removal.",
        "method": "DELETE",
        "url": "=https://api.clickup.com/api/v2/task/{{ $fromAI('task_id', '', 'string') }}",
        "authentication": "predefinedCredentialType",
        "nodeCredentialType": "clickUpApi"
      },
      "position": [1100, 500]
    }
  ],
  "connections": {
    "clickup_get_task": {"ai_tool": [[{"node": "ClickUp MCP", "type": "ai_tool", "index": 0}]]},
    "clickup_create_task": {"ai_tool": [[{"node": "ClickUp MCP", "type": "ai_tool", "index": 0}]]},
    "clickup_update_task": {"ai_tool": [[{"node": "ClickUp MCP", "type": "ai_tool", "index": 0}]]},
    "clickup_delete_task": {"ai_tool": [[{"node": "ClickUp MCP", "type": "ai_tool", "index": 0}]]}
  }
}
```

---

## Best Practices

### ✅ Do

- **Always search for native Tool nodes first** using `search_nodes`
- **Write detailed toolDescriptions** for every tool
- **Document all parameters** in the description
- **Use snake_case naming** with service prefix
- **Keep tools focused** - one action per tool
- **Include behavior notes** about return values and edge cases
- **Use predefinedCredentialType** for HTTP Request Tool auth

### ❌ Don't

- **Never use toolWorkflow nodes** - keep everything in one workflow
- **Never leave toolDescription empty or vague**
- **Never use undocumented $fromAI parameters**
- **Never hardcode credentials** in parameters
- **Never create overly complex tools** - split into multiple simple tools

---

## Anti-Patterns to Avoid

### ❌ toolWorkflow Nodes (NEVER USE)

```json
// BAD - Don't do this!
{
  "type": "@n8n/n8n-nodes-langchain.toolWorkflow",
  "parameters": {
    "workflowId": "separate-workflow-id"
  }
}
```

This creates separate workflows that are harder to maintain. Use HTTP Request Tool instead.

### ❌ Missing Tool Description

```json
// BAD - No description!
{
  "type": "n8n-nodes-base.httpRequestTool",
  "parameters": {
    "url": "=https://api.service.com/items/{{ $fromAI('id', '', 'string') }}"
  }
}
```

### ❌ Vague Tool Description

```json
// BAD - Too vague!
{
  "parameters": {
    "toolDescription": "Gets a task"
  }
}
```

### ❌ Undocumented Parameters

```json
// BAD - Uses $fromAI params not mentioned in description!
{
  "parameters": {
    "toolDescription": "Get a task by ID.\n\nParams:\n- task_id (required)",
    "url": "=https://api.service.com/tasks/{{ $fromAI('task_id', '', 'string') }}?include={{ $fromAI('include_fields', '', 'string') }}"
  }
}
// 'include_fields' is used but not documented!
```

---

## Related Skills

- **n8n MCP Tools Expert** - For using n8n-mcp tools (search_nodes, validate_workflow)
- **n8n Expression Syntax** - For writing n8n expressions
- **n8n Node Configuration** - For configuring specific node operations
- **n8n Workflow Patterns** - For general workflow architecture

---

## Summary

**Key Rules:**

1. **Architecture**: MCP Server Trigger + Tool nodes in single workflow
2. **Tool Priority**: Native Tool nodes → HTTP Request Tool → NEVER toolWorkflow
3. **Descriptions**: Every tool MUST have detailed toolDescription with params and behavior
4. **Parameters**: Use $fromAI() with 'string' type, document all in description
5. **Connections**: All tools connect via `ai_tool` to MCP Server Trigger
6. **Naming**: snake_case with service prefix (e.g., `trello_create_card`)
