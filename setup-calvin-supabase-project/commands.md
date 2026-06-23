# Supabase CLI — Common Commands

Use these as the canonical reference for `.claude/rules/supabase-commands.md`.

## Local dev lifecycle

```bash
npx supabase start          # Start all local Supabase services
npx supabase stop           # Stop all local Supabase services
npx supabase status         # Show running service URLs + keys
```

## Database

```bash
npx supabase db reset       # Drop and re-create local DB; re-run all migrations + seed
npx supabase db diff        # Diff local DB state vs migration files (detect schema drift)
npx supabase db push        # Push local migrations to the linked remote project
npx supabase db pull        # Pull remote schema changes into a new local migration
npx supabase db lint        # Run Postgres linter (plpgsql_check) against local DB
```

## Migrations

```bash
npx supabase migration new <name>      # Scaffold a new empty migration file
npx supabase migration list            # List migrations and their applied status
npx supabase migration up              # Apply pending migrations to local DB
npx supabase migration repair          # Mark a migration as applied/reverted without running it
```

## Type generation

```bash
npx supabase gen types typescript --local > supabase.types.ts   # Generate types from local DB
npx supabase gen types typescript --project-id <id> > supabase.types.ts  # From remote project
```

## Schema dump

```bash
npx supabase db dump > supabase/dumps/schema.sql                # Dump full schema (DDL only)
npx supabase db dump --data-only > supabase/dumps/seed.sql      # Dump data only
```

## Testing (pgTAP)

```bash
npx supabase test db        # Run all pgTAP tests in supabase/tests/
```

## Edge Functions

```bash
npx supabase functions new <name>          # Scaffold a new Edge Function
npx supabase functions serve               # Serve Edge Functions locally
npx supabase functions deploy <name>       # Deploy a function to remote
npx supabase functions delete <name>       # Delete a remote function
```

## Linking & remote

```bash
npx supabase link --project-ref <ref>      # Link local project to a remote Supabase project
npx supabase projects list                 # List all projects in your org
```

## Secrets (Edge Functions env vars)

```bash
npx supabase secrets list                  # List remote secrets
npx supabase secrets set KEY=value         # Set a remote secret
npx supabase secrets unset KEY             # Remove a remote secret
```

## Inspector / query

```bash
npx supabase inspect db calls              # Show most-called queries
npx supabase inspect db outliers           # Show slow queries
npx supabase inspect db locks              # Show active locks
```

## Logs

```bash
npx supabase logs api                      # API gateway logs
npx supabase logs db                       # Postgres logs
npx supabase logs storage                  # Storage logs
npx supabase logs realtime                 # Realtime logs
npx supabase logs edge-runtime             # Edge Function runtime logs
```
