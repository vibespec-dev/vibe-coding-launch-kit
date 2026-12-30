# Template 02 · AI Wrapper with Credits

## Who this is for

You are building an app that calls OpenAI, Anthropic, or another paid AI API, and users pay with credits or a monthly allowance. This spec stops leaked AI provider keys and users getting unlimited generations by skipping the credit check or repeating requests in a loop.

## Prompt to paste before building

```text
Read SPEC.md below before writing any code. Build the AI feature exactly as it describes.
Rules you must not break:
- The browser must never call the AI provider directly and must never receive the provider API key.
- All AI calls go through a server function that checks login, checks credits, and applies rate limits.
- Credit balances are changed only on the server, in one atomic step.
- Never put provider keys or SUPABASE_SERVICE_ROLE_KEY in frontend code or in any VITE_ / NEXT_PUBLIC_ variable.
When done, list each acceptance check in section 7 and say how I can test it.
```

## Full `SPEC.md`

```markdown
# SPEC.md — [Your app name]

- Coding tool: [Lovable / Bolt / Cursor / Replit]
- Auth & database: Supabase
- AI provider: [OpenAI / Anthropic / other]
- Payments: [Stripe / Polar / Lemon Squeezy] for credit packs or subscriptions
- Pricing: [e.g. 100 credits for US$X; each generation costs N credits]

## 1. Roles & permissions

| Role | Can do | Cannot do |
|---|---|---|
| Visitor (signed out) | View landing and pricing pages | Call the AI feature |
| Signed-in user | Generate while they have credits, buy credits, see own history | Change own credit balance, see other users' history |
| Admin | Adjust credits from a server-protected admin area, view usage totals | Be created by signing up |

## 2. Data tables & RLS rules (plain English)

| Table | Stores | Who can read | Who can write |
|---|---|---|---|
| profiles | user id, email, display name | Each user reads only their own row | Each user edits only display name on their own row |
| credit_balances | user id, current balance | Each user reads only their own row | Server only |
| credit_ledger | user id, change (+/-), reason, related payment or generation id, time | Each user reads only their own rows | Server only |
| generations | user id, input, output, credits used, status, time | Each user reads only their own rows | Server only |
| billing_events | provider event id, event type, status, time | Admin only | Server only |

- RLS is enabled on every table above.
- Users can never insert or update credit_balances or credit_ledger directly.

## 3. AI calls, credits & spend guardrails

1. Server-side proxy: the browser calls your server function. The server function holds the provider key and calls the AI provider.
2. The server checks the user is signed in before doing anything.
3. Atomic deduction: the server deducts credits in one database step that only succeeds if the balance is enough. Two requests at the same moment cannot both spend the same last credit.
4. If the AI provider returns an error, the deducted credits are refunded and recorded in credit_ledger.
5. Per-user rate limit: at most [N] generations per minute per user. Return a clear "slow down" message.
6. Per-request limits: cap input length and maximum output tokens so one request cannot cost a large amount.
7. Hard monthly spend cap: set a usage limit or budget in the AI provider dashboard, and stop AI calls in the app when total spend for the month reaches [amount].
8. Buying credits: credits are added only by a verified payment webhook, never by the checkout success page. Store each payment event id and ignore repeats so one payment never adds credits twice.
9. Free signup credits, if any: granted once per account on the server. [Decide whether to limit by verified email.]

## 4. Environment variable boundaries

| Variable | Where it lives |
|---|---|
| Supabase project URL, Supabase anon / publishable key | Frontend (public by design) |
| OPENAI_API_KEY / ANTHROPIC_API_KEY | Server secrets only |
| Payment secret key and webhook signing secret | Server secrets only |
| SUPABASE_SERVICE_ROLE_KEY | Server secrets only |

- Never paste secret values into the AI chat. Refer to secrets by name.

## 5. Out of scope for v1

- [Features you are deliberately not building yet]

## 6. Abuse cases to design against

- A user edits the request to say they have more credits.
- A user sends many requests at once to spend the same credits twice.
- A signed-out visitor calls the AI endpoint directly.
- Someone finds the provider key and uses it outside your app.

## 7. Pre-launch smoke tests (acceptance checks)

- [ ] The live site's JavaScript and network responses contain no sk-, sk-proj-, sk-ant-, or service_role value.
- [ ] A signed-out request to the AI endpoint is refused.
- [ ] A user with 0 credits cannot generate.
- [ ] Sending 10 generate requests at the same moment with credits for only 2 results in exactly 2 generations.
- [ ] Going over the per-minute limit returns a "slow down" message.
- [ ] A failed AI call refunds the credits.
- [ ] Credits appear only after the payment webhook arrives, and resending the same webhook does not add credits twice.
- [ ] A user cannot change their own credit balance through the API.
- [ ] A spending limit is set in the AI provider dashboard.
```

---

Need a version tailored to your own stack? The free generator at [spec.kalvark.com](https://spec.kalvark.com/?lang=en) writes a `SPEC.md`, a Supabase RLS draft, and a pitfall list. No login required.
For 55 checks, one prompt, get the [VibeSpec Pre-Launch Security & Billing Fix Kit](https://spec.kalvark.com/?lang=en#kit) (US$9 one-time): paste one master prompt into your AI coding tool and get a read-only audit report that marks every check PASS, FAIL, N/A or NEEDS REVIEW, with evidence and fixes.
