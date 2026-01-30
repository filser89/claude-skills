---
name: n8n-workflow-best-practices
description: Best practices for building n8n automation workflows. Use when creating, editing, or reviewing n8n workflows, when asked about n8n architecture patterns, when building subworkflows or multi-trigger systems, when writing n8n Code nodes, or when troubleshooting n8n workflow issues. Covers architecture patterns, node conventions, error handling, configuration management, and development workflows.
---

# N8N Workflow Best Practices

## Core Principles

### Multi-Trigger Architecture
- Build for multiple input sources, even if only one is required now
- Normalize inputs from different triggers into a common format before processing
- Include `source` field in normalized data (e.g., `telegram`, `whatsapp`, `slack`)
- Route responses by `source` — received via Telegram → send via Telegram

### Subworkflow Pattern
Standard structure: `trigger → normalize_trigger_input → [dependencies] → action`

**normalize_trigger_input rules:**
- Extract only specific fields actually used downstream
- Apply default values for optional fields
- Always create this node, even if not immediately needed

✅ Correct — extract only needed fields:
```javascript
{
  chat_id: $('trigger').first().json.message.chat_id,
  source: $('trigger').first().json.message.source,
  locale: $('trigger').first().json.locale
}
```

❌ Wrong — passing entire objects:
```javascript
{
  message: $('trigger').first().json.message,
  user: $('trigger').first().json.user
}
```

### Configuration & Translations
- Never hardcode configurable values — use a `get_settings` subworkflow
- Never hardcode user-facing texts — use a `get_translations` subworkflow returning a `t` object
- Reference: `$('get_settings').first().json.setting_name`
- Reference: `$('get_translations').first().json.t.key_name`

## Node Rules

### Naming Convention
Always use `lowercase_with_underscores`:
- ✅ `load_config`, `validate_input`, `send_message`
- ❌ `LoadConfig`, `Validate Input`, `sendMessage`

### Data Access
Never use implicit references. Always use explicit node references:
- ❌ `$input.first().json`, `$json`, `$item`
- ✅ `$('node_name').first().json`
- ✅ `$('node_name').all()`
- ✅ `$('node_name').item.json` (only when iterating)

### Switch Node Routes
Name routes by meaning:
- ✅ `has_email`, `no_email`, `expired`
- ❌ `0`, `1`, `output_1`

### Code Nodes
- Use for complex logic instead of inline expressions
- Always use "Run Once for All Items" mode unless explicitly stated otherwise
- Set nodes strip binary data — use Code nodes when binary preservation is required

## Error Handling

**Nodes requiring error handling:** HTTP Request, Database nodes, Messaging nodes, File operations, AI nodes, Authentication/OAuth

**Default config:**
- Retry on fail: 3 retries
- Wait between retries: 1000ms
- On error: Continue with error output

**Error output handling:** Route to Stop and Error node:
```javascript
{
  error: {
    message: 'Description of what failed',
    execution: $execution,
    workflow: $workflow
  },
  timestamp: new Date().toISOString()
}
```

## Development Workflow

1. **Discovery first** — find available nodes before proposing architecture. See [references/mcp-tools.md](references/mcp-tools.md)
2. **Propose architecture** — explain approach and get approval before building
3. **Creating new workflows:**
   - Ask for example workflows (workflow IDs)
   - Ask for permission before generating
   - After returning workflow, ask for new workflow ID before proceeding
4. **Editing existing workflows:**
   - Do NOT regenerate full workflow
   - Return only changed node(s) wrapped in `{"nodes": [...]}`
5. **Editing Code nodes:** Return only the code, not full node JSON
6. **No unnecessary suggestions** — just do what's requested
7. **Ask clarifying questions** if something is unclear

**Before returning any workflow or nodes:** Always get node configuration docs and pre-validate all node configs. See [references/mcp-tools.md](references/mcp-tools.md)

## Output Format

Always wrap nodes with:
```json
{
  "nodes": [
    { ... node definition ... }
  ]
}
```

Always return JSON in chat — never update workflows via MCP unless explicitly asked.

**Test data for subworkflow triggers:** Return only the test data array, not the whole workflow:
```json
[{"field": "value"}]
```
