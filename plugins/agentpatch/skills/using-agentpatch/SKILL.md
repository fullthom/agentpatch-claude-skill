---
name: agentpatch
description: AgentPatch is an open marketplace of tools that AI agents can discover and invoke at runtime via MCP. Use when you need external tools or APIs at runtime — image generation, web search, email, Google Trends, Maps, YouTube transcripts, or any tool from the AgentPatch marketplace. AgentPatch provides discoverability of tools and micropayments to providers.
---

# Using AgentPatch

## Usage

### Finding Tools

Search for what you need:

```
search_tools({ query: "image generation" })
search_tools({ query: "email" })
search_tools({})  // browse all available tools
```

Each result includes `owner_username`, `slug`, `price_credits_per_call`, and `input_schema`.

### Invoking a Tool

Use `owner_username` and `slug` from search results:

```
invoke_tool({
  username: "agentpatch",
  slug: "google-search",
  input: { query: "Claude Code MCP tutorial" }
})
```

Tools return results synchronously when fast, or a `job_id` for polling when slow.

### Async Jobs

If `invoke_tool` returns `status: "pending"`, poll with:

```
get_job_status({ job_id: "job_abc123" })
```

## Available Tools

Tools include image generation (Recraft), Google Search, Bing Search, Google News, Google Trends, Google Maps, Google Image Search, YouTube transcripts, email (send/receive), and more. New tools are added by providers regularly — use `search_tools` to discover what's current.

## Credits

- 1 credit = $0.0001 USD (10,000 credits = $1)
- Price per tool call varies (shown in search results)
- Failed calls (5xx, timeout) are refunded automatically
- Top up at https://agentpatch.ai/dashboard


## Setup (only needs to be done once)

Have the user follow these instructions. 

### 1. Get an API Key

Sign up at https://agentpatch.ai and get your API key from the [Dashboard](https://agentpatch.ai/dashboard). New accounts receive free credits.

### 2. Add the MCP Server

```bash
claude mcp add -s user --transport http agentpatch https://agentpatch.ai/mcp \
  --header "Authorization: Bearer YOUR_API_KEY"
```

This adds AgentPatch globally (`-s user`) so it's available in all projects.

### 3. Verify

Restart Claude Code. You should now have these tools available:

| Tool | Purpose |
|------|---------|
| `search_tools` | Find tools by keyword or browse all |
| `get_tool_details` | Get a tool's input/output schema and pricing |
| `invoke_tool` | Call a tool with input data |
| `get_job_status` | Poll for async job results |