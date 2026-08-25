# trading-journal
# Trading Journal — Live Website + Claude Connector

This gives you a real website showing your journal, plus a connector so you can
tell Claude "log this trade" and it writes straight to your database.

Three free services, ~30-45 minutes total.

---

## 1. Database — Supabase

1. Go to supabase.com → sign up free → **New project**
2. Once it's ready, open **SQL Editor → New query**
3. Paste in the contents of `schema.sql` (in this folder) → **Run**
4. Go to **Project Settings → API** and copy two values, you'll need them in step 3:
   - `Project URL`
   - `service_role` key (NOT the anon/public key — this one is secret, keep it private)

## 2. Put the code on GitHub

1. Create a free GitHub account if you don't have one (github.com)
2. Create a new repository, e.g. `trading-journal`
3. Upload all the files in this folder (`schema.sql`, `package.json`, the `app/` folder) to that repo
   - Easiest way: on the repo page, click **Add file → Upload files**, drag everything in, commit

## 3. Deploy the website — Vercel

1. Go to vercel.com → sign up free with your GitHub account
2. **Add New → Project** → select your `trading-journal` repo → **Import**
3. Before deploying, add environment variables (Vercel will prompt you):
   - `SUPABASE_URL` = the Project URL from step 1
   - `SUPABASE_SERVICE_ROLE_KEY` = the service_role key from step 1
4. Click **Deploy**
5. When it finishes, Vercel gives you a live URL like `trading-journal-yourname.vercel.app` — that's your website. Open it; it'll show an empty journal for now.

## 4. Connect it to Claude

Your MCP server lives at: `https://YOUR-VERCEL-URL/api/mcp`

1. In Claude.ai: **Settings → Connectors → Add custom connector**
2. Paste in that URL
3. Save — Claude should detect three tools: `log_trade`, `close_trade`, `get_journal`

Once connected, telling me "log this trade: long SPX500, entry 7660, stop 7599, target 7799, qty 0.8" will call `log_trade` directly — it'll appear on your website within a few seconds of a refresh.

---

### Honest heads-up on step 4

The MCP-over-HTTP code in `app/api/mcp/route.js` uses the official `@modelcontextprotocol/sdk`,
but that SDK's HTTP transport was built with a plain Node server in mind, not Next.js's
App Router request/response objects. It's very possible you'll hit an error on first deploy
where the request/response shapes don't line up — this is a fast-moving SDK and Next.js
integration examples change often.

If that happens, tell me the exact error from Vercel's function logs and I'll adjust the
route code to match — this is a one-file fix, not a redo of the whole project.

### What each file is

- `schema.sql` — the database table
- `package.json` — dependencies
- `app/page.js` — the website homepage (read-only view of your journal)
- `app/api/mcp/route.js` — the connector Claude talks to (log/close/read trades)
