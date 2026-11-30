---
name: supabase-postgres-expert
description: Build, optimize, and secure Postgres databases and Supabase apps (schemas, indexes, EXPLAIN plans, RLS policies, Auth SSR, Edge Functions, migrations, and pgvector) using supabase/agent-skills. Use when writing SQL/migrations, debugging slow queries or RLS errors, or installing Supabase agent skills in Claude Code.
allowed-tools: client
---
# Supabase & Postgres Expert

Design, optimize, and secure PostgreSQL schemas and Supabase applications—covering query performance, indexing, connection pooling, Row-Level Security (RLS), Auth SSR, Edge Functions, and migrations—using [supabase/agent-skills](https://github.com/supabase/agent-skills).

## When to Use

- The user is writing or modifying Postgres tables, columns, migrations, indexes, triggers, functions, or `pgvector` / `pg_cron` / `pgmq` jobs.
- The user is diagnosing slow SQL queries, `EXPLAIN ANALYZE` plans, connection exhaustion, locking, bloat, or RLS permission errors.
- The user is building or debugging Supabase Auth (`@supabase/ssr`, `getUser()`, `getClaims()`, JWT cookies), Storage, Realtime, or Edge Functions.
- The user wants to install `supabase/agent-skills` or the Supabase MCP server in Claude Code.

## Steps

### 1. Optional: Install `supabase/agent-skills`

Install via the cross-agent `skills` CLI or Claude Code plugin marketplace:

```bash
# Install specific skills (project-scoped; add --global for all projects)
npx skills add supabase/agent-skills --skill supabase
npx skills add supabase/agent-skills --skill supabase-postgres-best-practices

# Or via Claude Code plugin marketplace
/plugin marketplace add supabase/agent-skills
/plugin install supabase@supabase-agent-skills
/plugin install postgres-best-practices@supabase-agent-skills
```

### 2. Apply Core Postgres & Schema Best Practices

Before writing migrations or SQL:

- **Indexing & Query Performance**: Add B-tree indexes on foreign keys and frequent `WHERE`/`JOIN`/`ORDER BY` columns; use partial or composite indexes for selective filters; verify with `EXPLAIN (ANALYZE, BUFFERS)` rather than guessing.
- **Connection Management**: Route serverless/edge traffic through Supavisor/PgBouncer transaction pooling (`6543`) and keep direct connections (`5432`) for migrations.
- **Zero-Downtime Migrations**: Prefer additive changes, `CREATE INDEX CONCURRENTLY` on large live tables, and `NOT NULL` constraints validated in two steps on busy tables.

### 3. Enforce Supabase Security & Auth Checklist

- **RLS Everywhere**: Enable Row-Level Security on every `public` schema table; never rely on `user_metadata` in RLS policies (users can edit it)—use `app_metadata` or server-verified claims.
- **Auth Verification**: On servers/middleware, validate sessions with `supabase.auth.getUser()` or `getClaims()` rather than trusting unverified `getSession()` cookies.
- **Views & Functions**: Watch out for `SECURITY DEFINER` functions (pin `search_path = ''`) and views that bypass caller RLS (`security_invoker = true`).
- **Verify After Changes**: Run a test query or local `supabase db reset` / migration check to confirm the schema and RLS policies behave as intended.

## Gotchas

- **Least-privilege tokens**: Use scoped/limited-rights tokens for the Supabase CLI, MCP server, and Management API rather than full-account classic tokens.
- **Check live CLI flags**: Use `supabase <cmd> --help` instead of guessing CLI flags, and review current Supabase docs for breaking SDK changes.
- **Never expose `service_role` keys**: Keep `service_role` and secret keys strictly on the server—never in client bundles or public repos.
