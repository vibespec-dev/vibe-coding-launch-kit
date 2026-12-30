# 04 · 66 live AI-built apps: 4 in 10 Supabase backends had a readable table

## What happened

In July 2026, UX Continuum scanned 66 live apps built with Lovable, Bolt, Cursor, Base44, and Tempo, using only what each app already sends to a visitor's browser plus one harmless read per table.

- 32 of the 66 apps ran on Supabase.
- 13 of those 32 (41%) had at least one table anyone could read using the app's own public anon key. No login was needed.
- 5 of the 32 (about 1 in 6) exposed tables that had no business being public, including `users`, `user_roles`, `profiles`, `subscriptions`, support chats, audit logs, and a bookings table.

Not every readable table is a leak. A product catalog or blog posts can be public on purpose. The sensitive count above leaves those out.

## Why AI tools write this by default

Supabase's anon key is supposed to be public. It is safe only when paired with RLS rules that say who can read what. AI builders reliably wire up the key and often skip the rules, because the demo works either way. The report notes that plenty of apps in the sample had clean RLS, so this is not true of every AI-built app. It is common enough, and invisible enough from the outside, that "my tool handles security" is not a safe assumption.

## How to prevent it in 5 minutes

1. Open your live app with the browser's DevTools on the **Network** tab and load a page that uses the database.
2. Find a request to `<your-project>.supabase.co` and note the table names your app requests.
3. Signed out (or in a private window), request each table with only the anon key, one row at a time. The [10-minute check](../checklists/10-minute-launch-check.md) has the exact steps.
4. Any private table that returns rows needs RLS enabled and rules limited to the owner.
5. Repeat for tables your app doesn't load on that page, such as `subscriptions`, logs, and admin tables.

## Original source / credit

- UX Continuum, [I Scanned 66 AI-Built Apps: 4 in 10 Supabase Backends Had a Readable Table](https://uxcontinuum.com/blog/app-security/ai-built-apps-exposure-report).

---

[← Previous incident](03-bolt-chat-history-api-keys.md) · [Back to the README](../README.md) · [Next incident →](05-reddit-63-vibe-coding-failures.md)

Want a `SPEC.md` with the access rules for your own app already written out? The free generator at [spec.kalvark.com](https://spec.kalvark.com/?lang=en) needs no login. For 55 checks, one prompt, see the [US$9 Fix Kit](https://spec.kalvark.com/?lang=en#kit): paste one master prompt into your AI coding tool and get a read-only audit report that marks every check PASS, FAIL, N/A or NEEDS REVIEW, with evidence and fixes.
