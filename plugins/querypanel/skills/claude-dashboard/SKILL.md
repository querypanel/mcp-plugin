---
name: claude-dashboard
description: Build a live Claude dashboard (an artifact) from a QueryPanel datasource, using the organization's glossary and gold SQL. Use when the user wants a dashboard or KPI page in Claude itself; for dashboards inside QueryPanel or its embed, use create_dashboard instead.
---

# Build a Claude dashboard with QueryPanel

QueryPanel's value here is the governed connection: the organization's definitions (glossary, gold SQL), its tenancy rules and its delivery. Use them; don't invent metric definitions. Tool descriptions on the QueryPanel connector have the arguments and return shapes.

1. **Pick the datasource.** Call `list_datasources`. If there is more than one, ask which to use. Keep its id for `execute_sql`, `search_schema` and `generate_sql`.
2. **Read the definitions before writing SQL.** Call `list_glossary` and `list_gold_sql` with `limit: 100`, paging until you have them all (narrow with `database` or `search` when there are many). Gold SQL is the agreed answer for a metric: when one fits, run it as written. Use glossary terms for names and meanings.
3. **Agree 3–6 metrics with the user.** Propose them from the definitions you found, with one line each on what it measures and its grain (per day, per customer). Wait for the user to confirm or change the list.
4. **Write and run each query with `execute_sql`.** Use `search_schema` (and `generate_sql` if needed) when no gold SQL covers a metric. Check every result before using it: row count, null or zero values, totals that should agree with each other, units and date range. If a number looks wrong, say so and fix the query first.
5. **Offer to save new definitions.** For a metric that had no gold SQL, or a term the user explained, ask whether to save it with `train_gold_sql` or `train_glossary`. Save only after the user agrees. These take the database and table name (from `search_schema` output or the gold SQL entry), not the datasource id.
6. **Build the dashboard.** Bind each dataset live to the QueryPanel connector's `execute_sql` with the datasource id and the SQL you ran. Never paste numbers from the conversation into the page. Add a short definitions section: each metric's name, what it means, and whether it comes from gold SQL.
7. **Explain sharing.** A live dataset runs as the viewer. Each viewer needs their own QueryPanel connection with access to this datasource, or the owner shares their own connection on the dashboard so viewers see the owner's results. Tenancy follows whoever's connection runs the query.
