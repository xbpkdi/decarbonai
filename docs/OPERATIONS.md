# Operations

## Keep Render warm: DISABLED

- **What it did:** `.github/workflows/keep-render-warm.yml` pinged
  `https://decarbonai-paid-api.onrender.com/health` every 10 minutes so the free
  Render demo API never went to sleep. It was built only for Demo Day (28 Nov 2026).
- **Disabled:** 2026-12-21, with `gh workflow disable`. The file and its cron are
  left as they were.
- **Why:** Render's free tier now answers the pings with 429
  (`x-render-routing: hibernate-rate-limited`), so every run failed and sent the
  owner a failure email.
- **Effect:** the Render demo API sleeps when idle. The first call after a quiet
  spell takes 30-60 s while it wakes up. The mainnet contracts are not affected.
- **Re-enable:**

  ```sh
  gh workflow enable keep-render-warm.yml -R xbpkdi/decarbonai
  ```
