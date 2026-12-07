# skills

Shared Agent Skills, served over MCP by the Shared Skills Executor app
(`skill://shared-skills/<name>/SKILL.md`).

## Layout

- `skills/<name>/SKILL.md` — one directory per skill, with `name` and
  `description` frontmatter. The directory name must match `name`.
- Supporting files live beside `SKILL.md` (for example
  `skills/<name>/references/notes.md`).

## Adding a skill

1. Add `skills/<name>/SKILL.md` with `name` and `description` frontmatter.
2. Keep the description to one line and avoid `": "` (colon + space) in
   frontmatter values — it breaks YAML parsing.
3. Commit to `main`. The Executor app picks new skills up within a few
   minutes; no redeploy needed.
