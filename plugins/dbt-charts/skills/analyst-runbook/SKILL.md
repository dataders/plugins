---
name: analyst-runbook
description: Triage an analytical request, choose the right dbt Charts deliverable, verify the answer, and provide a concise written read. Use for analytical questions such as show me, explain a change, or investigate a metric.
---

# Analyst Runbook

This workflow is owned by the Dataface CLI that powers dbt Charts during the package rename.

1. Call the dbt Charts MCP get_skill tool with name analyst-runbook.
2. Follow the returned workflow.
3. Use the dbt Charts MCP tools it describes. Do not substitute Wizard render_chart or another visualization engine.
