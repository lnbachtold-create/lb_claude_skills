# n8n MCP Server Skill

Build MCP (Model Context Protocol) servers in n8n that expose tools to AI agents and LLMs.

## When to Use This Skill

- Creating MCP servers in n8n
- Configuring MCP Server Trigger nodes
- Adding tools to MCP workflows
- Choosing between native Tool nodes and HTTP Request Tool
- Building AI-accessible tool interfaces

## Key Principles

### Architecture
- **MCP Server Trigger** as central node
- **All tools** connect via `ai_tool` connection
- **Single workflow** - never separate sub-workflows

### Tool Selection (In Order)
1. **Native Tool Nodes** - Use when available (`n8n-nodes-base.*Tool`)
2. **HTTP Request Tool** - When no native exists
3. **NEVER toolWorkflow** - Don't use separate workflows

### Critical Requirements
- Every tool MUST have detailed `toolDescription`
- All `$fromAI()` parameters MUST be documented in description
- Use `snake_case` naming: `service_action`

## Quick Reference

### Tool Description Format
```
[Short summary - what the tool does]

Params:
- param_name (required/optional): Description

Behavior:
- What it does
- What it returns
```

### $fromAI() Pattern
```javascript
$fromAI('param_name', 'default', 'string')
```

### Connection Pattern
```json
"connections": {
  "tool_name": {
    "ai_tool": [[{"node": "MCP Trigger", "type": "ai_tool", "index": 0}]]
  }
}
```

## Files

- [SKILL.md](SKILL.md) - Complete guide with patterns and examples
- [NODE_DISCOVERY.md](NODE_DISCOVERY.md) - How to find native Tool nodes

## Related Skills

- n8n MCP Tools Expert
- n8n Expression Syntax
- n8n Node Configuration
