---
name: dashboard-structural-review
description: Review dbt Charts dashboard YAML, validation, data-shape choices, layout intent, variables, and naming without rendering. Use for a fast structural dashboard review.
---

# Dashboard Structural Review

This workflow is owned by the Dataface CLI that powers dbt Charts during the package rename.

1. Call the dbt Charts MCP get_skill tool with name dashboard-structural-review.
2. Follow the returned workflow.
3. Use the dbt Charts MCP tools it describes. Do not substitute Wizard render_chart or another visualization engine.
