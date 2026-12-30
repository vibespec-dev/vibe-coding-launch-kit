# 02 · 5,600+ AI-built apps scanned: exposed secrets and personal data

## What happened

In October 2025, the security firm Escape.tech scanned more than 5,600 public apps built with Lovable, Base44, Create.xyz, Vibe Studio, and Bolt.new. It found more than 2,000 vulnerabilities, more than 400 exposed secrets, and 175 cases of exposed personal data, including medical records and bank account numbers.

Among the main causes named: missing or misconfigured RLS, and Supabase `service_role` keys sitting in frontend code.

## Why AI tools write this by default

Two separate mistakes show up together:

- **RLS rules that don't restrict anything.** The table has RLS switched on, but a rule allows anyone, or any signed-in user, to read or change every row.
- **The `service_role` key in the browser.** This key skips RLS completely. It exists for trusted server code. When an AI tool needs "admin" access to the database and the simplest place to put the key is the frontend, the key can end up in the JavaScript every visitor downloads. Anyone who finds it can read and change the whole database, whatever the RLS rules say.

Neither problem changes how the app behaves for a normal user, so testing by clicking around won't reveal it.

## How to prevent it in 5 minutes

1. Search the JavaScript your live site sends to the browser for `service_role` and for Supabase secret keys starting with `sb_secret_`. Finding either means the key must be rotated.
2. Make sure `service_role` is only stored as a server-side secret (for example a Supabase Edge Function secret), never in a variable starting with `VITE_` or `NEXT_PUBLIC_`.
3. Ask your AI tool: *"Is the Supabase service role key used anywhere in frontend code? List every file."*
4. Review each RLS rule and remove any that allow all rows to everyone.
5. If the `service_role` key was exposed, create a new one in Supabase, update the server secret, and revoke the old one.

See [never paste in AI chat](../checklists/never-paste-in-ai-chat.md) for which keys are public by design and which are not.

## Original source / credit

- Scan: Escape.tech, October 2025, as reported by Inople in [Supabase RLS checklist for Lovable and Bolt apps](https://inople.com/blog/supabase-rls-checklist-lovable-bolt/).

---

[← Previous incident](01-lovable-supabase-rls-cve.md) · [Back to the README](../README.md) · [Next incident →](03-bolt-chat-history-api-keys.md)

Want a `SPEC.md` with the access rules for your own app already written out? The free generator at [spec.kalvark.com](https://spec.kalvark.com/?lang=en) needs no login. For 55 checks, one prompt, see the [US$9 Fix Kit](https://spec.kalvark.com/?lang=en#kit): paste one master prompt into your AI coding tool and get a read-only audit report that marks every check PASS, FAIL, N/A or NEEDS REVIEW, with evidence and fixes.
