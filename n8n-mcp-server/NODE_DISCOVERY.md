# Node Discovery Guide

How to find native n8n Tool nodes before defaulting to HTTP Request Tool.

---

## Why This Matters

Native Tool nodes provide:
- ✅ Built-in credential management
- ✅ Pre-configured operations
- ✅ Proper error handling
- ✅ Less configuration needed
- ✅ Better n8n integration

HTTP Request Tool requires:
- Manual API endpoint configuration
- Custom authentication setup
- More verbose JSON bodies
- More maintenance

**Always check for native Tool nodes first!**

---

## Step 1: Search for Tool Nodes

Use the `search_nodes` MCP tool to find native Tool nodes:

```
search_nodes query: "{service}Tool"
```

### Examples

**Looking for Trello tools:**
```
search_nodes query: "trelloTool"
```
→ Returns: `n8n-nodes-base.trelloTool`

**Looking for Slack tools:**
```
search_nodes query: "slackTool"
```
→ Returns: `n8n-nodes-base.slackTool`

**Looking for Airtable tools:**
```
search_nodes query: "airtableTool"
```
→ Returns: `n8n-nodes-base.airtableTool`

---

## Step 2: Check Node Details

Once you find a Tool node, get its details:

```
get_node nodeType: "n8n-nodes-base.trelloTool" format: "full"
```

This shows:
- Available operations (create, get, update, delete, etc.)
- Required parameters for each operation
- Credential requirements
- Property configurations

---

## Step 3: Decision Tree

```
Is there a native *Tool node for this service?
│
├─ YES → Use the native Tool node
│        ├─ Configure with descriptionType: "manual"
│        ├─ Write detailed toolDescription
│        └─ Use $fromAI() for dynamic parameters
│
└─ NO → Use HTTP Request Tool
         ├─ Configure API endpoint manually
         ├─ Use predefinedCredentialType for auth
         ├─ Write detailed toolDescription
         └─ Use $fromAI() for dynamic parameters
```

---

## Known Native Tool Nodes

These services have native Tool nodes in n8n:

### Productivity & Project Management
| Service | Node Type |
|---------|-----------|
| Trello | `n8n-nodes-base.trelloTool` |
| Airtable | `n8n-nodes-base.airtableTool` |
| Notion | `n8n-nodes-base.notionTool` |
| Todoist | `n8n-nodes-base.todoistTool` |

### Communication
| Service | Node Type |
|---------|-----------|
| Slack | `n8n-nodes-base.slackTool` |
| Discord | `n8n-nodes-base.discordTool` |
| Gmail | `n8n-nodes-base.gmailTool` |

### Development
| Service | Node Type |
|---------|-----------|
| GitHub | `n8n-nodes-base.githubTool` |
| GitLab | `n8n-nodes-base.gitlabTool` |
| Jira | `n8n-nodes-base.jiraTool` |

### CRM & Sales
| Service | Node Type |
|---------|-----------|
| HubSpot | `n8n-nodes-base.hubspotTool` |
| Salesforce | `n8n-nodes-base.salesforceTool` |

### Storage & Files
| Service | Node Type |
|---------|-----------|
| Google Drive | `n8n-nodes-base.googleDriveTool` |
| Google Sheets | `n8n-nodes-base.googleSheetsTool` |

**Note:** This list is not exhaustive. Always use `search_nodes` to check for new Tool nodes!

---

## Services WITHOUT Native Tool Nodes

These commonly need HTTP Request Tool:

- ClickUp (use `clickUpApi` credential)
- Monday.com
- Asana
- Linear
- Basecamp
- Many others

For these, use `n8n-nodes-base.httpRequestTool` with appropriate API endpoints.

---

## Search Tips

### Broader Search
If exact Tool node search fails, try:
```
search_nodes query: "{service}"
```
This shows all nodes for that service, including triggers and regular nodes.

### Check for "Tool" Suffix
Native Tool nodes always end with "Tool":
- `trelloTool` ✅
- `trello` ❌ (regular node, not for MCP)

### Verify Node Type
MCP-compatible Tool nodes have type pattern:
```
n8n-nodes-base.*Tool
```

---

## Example: Finding ClickUp Tools

**Step 1: Search**
```
search_nodes query: "clickUpTool"
```
→ Result: No matches

**Step 2: Broader search**
```
search_nodes query: "clickUp"
```
→ Result: `n8n-nodes-base.clickUp` (regular node, not Tool)

**Step 3: Decision**
No native Tool node exists → Use HTTP Request Tool with `clickUpApi` credentials

---

## Example: Finding Trello Tools

**Step 1: Search**
```
search_nodes query: "trelloTool"
```
→ Result: `n8n-nodes-base.trelloTool` ✅

**Step 2: Get details**
```
get_node nodeType: "n8n-nodes-base.trelloTool" format: "full"
```
→ Shows available operations and parameters

**Step 3: Decision**
Native Tool node exists → Use `n8n-nodes-base.trelloTool`

---

## Summary

1. **Always search first**: `search_nodes query: "{service}Tool"`
2. **Check node details**: `get_node nodeType: "..." format: "full"`
3. **Use native when available**: Better integration, less config
4. **Fall back to HTTP Request Tool**: When no native exists
5. **Never use toolWorkflow**: Keep everything in one workflow
