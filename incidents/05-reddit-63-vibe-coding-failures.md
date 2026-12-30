# 05 · 63 Reddit threads on what actually breaks in vibe-coded apps

## What happened

Cioc & Co. collected 63 Reddit threads posted between 22 September and 20 December 2026 about things going wrong with apps made with Lovable, Bolt, Replit, Base44, Cursor, or Claude Code. Each thread was opened, dated, and counted once, by its main problem.

| Main problem | Threads |
|---|---|
| Credits, prices, and lock-in | 18 |
| Code nobody can fix | 11 |
| Security holes | 10 |
| Data lost or deleted | 8 |
| Hosting and deploys | 7 |
| Breaks under real traffic | 3 |
| Invisible to Google | 3 |
| Other | 3 |

Examples quoted in the analysis include burning through a monthly allowance of integration credits, AI costs running several times higher within days, and "I'd fix one bug, only to have something else break."

The author notes a limit: people post when something breaks, not when an app runs fine. So this shows which problems come up often, not how often apps fail.

## Why AI tools write this by default

- **Costs:** every AI retry is billed. When the AI says it fixed something and it is still broken, the next attempt costs more credits.
- **Security:** the AI builds what it was asked to build. If nobody said who may read which data, that rule may never get written.
- **Data loss:** an AI agent with access to production can change or delete real data while trying to fix something else.

## How to prevent it in 5 minutes

1. Set a spending limit with your AI platform and with every paid API provider your app uses.
2. If the AI fails to fix the same bug three times, stop and write down what "fixed" means before trying again. A spec with acceptance checks gives it that.
3. Write the access rules before building: who can read, create, edit, and delete each kind of data. The [`SPEC.md` templates](../templates/) do this for five common app types.
4. Keep production data and production keys away from the AI agent, and keep a backup outside the platform.
5. Run the [10-minute check](../checklists/10-minute-launch-check.md) before launch.

## Original source / credit

- Cioc & Co. (Alexandru Cioc), [What breaks in vibe-coded apps: 63 Reddit threads](https://ciocandco.com/writing/what-breaks-in-vibe-coded-apps). The page links all 63 original threads.

---

[← Previous incident](04-uxcontinuum-supabase-readable-tables.md) · [Back to the README](../README.md) · [Next incident →](06-leo-enrichlead-under-attack.md)

Want a `SPEC.md` with the access rules for your own app already written out? The free generator at [spec.kalvark.com](https://spec.kalvark.com/?lang=en) needs no login. For 55 checks, one prompt, see the [US$9 Fix Kit](https://spec.kalvark.com/?lang=en#kit): paste one master prompt into your AI coding tool and get a read-only audit report that marks every check PASS, FAIL, N/A or NEEDS REVIEW, with evidence and fixes.
