# MCP Tools Reference

Reference for n8n-MCP tools used during workflow development.

## Discovery Phase

Find the right nodes before building:

```
search_nodes({query: 'keyword'})     # Search by functionality
list_nodes({category: 'trigger'})    # Browse by category
list_ai_tools()                      # See AI-capable nodes
```

**Note:** ANY node can be an AI tool — not just those with `usableAsTool=true`

## Configuration Phase

Get node details efficiently:

```
get_node_essentials(nodeType)              # Start here — only 10-20 essential properties
search_node_properties(nodeType, 'auth')   # Find specific properties
get_node_documentation(nodeType)           # Human-readable docs when needed
```

Always refer to latest documentation for latest node versions.

## Pre-Validation Phase

Validate configurations BEFORE building:

```
validate_node_minimal(nodeType, config)           # Quick required fields check
validate_node_operation(nodeType, config, profile) # Full config validation
```

Profiles: `minimal`, `runtime`, `ai-friendly`, `strict`

Fix all validation errors before proceeding to build.
