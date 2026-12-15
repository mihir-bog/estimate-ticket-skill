# estimate-ticket

An agent skill that estimates the effort, complexity and risk of a ticket. It reads the ticket from
its tracker, investigates the codebase, and writes a read-only report with optimistic, recommended
and pessimistic hours.

The skill never edits code, creates branches, or changes the tracker. It only posts or sets an
estimate after you approve the exact payload.

## What it does

- Reads a ticket with its comments, linked tickets and related merge or pull requests
- Works with GitLab, GitHub and Jira through their MCP servers
- Reads the project's agent docs (`AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`, `README.md`)
- Investigates the code with `path:line` references: callers, reuse, tests and database impact
- Rates ten complexity dimensions, including security, performance and integrations
- Estimates each cost bucket separately, and decides the AI effect for each one instead of applying
  one multiplier
- Asks clarifying questions or recommends a time-boxed spike when a number would be misleading
- Recommends a split when the work is too large or has independent deployable parts

## Install

### For a team (Cursor Team Marketplace)

A Cursor admin adds this repository under Dashboard, Plugins, Team Marketplaces, imports
`https://github.com/mihir-bog/estimate-ticket-skill`, and marks the `estimate-ticket` plugin as
Required. It then installs for everyone on the team, including Cloud Agents.

### For one person

Copy or symlink the skill folder into your Cursor skills directory:

```bash
git clone https://github.com/mihir-bog/estimate-ticket-skill.git
mkdir -p ~/.cursor/skills
ln -s "$PWD/estimate-ticket-skill/plugins/estimate-ticket/skills/estimate-ticket" ~/.cursor/skills/estimate-ticket
```

Any agent that reads `SKILL.md` files can use it. You need the tracker's MCP server connected in
your agent for ticket reads.

## Layout

```text
.cursor-plugin/marketplace.json                          marketplace manifest
plugins/estimate-ticket/.cursor-plugin/plugin.json       plugin manifest
plugins/estimate-ticket/skills/estimate-ticket/SKILL.md  the skill
```

## Use

Ask in plain language, with a ticket number, URL or key:

- `estimate #1234`
- `estimate https://gitlab.com/group/project/-/issues/1234`
- `how long would ABC-123 take?`

## Requirements

- An agent that supports skills (Cursor, or another agent that reads `SKILL.md`)
- A connected MCP server for the tracker: GitLab, GitHub or Jira
- Git, for recording the analysed commit

## Limits

- Estimates are only as good as the ticket. Vague tickets get a low-confidence range or a spike
- AI effect is an assumption per task, not a measurement. Check it against your own history
- Historical comparison uses only real time data on closed tickets. It does not invent comparisons

## Contributing

Open an issue or a pull request. Keep the skill generic: no company names, internal systems or
project-specific paths.
