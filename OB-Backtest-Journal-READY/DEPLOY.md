# Deploying MY Journal: short steps

The five steps to put the Edge Functions and the Cloudflare Pages site online. The full guide, with troubleshooting and undo, is `DEPLOY.md` at the repo root (one folder up).

**🌐 = needs your browser or a login.** Everything else runs in a terminal from this folder (`OB-Backtest-Journal-READY/`).

**Before you start**
- Migrations `003`, `004` and `005` in `migrations/` have been run in the Supabase SQL Editor 🌐 (the functions need their tables).
- Run `npm run sync:edge`, then `npm test` (on Node 20). Both must be clean.
- **Fixed values:**
  - Supabase project ref: `ynloihdiiahlegpkzhae`
  - Function URL: `https://ynloihdiiahlegpkzhae.supabase.co/functions/v1/<name>`
  - Render API: `https://ob-backtest-journal.onrender.com`

## 1. CRON_SECRET 🌐

1. Make a random string of 32+ characters:

   ```text
   node -e "console.log(require('crypto').randomBytes(32).toString('base64url'))"
   ```

2. Supabase dashboard › Edge Functions › Secrets: add `CRON_SECRET` with that value. 🌐
   - Or from the terminal, once step 2 is done: `npx supabase secrets set CRON_SECRET=<value>`.
3. Keep the value in a password manager. Step 5 needs it.
   - Without it, `fetch-news` and `risk-check` refuse every call (HTTP 500 `CRON_SECRET_MISSING`).

## 2. Supabase login 🌐

```text
npx supabase login
npx supabase link --project-ref ynloihdiiahlegpkzhae
```

`login` opens a browser to sign in. `link` may ask for the database password. 🌐

## 3. Deploy the three Edge Functions

```text
npx supabase functions deploy fetch-news mt5-ingest risk-check
```

- `verify_jwt` is off for all three in `supabase/config.toml`: each checks its own header (`x-cron-secret` or `x-ea-key`). If a deploy ignores that file, add `--no-verify-jwt`.
- **Check:** Dashboard › Edge Functions lists the three. 🌐
- **Test fetch-news once** (replace `SECRET`):

  ```text
  curl -s -X POST -H "x-cron-secret: SECRET" https://ynloihdiiahlegpkzhae.supabase.co/functions/v1/fetch-news
  ```

  - **Expected:** `"ok":true` and a `kept` count. `kept: 0` is possible in a quiet week.
  - **If the answer is 500 with an empty `function_errors` table:** add the secret `DB_URL` (Dashboard › Connect › Transaction pooler string) and redeploy.

## 4. Cloudflare Pages 🌐

Cloudflare dashboard › Workers & Pages › Create › Pages › Connect to Git, repo `sami-fek/ob-backtest-journal`:

| Setting | Value |
|---|---|
| Framework preset | None |
| Production branch | `main` |
| Root directory (advanced) | `OB-Backtest-Journal-READY` |
| Build command | `npm run build:static` |
| Build output directory | `dist` |

Variables and secrets (Production):

| Name | Value |
|---|---|
| `API_ORIGIN` | `https://ob-backtest-journal.onrender.com` (no trailing slash) |
| `NODE_VERSION` | `20` |
| `GOOGLE_CLIENT_ID` | the value Render has (only if Google sign-in is used) |

- **Check:** the build log ends with "Static build written to dist". The build fails on purpose if anything in `dist/` looks like a secret.
- **Check:** `https://<your-project>.pages.dev/api/health` answers `"ok":true`. The first call can take about a minute while Render wakes up.
- **Sign in once on the Pages address.** The cookie belongs to each site.
- **Keep Render running:** `/api` goes there.
- **Google sign-in only:** add the Pages address under Authorized JavaScript origins in Google Cloud Console. 🌐

## 5. The external cron 🌐

At cron-job.org (not `pg_cron`: the free Supabase project pauses after 7 days idle, and this call is the activity that keeps it awake). Make two jobs with the same URL and header:

| Setting | Value |
|---|---|
| URL | `https://ynloihdiiahlegpkzhae.supabase.co/functions/v1/fetch-news` |
| Method | `POST` |
| Header | `x-cron-secret` = the `CRON_SECRET` value |
| Timeout | 30 seconds |
| Job 1, UTC | `0 0,6,12,18 * * *` |
| Job 2, UTC | `30 0 * * 0` (Sunday 00:30, the new week's file) |

- Extra or retried calls are safe: the feed is called at most once every 25 minutes.
- **Check:** "Test run" shows HTTP 200. A 502 means the feed refused that call, which is also fine for a test.
- **Optional:** a daily `POST .../functions/v1/risk-check` at 00:05 UTC with the same header. It is a safety net only: `mt5-ingest` already re-checks on every report.

**After this,** run `POST-DEPLOY-CHECK.md` (repo root).
