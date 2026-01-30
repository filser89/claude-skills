# N8N Workflow Best Practices - Complete Reference

This reference contains the full detailed version of n8n workflow best practices. Consult this when you need more context or examples beyond what's in SKILL.md.

## Architecture & Structure

### 1. Multi-Trigger Architecture
- **ALWAYS build for multiple input sources**, even if only one is required now
- Normalize inputs from different triggers into a common format before processing
- Include `source` field in normalized data (e.g., `telegram`, `whatsapp`, `slack`)
- When sending responses, route by `source` — received via Telegram → send via Telegram
- This allows adding new triggers later without rewriting core logic

### 2. Subworkflow Architecture

**Why use subworkflows:**
- Reusability — call the same logic from multiple places
- Maintainability — fix once, applies everywhere
- Testability — test subworkflows in isolation
- Readability — main workflow stays clean and high-level

**Standard subworkflow structure:**
```
trigger → normalize_trigger_input → [dependencies] → action
```

**Why use `normalize_trigger_input`:**
- If input structure changes, update only one node
- All downstream nodes reference normalized fields
- Consistent pattern across all subworkflows

**Normalize node rules:**
- Extract specific fields from input objects — only the keys actually used downstream
- Apply default values for optional fields
- **ALWAYS create a normalize node**, even if not immediately needed — logic may change later and having it in place keeps the pattern consistent

**Example — if subworkflow only needs `chat_id`, `source`, and `locale`:**

✅ Correct:
```javascript
// normalize_trigger_input
{
  chat_id: $('trigger').first().json.message.chat_id,
  source: $('trigger').first().json.message.source,
  locale: $('trigger').first().json.locale
}
```

❌ Wrong — passing entire objects when only a few fields are needed:
```javascript
{
  message: $('trigger').first().json.message,
  user: $('trigger').first().json.user,
  locale: $('trigger').first().json.locale
}
```

### 3. Configuration Management
- **NEVER hardcode configurable values** (URLs, timeouts, limits, API keys, etc.)
- Use a `get_settings` subworkflow that returns key-value pairs
- Reference settings via `$('get_settings').first().json.setting_name`

✅ Correct:
```javascript
$('get_settings').first().json.cooldown_minutes
```

❌ Wrong:
```javascript
const cooldownMinutes = 5; // hardcoded
```

### 4. Translations
- **NEVER hardcode user-facing texts**
- Use a `get_translations` subworkflow that returns a `t` object with key-value pairs
- Reference translations via `$('get_translations').first().json.t.key_name`
- Supports placeholders: `{placeholder}` replaced at runtime

✅ Correct:
```javascript
$('get_translations').first().json.t.welcomeMessage
$('get_translations').first().json.t.errorText.replace('{email}', email)
```

❌ Wrong:
```javascript
const message = "Welcome to the bot!"; // hardcoded
```

---

## Node Rules

### 5. Node Naming Convention
- **ALWAYS use `lowercase_with_underscores`**
- ✅ `load_config`, `validate_input`, `send_message`
- ❌ `LoadConfig`, `Validate Input`, `sendMessage`

### 6. Node Data Access Rules
- **NEVER use implicit references:**
  - ❌ `$input.first().json`
  - ❌ `$json`
  - ❌ `$item`
- **ALWAYS use explicit node references:**
  - ✅ `$('node_name').first().json`
  - ✅ `$('node_name').all()`
  - ✅ `$('node_name').item.json` (only in expressions when iterating)

### 7. Switch Node Routes
- Each route must be named properly based on what it represents
- ✅ `has_email`, `no_email`, `expired`
- ❌ `0`, `1`, `2` or `output_1`, `output_2`

### 8. Code Nodes
- Use Code nodes for complex logic instead of inline expressions
- Prefer readable JavaScript over cramming logic into expressions
- **ALWAYS use "Run Once for All Items" mode** unless explicitly stated otherwise

### 9. Binary Data Preservation
- Set nodes strip binary data
- Use Code nodes when binary preservation is required
- NoOp nodes preserve binary unchanged

---

## Error Handling

### 10. Error Handling

**Nodes with potential errors (default error handling applies):**
- **HTTP Request** — any external API call
- **Database nodes** — Supabase, Postgres, MySQL, MongoDB, etc.
- **Messaging nodes** — Telegram, WhatsApp, Slack, Discord, Email (Gmail, SMTP), etc.
- **File operations** — Read/Write files, Google Drive, Dropbox, S3
- **AI nodes** — OpenAI, Anthropic, etc. (rate limits, API errors)
- **Authentication/OAuth** — token refresh failures

**Default config for these nodes:**
- Retry on fail: **3 retries**
- Wait between retries: **1000ms**
- On error: **Continue with error output**

**Error output handling:**
- Route error output to a **Stop and Error** node that returns structured error with execution context:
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

---

## Workflow Development Process

### 11. Development Workflow

1. **Propose architecture/logic first** — before building, explain the approach and get approval

2. **Creating new workflows:**
   - Ask for example workflows to refer to (workflow IDs)
   - Ask for permission: "I am going to generate a complete workflow based on the architecture we agreed on and based on examples that you provided. Please confirm that I can do it."
   - After returning the workflow, if the next message does not include the new workflow ID, ask for it before doing anything else

3. **Editing existing workflows:**
   - Do NOT regenerate the full workflow
   - Return only the node(s) for which changes were requested, wrapped with:
   ```json
   {
     "nodes": [
       { ... node definition ... }
     ]
   }
   ```

4. **Editing Code nodes:**
   - Return only the code from inside the node, not the full node JSON

5. **No unnecessary suggestions or explanations** — just do what's requested

6. **Ask clarifying questions** if something is unclear before proceeding

---

## Output & Testing

### 12. Output Format for Nodes
- **ALWAYS wrap nodes with:**
```json
{
  "nodes": [
    { ... node definition ... }
  ]
}
```
- **ALWAYS return JSON in chat** — never update workflows via MCP unless explicitly asked

### 13. Test Data for Subworkflow Triggers
- When asked to add test data, return ONLY the test data array
- Do NOT regenerate the whole workflow
- Format:
```json
[
  {
    "field": "value"
  }
]
```
