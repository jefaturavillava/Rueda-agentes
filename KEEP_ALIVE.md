# Supabase keep-alive

The GitHub Actions workflow in `.github/workflows/supabase-keepalive.yml` calls the `public.keep_alive()` RPC every three calendar days (07:00 UTC). The function returns the constant `ok`; it does not read or change application data.

## Configure GitHub Secrets

In the `jefaturavillava/Rueda-agentes` repository, open **Settings → Secrets and variables → Actions → New repository secret** and add:

| Name | Value |
| --- | --- |
| `SUPABASE_URL` | The project URL from Supabase **Project Settings → API** (for example, `https://<project-ref>.supabase.co`) |
| `SUPABASE_PUBLISHABLE_KEY` | The project's publishable API key from Supabase **Project Settings → API** |

Use the publishable key only; never put a `service_role` or secret key in GitHub Actions. The workflow fails with a clear message if either secret is missing.

## Ensure the RPC exists

The workflow calls `POST /rest/v1/rpc/keep_alive`. If `public.keep_alive()` has not already been created in this Supabase project, run the following function-only SQL in the Supabase SQL Editor. The existing `supabase/keep_alive.sql` also contains unrelated `agents` column setup for another feature, so use this isolated snippet when setting up only the keep-alive check:

```sql
create or replace function public.keep_alive()
returns text
language sql
security invoker
as $$
    select 'ok'::text;
$$;

revoke all on function public.keep_alive() from public;
grant execute on function public.keep_alive() to anon;
```

You can run the workflow immediately from **Actions → Keep Supabase active → Run workflow**. The scheduled run uses GitHub's UTC cron calendar; GitHub may delay scheduled jobs, and this check does not guarantee that Supabase will keep a project active if its plan suspends projects for inactivity.
