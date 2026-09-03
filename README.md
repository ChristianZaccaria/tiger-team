# Tiger Team

Agent skills for taking a CVE from scan to fix to Jira for **RHOAI** or **upstream**. Skills work in [Cursor](https://cursor.com/) and [Claude Code](https://code.claude.com/). They are not tied to a specific team or git repo.

This repository is the skill library, not the codebase under repair.

## Prerequisites

Configure the MCP servers the skill you are running needs:

- **Jira MCP** — any skill that reads or writes Jira issues
- **GitHub MCP** — skills that work on a target repository (PRs, default branch, repo access)

## What you provide

Each skill asks only for what it needs. The full workflow may use:

- **Target repository** — local path or clone URL
- **Team name** — Jira team / board
- **Component name** — Jira component on that team’s project
- **Jira key(s)** — existing CVE tickets

Language is detected from the target repository when a repo is in play. Jira project, board, and component are resolved from the names above.

## Skills

Skills live in `.claude/skills/`. Cursor and Claude Code both load that path. How to add one is in [AGENTS.md](AGENTS.md).

- **`triage-cve`** — keep vs close for existing CVE or GHSA Jiras (GHSA is resolved to a CVE first). Uses or writes **CVSS Score**, and on keep **SLA Date** or **Due Date**. Vulnerability issues have CVSS Score, SLA Date, and VEX Justification fields; Bug issues have Due Date instead. Asks before posting a keep-open comment. **Requires** Jira key(s), target repository, and git branch before triage starts. Close recommendations are applied by `cve-close`.
- **`cve-close`** — resolve CVE Jiras after a close decision. Sets **VEX Justification** when the field is on the issue; otherwise the wording goes in the comment. **Requires** Jira key(s), close reason, and resolve comment. Jira write required.

## Status

`triage-cve` and `cve-close` are in place. `resolve-cve` and an orchestrator come next.
