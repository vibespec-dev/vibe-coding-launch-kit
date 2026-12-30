# Template 04 · Client Portal & Paid Booking

## Who this is for

You run a service (coaching, design, consulting, a studio) and want a portal where each client signs in, sees their own files and messages, and books and pays for sessions. If you manage several businesses or teams in one app, each one is a separate workspace. This spec stops Client A from opening Client B's files, and stops bookings being confirmed before payment.

## Prompt to paste before building

```text
Read SPEC.md below before writing any code. Build the portal, files, and bookings exactly as it describes.
Rules you must not break:
- Every table and every stored file belongs to one client (and one workspace). Access rules must check that ownership on every read and write.
- Private files are stored in a private bucket and opened only through short-lived signed links created by the server after checking ownership.
- A booking is confirmed only after a verified payment webhook.
- Never put payment secret keys, webhook secrets, or SUPABASE_SERVICE_ROLE_KEY in frontend code or any VITE_ / NEXT_PUBLIC_ variable.
When done, list each acceptance check in section 7 and say how I can test it.
```

## Full `SPEC.md`

```markdown
# SPEC.md — [Your app name]

- Coding tool: [Lovable / Bolt / Cursor / Replit]
- Auth, database & file storage: Supabase
- Payments: [Stripe / Polar / Lemon Squeezy] checkout for bookings
- Workspaces: [single business / multiple businesses, each with its own clients]
- Booking price: [price per session or deposit]

## 1. Roles & permissions

| Role | Can do | Cannot do |
|---|---|---|
| Visitor (signed out) | View public pages, request an invite or sign up if allowed | See any client data or files |
| Client | See own profile, files, messages, and bookings; book and pay for a session | See or download anything belonging to another client or workspace |
| Staff / workspace owner | See clients, files, and bookings in their own workspace; upload files for a client | See other workspaces |
| Admin | Manage workspaces from a server-protected admin area | Be created by signing up |

## 2. Data tables & RLS rules (plain English)

| Table | Stores | Who can read | Who can write |
|---|---|---|---|
| workspaces | workspace id, name, owner id | Members of that workspace | Workspace owner only |
| workspace_members | workspace id, user id, role (client / staff / owner) | Each user reads their own memberships; staff read members of their workspace | Workspace owner or server only |
| profiles | user id, name, email | Each user reads own row; staff read clients in their workspace | Each user edits own name |
| client_files | file id, workspace id, client id, storage path, file name, uploaded by, time | The client it belongs to, and staff of that workspace | Staff of that workspace upload; clients upload only to their own folder if allowed |
| messages | workspace id, client id, sender id, text, time | The client in that thread, and staff of that workspace | The client or staff in that thread |
| bookings | workspace id, client id, start time, status, payment id | The client who booked, and staff of that workspace | Client creates a pending booking for themselves; status changes are server only |
| billing_events | provider event id, event type, status, time | Admin only | Server (webhook) only |

- RLS is enabled on every table above.
- Membership is checked against workspace_members, not against a workspace id sent by the browser.
- Booking status values: pending_payment, confirmed, canceled, completed.

## 3. Private files

1. Files live in a private storage bucket. The bucket is never public.
2. File paths include the workspace id and client id, e.g. workspace/[id]/client/[id]/[file].
3. Storage access rules allow a download only if the signed-in user is that client or staff of that workspace.
4. To open a file, the app asks the server, which checks ownership and returns a signed link that expires after [e.g. 5 minutes].
5. Signed links are never stored in the database or sent in public emails.

## 4. Paid booking guardrails

1. The client picks a time. The server creates a booking with status pending_payment and creates the checkout with the price from its own list.
2. The success page shows "Confirming your booking…" and reads the booking status from the server.
3. The webhook verifies the signature against the raw request body, stores the event id, ignores repeats, and sets the booking to confirmed.
4. Pending bookings that are not paid within [e.g. 30 minutes] release the time slot.
5. Two clients cannot confirm the same time slot.
6. Refunds set the booking to canceled.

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

- [ ] Signed in as Client B, opening Client A's file, messages, or bookings by changing the URL or id fails.
- [ ] A signed link to Client A's file stops working after it expires.
- [ ] The storage bucket is private: the plain file URL without a signed link does not open.
- [ ] Staff of workspace 1 cannot see workspace 2's clients.
- [ ] Signed out, requesting client_files, messages, or bookings returns no rows or an error.
- [ ] A booking stays pending_payment until the sandbox payment webhook arrives.
- [ ] Opening the success URL without paying does not confirm a booking.
- [ ] Resending the same webhook does not create a second confirmed booking.
- [ ] The live site's JavaScript contains no secret key, webhook secret, or service_role value.
```

---

Need a version tailored to your own stack? The free generator at [spec.kalvark.com](https://spec.kalvark.com/?lang=en) writes a `SPEC.md`, a Supabase RLS draft, and a pitfall list. No login required.
For 55 checks, one prompt, get the [VibeSpec Pre-Launch Security & Billing Fix Kit](https://spec.kalvark.com/?lang=en#kit) (US$9 one-time): paste one master prompt into your AI coding tool and get a read-only audit report that marks every check PASS, FAIL, N/A or NEEDS REVIEW, with evidence and fixes.
