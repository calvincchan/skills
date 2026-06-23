# Skills Repo — Maintainer Notes

## Adding a new skill

1. `mkdir skills/<skill-name>`
2. Create `skills/<skill-name>/SKILL.md` with frontmatter:

```yaml
---
name: skill-name
description: One-line description shown in `npx skills` lists.
disable-model-invocation: true   # omit if skill should auto-trigger
---
```

3. Add supporting files (reference docs, templates) alongside `SKILL.md`
4. Add a `### \`skill-name\`` section to `README.md` — brief description + bullet list of what it sets up
5. Commit and push

## Verifying a skill is discoverable

```bash
npx skills add ./ --list
```

Run from repo root. Should show the new skill without installing.

## Installing locally after changes

```bash
npx skills add ./ -g --skill <skill-name> --copy
```

`--copy` writes files directly instead of symlinking — safer for local edits.

## Syncing to ~/.claude/skills/ manually

If `npx skills` isn't picking up changes, copy directly:

```bash
cp -r skills/<skill-name> ~/.claude/skills/
```

## Repo conventions

- Skill dirs go in `skills/` — not at repo root
- Supporting files (templates, command references) live alongside `SKILL.md` in the skill dir
- `SKILL.md` frontmatter: always include `name` and `description`; add `disable-model-invocation: true` for skills that should only run on explicit user invocation
- Commit message format: `add <skill-name> skill` / `update <skill-name>: <what changed>`
