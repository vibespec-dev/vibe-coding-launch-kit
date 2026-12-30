# 06 · Leo's EnrichLead: "maxed out usage on api keys, people bypassing the subscription"

## What happened

In March 2025, Leo, a non-technical founder, built the sales-lead SaaS EnrichLead with Cursor and shared the build in public on X. On 17 March 2025 he posted:

> guys, i'm under attack
>
> ever since I started to share how I built my SaaS using Cursor
>
> random thing are happening, maxed out usage on api keys, people bypassing the subscription, creating random shit on db

Indie Hackers reported that the app's API keys existed in its codebase where users could easily access them, and quoted another user saying the paywall could be bypassed with "two lines of CSS" and the browser's option to hide elements.

## Why AI tools write this by default

- **Keys where users can reach them.** If the AI calls a paid API straight from the frontend, or hardcodes the key, every visitor can find it and use it on your account.
- **A paywall that only hides things.** Hiding the paid content or button with styling, or checking the plan only in the browser, stops nobody who opens developer tools or calls the server directly.
- **Writes nobody restricted.** If the database accepts inserts from anyone, strangers can add junk rows.

## How to prevent it in 5 minutes

1. Search the JavaScript your live site sends to browsers for API keys. Anything secret found there must be moved to the server and rotated.
2. As a free or signed-out user, try to use a paid feature by calling it directly, not by clicking the button. It should be refused by the server.
3. Check that the plan or subscription status is stored where the user cannot edit it, and is only changed by your payment webhook.
4. Check that your database rules don't let anonymous visitors insert or edit rows in tables they don't own.
5. Set spending limits on every paid API.

Spec that covers these rules: [Paid SaaS subscription](../templates/01-paid-saas-subscription.md).

## Original source / credit

- Leo on X, 17 March 2025: [original post](https://x.com/leojrr/status/1901560276488511759) (posted as @leojr94_; the account is now @leojrr).
- Background: Indie Hackers, [Vibe coding has a security problem](https://www.indiehackers.com/post/vLxyPTrTlZVwDo76oqvr) by Channing Allen, 19 March 2025.

---

[← Previous incident](05-reddit-63-vibe-coding-failures.md) · [Back to the README](../README.md) · [Next incident →](07-reddit-frontend-api-key-surprise-bill.md)

Want a `SPEC.md` with the access rules for your own app already written out? The free generator at [spec.kalvark.com](https://spec.kalvark.com/?lang=en) needs no login. For 55 checks, one prompt, see the [US$9 Fix Kit](https://spec.kalvark.com/?lang=en#kit): paste one master prompt into your AI coding tool and get a read-only audit report that marks every check PASS, FAIL, N/A or NEEDS REVIEW, with evidence and fixes.
