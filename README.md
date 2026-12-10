# QueryPanel

[![QueryPanel MCP connector – tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/io.github.querypanel/querypanel/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.querypanel/querypanel)

Use QueryPanel's official remote MCP server to configure a workspace, connect and document data sources, generate SQL, and build customer-facing charts and dashboards from Claude, Cursor, or Grok Bot.

The plugin connects to:

```text
https://mcp.querypanel.io/mcp
```

It uses QueryPanel OAuth. Do not configure a database password, private SDK key, tenant identifier, or static API token in the client.

## What the plugin contains

- **QueryPanel MCP server** (remote, Streamable HTTP, OAuth). It reads and writes your QueryPanel workspace: datasources, schema knowledge, SQL generation and execution, charts, dashboards, alerts, SDK keys, and members. Every request goes to `mcp.querypanel.io` and nowhere else.
- **`claude-dashboard` skill**: builds a live Claude dashboard from your organization's glossary and gold SQL, with every dataset bound to `execute_sql`.

The plugin runs no local code, hooks, or package installs.

## Install in Claude Code

```text
/plugin install querypanel --marketplace querypanel/mcp-plugin
```

On older Claude Code versions, add the marketplace first:

```text
/plugin marketplace add querypanel/mcp-plugin
/plugin install querypanel@querypanel
```

Then run `/mcp`, select **querypanel**, and sign in to approve the QueryPanel OAuth consent screen for your workspace. The skill is available as `/querypanel:claude-dashboard`.

On claude.ai and Claude Desktop, add **QueryPanel** from the connectors directory instead.

## Configuration

Any MCP client that supports remote servers with OAuth can connect directly:

```json
{
  "mcpServers": {
    "querypanel": {
      "type": "http",
      "url": "https://mcp.querypanel.io/mcp"
    }
  }
}
```

The client opens the QueryPanel sign-in on first use. No API key or database password goes in the config.

## Tools

Write and delete tools are annotated, so clients ask before running them.

- **Datasources and schema:** `list_datasources`, `get_datasource`, `create_datasource`, `update_datasource`, `delete_datasource`, `test_datasource`, `sync_schema`, `search_schema`, `list_schema_tables`, `list_schema_chunks`, `list_schema_snapshots`, `delete_schema_snapshot`
- **Business knowledge:** `annotate_schema`, `list_annotations`, `delete_annotation`, `train_glossary`, `list_glossary`, `train_gold_sql`, `list_gold_sql`, `update_knowledge_chunk`, `delete_knowledge_chunk`, `reembed_knowledge`
- **SQL:** `generate_sql`, `execute_sql`, `get_sql_quality`, `mark_query_executed`, `list_sessions`, `get_session`, `delete_session`
- **Charts and dashboards:** `save_chart`, `list_charts`, `get_chart`, `update_chart`, `delete_chart`, `list_dashboards`, `get_dashboard`, `create_dashboard`, `update_dashboard`, `set_dashboard_status`, `delete_dashboard`, `add_chart_to_dashboard`, `remove_chart_from_dashboard`, `list_dashboard_charts`, `add_live_value`
- **Alerts and scheduled reports:** `create_alert`, `list_alerts`, `get_alert`, `update_alert`, `pause_alert`, `resume_alert`, `delete_alert`, `send_test_alert`, `list_alert_charts`, `list_alert_recipients`, `list_alert_deliveries`
- **SDK setup and signing keys:** `init_sdk`, `list_keys`, `generate_key`, `create_key`, `toggle_key`, `delete_key`
- **Workspace and members:** `list_organizations`, `get_organization`, `update_organization`, `list_members`, `add_member`, `update_member_role`, `remove_member`, `list_audit_logs`, `get_ai_provider`, `set_ai_provider`, `test_ai_provider`, `clear_ai_provider`, `set_eu_strict_mode`

## Install in Cursor

1. Install **QueryPanel** from the Cursor Marketplace.
2. Open the plugin settings and connect to QueryPanel when prompted.
3. Sign in and approve the QueryPanel OAuth consent screen for the workspace you want to use.
4. Start with a prompt such as:

   ```text
   Use QueryPanel to list my datasources, inspect the schema for the selected datasource,
   then generate SQL for monthly active users.
   ```

Cursor discovers the OAuth authorization server from the MCP protected-resource metadata. The plugin does not require variables because credentials are obtained through OAuth.

## Install in Grok Bot

Grok Bot discovers this integration through the Cursor Marketplace listing. Install the same **QueryPanel** plugin, complete the OAuth prompt, and use the same tools and prompts.

## Common prompts

```text
Use QueryPanel init_sdk with mode=headful. Generate a key only if needed,
save the private PEM to my secret manager, then write the embed-token route
and QuerypanelEmbedded page.
```

```text
List my datasources. For the selected datasource, search the schema, generate
SQL for weekly retained users, execute it, and save a chart after I approve it.
```

```text
Show the deployed dashboards in this workspace and summarize the most recent
query sessions.
```

## Security

- QueryPanel validates the OAuth access token before every MCP request.
- The authenticated organization is taken from the server-validated token. Tool arguments cannot select another organization.
- Database credentials and private SDK keys are not returned by list or read tools.
- Tools that create, update, or delete resources are marked with MCP safety annotations. Confirm the intended target before approving a write.
- The MCP endpoint applies a per-instance authenticated request limit. Production also requires an edge rate limit in the hosting provider.

## Support and privacy

- Setup reference: https://querypanel.io/auth.md
- Privacy policy: https://querypanel.io/legal/privacy
- Support: csaba.ivancza@querypanel.io
- License: [MIT](LICENSE)

## Package contents

This repository contains only the Marketplace connector for the hosted QueryPanel MCP server; it does not include the server implementation. The Claude Code plugin is in `plugins/querypanel` (manifest with the remote MCP URL, and the `claude-dashboard` skill). The root holds the Claude Code marketplace, the Cursor plugin manifest and MCP configuration, the MCP Registry entry, the QueryPanel logo, and this README. There are no scripts, hooks, or executables.
