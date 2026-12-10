# DECISIONS.md

Decisions made on the owner's instruction. Dates are DD/MM/YYYY (Pacific/Auckland).

---

## 11/12/2026 — Lifecycle cron paused

- **Decision:** Removed the `/api/cron/lifecycle` schedule (`*/5 * * * *`) from `vercel.json`, so Vercel no longer calls it.
- **Why:** The 5-minute call kept the Neon database awake 24/7 (no pause since late October), costing about US$0.68 a day (~US$21/month) on the Launch plan. Owner chose to turn it off fully to save that; Stakr has no users yet, so nothing is waiting to settle.
- **Effect:** Challenges no longer start, end or settle automatically. The route itself is unchanged, so an admin can still process individual challenges, or call the route by hand with `Authorization: Bearer $CRON_SECRET`.
- **To undo:** Put the `crons` block back in `vercel.json` and redeploy. An hourly schedule (`0 * * * *`) costs about US$1.60/month and still lets the database pause between runs.
