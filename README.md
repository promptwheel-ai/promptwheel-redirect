# promptwheel.com → redirect

`promptwheel.com` currently serves the **archived orchestrator** landing (from
`_archive/promptwheel-orchestration/promptwheel/cloud/`) and links to a repo that
now describes a *different* product (the outcome gate). This retires that
contradiction by redirecting the domain to the canonical source of truth: the repo.

Target: **https://github.com/promptwheel-ai/promptwheel**
(Temporary `307` redirect — swap the target or replace with a real one-pager later
without SEO lock-in. To funnel leads instead, point it at
`https://codewheel.ai/services/ai-reliability-sprint`.)

## Deploy options (pick one)

**A — Dashboard (fastest, ~60s, no code).** In whatever hosts `promptwheel.com`
(likely Vercel), add a domain redirect: `promptwheel.com` → the GitHub repo.
On Vercel: Project → Settings → Domains/Redirects, or a DNS-level URL redirect.

**B — Deploy this folder.** It's a static redirect (platform `vercel.json` + an
`index.html` meta-refresh fallback that works on any static host):

```bash
cd promptwheel-redirect
vercel --prod        # deploy, then attach the promptwheel.com domain to this project
# or push to any static host / GitHub Pages and point the domain at it
```

Either way, take the **old orchestrator deploy** offline so it stops serving the
stale landing.
