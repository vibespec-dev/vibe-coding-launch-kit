# 07 · A recipe generator, a surprise AI bill, and a key in the frontend

## What happened

A builder on r/vibecoding shared a side project, a recipe generator, with friends, then got a surprise bill from the AI provider:

> Turned out my key was sitting right there in the JavaScript that loads in the browser, and someone had found it and used it for their own stuff. I had no idea that was even possible because the app "worked fine".

Their fix was to move the call to a small server function so the key never leaves the backend, and to set a spending limit on the provider dashboard. They added: "Don't assume it set it up safely, mine didn't, and I didn't know enough to ask."

## Why AI tools write this by default

Calling the AI provider directly from the browser is the shortest way to make a feature work, and it does work. But anything the browser uses, it also downloads. Minifying the code doesn't hide a key. Any variable starting with `VITE_` or `NEXT_PUBLIC_` is meant to be public and is included in the browser code.

## How to prevent it in 5 minutes

1. Open your live app, open DevTools, and search the loaded JavaScript and network responses for `sk-`, `sk-ant-`, and `sk-proj-`.
2. If a key is there, treat it as exposed: create a new key, put it only in server-side secrets, and delete the old one.
3. Ask your AI tool: *"Move every call to a paid API into a server function. The browser must never receive the API key."*
4. Require sign-in on that server function, and limit how many requests each user can make.
5. Set a spending limit or budget alert with the AI provider.

Spec for this setup: [AI wrapper with credits](../templates/02-ai-wrapper-credits.md).

## Original source / credit

- r/vibecoding, [PSA from someone who learned the hard way: check if your API key is in your frontend](https://www.reddit.com/r/vibecoding/comments/1y9iruw/psa_from_someone_who_learned_the_hard_way_check/).

---

[← Previous incident](06-leo-enrichlead-under-attack.md) · [Back to the README](../README.md)

Want a `SPEC.md` with the access rules for your own app already written out? The free generator at [spec.kalvark.com](https://spec.kalvark.com/?lang=en) needs no login. For 55 checks, one prompt, see the [US$9 Fix Kit](https://spec.kalvark.com/?lang=en#kit): paste one master prompt into your AI coding tool and get a read-only audit report that marks every check PASS, FAIL, N/A or NEEDS REVIEW, with evidence and fixes.
