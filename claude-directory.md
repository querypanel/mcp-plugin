# Claude directory submission

QueryPanel is listed in two parts, both from the developer portal at https://claude.ai/directory/manage (**Submit new**). A Team or Enterprise organization is required, and the submitter needs Directory access (Owners have it by default).

1. **MCP connector**: the remote server below. This is what claude.ai and Claude Desktop users add. Claude does not accept a repository manifest for a remote connector.
2. **Plugin bundle**: this folder (`.claude-plugin/plugin.json`, the MCP server, and the `claude-dashboard` skill). Once approved it appears in Claude Code's official `claude-plugins-official` marketplace and in the claude.ai directory. Anthropic asks for both when a plugin references a server you run.

Shared reviewer prompts: [reviewer-tests.md](./reviewer-tests.md).

Portal field limits: server name 100 characters, tagline 55, description 2,000. The slug is permanent after publish. This connector has no MCP App UI, so do not upload carousel screenshots.

## Plugin bundle

Docs: https://claude.com/docs/plugins/submit and https://claude.com/docs/plugins/pre-submission-checklist

- Repository: `querypanel/mcp-plugin` (public mirror; push it first with `pnpm subtree:push:mcp-plugin`). Plugin path: empty (the plugin is at the mirror root). Branch: `main`.
  - Alternative: `querypanel/querypanel-mono` with plugin path `mcp/marketplace`. The portal can validate a private repo, but publishing needs it public, so use the mirror.
- Connect GitHub on claude.ai in the submitting organization with an account that can push to the repository.
- Before submitting, run `claude plugin validate mcp/marketplace` and the portal's **Validate**. Fix anything marked **Blocking**.
- Data handling: reads/stores QueryPanel workspace data only through the declared connector `mcp.querypanel.io`; no other destinations; not for people under 18.
- Keep **GitHub push webhook** on, and raise `version` in `.claude-plugin/plugin.json` with every release.

Until the listing is live, Claude Code users can install from the mirror directly:

```text
/plugin marketplace add querypanel/mcp-plugin
/plugin install querypanel@querypanel
```

## Connection

- Server URL: `https://mcp.querypanel.io/mcp`
- Transport: Streamable HTTP
- Connection type: Universal URL
- Authentication: OAuth 2.0 with dynamic client registration
- Protected resource metadata: `https://mcp.querypanel.io/.well-known/oauth-protected-resource/mcp`

## Listing

- Name: QueryPanel
- Tagline: Governed text-to-SQL and dashboards for your SaaS data (54 characters). Also the `description` in `plugin.json`, which the plugin listing uses as its one-liner.
- Slug: `querypanel`
- Categories: Developer Tools, Data and Analytics
- Documentation: https://querypanel.io/auth.md
- Privacy policy: https://querypanel.io/legal/privacy
- Support: csaba.ivancza@querypanel.io
- Company: QueryPanel
- Website: https://querypanel.io
- Icon: `assets/querypanel.svg`

### Description

1132 characters (limit 2,000).

QueryPanel gives Claude a governed connection to your product database. Ask a question in plain language and Claude finds the right tables, writes SQL using your team's own metric definitions (glossary and gold SQL), runs it, and turns the result into a chart or dashboard you can embed in your SaaS app.

What you can do:
- Connect Postgres, ClickHouse or BigQuery, sync the schema, and annotate tables so answers use your business terms.
- Generate and run SQL, then save the results as charts, dashboards and alerts.
- Build a live dashboard in Claude with the bundled claude-dashboard skill, where every number is re-queried when the page opens.
- Scaffold QueryPanel's React embed or headless Node SDK in your codebase with init_sdk, so your customers get the same analytics in your product.

Built for multi-tenant SaaS: sign-in is OAuth, the workspace comes from the validated token so tool arguments cannot switch organizations, tenant isolation is enforced server-side, and database credentials and private SDK keys are never returned to the model. Write and delete tools are marked so Claude asks before changing anything.

## Skill: build a Claude dashboard

The plugin package also ships the `claude-dashboard` skill
([`skills/claude-dashboard/SKILL.md`](./skills/claude-dashboard/SKILL.md)): it builds a live
dashboard from the organization's glossary and gold SQL, with every dataset bound to `execute_sql`.
The remote connector listing itself carries no skills; users get the skill by installing the plugin.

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
