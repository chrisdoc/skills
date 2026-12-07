---
name: repo-guide
description: How to add a skill to the shared skills repo at chrisdoc/skills.
---

# Repo Guide

This repo is the store for the Shared Skills Executor app. Skills committed
here are served over the MCP Skills extension as
`skill://shared-skills/<name>/SKILL.md`.

## Adding a skill

- Create `skills/<name>/SKILL.md` with YAML frontmatter containing `name`
  (matching the directory name, lowercase letters/digits with single hyphens)
  and a one-line `description`.
- Put supporting files beside `SKILL.md`, for example
  `skills/<name>/references/notes.md`, and link them with relative paths.
- Do not use `": "` (colon + space) inside frontmatter values; it breaks YAML
  parsing and blocks the whole app's skill load.
- Commit to `main`. New skills appear within a few minutes; no app redeploy
  is needed.
- Skill names must not duplicate the app's packaged skills
  (`agent-comms`, `sleep-stats`, `mcp-skills`).
