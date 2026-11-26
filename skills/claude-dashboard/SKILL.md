---
name: claude-dashboard
description: Build a live Claude dashboard on a database connected through QueryPanel, using the organization's glossary and gold SQL definitions. Use when the user asks for a dashboard, KPI page, metrics overview or live report on their QueryPanel data.
---

# Build a Claude dashboard with QueryPanel

QueryPanel's value here is the governed connection: the organization's definitions (glossary, gold SQL), its tenancy rules and its delivery. Use them; don't invent metric definitions. Tool descriptions on the QueryPanel connector have the arguments and return shapes.

1. **Pick the datasource.** Call `list_datasources`. If there is more than one, ask which to use. Keep its id for every later call.
2. **Read the definitions before writing SQL.** Call `list_glossary` and `list_gold_sql` (filter with `database` when the organization has several). Gold SQL is the agreed answer for a metric: when one fits, run it as written so QueryPanel can mark the result as certified. Use glossary terms for names and meanings.
3. **Agree 3–6 metrics with the user.** Propose them from the definitions you found, with one line each on what it measures and its grain (per day, per customer). Wait for the user to confirm or change the list.
4. **Write and run each query with `execute_sql`.** Use `search_schema` (and `generate_sql` if needed) when no gold SQL covers a metric. Check every result before using it: row count, null or zero values, totals that should agree with each other, units and date range. If a number looks wrong, say so and fix the query first. Use the `fieldTypes` of the result to choose number, date or text formatting.
5. **Offer to save new definitions.** For a metric that had no gold SQL, or a term the user explained, ask whether to save it with `train_gold_sql` or `train_glossary`. Save only after the user agrees.
6. **Build the dashboard.** Bind each dataset live to the QueryPanel connector's `execute_sql` with the datasource id and the SQL you ran. Never paste numbers from the conversation into the page. Add a short definitions section: each metric's name, what it means, and whether it comes from gold SQL.
7. **Explain sharing.** A live dataset runs as the viewer. Each viewer needs their own QueryPanel connection with access to this datasource, or the owner shares their own connection on the dashboard so viewers see the owner's results. Tenancy follows whoever's connection runs the query.
