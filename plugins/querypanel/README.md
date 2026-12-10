# QueryPanel

Governed text-to-SQL and dashboards for your SaaS data.

This plugin connects Claude to the hosted QueryPanel MCP server. Claude can configure a QueryPanel workspace, connect and document data sources, generate and run SQL with your team's own metric definitions, and build charts, dashboards and alerts.

## What the plugin contains

- **QueryPanel MCP server**: a remote server with OAuth sign-in. It reads and writes your QueryPanel workspace only: datasources, schema knowledge, SQL generation and execution, charts, dashboards, alerts, SDK keys and members.
- **claude-dashboard skill**: builds a live Claude dashboard from your organization's glossary and gold SQL, with every dataset bound to `execute_sql`.

The plugin runs no local code and has no hooks.

## Getting started

After installing, connect the QueryPanel server and sign in. The organization comes from your sign-in, so tool arguments cannot switch to another workspace. No database password, private key or token goes in any setting.

## Security

- Every request is checked against your QueryPanel sign-in.
- Database credentials and private SDK keys are never returned by list or read tools.
- Tools that create, update or delete anything are marked, so Claude asks before running them.

## License

MIT
