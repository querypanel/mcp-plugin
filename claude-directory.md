# Claude Connectors Directory submission

This file is the source copy for the remote QueryPanel connector. Submit it in Claude.ai organization settings. A Team or Enterprise organization is required, and the submitter needs Directory access (Owners have it by default). Claude does not accept a repository manifest for a remote connector.

Shared reviewer prompts: [reviewer-tests.md](./reviewer-tests.md).

Portal field limits: server name 100 characters, tagline 55, description 2,000. The slug is permanent after publish. This connector has no MCP App UI, so do not upload carousel screenshots.

## Connection

- Server URL: `https://mcp.querypanel.io/mcp`
- Transport: Streamable HTTP
- Connection type: Universal URL
- Authentication: OAuth 2.0 with dynamic client registration
- Protected resource metadata: `https://mcp.querypanel.io/.well-known/oauth-protected-resource/mcp`

## Listing

- Name: QueryPanel
- Tagline: Build tenant-safe analytics with your AI agent (45 characters)
- Slug: `querypanel`
- Categories: Developer Tools, Data and Analytics
- Documentation: https://querypanel.io/auth.md
- Privacy policy: https://querypanel.io/legal/privacy
- Support: csaba.ivancza@querypanel.io
- Company: QueryPanel
- Website: https://querypanel.io
- Icon: `assets/querypanel.svg`

### Description

QueryPanel lets your AI agent configure analytics for a SaaS product without bypassing your workspace permissions. Connect data sources, inspect schema context, generate and execute SQL, train business knowledge, and create charts or dashboards through one OAuth-protected MCP server.

The connector is designed for product and engineering teams building customer-facing analytics. Use `init_sdk` to scaffold QueryPanel's headful embed or headless Node SDK, then use the schema and chart tools to build analytics workflows. The server takes the workspace identity from the validated OAuth token, so tool arguments cannot switch organizations. Database credentials and private SDK keys are never returned by read tools.

## Skill: build a Claude dashboard

The plugin package also ships the `claude-dashboard` skill
([`skills/claude-dashboard/SKILL.md`](./skills/claude-dashboard/SKILL.md)). It guides Claude to
build a live dashboard on QueryPanel data: pick the datasource, read `list_glossary` and
`list_gold_sql` before writing SQL, agree 3–6 metrics with the user, run and sanity-check each
query with `execute_sql`, offer to save new definitions with `train_glossary` / `train_gold_sql`,
bind every dataset live to the QueryPanel connector with a short definitions section, and explain
sharing (each viewer needs their own QueryPanel connection, or the owner shares theirs). The
remote connector listing itself carries no skills; users get the skill by installing the plugin.

## Use cases and data handling

- Configure an existing QueryPanel workspace and scaffold an SDK integration.
- Inspect schema metadata, generate SQL, and create charts or dashboards.
- Maintain data sources, schema knowledge, signing keys, and workspace members after explicit user approval.
- The connector reads and writes QueryPanel's first-party API on behalf of the OAuth user. It does not collect payment data or health data.
- It processes QueryPanel account, organization, schema metadata, query, and analytics configuration data. Database credentials are write-only and are not returned by list or read tools.

## Reviewer test instructions

Provide a dedicated QueryPanel reviewer account that belongs to a populated test organization before submission. Include the account email, password or SSO invitation instructions, organization name, and a sample datasource with non-sensitive data in the portal.

After connecting the reviewer account:

1. Run `list_datasources`.
2. Run `search_schema` with a datasource ID and a sample analytics question.
3. Run `generate_sql` with returned context chunks.
4. Run `execute_sql` with the generated SQL only after confirming the datasource is read-only or uses non-sensitive test data.
5. Run `list_charts` and `list_dashboards`.
6. Run every remaining tool with a dedicated disposable test resource where the tool writes or deletes state.

## Submission checklist

- Connection: Universal URL, Streamable HTTP, OAuth with dynamic client registration.
- Verify production `/health`, OAuth metadata, and Streamable HTTP transport.
- In the Tools step, confirm every tool has a title and is grouped as read-only or write. `execute_sql` is a write because caller-supplied SQL can change the datasource.
- Run the prompts in [reviewer-tests.md](./reviewer-tests.md) with a populated reviewer account that has no MFA.
- Use cases: reads and writes QueryPanel's first-party API. No health data, no sponsored content, no payment data.
- Complete the seven compliance acknowledgments.
- Monitor the submission dashboard and answer review feedback. Escalate delayed reviews to `mcp-review@anthropic.com`.
