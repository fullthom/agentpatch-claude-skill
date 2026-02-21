# AgentPatch Claude Code Plugin

A [Claude Code plugin](https://docs.anthropic.com/en/docs/claude-code/plugins) for discovering and using tools from the [AgentPatch](https://agentpatch.ai) marketplace.

## Install

### 1. Add the marketplace and install the plugin

```bash
/plugin marketplace add fullthom/agentpatch-claude-skill
/plugin install agentpatch@agentpatch
```

### 2. Add the MCP server

```bash
claude mcp add -s user --transport http agentpatch https://agentpatch.ai/mcp \
  --header "Authorization: Bearer YOUR_API_KEY"
```

Get your API key from the [AgentPatch Dashboard](https://agentpatch.ai/dashboard). New accounts receive free credits.

### Manual install (alternative)

Copy the skill directly:

```bash
cp -r plugins/agentpatch/skills/using-agentpatch ~/.claude/skills/using-agentpatch
```

## What's Included

The `using-agentpatch` skill teaches Claude Code how to discover and invoke tools from the AgentPatch marketplace — image generation, web search, email, Google Trends, Maps, YouTube transcripts, and more.

## Structure

```
.claude-plugin/
  marketplace.json          # Marketplace catalog
plugins/
  agentpatch/
    .claude-plugin/
      plugin.json           # Plugin manifest
    skills/
      using-agentpatch/
        SKILL.md            # The skill
```
