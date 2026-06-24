---
name: setup-calvin-supabase-project
description: Wire a Supabase repo for great DX with Claude Code and Matt Pocock's engineering framework. Run once on a new or cloned project. All steps are idempotent — safe to re-run.
disable-model-invocation: true
---

# Setup Calvin Supabase Project

Wire a Supabase repo for great DX with Claude Code and Matt Pocock's engineering framework. All steps idempotent — re-run any time.

## Steps

### 1. Engineering skills prereq — /setup-matt-pocock-skills

Check whether the Matt Pocock engineering skills have been configured for this repo.

Required files:
- `docs/agents/issue-tracker.md`
- `docs/agents/triage-labels.md`
- `docs/agents/domain.md`

If any are missing, invoke `/setup-matt-pocock-skills` and complete it fully before continuing. The domain modeling step (Step 2) writes to `CONTEXT.md` and `docs/adr/` — both of which that skill sets up expectations for.

Done when: all three `docs/agents/` files exist.

### 2. Domain context — /ask-matt → /grill-with-docs → /domain-modeling

Invoke `/ask-matt`. Enter the main flow and steer to `/grill-with-docs`.

Feed the grill these files (read them, pass content as context):
- `supabase/migrations/` — all migration files
- `supabase/dumps/schema.sql` — if present
- `CONTEXT.md` — if already present, continue from it; do not overwrite

The grill covers: core entities, relationships, RLS intent, access patterns, open unknowns. Clarify unknowns with the user in real time — don't defer them.

After the grill session completes, invoke `/domain-modeling` to commit the findings:
- `CONTEXT.md` at project root — glossary + domain summary
- `docs/adr/` — one ADR file per hard architectural decision surfaced (only if it meets all three criteria: hard to reverse, surprising, real trade-off)

Done when: `CONTEXT.md` exists at project root with a populated glossary section.

### 3. Start/stop config — CLAUDE.md

Check `CLAUDE.md` for lines containing `supabase start` and `supabase stop`.

If absent, ask the user:
> How do you start and stop the local Supabase instance?
> Defaults: `npx supabase start` / `npx supabase stop`

Write to `CLAUDE.md` under a `## Local Dev` section (create the section if absent):

```markdown
## Local Dev

Start: <command>
Stop:  <command>
```

Done when: `CLAUDE.md` contains both start and stop commands.

### 4. Postgres best-practices skill — CLAUDE.md

Check `CLAUDE.md` for a `## Skills` section mentioning `supabase-postgres-best-practices`.

If absent, append to `CLAUDE.md`:

```markdown
## Skills

Use `/supabase-postgres-best-practices` for all schema design, RLS policy, migration, and query work.
```

Done when: `CLAUDE.md` contains that instruction.

### 5. Rules files & helper scripts

Check `.claude/rules/` for the four convention files. Create any missing using templates from [rules-templates.md](rules-templates.md):

| File | What it enforces |
|------|-----------------|
| `.claude/rules/migrations.md` | Migration naming, idempotency, RLS policy |
| `.claude/rules/schema.md` | Auto-dump after every migration |
| `.claude/rules/fullstack.md` | Migration → types → frontend → permissions checklist |
| `.claude/rules/types.md` | TypeScript type generation policy |

Check project root for the three helper scripts. Create any missing using templates from [rules-templates.md](rules-templates.md):

| Script | Purpose |
|--------|---------|
| `new.sh` | Scaffold a new migration |
| `dump.sh` | Dump schema to `supabase/dumps/schema.sql` |
| `gen-types.sh` | Generate TypeScript types + copy to frontend repo |

After creating scripts: `chmod +x new.sh dump.sh gen-types.sh`

**Adapt `gen-types.sh`**: ask the user for the frontend types path (default: `../frontend/src/types/supabase.types.ts`) before writing the script.

> **Optional — DB URL injection (`run.sh`):** If the project targets a non-default local DB port, a staging DB, or needs `PGSSLMODE` control, scaffold a project-specific `run.sh` wrapper (template in [rules-templates.md](rules-templates.md)). Skip this for standard local dev — `npx supabase` auto-detects the local instance.

Done when: all 4 rules files exist + all 3 scripts exist and are executable.

### 6. CLI commands reference

Create or update `.claude/rules/supabase-commands.md` by copying content from [commands.md](commands.md).

If the file already exists, merge — preserve any project-specific additions, update the canonical section from `commands.md`.

Done when: `.claude/rules/supabase-commands.md` exists in the project.
