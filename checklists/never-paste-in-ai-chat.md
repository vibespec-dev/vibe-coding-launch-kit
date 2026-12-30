# Never Paste in AI Chat

A short list of which keys are fine to be public, which must stay secret, and what to do if a secret one leaked.

## Safe to be public

These are designed to be visible in the browser. Seeing them in your site's code is not a leak.

| Key | Looks like |
|---|---|
| Stripe publishable key | `pk_live_...`, `pk_test_...` |
| Supabase anon key (older format) | a long token starting with `eyJ`, labeled anon |
| Supabase publishable key (newer format) | `sb_publishable_...` |
| Supabase project URL | `https://<your-project>.supabase.co` |

Public keys are only safe when the database rules (RLS) behind them are correct. See the [10-minute check](10-minute-launch-check.md).

## Never paste into AI chat, and never put in `VITE_` / `NEXT_PUBLIC_` variables

Anything starting with `VITE_` or `NEXT_PUBLIC_` is included in the code every visitor downloads.

| Secret | Looks like | What someone can do with it |
|---|---|---|
| Stripe secret key | `sk_live_...`, `sk_test_...` | Act as your Stripe account |
| Stripe restricted key | `rk_live_...` | Do whatever that key is allowed to do |
| Stripe webhook signing secret | `whsec_...` | Fake "payment succeeded" messages to your app |
| Supabase service role key | labeled `service_role` (older `eyJ...` format) | Read and change your whole database, skipping RLS |
| Supabase secret key | `sb_secret_...` | Same as the service role key |
| OpenAI API key | `sk-...`, `sk-proj-...` | Use the AI on your bill |
| Anthropic API key | `sk-ant-...` | Use the AI on your bill |
| Database connection string | `postgres://...` or `postgresql://...` with a password | Connect to your database directly |
| GitHub token | `ghp_...`, `github_pat_...` | Access your repositories |
| AWS access key | `AKIA...` | Use your AWS account |
| Other payment providers' access tokens and webhook secrets | varies | Act as your account or fake payment events |
| Passwords, `.env` files, error logs that include any of the above | varies | Depends on what they contain |

An older Supabase key starting with `eyJ` can be either the anon key or the `service_role` key. Check the label in Supabase before deciding it is safe.

## What to do instead

Tell the AI the **name** of the secret, and enter the value yourself in your tool's secrets or environment settings:

```text
Use the secret named OPENAI_API_KEY from the server-side secrets. Do not ask me for the value and do not write any key into the code.
```

## If a secret was pasted or exposed: rotate it in this order

1. **Create a new key** with the provider. Don't delete the old one yet, unless you can see someone using it.
2. **Put the new key where your app reads it**: your tool's Secrets settings, and the environment variables on your hosting (for example Netlify or Vercel). Redeploy.
3. **Test the feature** that uses the key.
4. **Delete or revoke the old key** with the provider.

Start with the keys that can cost you money or expose customer data: AI provider keys, the Supabase `service_role` key, database passwords, and live payment keys. Then do email, GitHub, and the rest.

Deleting the key from the chat is not enough. If a copy was made, the key has to stop working.

---

Generate a custom `SPEC.md` and Supabase RLS draft for your stack (free, no login): [spec.kalvark.com](https://spec.kalvark.com/?lang=en).
Need all 55 pre-launch checks in one prompt? [VibeSpec Pre-Launch Security & Billing Fix Kit](https://spec.kalvark.com/?lang=en#kit) (US$9 one-time, instant download): paste one master prompt into your AI coding tool and get a read-only audit report that marks every check PASS, FAIL, N/A or NEEDS REVIEW, with evidence and fixes.

[Back to the README](../README.md) · [10-minute pre-launch check](10-minute-launch-check.md)
