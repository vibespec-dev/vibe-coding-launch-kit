# Template 05 · Digital Product One-Time Checkout + Waitlist

## Who this is for

You sell a digital product (template pack, ebook, prompt library, course files) with a one-time payment through Polar, Stripe, or another merchant of record, and you collect a waitlist before or alongside launch. This spec stops people downloading the files from a direct link without paying, and stops bots flooding your waitlist.

## Prompt to paste before building

```text
Read SPEC.md below before writing any code. Build checkout, downloads, and the waitlist exactly as it describes.
Rules you must not break:
- Product files live in private storage. A download link is created by the server only for a buyer with a confirmed purchase, and it expires.
- A purchase is confirmed only by a verified payment webhook, never by the checkout success page.
- The waitlist form is rate-limited, and the list of emails is never readable from the browser.
- Never put payment secret keys, webhook secrets, or SUPABASE_SERVICE_ROLE_KEY in frontend code or any VITE_ / NEXT_PUBLIC_ variable.
When done, list each acceptance check in section 7 and say how I can test it.
```

## Full `SPEC.md`

```markdown
# SPEC.md — [Your product name]

- Coding tool: [Lovable / Bolt / Cursor / Replit]
- Database & file storage: Supabase
- Payments: [Polar / Stripe / Lemon Squeezy] one-time checkout
- Price: [price]
- Delivery: [download page after purchase / download link by email]
- Buyer accounts: [no account, email only / account required]

## 1. Roles & permissions

| Role | Can do | Cannot do |
|---|---|---|
| Visitor | View the product page, join the waitlist, start checkout | Download product files, read the waitlist or orders |
| Buyer | Download the product they bought, within the download rules | Download products they did not buy, see other buyers' orders |
| Admin | See orders and waitlist signups, re-send download links, handle refunds | Be created by signing up |

## 2. Data tables & RLS rules (plain English)

| Table | Stores | Who can read | Who can write |
|---|---|---|---|
| products | product id, name, price, private file path, active flag | Anyone reads name and price of active products; file path is server-only | Admin only |
| orders | order id, product id, buyer email, provider order id, status, download count, time | Buyer reads own order only if signed in; admin reads all | Server (webhook) only |
| download_tokens | token, order id, expires at, used count | Nobody from the browser | Server only |
| waitlist_signups | email, source, confirmed flag, time | Admin only | Server function only (the form never writes to the table directly) |
| billing_events | provider event id, event type, status, time | Admin only | Server (webhook) only |

- Order status values: pending, paid, refunded.
- RLS is enabled on every table above.

## 3. Checkout & download guardrails

1. The browser starts checkout through the server. The server picks the product and price from its own list.
2. The success page shows "Confirming your payment…" and waits until the order is marked paid. It never shows a download link based only on the URL.
3. The webhook verifies the provider signature against the raw request body, stores the event id, and ignores repeated events.
4. On confirmed payment, the server marks the order paid and creates a download token.
5. Download: the server checks the token or the signed-in buyer, checks the order is paid and not refunded, then returns a signed link to the private file that expires after [e.g. 10 minutes].
6. Limit downloads to [e.g. 5] per order.
7. A refund marks the order refunded and disables its download tokens.
8. If you use Polar or another merchant of record, they handle sales tax; still verify their webhook signatures the same way.

## 4. Waitlist guardrails

- The form sends signups to a server function, not straight to the table.
- Limit signups per IP address, e.g. [5] per hour.
- Add a bot check (for example Cloudflare Turnstile or a hidden honeypot field).
- Use double opt-in if you will email the list.
- Show the same "Thanks, check your email" message whether or not the email was already on the list, so nobody can test which emails are signed up.
- Nobody can read, export, or delete waitlist emails from the browser.

## 5. Environment variable boundaries

| Variable | Where it lives |
|---|---|
| Supabase project URL, Supabase anon / publishable key | Frontend (public by design) |
| Payment access token / secret key and webhook signing secret | Server secrets only |
| SUPABASE_SERVICE_ROLE_KEY | Server secrets only |
| Email provider API key | Server secrets only |

- Never paste secret values into the AI chat. Refer to secrets by name.

## 6. Out of scope for v1

- [Features you are deliberately not building yet]

## 7. Pre-launch smoke tests (acceptance checks)

- [ ] The product file's plain storage URL does not open without a signed link.
- [ ] Opening the success URL without paying shows no download link.
- [ ] A sandbox purchase shows the download only after the webhook arrives.
- [ ] A download link stops working after it expires, and after the download limit.
- [ ] A refunded order can no longer download.
- [ ] Resending the same webhook does not create a second order.
- [ ] Signed out, requesting orders, download_tokens, or waitlist_signups returns no rows or an error.
- [ ] Submitting the waitlist form many times quickly gets rate-limited.
- [ ] The live site's JavaScript contains no secret key, webhook secret, or service_role value.
```

---

Need a version tailored to your own stack? The free generator at [spec.kalvark.com](https://spec.kalvark.com/?lang=en) writes a `SPEC.md`, a Supabase RLS draft, and a pitfall list. No login required.
For 55 checks, one prompt, get the [VibeSpec Pre-Launch Security & Billing Fix Kit](https://spec.kalvark.com/?lang=en#kit) (US$9 one-time): paste one master prompt into your AI coding tool and get a read-only audit report that marks every check PASS, FAIL, N/A or NEEDS REVIEW, with evidence and fixes.
