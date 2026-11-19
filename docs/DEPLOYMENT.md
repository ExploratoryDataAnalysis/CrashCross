# Deployment

Two independent parts:

1. **Website** (`web/`) — static files (`web/dist`, ≈ 20 MB including the 13.7 MB data bundle).
   Any static host with SPA fallback works. Candidate: **Vercel**.
2. **EDAgent API** (`api/`) — a small Python web service, needed only for the EDAgent tab.
   Candidate: **Render** (`render.yaml` blueprint included).

If the API is not deployed (or asleep), every research page, the report reader and Resources still work;
the EDAgent tab shows a "server unreachable / waking up" message with a retry button.

## Platform constraints (checked 2026-11-20 against the official docs)

**Render free web service** ([render.com/docs/free](https://render.com/docs/free), [compute plans](https://render.com/docs/compute-plans)):
0.1 CPU, 512 MB RAM; spins down after 15 minutes without traffic and takes about a minute to spin up;
750 free instance-hours per workspace per month; ephemeral filesystem, no persistent disks; single
instance; may be restarted at any time; Render states free instances should not be used for production.
Bandwidth allowance is shown only in the dashboard (not verified).
Consequences here: the first EDAgent request after idle waits ~1 minute (the UI allows 75 s for the
health check); any restart or spin-down deletes all sessions (by design, sessions are in memory); keep
`MAX_SESSIONS` low (blueprint sets 5) and `MAX_UPLOAD_MB` ≤ 10 so pandas stays within 512 MB.

**Vercel Hobby** ([limits](https://vercel.com/docs/limits), [Hobby plan](https://vercel.com/docs/plans/hobby)):
100 GB Fast Data Transfer, 1 M CDN requests per month; 100 MB CLI source upload; 45-minute build limit;
**Hobby projects cannot connect to Git repositories owned by a GitHub organization** — this repository
is under the `ExploratoryDataAnalysis` organization, so Git-connected auto-deploys need a Vercel Pro team
(or deploy with the Vercel CLI as below). Usage beyond Hobby limits pauses the feature for 30 days rather
than billing. Commercial-use terms are in Vercel's Terms of Service and were **not** verified here.

So the full application *can* run on free tiers, with these practical limits: cold starts, sessions lost
on spin-down, one small instance, and CLI-based (not Git-connected) Vercel deploys for an organization
repo. It is not an always-on or production-grade setup.

## 1. Website on Vercel

Project settings: Root Directory `web`, Framework Vite, Build `npm run build`, Output `dist`
(`web/vercel.json` also sets these and the SPA rewrite `/(.*) → /index.html`; static files take
precedence over rewrites).

Environment variable (build time): `VITE_EDAGENT_API_URL=https://<your-render-service>.onrender.com`

Deploy with the CLI (works with Hobby for an organization repo):

```powershell
npm i -g vercel
cd web
vercel link
vercel env add VITE_EDAGENT_API_URL production
vercel --prod
```

Or connect the Git repository from a Vercel Pro team for automatic deploys on push.

## 2. EDAgent API on Render

1. Render dashboard → New → Blueprint → select this repository (`render.yaml`), or create a Web
   Service manually: Root Directory `api`, Runtime Python, Build `pip install -r requirements.txt`,
   Start `uvicorn app.main:app --host 0.0.0.0 --port $PORT --proxy-headers --forwarded-allow-ips="*"`,
   Health check `/api/health`, env `PYTHON_VERSION=3.13.7`.
2. Set `ALLOWED_ORIGINS` to the website URL(s), e.g. `https://crashcross.vercel.app` (comma-separated, no trailing slash).
3. Optional chat: set `ANTHROPIC_API_KEY` as a secret env var. Leave unset to disable chat.
   `ALLOW_BYOK=true` only if you want visitors to use their own keys (HTTPS only).
4. Deploy, then open `https://<service>.onrender.com/api/health` and check `ai.server_configured`.
5. Rebuild the website with `VITE_EDAGENT_API_URL` pointing to the service.

## Alternatives

- **Static site:** Cloudflare Pages, Netlify, Render Static Site or GitHub Pages (GitHub Pages needs a
  `404.html` copy of `index.html` for client-side routes). Any of these can serve `web/dist`.
- **API:** Render paid instance (no spin-down, more RAM), Fly.io, Railway, Google Cloud Run (scales to
  zero; note sessions are per-instance memory — keep max instances at 1 or move sessions to Redis),
  or a small VM. Run with one worker process: sessions are per-process.
- **Single host:** the API could also serve `web/dist` (not implemented; would need a static mount).

Free-tier terms change; re-check the linked pages before relying on them.

## Post-deploy checks

- Visit `/`, `/visualization#figure-3-7`, `/report?page=17`, `/resources` on the deployed site.
- EDAgent: upload a small CSV, create a chart, download `report.html`; if a key is set, ask a question.
- Browser devtools: no requests to the API from research pages; no key visible in any response.
