# EveBank (Next.js-ready)

This repo is auto-detected by Vercel as **Next.js** (via `vercel.json`) and includes:
- `/` (Supabase Auth UI dashboard)
- `/admin` (create Flutterwave virtual accounts)
- API routes: `/api/ping`, `/api/health`, `/api/me`, `/api/bootstrap`, `/api/admin/accounts/create`, `/api/webhooks/flutterwave`
- `supabase/schema.sql`

## Deploy
1. Upload ALL files at the GitHub repo main page (root).
2. Import to Vercel. Framework will show **Next.js** automatically.
3. Set Production env vars (see `.env.local.example`).
4. In Supabase: run `supabase/schema.sql`; enable Email auth.
