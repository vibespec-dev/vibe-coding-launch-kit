# Template 03 · Paid Directory / Job Board

## Who this is for

You are building a directory or job board where people pay once to publish a listing, visitors browse listings for free, and you approve or remove listings as the admin. This spec stops listings going live without payment, and stops spam or other users editing or taking over someone else's listing.

## Prompt to paste before building

```text
Read SPEC.md below before writing any code. Build listings, payments, and moderation exactly as it describes.
Rules you must not break:
- A listing becomes public only after a verified payment webhook marks it paid and, if moderation is on, an admin approves it.
- Only the listing owner can edit their listing, and only an admin can change its status, featured flag, or payment state.
- Enable RLS on every table and write the policies described below.
- Never put payment secret keys, webhook secrets, or SUPABASE_SERVICE_ROLE_KEY in frontend code or any VITE_ / NEXT_PUBLIC_ variable.
When done, list each acceptance check in section 7 and say how I can test it.
```

## Full `SPEC.md`

```markdown
# SPEC.md — [Your app name]

- Coding tool: [Lovable / Bolt / Cursor / Replit]
- Auth & database: Supabase
- Payments: [Stripe / Polar / Lemon Squeezy] one-time checkout
- Listing price: [price] for [duration, e.g. 30 days]
- Moderation: [admin approves before publishing / publish automatically after payment]

## 1. Roles & permissions

| Role | Can do | Cannot do |
|---|---|---|
| Visitor (signed out) | Browse and search published listings | See draft, unpaid, pending, or rejected listings; submit without the rules below |
| Listing owner (signed in) | Create a draft, pay, edit own listing, see own listing status | Publish without payment, edit others' listings, change status, featured, or paid fields |
| Admin | Approve, reject, unpublish, feature, and refund listings from a server-protected admin area | Be created by signing up |

## 2. Data tables & RLS rules (plain English)

| Table | Stores | Who can read | Who can write |
|---|---|---|---|
| profiles | user id, email, display name, role | Each user reads only their own row | Each user edits only display name; role is server-only |
| listings | owner id, title, description, link, category, status, is_featured, paid_until, created time | Anyone reads listings with status = published and paid_until in the future; owners also read their own listings in any status; admin reads all | Owners create drafts for themselves and edit only their own listing's content fields; status, is_featured, and paid_until are server or admin only |
| listing_payments | listing id, owner id, provider payment id, amount, status, time | Owner reads own rows; admin reads all | Server (webhook) only |
| billing_events | provider event id, event type, status, time | Admin only | Server (webhook) only |
| reports | listing id, reporter email, reason, time | Admin only | Anyone can submit a report through a rate-limited server function |

- Listing status values: draft, pending_payment, pending_review, published, rejected, expired.
- RLS is enabled on every table above.
- Owners cannot change owner id, status, is_featured, or paid_until, even on their own listing.

## 3. Payment & publishing guardrails

1. The owner creates a draft. The server creates the checkout and sets the price from its own list.
2. The checkout stores the listing id and owner id.
3. The success page shows "Payment received, your listing is being processed" and reads the listing status from the server. It never publishes the listing itself.
4. The webhook verifies the provider signature against the raw request body, stores the event id, and ignores repeated events.
5. On confirmed payment, the server sets paid_until and moves the listing to pending_review (or published, if moderation is off).
6. A refund or chargeback unpublishes the listing.
7. Expired listings (paid_until in the past) disappear from public pages automatically.

## 4. Spam & abuse guardrails

- Limit listing creation and report submissions per user and per IP address.
- Sanitize listing text and allow only http/https links.
- Admin pages and admin actions check the admin role on the server.

## 5. Environment variable boundaries

| Variable | Where it lives |
|---|---|
| Supabase project URL, Supabase anon / publishable key | Frontend (public by design) |
| Payment secret key and webhook signing secret | Server secrets only |
| SUPABASE_SERVICE_ROLE_KEY | Server secrets only |

- Never paste secret values into the AI chat. Refer to secrets by name.

## 6. Out of scope for v1

- [Features you are deliberately not building yet]

## 7. Pre-launch smoke tests (acceptance checks)

- [ ] Signed out, requesting listings returns only published, unexpired listings.
- [ ] A signed-in owner cannot read another owner's draft or unpaid listing.
- [ ] An owner cannot set their own listing to published, featured, or paid through the API.
- [ ] An owner cannot edit another owner's listing.
- [ ] Opening the success URL without paying does not publish a listing.
- [ ] A sandbox payment moves the listing to pending_review or published only after the webhook arrives.
- [ ] Resending the same webhook does not extend paid_until twice.
- [ ] A non-admin calling an admin action is refused.
- [ ] The live site's JavaScript contains no secret key, webhook secret, or service_role value.
```

---

Need a version tailored to your own stack? The free generator at [spec.kalvark.com](https://spec.kalvark.com/?lang=en) writes a `SPEC.md`, a Supabase RLS draft, and a pitfall list. No login required.
For 55 checks, one prompt, get the [VibeSpec Pre-Launch Security & Billing Fix Kit](https://spec.kalvark.com/?lang=en#kit) (US$9 one-time): paste one master prompt into your AI coding tool and get a read-only audit report that marks every check PASS, FAIL, N/A or NEEDS REVIEW, with evidence and fixes.
