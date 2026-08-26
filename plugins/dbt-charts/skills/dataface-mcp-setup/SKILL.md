---
name: dataface-mcp-setup
description: Configure or troubleshoot the Dataface MCP server used by dbt Charts. Use when tools do not appear, the server fails to start, or the Dataface MCP dependency needs diagnosis.
---

# Dataface MCP Setup

This workflow is owned by the Dataface CLI that powers dbt Charts during the package rename.

1. Call the dbt Charts MCP get_skill tool with name dataface-mcp-setup.
2. Follow the returned workflow.
3. Report startup and dependency errors directly; do not claim the server is connected unless its tools are available.
