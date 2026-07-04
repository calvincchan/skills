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

### `server-hardening`

A safety-first, stack- and distro-agnostic methodology for hardening and instrumenting a remote server over SSH. States each phase's objective, safety concern, and verification gate — the agent maps every step to the target's actual tooling.

Covers:
- Golden rules (keep SSH open, map every port before firewalling, verify apps after each change)
- Read-only recon → port mapping → firewall → SSH hardening + brute-force jail
- Swap, repo-audited patching, offline/FOSS monitoring, reboot-safety gates
- Ships `srvmon` — a `templates/` observability wrapper (glances/btop/vnstat/nethogs/journalctl) + a cron-safe text health report
- Leaves host docs behind (`~/README.md` reference + append-only `~/LOGBOOK.md`) so future sessions skip re-recon
- Encoded failure lore (dead repo blocks all updates; reboot before persistence loses apps)
