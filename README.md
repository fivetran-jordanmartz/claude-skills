# claude-skills

A public collection of Claude skills for the data and AI community. These skills are designed for use with [Claude Code](https://docs.anthropic.com/en/docs/claude-code) and follow the [Claude Agent SDK](https://docs.anthropic.com/en/docs/agents) skill format.

## What are Claude skills?

A skill is a reusable instruction set — a Markdown file that tells Claude how to handle a specific category of task. Once installed, you activate a skill with a slash command or by describing what you want to do. Skills encode hard-won patterns and institutional knowledge so you don't have to re-explain context in every session.

## Skills

| Skill | Description | Best for |
|-------|-------------|----------|
| [fivetran-connector-builder](skills/fivetran-connector-builder/) | Build production-ready Fivetran custom connectors using the Connector SDK v2+. Generates `connector.py`, `configuration.json`, `README.md`, pytest harness, and the pre-submission gate script. | Data engineers building custom Fivetran integrations |
| [fivetran-connector-sdk-submission](skills/fivetran-connector-sdk-submission/) | End-to-end workflow for submitting a connector to the official `fivetran/fivetran_connector_sdk` repo. Covers 29 compliance checks, credential scrubbing, live debug evidence, and per-thread reviewer response. | Anyone contributing to the Fivetran Connector SDK examples repo |
| [se-qbr-deck-builder](skills/se-qbr-deck-builder/) | Builds a branded, infographic-style Fivetran QBR (Quarterly Business Review) Google Slides deck for SE account reviews. Researches each account via the FivetranKnowledge MCP (Gong, Zendesk, Jira, Salesforce), combines it with SE-provided context, and outputs a 4–5 slide deck to Google Drive. | SEs preparing QBR/MBR account reviews for management |

More skills coming as they are built and hardened.

## Installation

### Claude Code (CLI / Desktop / IDE extension)

1. Copy the skill directory to `~/.claude/skills/<skill-name>/`:

```bash
# Example: install the connector builder
mkdir -p ~/.claude/skills/fivetran-connector-builder
cp skills/fivetran-connector-builder/SKILL.md ~/.claude/skills/fivetran-connector-builder/
cp -r skills/fivetran-connector-builder/references ~/.claude/skills/fivetran-connector-builder/
```

2. The skill is available in your next Claude Code session. Activate it by typing the skill name as a slash command (e.g., `/fivetran-connector-builder`) or by describing your task naturally.

### Claude Web (claude.ai)

1. Open claude.ai and navigate to your profile settings
2. Find the Skills or Custom Instructions section
3. Create a new skill and paste the contents of `SKILL.md` from the skill directory

## Using skills with reference files

Some skills (like `fivetran-connector-builder`) have a `references/` directory containing supplementary files. These are loaded on demand by the skill — Claude will read them when the task requires them. When installing, copy the full skill directory (SKILL.md + references/) so all reference files are available.

## Contributing

Have a skill that encodes patterns useful to the data and AI community? Open an issue or PR. The bar for inclusion: the skill should encode non-obvious patterns that took real trial and error to learn — not just a system prompt wrapper around basic instructions.

## License

MIT — see [LICENSE](LICENSE).
