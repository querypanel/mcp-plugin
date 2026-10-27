# ChatGPT and Codex submission

Submit QueryPanel in the [OpenAI plugin portal](https://developers.openai.com/plugins/deploy/submission) as **With MCP**. That is the connector listing. It appears in the directory shared by ChatGPT and Codex after you publish an approved draft. Do not choose Skills only, and do not reference an existing integration id.

The submitter needs Apps Management write access on an OpenAI organization with global data residency. Publish under a verified QueryPanel business identity.

## Connection

- URL type: Universal
- MCP server URL: `https://mcp.querypanel.io/mcp`
- Transport: Streamable HTTP
- Authentication: OAuth 2.0
- Protected resource metadata: `https://mcp.querypanel.io/.well-known/oauth-protected-resource/mcp`
- No custom UI, so leave the content security policy empty and do not upload screenshots

### Domain check

When the portal shows a domain challenge, set `OPENAI_APPS_CHALLENGE_TOKEN` on the production MCP project to the exact token, deploy, and confirm:

```text
curl -fsS https://mcp.querypanel.io/.well-known/openai-apps-challenge
```

The response must be that token alone, as `text/plain`. `https://querypanel.io/.well-known/openai-apps-challenge` also works if you set the challenge base to the parent host.

### OAuth note

Authorization-server metadata advertises `email` and `profile` and omits `openid`, because this Supabase flow does not issue ID tokens. Reviewers can still connect with normal OAuth. Workspace domain restrictions need a UserInfo endpoint plus `openid` and `email`. That is a follow-up if the portal requires it.

## Listing

| Field | Value |
| --- | --- |
| Name | QueryPanel |
| Short description | Tenant-safe analytics tools |
| Category | Data & Analytics |
| Developer | QueryPanel |
| Website | https://querypanel.io |
| Privacy | https://querypanel.io/legal/privacy |
| Terms | https://querypanel.io/legal/terms |
| Support | https://querypanel.io/support |

Short description is 27 characters. The portal limit is 30.

### Long description

QueryPanel lets an AI agent configure analytics for a SaaS product without bypassing workspace permissions. Connect data sources, inspect schema context, generate and execute SQL, train business knowledge, and create charts or dashboards through one OAuth-protected MCP server.

The workspace identity comes from the validated OAuth token, so tool arguments cannot switch organizations. Database credentials and private SDK keys are not returned by read tools.

### Starter prompts

- List my datasources, then generate SQL for monthly active users.
- Show the deployed dashboards in this workspace.
- Search the schema, generate SQL for weekly retained users, and save a chart after I approve it.

## Tool annotations

Scan Tools copies the live server. Every tool sends `openWorldHint: false` because it stays inside the signed-in workspace. `readOnlyHint: true` is only on list, get, search, and generate tools (including `list_alert_recipients`, which lists organization members that may receive alerts; alert recipients are restricted to organization members). `destructiveHint: true` is on delete tools (including `delete_alert`, which also requires `confirm: true`) and on `execute_sql`, because caller-supplied SQL can change the customer database. `send_test_alert` is a non-destructive write: it sends one email with the chart's current data to the alert's stored recipients, who can only be members of the signed-in organization (never external addresses), and changes no stored data, so it has no `destructiveHint`. Justifications in the form must match those values.

## Tests and release notes

Use [reviewer-tests.md](./reviewer-tests.md): five positive cases and three negative cases.

Release notes: initial connector submission of the production QueryPanel MCP server. OAuth workspace tools for schema, SQL, charts, and dashboards. No custom UI.

## Before submit

- Deploy the annotation and domain-check changes to `https://mcp.querypanel.io`.
- Scan Tools after that deploy, then submit.
- Confirm tool responses omit passwords, private keys, and debug identifiers.
- Publish from the portal only after approval.
