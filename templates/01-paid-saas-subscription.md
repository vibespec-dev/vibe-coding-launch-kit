# Template 01 · Paid SaaS Subscription

## Who this is for

You are building a SaaS with a free plan and a paid monthly or yearly plan, using Supabase for login and data and Stripe for payments. This spec stops the two most common launch traps: users changing their own plan to Pro, and customers being charged or granted access twice when a webhook is retried.

## Prompt to paste before building

```text
Read SPEC.md below before writing any code. Build login, data, and billing exactly as it describes.
Rules you must not break:
- Never put STRIPE_SECRET_KEY, STRIPE_WEBHOOK_SECRET, or SUPABASE_SERVICE_ROLE_KEY in frontend code or in any VITE_ / NEXT_PUBLIC_ variable.
- Enable RLS on every table and write the policies described below.
- Users must not be able to change their own plan, role, or subscription status.
- Grant paid access only from a verified webhook, never from the checkout success page.
When done, list each acceptance check in section 7 and say how I can test it.
```

## Full `SPEC.md`

```markdown
# SPEC.md — [Your app name]

- Coding tool: [Lovable / Bolt / Cursor / Replit]
- Auth & database: Supabase
- Payments: Stripe Checkout + Stripe webhooks + Stripe Billing Portal
- Plans: Free, [Pro monthly price], [Pro yearly price]

## 1. Roles & permissions

| Role | Can do | Cannot do |
|---|---|---|
| Visitor (signed out) | View landing and pricing pages | Read any user, profile, or subscription data |
| Free user | Use free features, start checkout, open Billing Portal | Use Pro features, change own plan or role |
| Pro user | Use Pro features while subscription is trialing or active | Change own plan or role, see other users' data |
| Admin | Manage users from a server-protected admin area | Be created by signing up |

- Admin status is set only by the owner in the database, never by a value the browser sends.

## 2. Data tables & RLS rules (plain English)

| Table | Stores | Who can read | Who can write |
|---|---|---|---|
| profiles | user id, email, display name, role | Each user reads only their own row | Each user edits only display name on their own row; role is server-only |
| subscriptions | user id, Stripe customer id, Stripe subscription id, status, current_period_end, cancel_at_period_end | Each user reads only their own row | Server (webhook) only |
| billing_events | provider event id, event type, status, received time, processed time | Admin only | Server (webhook) only |
| [your app data table] | [what it stores] | Each user reads only their own rows; Pro-only rows also require an active subscription | Each user creates, edits, deletes only their own rows |

- RLS is enabled on every table above.
- No policy uses "allow all rows".
- Status values: free, trialing, active, past_due, canceled, expired. Do not use a single is_pro true/false field.
- A user has Pro access when status is trialing or active, or when status is canceled and today is before current_period_end.

## 3. Payment & webhook guardrails

1. Checkout: the browser asks the server to start checkout. The server picks the Stripe price from its own list. The browser never sends a price or amount.
2. The server attaches the signed-in user's id to the Checkout Session.
3. Success page: shows "Confirming your payment…" and checks the subscription status on the server until the webhook has updated it. Visiting the success URL without paying grants nothing.
4. Webhook: verifies the Stripe signature against the raw request body using STRIPE_WEBHOOK_SECRET. Reject events with a missing or invalid signature.
5. Idempotency: store every event id in billing_events. If the same event id arrives again, do nothing and return success.
6. Events to handle: checkout.session.completed, customer.subscription.created, customer.subscription.updated, customer.subscription.deleted, invoice.paid, invoice.payment_failed.
7. Before creating a new Checkout Session, check whether the user already has an active subscription, to avoid double subscriptions.
8. Billing Portal: users cancel, change card, and download invoices there. Canceling keeps access until current_period_end.
9. Account deletion: cancel any active Stripe subscription first, then delete or anonymize the user's data.

## 4. Environment variable boundaries

| Variable | Where it lives |
|---|---|
| Supabase project URL, Supabase anon / publishable key | Frontend (public by design) |
| STRIPE_SECRET_KEY | Server secrets only |
| STRIPE_WEBHOOK_SECRET | Server secrets only |
| SUPABASE_SERVICE_ROLE_KEY | Server secrets only |

- Never paste secret values into the AI chat. Refer to secrets by name.

## 5. Rate limits

- Limit checkout creation, login, and password reset attempts per user and per IP address.

## 6. Out of scope for v1

- [Features you are deliberately not building yet]

## 7. Pre-launch smoke tests (acceptance checks)

- [ ] Signed out, requesting profiles or subscriptions with the anon key returns no rows or an error.
- [ ] Signed in as user B, reading or editing user A's profile or subscription fails.
- [ ] A signed-in free user cannot set their own plan or role to Pro through the API.
- [ ] A free user calling a Pro feature directly gets 403.
- [ ] A sandbox test payment switches the user to Pro only after the webhook arrives.
- [ ] Opening the success URL without paying does not grant Pro.
- [ ] Resending the same webhook event from the Stripe dashboard does not create a second subscription record or extend access twice.
- [ ] A webhook with a wrong signature is rejected.
- [ ] Canceling in the Billing Portal keeps Pro until the end of the paid period.
- [ ] The live site's JavaScript contains no sk_live_, whsec_, or service_role value.
```

---

Need a version tailored to your own stack? The free generator at [spec.kalvark.com](https://spec.kalvark.com/?lang=en) writes a `SPEC.md`, a Supabase RLS draft, and a pitfall list. No login required.
For 55 checks, one prompt, get the [VibeSpec Pre-Launch Security & Billing Fix Kit](https://spec.kalvark.com/?lang=en#kit) (US$9 one-time): paste one master prompt into your AI coding tool and get a read-only audit report that marks every check PASS, FAIL, N/A or NEEDS REVIEW, with evidence and fixes.
