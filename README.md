# Dialed Kitchen

[![CI](https://github.com/saltylvn/dialed-kitchen/actions/workflows/ci.yml/badge.svg)](https://github.com/saltylvn/dialed-kitchen/actions/workflows/ci.yml)
[![CodeQL](https://github.com/saltylvn/dialed-kitchen/actions/workflows/github-code-scanning/codeql/badge.svg)](https://github.com/saltylvn/dialed-kitchen/security/code-scanning)
![TypeScript strict](https://img.shields.io/badge/TypeScript-strict-3178c6)
![Tests: 522](https://img.shields.io/badge/tests-522%20passing-556640)
![Node 24](https://img.shields.io/badge/Node-24.x-5fa04e)
![License: all rights reserved](https://img.shields.io/badge/license-all%20rights%20reserved-5e5d58)

**Plan it, price it, cook it.** An iPhone-first web app (installable PWA) that my household uses every day to shop, compare grocery prices across stores, plan the week's meals and cook from saved recipes. AI reads receipts and recipe photos, behind strict guard rails.

> **Live:** [dialed-kitchen.vercel.app](https://dialed-kitchen.vercel.app) · **Status:** in daily use, all roadmap milestones shipped
>
> **Try it:** open the app and tap **Try the demo**. It's a shared demo kitchen with sample recipes, a planned week and price history, reset daily, with no sign-up needed ([how it works](docs/decisions/0026-demo-account.md)). The app is built for iPhone; on a computer the demo opens at phone width.

![Dialed Kitchen: real screens of the weekly plan with this week's grocery cost, the price book comparing stores, and the recipes, with the engineering highlights: multi-tenant Postgres, application security, production AI, data correctness, testing and delivery](docs/images/dialed-kitchen-overview.png)

## At a glance

| For hiring managers and leaders                                                                                                                                  | For engineers                                                                                                                                    |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| A real product with real users: my household runs its groceries, meal plans and recipes on it every day.                                                         | Next.js 16 Server Components and Server Actions, TypeScript strict, Postgres with row-level security on every exposed table.                     |
| Shipped end to end by one person: product, design, data model, security, AI features and delivery.                                                               | **522 automated tests**, 198 of them against a real Postgres, signing in as different users to try to read or forge each other's data.           |
| Runs at **$0 a month** on free tiers, with cost limits built in (40 AI requests per person per day, at most 25 accounts).                                        | AI that's safe to put in front of users: schema-shaped output, Zod validation, model fallbacks, a human review before anything saves.            |
| Every choice is written down: **58 decision records**, each with the alternatives and trade-offs, and **79 merged pull requests**, each passing CI before merge. | Security in depth: strict nonce CSP, SSRF-safe link fetching, invite-only sign-up decided inside Postgres through a signed, fail-closed webhook. |

## The problem, and the value

**The problem.** Grocery prices for the same thing vary a lot between stores, and the gap is hidden by package sizes (a 5 lb bag at one store, 2 lb at another). Meal planning, the shopping list and what's already in the kitchen usually live in different places, so a household buys things it already has, shops at the wrong store for each item and only sees the week's cost at the register.

**What Dialed Kitchen does about it.**

- **Spend less per trip:** every price is compared per unit (per lb, per fl oz, each) across six local stores, so the cheapest store for each item is obvious, and the list can be split by store with a subtotal for each.
- **Know the cost before shopping:** the week's meal plan turns into a grocery list with an estimated cost, compared against a weekly budget.
- **Buy only what's needed:** the list skips what's already In stock, and a scanned receipt restocks the kitchen and clears the list.
- **Less typing, more data:** one receipt photo records a whole trip's prices, so the price book grows as a side effect of shopping.
- **Cook from what's planned:** recipes come in from a link, a cookbook photo or typing, and feed both the plan and its calories and macros.

**What it shows about how I work.**

- **Product judgement:** a focused tool with an explicit "not doing" list (no public sign-up, no sharing beyond a couple, no sale tracking, iPhone only), each cut recorded in a decision record, such as [0046 no sale tracking](docs/decisions/0046-no-sale-tracking.md) and [0056 iPhone only](docs/decisions/0056-iphone-only.md).
- **Built for the real setting:** designed and tested on an iPhone, in a store, one-handed, in daylight: big tap targets, swipe wheels instead of typing, tested contrast.
- **Risk managed up front:** private data stays private (each partner's food log is hidden even from the other), AI cost is capped, accounts are capped, and the database enforces the rules even if app code has a bug.
- **Operational discipline:** versioned migrations, CI that blocks merging, Dependabot updates tested one at a time, and a live demo anyone can try without signing up.

## For engineers: a five-minute tour

| Look at                                                                                             | What it shows                                                                                                               |
| --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| [`db/migrations/…_households.sql`](db/migrations/20261023000000_households.sql)                     | Multi-tenant data model: row-level security, composite foreign keys, column grants, invite tokens stored only as hashes     |
| [`db/tests/`](db/tests/)                                                                            | 198 tests against real Postgres (PGlite) that sign in as different users and try to read or forge each other's data         |
| [`lib/server/safeFetch.ts`](lib/server/safeFetch.ts)                                                | SSRF-safe fetching of user-supplied links, with the address check inside the socket's own DNS lookup (no DNS rebinding)     |
| [`db/migrations/…_waitlist_and_invites.sql`](db/migrations/20261110000000_waitlist_and_invites.sql) | Invite-only sign-up decided by one Postgres function, asked through a signed, fail-closed webhook before any account exists |
| [`lib/ai/receiptFromImage.ts`](lib/ai/receiptFromImage.ts)                                          | Production AI: a JSON schema for Gemini, Zod validation of every reply, and prompt-injection-aware instructions             |
| [`lib/pricing.ts`](lib/pricing.ts), [`lib/units.ts`](lib/units.ts)                                  | Pure, unit-tested money and unit math: prices compared per gram, millilitre or item, never guessed across kinds             |
| [`docs/decisions/`](docs/decisions/)                                                                | 58 architecture decision records: context, decision, alternatives and consequences                                          |

## What it does

**Grocery** (where the app opens)

- **Meal plan · next 7 days:** the planned week's groceries with an estimated cost against the weekly budget, from your own prices first and AI estimates (marked "~") for anything not priced yet.
- **Price book:** every item, with each store's latest price shown as a chip, cheapest first and marked ✓. Prices are compared **per unit**, so a 5 lb bag and a 2 lb bag compare fairly. Each item also has its best price ever, full history and a trend chart.
- **Scan a receipt:** take up to three photos of a receipt. AI reads each line and matches it to your price book (remembering each store's abbreviations), and you review everything before one tap saves a whole trip's prices. Everything on the receipt then goes In stock and comes off the grocery list.
- **Log a price** with swipe wheels for the store, price and package size, and see "🎉 New best price!" or how far above your best it is.
- **Grocery list** grouped by store section (non-food things sort into Grooming and Cleaning), with where each item is cheapest now (each store's latest price). Switch to **By store** to split the list by the store to buy each thing at, with an estimated subtotal per store. Tick something and it moves **In stock**, the kitchen inventory, with Undo.

**Plan**

- Today and the next six days, today on top, with four spots a day: Breakfast, Lunch, Snacks, Dinner. Each spot offers that meal's recipes, picked by swipe wheel.
- **Calories** and **Macros** per person for each day.
- **Calorie counting:** a **Today** card logs what you actually ate in one tap (**✓ Ate it** remembers your usual portion; **Ate the plan** logs the whole day), with **Quick add** for anything else, against a daily calorie and protein goal. Each person's log and goal are private, even from their partner.
- **This week's groceries:** every ingredient summed across the week and scaled to the servings planned, skipping what's In stock or already listed, with an estimated cost at today's cheapest prices. One tap adds it all to the list.
- **Faster planning:** **Repeat last week** in one tap, plan **leftovers** of a meal for a later day, see which recipes you can make from what's In stock ("4 of 5 in stock"), and compare the week's groceries with a shared **weekly budget**.

**Recipes**

- Grouped by meal, with favorites and "regulars" (recipes you plan often) first.
- Add a recipe from a **website link** (read from the page's schema.org data, no AI), from **photos** of a cookbook or recipe card (read by Gemini), or by typing.
- Cook from your phone with the screen kept awake. Tick ingredients In stock and add what's missing to the list. **Estimate with AI** fills in calories and macros.

**Sharing and access**

- **Partner sharing:** a married couple shares one kitchen through an invite-only household of at most two people, enforced by database constraints.
- **Invite-only sign-up:** anyone can join a waitlist. Only the admin can approve someone, which creates a single-use, email-bound invite code that's stored only as a hash. Accounts are capped at 25. **Try the demo** stays open to everyone.

![Four real screens: the price book comparing stores, an item's prices by store with its trend chart, the weekly plan with today's calories and this week's groceries priced, and recipes grouped by meal](docs/images/dialed-kitchen-screens.png)

## How it was built: AI-assisted engineering

I built Dialed Kitchen with **Claude Code** as an AI pair programmer. I owned the product and the engineering decisions:

- the features and how each screen should work, tested on my own iPhone in the store;
- the architecture, data model and security model, each written up as a [decision record](docs/decisions/) with the alternatives considered (58 so far);
- reviewing every change and checking it in the browser at phone size against the live database;
- a professional delivery pipeline: a branch and pull request per change (79 merged), CI that blocks merging until a security audit, formatting, lint, type check, tests and a production build all pass, versioned database migrations, and Dependabot updates tested one at a time.

## Architecture

| Layer             | Choice                                                                                       | Why                                                                                             |
| ----------------- | -------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| UI and server     | Next.js 16 (App Router), React 19 Server Components and Server Actions, TypeScript (strict)  | One codebase; data access and secrets stay on the server, and little JavaScript ships to phones |
| Styling           | Tailwind CSS v4 with named design tokens                                                     | One source of truth for colors; text contrast is checked by a test                              |
| Database and auth | Neon: Postgres, row-level security, the Data API, Neon Auth (Google sign-in)                 | Real relational data; the database itself enforces who can see what                             |
| AI                | Google Gemini (server-side only), structured JSON output, model fallback chain               | Reads receipts and recipe photos and estimates nutrition, on the free tier                      |
| Validation        | Zod at every trust boundary: forms, URL parameters, fetched pages, AI replies, database rows | Types aren't validation                                                                         |
| Hosting and CI    | Vercel (Node 24), GitHub Actions, CodeQL, Dependabot                                         | Every push is checked; every merge to `main` deploys                                            |

```mermaid
flowchart LR
  phone["iPhone PWA<br/>Server Components"] --> action["Server Action / page<br/>Zod + sign-in check"]
  action --> dal["Data access layer<br/>server-only, user's own token"]
  dal --> pg[("Neon Postgres<br/>row-level security")]
  action --> ai["lib/server/gemini.ts<br/>daily limit, Zod on replies"]
  action --> fetch["safeFetch<br/>SSRF-safe link import"]
  auth["Neon Auth<br/>Google sign-in"] -- "signed webhook<br/>before any account" --> gate["private.check_signup<br/>invite + 25-account cap"]
  gate --> pg
```

**Request flow, with a check at each layer:** UI → Server Action (Zod validation and sign-in check) → server-only data access (the user's own session, never a service key) → **Postgres row-level security**, the final guard even if app code has a bug.

### Data model

```
households ──< household_members             household_invites (partner, hashed, single-use)
    │
    ├──< stores (fixed six) ──< item_prices >── items ──< grocery_list_items
    │                                             │  └──< receipt_aliases (per store)
    ├──< pantry_items (In stock)                  ├──< price_estimates (AI, marked "~")
    └──< recipes ──< recipe_ingredients ──────────┘
            └──< meal_plan_entries ──< food_log (per person, private)

waitlist ──< signup_invites (hashed codes, email-bound, single-use, 7 days)     private.admins
ai_requests (per-person daily AI limit)     nutrition_goals (per person, private)
```

Every household table carries `household_id` with row-level security, and composite foreign keys (`(id, household_id)`) stop rows from pointing at another household's data. Unit price and best price are **computed from history**, never stored, so they can't go stale. The week's shopping list and its cost come from **one SQL function**, so the Plan card and the list always agree.

## Security

- **Row-level security on every table the app can reach** (all 19 in the public schema), column-level grants (the app can't set `household_id`), and 60+ `check` constraints for invariants.
- **Invite-only accounts decided in Postgres:** before the sign-in service creates any account it calls a signed webhook (Ed25519, replay-protected), which asks one database function; that refuses any new account without a redeemed invite code for that email, and keeps the 25-account cap. If the webhook can't be reached, the sign-up is refused. The webhook's database login can run two functions and read nothing ([0049](docs/decisions/0049-move-to-neon.md)). Codes have 80 bits of randomness and are stored as SHA-256 hashes.
- **Strict Content Security Policy** with a per-request nonce (no inline scripts or styles in production), plus HSTS, nosniff, COOP, frame blocking and a tight Permissions-Policy.
- **Server-side auth only:** no database client in the browser; HttpOnly, SameSite, Secure cookies; Google sign-in starts from a POST with an Origin check (CSRF).
- **SSRF-safe link import:** https on port 443 only, every resolved address checked inside the connection's own DNS lookup (closing DNS rebinding), and redirects re-checked at each hop, with time, size and type limits.
- **AI guard rails:** keys only on the server; every reply validated and range-checked; prompts treat text inside photos as data; a 40-a-day per-person limit counted atomically in Postgres; photos shrunk in the browser (stripping GPS data) and never stored.
- **Code and supply chain:** CodeQL on every push, secret scanning with push protection, a production dependency audit in CI, GitHub Actions pinned to commit SHAs, and Dependabot with written hold-back rules ([0024](docs/decisions/0024-dependency-updates.md)).

## AI features

| Feature            | How                                                                                                                                                      |
| ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Receipt scanning   | Up to 3 photos; Gemini returns each line as schema-shaped JSON; lines are validated, matched to the price book, and reviewed by the person before saving |
| Recipe from photos | Up to 3 photos, resized on the phone; the validated answer fills an editable form; nothing saves on its own                                              |
| Nutrition estimate | Per-serving calories and macros from the ingredients; any impossible value rejects the whole estimate                                                    |
| Price estimates    | One request estimates the missing prices in the week's groceries; shown with "~" and never mixed up with prices you logged                               |
| Reliability        | A chain of free models: overloaded or slow models fall through to the next, a bad key stops at once, with per-model timeouts and a total time budget     |
| Cost control       | A shared 40-a-day limit per person, counted in Postgres                                                                                                  |

## Quality

- **522 automated tests** (Vitest), plus 6 opt-in network checks against the real internet and Gemini. **198 run against real Postgres** (PGlite, Postgres compiled to WebAssembly) with all 27 migrations applied, testing row-level security as real users: partners share, strangers see nothing, nobody can forge or move rows, and no account appears without an invite.
- **CI on every pull request:** production security audit, Prettier, ESLint, TypeScript type check, all tests, and a production build.
- **Accessibility:** WCAG AA text contrast enforced by a test that reads the CSS, 48px tap targets, 17px+ body text, labels on every control, and meaning never shown by color alone.
- **58 [architecture decision records](docs/decisions/).**

## Design

- **Built for daylight, one-handed, in a store:** always light mode, every text color at 4.5:1 contrast or better (checked by [`lib/contrast.test.ts`](lib/contrast.test.ts)), the most-used tab in the middle, and big targets.
- **A clean, bright look**: near-black type on white, hairline borders, violet pill buttons, green for the best price, Inter for everything readable and DM Mono for small labels ([0050](docs/decisions/0050-monochrome-redesign.md), [0055](docs/decisions/0055-violet-and-green.md); guide in [docs/brand.md](docs/brand.md)).
- **Choosing by swipe wheel:** stores, prices, package sizes, meals and servings are picked on iPhone-style wheels, never typed.
- **App icon:** a minimal one-line shopping cart in the accent color ([0047](docs/decisions/0047-minimal-cart-app-icon.md)).

## Running locally

Requires Node.js 24, a free Neon project with Neon Auth and the Data API switched on, and the Neon CLI (`npm i -g neon`).

```bash
cp .env.example .env.local   # fill in the Neon values (and optionally a Gemini key)
npm install
neon link                    # connect this folder to your Neon project
npm run db:migrate           # applies the migrations in db/migrations
npm run db:gate-password     # gives the sign-up webhook its own database login
npm run dev                  # http://localhost:3000
npm test                     # unit and database tests
npm run lint && npm run typecheck && npm run build
```

## Project structure

```
app/                 routes only: pages, layouts, loading and error states (no business logic, no SQL)
features/<feature>/  components, actions.ts (writes), queries.ts (reads), schema.ts (Zod) per feature
components/ui/       shared UI: buttons, cards, sheets, swipe wheels, the wordmark
lib/                 pure, unit-tested logic: pricing, units, plan rules, contrast
lib/server/          server-only infrastructure: database client, auth, env, Gemini, safeFetch
db/migrations/       versioned SQL: tables, indexes, RLS policies, functions
db/tests/            database tests on PGlite, run as real signed-in users
docs/decisions/      architecture decision records
```

## Roadmap

- [x] 0. Project setup, design tokens, CI, first deploy
- [x] 1. Google sign-in and app layout (Plan · Grocery · Recipes tabs, opening on Grocery)
- [x] 1b. Partner sharing: invite-only, for a married couple
- [x] 2. Stores, items, prices: unit price, best price, history
- [x] 3. Grocery list and shopping mode
- [x] 4. Recipes entered by hand
- [x] 4b. In stock: kitchen inventory synced with recipes and the list
- [x] 5. Recipe import from a website
- [x] 6. Recipe import from a photo
- [x] 7. Weekly meal planner
- [x] 7b. Calories and macros per day on the plan
- [x] 7c. Calorie counting: a private food log per person, logged from the plan, with daily goals
- [x] 8. Meal plan → grocery list with estimated cost
- [x] 8b. Recipes sorted by meal (the Plan picker offers only that meal)
- [x] 9. Price trends, cheapest store, app icon, food emojis
- [x] 10. Receipt scanning, the store-comparison price book, invite-only sign-up with a waitlist
- [x] 11. Redesign: monochrome look, calorie counting, smarter shopping (cheapest now, By store, receipts restock)
- [x] 12. Faster planning (repeat last week, leftovers, budget), violet and green look, iPhone only, the week's cost on Grocery with AI price estimates

## Reporting a vulnerability

See [SECURITY.md](SECURITY.md).

## License

Copyright © 2026 Tyler Clark. All rights reserved. The code is public to be read and evaluated; see [LICENSE](LICENSE).
