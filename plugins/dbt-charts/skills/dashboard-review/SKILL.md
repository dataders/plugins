---
name: dashboard-review
description: Review a dbt Charts dashboard structurally and visually, then return one ranked findings list. Use after building or editing a dashboard and when asked to review one.
---

# Dashboard Review

This workflow is owned by the Dataface CLI that powers dbt Charts during the package rename.

1. Call the dbt Charts MCP get_skill tool with name dashboard-review.
2. Follow the returned workflow.
3. Use the dbt Charts MCP tools it describes. Do not substitute Wizard render_chart or another visualization engine.
