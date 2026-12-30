# 10-Minute Pre-Launch Check

A browser-only check you can run before you post your launch on X or Reddit. You need your live app, a browser with DevTools (Chrome, Edge, Firefox, or Safari), and two test accounts. Use your payment provider's sandbox / test mode, not real cards.

This is a self-review. Passing it does not prove your app is secure; it catches the mistakes that show up most often in AI-built apps.

Before you start, write down your table names (in Supabase: **Table Editor**) and your project URL (`https://<your-project>.supabase.co`).

## Minute 0–2 · Search the shipped JavaScript for secrets

1. Open your live app and reload it with DevTools open (`F12`, or right-click → **Inspect**).
2. Open the DevTools **Search** panel (`Ctrl+Shift+F` on Windows/Linux, `Cmd+Option+F` on Mac, or DevTools menu `⋮` → **More tools** → **Search**). Don't use the Network filter box—it only filters request URLs, not JavaScript file contents.
3. Search across all loaded files for `sk_`, then `sk-`, then `whsec_`, then `service_role`, then `sb_secret_`.

**Pass:** no matches, except public keys such as `pk_live_`, `pk_test_`, or the Supabase anon / publishable key.
**Fail:** any secret key is visible. Move it to server-side secrets, rotate it (see [never paste in AI chat](never-paste-in-ai-chat.md)), and redeploy.

## Minute 2–4 · Read your tables as a stranger

1. In the Network tab, find a request to `<your-project>.supabase.co`. Click it and copy the `apikey` request header. This is your public anon key.
2. Sign out, or open a private window.
3. For each table, paste this into the address bar, replacing the parts in angle brackets:

```text
https://<your-project>.supabase.co/rest/v1/<table_name>?select=*&limit=1&apikey=<anon_key>
```

**Pass:** private tables (users, profiles, subscriptions, orders, messages, files, waitlist) return `[]` or an error.
**Fail:** a private table returns rows. Turn on RLS for that table and limit the rules to the owner. Some tables are public on purpose, such as published listings or a product catalog. Judge each one.

## Minute 4–6 · Try another user's data

1. Create two test accounts, A and B. Add a record or upload a file as A.
2. Sign in as B. Open A's page, and try changing the id in the URL to A's record or file.
3. Sign out, then open the same URLs again.

**Pass:** B and signed-out visitors cannot see or change A's data or files.
**Fail:** they can. The access rules for that table or file bucket don't check ownership.

## Minute 6–7 · Try the paid feature as a free user

1. Sign in with a free account.
2. Look at the paid feature. If the button is hidden, try opening the paid page URL directly.
3. If your app has an admin page, try opening its URL as a normal user.

**Pass:** the server refuses, or the page shows no paid data.
**Fail:** the paid content or admin data loads. The plan or role is only checked in the browser.

## Minute 7–9 · Pay once in sandbox mode

1. Switch your payment provider to test / sandbox mode and pay with its test card (for Stripe: `4242 4242 4242 4242`, any future date, any CVC).
2. Watch what happens after checkout.

**Pass:** the plan, credits, listing, booking, or download appears after payment is confirmed, and the success page waits if confirmation is slow.
**Fail:** the success page grants access by itself, or payment succeeds but the app still shows the free plan. Check the webhook setup: live mode needs its own webhook endpoint and signing secret, separate from test mode.

Also open the checkout success URL in a new window without paying.

**Pass:** nothing is granted.

## Minute 9–10 · Replay the webhook

1. In your payment provider's dashboard, open the webhook endpoint and find the event from your test payment (for Stripe: **Developers → Webhooks → your endpoint → event → Resend**).
2. Resend it once.

**Pass:** nothing changes twice. No second subscription, no extra credits, no extended access.
**Fail:** the same payment is applied again. The webhook handler needs to store each event id and skip events it has already processed.

In Supabase, also check the webhook's recent deliveries. Repeated `401` responses on a Supabase Edge Function often mean the function is requiring a Supabase login token that the payment provider does not send.

## After the check

- Fix every **Fail**, then run that step again.
- Keep a note of what you tested and when.

---

[Back to the README](../README.md) · [Never paste in AI chat](never-paste-in-ai-chat.md)

Want a `SPEC.md` with these rules written for your own app? Try the free generator at [spec.kalvark.com](https://spec.kalvark.com/?lang=en). No login required.
For 55 checks, one prompt, see the [VibeSpec Pre-Launch Security & Billing Fix Kit](https://spec.kalvark.com/?lang=en#kit) (US$9 one-time): paste one master prompt into your AI coding tool and get a read-only audit report that marks every check PASS, FAIL, N/A or NEEDS REVIEW, with evidence and fixes.
