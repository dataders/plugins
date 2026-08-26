---
name: dashboard-visual-review
description: Render and visually inspect a dbt Charts dashboard for collisions, contrast, spacing, axes, and formatting. Use when asked how a dashboard looks or whether it renders correctly.
---

# Dashboard Visual Review

This workflow is owned by the Dataface CLI that powers dbt Charts during the package rename.

1. Call the dbt Charts MCP get_skill tool with name dashboard-visual-review.
2. Follow the returned workflow.
3. Use the dbt Charts MCP tools it describes. Do not substitute Wizard render_chart or another visualization engine.
