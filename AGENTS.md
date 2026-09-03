# Tiger Team Skills

This repository holds agent skills for a CVE workflow on **RHOAI** or **upstream** (default/main/master). Scan a user-provided codebase, fix what is found, and file, update, or close the Jira. Skills run in Cursor and Claude Code. This repo is not the target codebase.

## Keep it simple

Write the smallest skill that does the job well. Do not add registries, lookup tables, extra config files, or abstractions for later. A new language or step is a new skill. When an orchestrator exists, it is a short sequence of skill calls, not a plugin system.

## Runtime inputs

Each skill asks only for the inputs it needs. Never hardcode those values in a skill. If a required input is missing or a name does not exist, stop and ask. Do not guess.

The full workflow may use:

| Input | Meaning |
| --- | --- |
| Target repository | Local path or clone URL of the codebase to scan and fix |
| Team name | Jira team / board name |
| Component name | Jira component name on that team’s project |
| Jira key(s) | Existing CVE or GHSA tickets (e.g. triage) |
| Branch | Git branch in the target repository to inspect (required for `triage-cve`) |
| Close reason, resolve comment | Required for `cve-close` after a close decision |

Detect language from the target repository when the skill operates on a repo. Resolve Jira project, board, and component from the names the user provided, using the Jira tools available.

MCP: a skill must have the tools **it** uses. If those are missing, stop and tell the user to set them up. Do not require GitHub MCP for a Jira-only skill, or Jira MCP for a repo-only skill. Do not hardcode MCP server or tool names in skills. **Always use snake_case parameter names** when calling MCP tools (e.g. `issue_key`, not `issueKey`).

## Durable and agnostic

Skills must keep working as tools, Jira schemas, and languages change. They are **codebase- and team-agnostic**. The **product** is RHOAI or upstream (default/main/master) — not some other product line.

- Look up Jira entities by the **names the user provided**. Do not embed project keys, board IDs, field IDs, team names, component names, or repository names in a skill.
- Language-specific skills are allowed. Team-specific or repo-specific skills are not. RHOAI lifecycle and upstream default-branch rules are allowed.
- Prefer steps that stay true when APIs change: set Team and Component by name; if create rejects a field, set it on update.
- Do not pin scanner versions, support dates, or “as of …” notes. Fetch product support dates at runtime.

## How to write a skill

1. One job per skill.
2. Put it in `.claude/skills/<skill-name>/SKILL.md` (Cursor loads this path too).
3. Frontmatter: `name` (matches the folder) and `description` (what it does and when to use it, third person). Do not rely on Cursor-only or Claude-only frontmatter.
4. Keep `SKILL.md` short. Put extra reference material next to it only if needed.
5. If another skill should run after this one, name it at the end.

## Checklist

Before adding or changing a skill:

- [ ] One job
- [ ] No hardcoded repos, teams, components, project keys, or field IDs
- [ ] No pinned support dates or tool versions
- [ ] Works in Cursor and Claude Code
- [ ] Next skill named, or explicitly none
- [ ] You would run it without knowing the team; each skill asks for the runtime inputs it needs (e.g. triage-cve asks for Jira keys, target repository, and branch; cve-close asks for Jira keys, close reason, and resolve comment)
