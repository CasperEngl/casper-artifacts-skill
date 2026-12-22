# Casper Artifacts

Give your coding agent the [Casper Artifacts](https://casper-artifacts.casperengl.workers.dev/) publishing workflow. Check a self-contained HTML page, publish privately by default, update an existing link, or publish a pull request review with a Markdown companion.

## Install

1. [Install the artifact CLI and sign in](https://casper-artifacts.casperengl.workers.dev/docs/) on your trusted machine.
2. Run the command below and select your agent.

```sh
npx skills add CasperEngl/casper-artifacts-skill
```

For manual installation, [download the ZIP](https://casper-artifacts.casperengl.workers.dev/bin/casper-artifacts.zip) and extract it under `~/.agents/skills/` for Codex or `~/.claude/skills/` for Claude Code. The ZIP contains a single `casper-artifacts` folder.

## Try it

Start a new session in a project containing an HTML file and ask your agent to do this.

> Use Casper Artifacts to check report.html, publish it privately and give me its URL and page ID.

The agent uses your existing CLI session. Internal pages are visible to your entire workspace, including accepted guests. Public pages require no sign-in. [Read the instructions](skills/casper-artifacts/SKILL.md) before installing.
