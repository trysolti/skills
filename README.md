# Solti Agent Skills

Official agent skills for the [Solti Platform](https://www.solti.run) — infrastructure-free batch execution and scheduling. These are plain-Markdown skill definitions your AI agent such as Claude Code, pi, or any agent supporting the agent-skills format can load and execute.

## Available Skills

| Skill | Description |
| --- | --- |
| [`solti`](./solti/SKILL.md) | Unified platform skill: submit and monitor jobs, schedule cron jobs and workflows, retrieve logs and metrics, provision first-party storages and registries, connect cloud accounts for BYOC via WIF, and onboard from zero to first workload. |
| [`solti-quickstart`](./solti-quickstart/SKILL.md) | Compatibility pointer stub redirecting to the unified `solti` skill. |

Note: `solti-quickstart` has been generalized into the `solti` platform skill. The complete quickstart flow is preserved under [`solti/references/onboarding.md`](./solti/references/onboarding.md), and `solti-quickstart` remains as a temporary pointer stub.

## Install

Clone the repository and copy the skill directory into your agent's skills folder:

```bash
git clone https://github.com/trysolti/skills.git
```

- **Claude Code**: copy `solti/` to `~/.claude/skills/solti/`
- **pi**: copy `solti/` to `~/.pi/agent/skills/solti/`
- **Other agents**: copy `solti/` into the agent equivalent skills directory, or point the agent at `solti/SKILL.md`.

Then just ask: *"Use the solti skill to run my workload on Solti."*

The Solti CLI itself is installed by the skill or ahead of time:

```bash
brew install trysolti/tap/solti
```

## Documentation

- Getting Started: https://docs.solti.run/docs/getting-started/quickstart
- Docs portal: https://docs.solti.run
- API reference: https://api.docs.solti.run
