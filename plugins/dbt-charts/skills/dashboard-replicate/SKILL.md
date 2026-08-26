---
name: dashboard-replicate
description: Reproduce a dashboard from a screenshot, image, or export in dbt Charts, then connect it to verified warehouse data. Use for dashboard replication and migration requests.
---

# Dashboard Replicate

This workflow is owned by the Dataface CLI that powers dbt Charts during the package rename.

1. Call the dbt Charts MCP get_skill tool with name dashboard-replicate.
2. Follow the returned workflow.
3. Use the dbt Charts MCP tools it describes. Do not substitute Wizard render_chart or another visualization engine.
