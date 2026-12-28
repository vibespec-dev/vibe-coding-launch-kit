# Contributing

Thanks for helping other builders avoid launch-day surprises. Two kinds of contributions are welcome.

## 1. A real launch story

Share a security, billing, data, or cost problem that happened to an AI-built app.

Please include:

- **What happened**, in a few sentences.
- **What caused it**, if known.
- **What fixed it.**
- **A link to the original public post** (X, Reddit, blog, or forum).
- **The author's handle**, so the story is credited to them.

Only submit stories that were shared publicly, or your own story. Don't include anyone's private data, keys, or customer information. Remove real keys, emails, and project URLs from screenshots and quotes.

Open an issue or pull request with the title `Incident: <short description>`.

## 2. A new `SPEC.md` template

Templates for other app types are welcome, for example marketplaces, communities, internal tools, or mobile apps.

Please follow the structure of the existing templates in [`templates/`](templates/):

1. Who this is for
2. Prompt to paste before building
3. Full `SPEC.md` block with roles and permissions, data tables and access rules in plain English, payment guardrails, environment variable boundaries, and pre-launch smoke tests

Write for builders who don't code. Explain each rule in plain English, and keep it defensive: what to specify and how to check it.

## Ground rules

- No affiliate links, referral codes, or promotional posts.
- No invented stories, quotes, or numbers. Every incident needs a source link.
- Keep pull requests focused on one story or one template.

Questions: spec@kalvark.com
