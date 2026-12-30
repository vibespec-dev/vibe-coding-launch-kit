# 03 · Bolt.new chat history copied: keys pasted into AI chat

## What happened

On 14 December 2026, StackBlitz, the company behind Bolt.new, emailed some users to say that an attacker had copied their chat history. The attacker got into an internal reporting tool and used it to query the place where Bolt keeps chats for analytics. The copied data included certain chat messages, plus the account ID and email address of each affected user. StackBlitz thinks the attacker was after API keys for AI providers such as OpenAI and Anthropic. The number of affected users was not made public.

According to StackBlitz, keys that were only saved in Bolt's Secrets tab were not part of the copied data. Keys typed into the chat were.

## Why AI tools write this by default

"Here's my OpenAI key, make it work" is a normal thing to type when you're stuck. The AI then often writes that key into a config file, a `.env` file, or directly into the code. Pasted error logs and whole `.env` files can carry keys you weren't thinking about.

Any chat you type into is stored somewhere, on the tool's side. This incident was about Bolt, but the habit applies to Lovable, Replit, Cursor, and other AI tools too.

## How to prevent it in 5 minutes

1. Go back through your AI chat history, starting with the earliest messages, when you were connecting services.
2. Search for key prefixes: `sk-` and `sk-ant-` (OpenAI, Anthropic), `sk_live_`, `rk_live_`, and `whsec_` (Stripe), `sb_secret_` (Supabase), `ghp_` and `github_pat_` (GitHub), `AKIA` (AWS), and connection strings starting with `postgres://`. Also search for "key", "token", "password", and "secret".
3. Treat every key you find as exposed. Deleting the message doesn't help, because a copy may already exist.
4. Rotate in this order: create the new key, put it in the tool's Secrets or environment settings, test the feature, then delete the old key.
5. From now on, tell the AI *"use the secret named `OPENAI_API_KEY`"* and enter the value in the Secrets settings yourself.

Full list and rotation steps: [never paste in AI chat](../checklists/never-paste-in-ai-chat.md).

## Original source / credit

- RescueMySites, [Bolt.new chat history was copied: rotate the keys you pasted into it](https://rescuemysites.com/blog/bolt-new-chat-history-copied-rotate-api-keys-december-2026) (25 December 2026), based on reports of StackBlitz's email to users.

---

[← Previous incident](02-escape-5600-apps-leaked-keys.md) · [Back to the README](../README.md) · [Next incident →](04-uxcontinuum-supabase-readable-tables.md)

Want a `SPEC.md` with the access rules for your own app already written out? The free generator at [spec.kalvark.com](https://spec.kalvark.com/?lang=en) needs no login. For 55 checks, one prompt, see the [US$9 Fix Kit](https://spec.kalvark.com/?lang=en#kit): paste one master prompt into your AI coding tool and get a read-only audit report that marks every check PASS, FAIL, N/A or NEEDS REVIEW, with evidence and fixes.
