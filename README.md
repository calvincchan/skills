# Calvin's Agent Skills

Personal skill collection for [Claude Code](https://claude.ai/code) and other AI editors, managed via [`npx skills`](https://skills.sh/).

## Install

Install all skills globally:

```bash
npx skills add <your-github-username>/skills -g
```

Install a single skill:

```bash
npx skills add <your-github-username>/skills --skill setup-calvin-supabase-project -g
```

## Skills

| Skill | Description |
|-------|-------------|
| [`setup-calvin-supabase-project`](./skills/setup-calvin-supabase-project/SKILL.md) | Wire a Supabase repo for great DX with Claude Code and Matt Pocock's engineering framework. Run once on a new or cloned project. |

## Adding a New Skill

1. Create a subdirectory: `mkdir skills/my-new-skill`
2. Add `skills/my-new-skill/SKILL.md` with YAML frontmatter:

```yaml
---
name: my-new-skill
description: One-line description shown in skill lists.
---

# My New Skill

Steps or instructions here.
```

3. Add any supporting files (reference docs, templates) alongside `SKILL.md`
4. Commit and push — `npx skills add <username>/skills --skill my-new-skill` picks it up immediately
