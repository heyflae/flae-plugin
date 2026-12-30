# FLAE plugin

The plugin teaches Claude Code and Codex to build and check Agents, Tools, Skills and Workforces in [FLAE](https://app.heyflae.com), and to use the Workspace Brain. It holds skills only; the connection to a Workspace is added to each project.

[Tiếng Việt](README.md)

## Installation

The quickest way: in FLAE, open **Settings › AI clients**, section **Install the FLAE plugin**, copy the prompt and send it to your client. Or run the commands yourself in the project root, with the MCP address and the server name (`flae-<id>`) shown on that page. The name is `flae-` and the last 6 characters of the Workspace's id.

### Claude Code

```bash
claude plugin marketplace add heyflae/flae-plugin --scope project
claude plugin install flae@flae --scope project
claude mcp add --transport http --scope project flae-<id> https://api.heyflae.com/mcp/w/<workspace_id>
```

### Codex

```bash
codex plugin marketplace add heyflae/flae-plugin
codex plugin add flae@flae
```

Then add this to the project's `.codex/config.toml`:

```toml
[mcp_servers.flae-<id>]
url = "https://api.heyflae.com/mcp/w/<workspace_id>"
```

### After installing

So that the client starts from the plugin's skills, add this to the project's `AGENTS.md`. For Claude Code, if the project has a `CLAUDE.md`, add it there instead:

```markdown
## FLAE

This project works with FLAE over MCP. Use the skills of the FLAE plugin:
- Before you create, change, test or publish anything in FLAE, read `orchestrating-build`.
- Before you answer from the business's data, read `answering-with-data`; for how the company works, read `using-flae-brain`.
```

**Approve the server (Claude Code only):** open Claude Code again in the project and choose **Use this MCP server**; the answer selected at first is the other one. If you chose that one, run `claude mcp reset-project-choices` and open Claude Code again.

**Sign in:** run `claude mcp login flae-<id>` or `codex mcp login flae-<id>`, then press **Allow** in the browser. After that, open a new session. You need the Builder or Admin role in the Workspace. When you first open a project, Codex asks **Trust this folder?**: choose **Trust and continue**, or Codex ignores `.codex/config.toml`.

**End a connection:** in FLAE, **Settings › AI clients**, press **Revoke**. Signing out in Codex does not end the connection.

## What's inside

### Start and plan

- [`orchestrating-build`](skills/orchestrating-build/SKILL.md): Read first: takes a build request from research to going live
- [`researching-workspace`](skills/researching-workspace/SKILL.md): Looks at what the Workspace has and what FLAE can do
- [`interviewing-user`](skills/interviewing-user/SKILL.md): Asks what the Workspace cannot answer
- [`writing-plan`](skills/writing-plan/SKILL.md): Writes the build plan
- [`designing-agents`](skills/designing-agents/SKILL.md): Chooses one Agent or a Workforce and splits the work
- [`designing-team`](skills/designing-team/SKILL.md): Designs a team for several jobs

### Build

- [`implementing-task`](skills/implementing-task/SKILL.md): Builds one task of the plan
- [`build-tool`](skills/build-tool/SKILL.md): Creates and changes Tools
- [`build-workspace-skill`](skills/build-workspace-skill/SKILL.md): Creates and changes Workspace Skills
- [`build-agent`](skills/build-agent/SKILL.md): Creates and changes chat and voice Agents
- [`build-workforce`](skills/build-workforce/SKILL.md): Creates and changes Workforces

### Check and go live

- [`build-eval-set`](skills/build-eval-set/SKILL.md): Builds and runs eval sets
- [`review-quality-checks`](skills/review-quality-checks/SKILL.md): Sets quality Checks for real Tasks
- [`final-review`](skills/final-review/SKILL.md): Does the final review before publishing

### Data and daily work

- [`using-flae-brain`](skills/using-flae-brain/SKILL.md): Uses the Workspace Brain
- [`answering-with-data`](skills/answering-with-data/SKILL.md): Answers questions about orders, customers and revenue
- [`planning-big-task`](skills/planning-big-task/SKILL.md): Hands work to an Agent, one piece or a whole list
- [`writing-report`](skills/writing-report/SKILL.md): Writes the report of the results

### Business know-how

- [`business-sales`](skills/business-sales/SKILL.md): Sales
- [`business-marketing`](skills/business-marketing/SKILL.md): Marketing
- [`business-customer-care`](skills/business-customer-care/SKILL.md): Customer care
- [`business-operations`](skills/business-operations/SKILL.md): Operations

## License

The skills `business-customer-care`, `business-marketing`, `business-operations`, `business-sales` and `designing-team` are adapted from [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins), under the Apache License 2.0 ([`LICENSE-APACHE-2.0.txt`](LICENSE-APACHE-2.0.txt)).
