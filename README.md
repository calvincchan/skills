# Calvin's Agent Skills

A collection of agent skills for [Claude Code](https://claude.ai/code) and other AI editors, installable via [`npx skills`](https://skills.sh/).

## Install

```bash
# All skills (global)
npx skills add calvincchan/skills -g

# Single skill
npx skills add calvincchan/skills --skill setup-calvin-supabase-project -g
```

## Skills

### `setup-calvin-supabase-project`

Wires a Supabase project for great DX with Claude Code. Run once on a new or cloned repo — all steps are idempotent.

Sets up:
- Domain model via grilling session → `CONTEXT.md` + ADRs
- Local dev start/stop commands in `CLAUDE.md`
- Postgres best-practices skill reference in `CLAUDE.md`
- Convention rule files (migrations, schema dump, types, full-stack checklist)
- Helper scripts (`new.sh`, `dump.sh`, `gen-types.sh`)
- Supabase CLI command reference at `.claude/rules/supabase-commands.md`
