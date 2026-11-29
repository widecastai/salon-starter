# Salon booking app (class starter)

A booking app for a nail, spa or beauty salon that **you** own: a calendar, services, staff and customers,
running on Cloudflare at your own public link. You change it with an AI agent (Codex or the one you use).

> **Demo — bookings are not real.** Use test data only: no real names, emails or phone numbers.

## Get your own copy (about 10 minutes)

**Do this first, or your real email goes public with your code:**
GitHub → your photo → **Settings** → **Emails** → tick **Keep my email addresses private**.

Then press the button:

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/widecastai/salon-starter)

On the Cloudflare page:
1. Sign in to Cloudflare (under 18: a parent makes the account and signs in) and connect your GitHub.
2. Keep the names it suggests (or type your salon's name in lowercase-with-dashes).
3. **OWNER_PASSWORD**: make up a new password (8 or more characters) for the salon owner. Not a password
   you use anywhere else.
4. Press **Create and deploy**. Cloudflare copies this project into your GitHub, makes your database and
   publishes the app.

You see it worked when your link (`https://<name>.<your-subdomain>.workers.dev`) opens on your phone, shows
the black **Demo — bookings are not real** bar and the owner sign-in, and your password opens the dashboard.

From then on, every change saved to the `main` branch of your GitHub copy is published by Cloudflare in
about a minute.

## What is inside

| Part | Where |
|---|---|
| Salon name and about sentence | `src/salon.json` |
| Pages (owner dashboard, calendar, services…) | `src/client/` |
| Server and owner login | `src/server/` |
| Database tables and test data | `migrations/` (any change = a new numbered file) |
| Rules for the AI agent | `AGENTS.md` |
| Class skills | `.agents/skills/`: `$spec-writer`, `$design-picker`, `$ux-review`, `$qa-check`, `$ship`, `$skill-maker` |

## Run it on your laptop (optional)
Needs Node.js 22.6 or newer. Copy `.dev.vars.example` to `.dev.vars` and set your own password, then:
`npx -y pnpm@9 install`, `npx -y pnpm@9 dev` → http://localhost:8787 . Tests: `npx -y pnpm@9 test`.
(Your AI agent can run these for you.)

## Credits and licences
- Based on **[OpenSalon](https://github.com/clawnify/OpenSalon)** by Clawnify, MIT licence (`LICENSE`).
- `design-picker` and `skill-maker` are adapted from **[anthropics/skills](https://github.com/anthropics/skills)**
  (`frontend-design`, `skill-creator`), Apache-2.0 (licence files inside each skill folder).
- Full list: `SOURCES.md`.
