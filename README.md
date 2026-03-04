# AgentPatch Claude Code Plugin

A [Claude Code plugin](https://docs.anthropic.com/en/docs/claude-code/plugins) for discovering and using tools from the [AgentPatch](https://agentpatch.ai) marketplace.

## Install

### 1. Add the marketplace and install the plugin

```bash
/plugin marketplace add fullthom/agentpatch-claude-skill
/plugin install agentpatch@agentpatch
```

### 2. Install the CLI

```bash
pip install agentpatch
agentpatch config set-key
```

Get your API key from the [AgentPatch Dashboard](https://agentpatch.ai/dashboard). New accounts receive 10,000 free credits.

### Manual install (alternative)

Copy the skill directly:

```bash
cp -r plugins/agentpatch/skills/using-agentpatch ~/.claude/skills/using-agentpatch
```

## What's Included

The `using-agentpatch` skill teaches Claude Code how to discover and invoke tools from the AgentPatch marketplace via the CLI — image generation, web search, email, Google Trends, Maps, YouTube transcripts, and more.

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
