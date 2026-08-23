# Gift List

A private, shared list of gift ideas for the children — for two parents, on two phones, with the option to keep an idea to yourself.

Live at: `https://sophiecee.github.io/<repo-name>/`

Shares one Supabase project with Skill Chronicle and the developmental journal. Its tables all start `gift_`, so nothing collides.

---

## What it does

Add an idea, say who it's for and what it's for, and tick it off when you've bought it. Both phones see the same list in real time.

Each idea can record:

- What it is, and free-text notes (size, colour, why they'd like it)
- Who it's for, and which occasion
- Price, and where to buy it
- A link
- Up to three photos
- Whether it's been bought — and once bought, when

Running totals at the top show how much you've spent and how much is still planned.

---

## Secret ideas

Tap the eye icon in the editor to hide an idea from your partner. This is the one place these apps distinguish between the two of you: everywhere else you have identical access.

A secret idea is invisible to the other parent **at the database level**, not just hidden in the interface. They couldn't see it by querying the API directly. Only the person who created it can see or edit it.

Useful for a present for each other, or anything you don't want spoiled.

---

## Two phones

The thing that breaks shared apps is state that quietly lives on one device. Here, **the children list and the occasion list live in the database from the start** — add "Grandma" or "Easter" on one phone and it appears on the other. Neither list has a device-local home, so the two phones can't drift apart.

The local cache is a mirror, never a source. On a successful load it's replaced wholesale by the database copy, so a stale phone can't promote its old copy to truth.

**Marking something bought** is safe to do twice — if you're both in a shop and both tick it, nothing breaks. Un-ticking only ever happens from a deliberate tap with a confirmation, so an old device syncing late can never silently un-buy something.

---

## Offline

Every change saves to the phone first and queues for the database. A banner shows how many are waiting; Settings has a Retry now button. Nothing is dropped silently — a rejected write stays in the queue and the red error panel says why.

Photos need a connection, as they're too big to hold in the queue. Everything else works offline.

A completely cold start needs a connection, because React and Tailwind load from a CDN. Once loaded, it works offline.

---

## Signing in

Same account as your other apps — same Supabase project, same email and password. There's nothing separate to set up.

If a password reset says **"email rate limit exceeded"**, that's the free tier capping outgoing emails, not a problem with the account. It clears within the hour. You can skip it entirely by setting a new password directly: Supabase dashboard → Authentication → Users → your account → three-dot menu.

**Autofill warning.** All three apps sit on `sophiecee.github.io`, so Google Password Manager may offer your GitHub password here. It looks plausible and is wrong. When you save the right one, check it's stored against the full address including the repo name, not just `sophiecee.github.io`.

---

## Database

Three tables, all with Row Level Security on, all requiring a parent role.

- **gift_children** — who gifts are for. Shared, in the database.
- **gift_occasions** — birthday, Christmas, and so on. Shared, in the database.
- **gift_ideas** — the ideas themselves, including `is_secret`, `is_bought`, and `created_by`.

Plus a private storage bucket, `gift-photos`.

The read policy on `gift_ideas` is the interesting one:

```sql
using (is_parent() and (not is_secret or created_by = auth.uid()))
```

That's what makes secrets real rather than cosmetic. `is_parent()` is the same helper Skill Chronicle uses.

Note that any parent-role account in this project can see the non-secret lists. That's just the two of you at present, but worth knowing if you ever add another parent account for something else.

---

## Backups

The free tier has **no automated backups**. Losing this would be annoying rather than serious, but if a list matters — the run-up to Christmas, say — take a moment to note the ideas somewhere else, or export the table as CSV from the Supabase dashboard (Table Editor → gift_ideas → Export).

Free projects also pause after 7 days of no activity. Resumable from the dashboard, not lost.

---

## Working on this from a phone

- One file, `index.html`, no build step. To update: delete the old file in GitHub and upload the new one.
- **All these apps produce a file called `index.html`.** Rename each download as soon as it lands, or you'll upload the wrong app to the wrong repo — check the browser tab title to confirm which is which.
- **After uploading, add `?v=2` to the address.** GitHub's CDN caches hard and will otherwise serve the old page for several minutes, which looks exactly like an upload failing.
- The Supabase SQL editor on mobile adds a stray closing bracket to pasted SQL. End every block with `select (1)` on its own line to absorb it. Run one block at a time.
- If the app breaks, a red panel appears at the bottom with the exact failure. That's the thing worth screenshotting.

---

## Stack

Single-file HTML. React 18 and Tailwind via CDN, Babel standalone compiling in the browser, Supabase for database, auth and storage, GitHub Pages for hosting. The icon is embedded in the file, so there's nothing else to upload and "Add to Home Screen" works.

The repo is public, which GitHub Pages requires on the free tier. That's fine — it holds code, not data, and no secrets. The Supabase key in the file is the publishable one, which is designed to be public; everything protecting the data is in the policies.
