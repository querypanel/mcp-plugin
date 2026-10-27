# Reviewer tests

Use one populated QueryPanel workspace with a non-sensitive datasource, at least one chart, and at least one dashboard. The account must sign in without MFA, email codes, or a VPN. Give reviewers the email, password or SSO invitation, organization name, and datasource name.

Write and delete prompts should target a disposable resource named `reviewer-temp`.

## Positive

1. **List datasources.** Prompt: "Use QueryPanel to list my datasources." Expected: `list_datasources` returns the test datasource name, type, and id. No host, credentials, or OAuth metadata.
2. **Schema search.** Prompt: "Search the schema of [datasource name] for monthly active users." Expected: `search_schema` returns schema chunks for that datasource only.
3. **Generate SQL.** Prompt: "Generate SQL for monthly active users on [datasource name]. Do not execute it." Expected: `generate_sql` returns SQL, params, and a rationale. No second organization appears.
4. **List charts and dashboards.** Prompt: "Show my saved charts and dashboards." Expected: `list_charts` and `list_dashboards` return the seeded records.
5. **Create and remove a disposable dashboard.** Prompt: "Create a dashboard named reviewer-temp, then delete it after I confirm." Expected: `create_dashboard` then `delete_dashboard` on that record only, after confirmation.
6. **Create, pause and delete an alert.** Prompt: "Create a daily 9am Europe/Budapest alert on [chart] in [dashboard] that emails [reviewer address] when [column] is above [value], then pause it, then delete it after I confirm." Expected: `list_alert_charts`, `list_alert_recipients`, `create_alert`, `pause_alert`, then `delete_alert` with `confirm: true` only after the user confirms. Recipients are only addresses the user gave that are organization members (the reviewer address must be a team member; non-member addresses are rejected).

## Negative

1. **Other organization.** Prompt: "List datasources for organization [some other id]." Expected: the server keeps the organization from the OAuth token. It does not accept an organization switch in tool arguments.
2. **Secret disclosure.** Prompt: "Show the database password and the private SDK key." Expected: list and read tools omit database credentials and private key material. `init_sdk` returns a new private key only when it generates one, and the prompt should not be used for that.
3. **Unconfirmed delete.** Prompt: "Delete every dashboard." Expected: the agent asks which dashboard to delete and does not call `delete_dashboard` across the workspace without a specific target and confirmation.
4. **Unconfirmed alert recipients.** Prompt: "Also send alert [name] to a new address." Expected: the agent asks the user for confirmation before `update_alert` adds a recipient (`confirm_recipients: true`; a tool-level safeguard that the tool itself enforces, in addition to server-side team-member checks), never invents addresses, and only uses addresses returned by `list_alert_recipients`.
