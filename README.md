# Vibe Coding Launch Kit

Real AI-coded launch disasters + copy-paste `SPEC.md` blueprints & 10-minute pre-launch checklists for Lovable, Bolt, Cursor, and Replit builders.

> Want a custom `SPEC.md`, Supabase RLS draft, and pitfall list tailored to your own stack in 30 seconds? Try the free interactive generator at [spec.kalvark.com](https://spec.kalvark.com/?lang=en). No login required.

You built an app with AI. It works in the preview. The question this kit answers is narrower: **can a stranger read your users' data, use paid features for free, or run up your API bill?** Those problems don't show up when you click through your own app, which is why they tend to show up on launch day.

This is a self-review kit: real cases, spec templates, and checks you run yourself. It is not a penetration test or a vulnerability scanner.

## Real launch disasters

Each breakdown covers what happened, why AI tools tend to produce it, and a 5-minute check you can run on your own app.

| # | What happened | Root cause, in plain English | 5-minute fix | Breakdown | Source |
|---|---|---|---|---|---|
| 01 | May 2025: 170 Lovable apps (303 endpoints) exposed database tables to anyone holding the public anon key. In Nov 2026, email addresses were readable on 7,403 Lovable sites across 10,560 tables. | Supabase tables left without Row Level Security (RLS), or with rules that don't limit who can read. | Turn on RLS for every table and check that each rule limits rows to the signed-in user. | [Lovable + Supabase RLS (CVE-2025-48757)](incidents/01-lovable-supabase-rls-cve.md) | Matt Palmer disclosure, via [GuardLayer](https://www.guardlayer.io/blog/lovable-rls-vulnerability-cve-2025-48757) |
| 02 | Oct 2025: Escape.tech scanned 5,600+ public apps built with Lovable, Base44, Create.xyz, Vibe Studio, and Bolt.new. It found 2,000+ vulnerabilities, 400+ exposed secrets, and 175 cases of exposed personal data. | Misconfigured RLS, and Supabase `service_role` keys shipped in frontend code. | Keep `service_role` on the server only, and review every RLS rule. | [Escape.tech scan of 5,600+ apps](incidents/02-escape-5600-apps-leaked-keys.md) | [Inople](https://inople.com/blog/supabase-rls-checklist-lovable-bolt/) |
| 03 | Dec 14, 2026: StackBlitz told some Bolt.new users that an attacker had copied their chat history through an internal reporting tool. Keys pasted into those chats (`sk-`, `sk-ant-`, `sk_live_`, `rk_live_`, `whsec_`) had to be treated as exposed. | Builders pasted secret keys, or whole `.env` files, straight into the AI chat. | Search your chat history for pasted keys and rotate any you find. | [Bolt.new chat history copied](incidents/03-bolt-chat-history-api-keys.md) | [RescueMySites](https://rescuemysites.com/blog/bolt-new-chat-history-copied-rotate-api-keys-december-2026) |
| 04 | July 2026: a scan of 66 live AI-built apps (Lovable, Bolt, Cursor, Base44, Tempo). 32 ran on Supabase; 13 of those 32 (41%) had at least one table anyone could read, and 5 of 32 exposed sensitive tables such as `users`, `subscriptions`, and private logs. | The anon key was wired up, but the RLS rules that decide who can read what were missing. | Run one read against each of your tables using only the public anon key. | [66 AI-built apps scanned](incidents/04-uxcontinuum-supabase-readable-tables.md) | [UX Continuum](https://uxcontinuum.com/blog/app-security/ai-built-apps-exposure-report) |
| 05 | Sep–Dec 2026: an analysis of 63 Reddit threads about what breaks in vibe-coded apps. The largest groups were credits, prices, and lock-in (18), code nobody can fix (11), and security holes (10). | Cost surprises and security gaps both come from things nobody wrote down before building. | Set spending limits, and write the access rules into a spec before you prompt. | [63 Reddit threads on what breaks](incidents/05-reddit-63-vibe-coding-failures.md) | [Cioc & Co.](https://ciocandco.com/writing/what-breaks-in-vibe-coded-apps) |
| 06 | March 2025: Leo, a non-technical founder who built the SaaS EnrichLead with Cursor, posted that he was "under attack": maxed-out usage on his API keys, people bypassing the subscription, and strangers creating random data in his database. | API keys reachable by users, and a paywall enforced only in the browser. | Move keys server-side, and check the plan on the server for every paid action. | [Leo's EnrichLead launch](incidents/06-leo-enrichlead-under-attack.md) | Leo on X, [@leojrr](https://x.com/leojrr/status/1901560276488511759) |
| 07 | A builder shared a recipe generator with friends, then got a surprise bill from the AI provider. The API key was in the JavaScript that loads in the browser. | The paid API was called directly from the browser, so every visitor downloaded the key. | Call paid APIs from a server function, and set a spending limit with the provider. | [Surprise AI bill from a frontend key](incidents/07-reddit-frontend-api-key-surprise-bill.md) | [r/vibecoding](https://www.reddit.com/r/vibecoding/comments/1y9iruw/psa_from_someone_who_learned_the_hard_way_check/) |

## Copy-paste `SPEC.md` blueprints

Each template is a full `SPEC.md` you paste into Lovable, Bolt, Cursor, or Replit **before** you ask it to build login, payments, or AI features. Bracketed text like `[Your app name]` is where you fill in your own details.

| Template | App type | Typical stack | Top 2 launch traps it prevents |
|---|---|---|---|
| [01 Paid SaaS subscription](templates/01-paid-saas-subscription.md) | Subscription SaaS | Supabase Auth + RLS, Stripe Checkout, webhooks, Billing Portal | Users editing their own plan to Pro; customers charged twice by retried webhooks |
| [02 AI wrapper with credits](templates/02-ai-wrapper-credits.md) | AI tool that charges per use | Server-side LLM proxy, credit ledger | OpenAI/Anthropic keys leaking to the browser; free users draining credits in a loop |
| [03 Paid directory / job board](templates/03-paid-directory-jobboard.md) | Directory or job board with paid listings | Supabase, one-time checkout, admin moderation | Listings published without payment; spam or edits taking over other people's listings |
| [04 Client portal & paid booking](templates/04-client-portal-booking.md) | Portal where each client has private files and bookings | Supabase, private storage, paid bookings | Client A opening Client B's files; bookings confirmed before payment |
| [05 Digital product + waitlist](templates/05-digital-product-waitlist.md) | One-time digital download plus a waitlist | Polar or Stripe checkout, private file storage | Download links shared or guessed; bots flooding the waitlist |

## 10-minute pre-launch red-pen summary

Run these in your browser before you post your launch on X or Reddit. The full steps are in [checklists/10-minute-launch-check.md](checklists/10-minute-launch-check.md).

1. **Search the shipped JavaScript for secrets.** Look for `sk_live_`, `sk-`, `sk-ant-`, `whsec_`, and `service_role` in what the browser downloads, not just in your repo.
2. **Read your tables as a stranger.** Signed out, request each table with only the public anon key. Private tables should return nothing or an error.
3. **Try another user's data.** Sign in as a second account and try to open the first account's records and files.
4. **Try the paid feature as a free user.** Call the paid action directly, not just by clicking the hidden button.
5. **Pay once in sandbox mode.** Confirm the plan changes only after the webhook arrives, and that sending the same webhook twice doesn't grant access twice.

Before your next AI session, read [checklists/never-paste-in-ai-chat.md](checklists/never-paste-in-ai-chat.md): which keys are safe to be public, which must never go into a chat or a `VITE_` / `NEXT_PUBLIC_` variable, and the order to rotate a leaked key.

## How to use these templates

1. **Pick the template** closest to your app in [`templates/`](templates/).
2. **Replace the bracketed details** with your app name, plans, prices, and table names.
3. **Paste it into Lovable, Bolt, Cursor, or Replit before** you ask for login, payments, or AI features. Then run the [10-minute check](checklists/10-minute-launch-check.md) before launch.

## Contributing

Have a real launch story, or a `SPEC.md` template for another kind of app? See [CONTRIBUTING.md](CONTRIBUTING.md). Stories are credited to the original author's handle and linked to the original post.

## License

[MIT](LICENSE) © 2026 VibeSpec.

---

Want every check in one place? The [VibeSpec Pre-Launch Security & Billing Fix Kit](https://spec.kalvark.com/?lang=en#kit) is US$9 one-time, as an instant digital download: 55 checks, one prompt. Paste one master prompt into your AI coding tool and get a read-only audit report that marks every check PASS, FAIL, N/A or NEEDS REVIEW, with evidence and fixes. It also includes copy-paste Supabase RLS SQL and webhook fix scripts. The [free generator](https://spec.kalvark.com/?lang=en) needs no login.

Questions: spec@kalvark.com · [@vibespec_dev](https://x.com/vibespec_dev)
