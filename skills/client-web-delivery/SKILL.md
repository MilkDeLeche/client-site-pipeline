---
name: client-web-delivery
description: A safe, repeatable workflow for delivering a client website end-to-end — intake (starting from a PRD, or drafting one from a seed link to the client's current site), an architecture plan, build, the "what we need from the client" setup-list, the pre-launch gate, deploy, and a final client handoff. Use when starting or finishing a client website project, when the user asks "what do I need from the client", wants a client setup / onboarding list or handoff document, wants to choose hosting, database, auth, or storage, wants to hand a project off, wants a pitch kit to sell a near-final pitch (a plan poster with a working QR, a contract-questions sheet, a deliverables folder), or wants a professional / safe / repeatable workflow for shipping client sites. Produces a per-project setup-list and architecture-plan tailored to what the site connects to (payments/POS, booking, CMS, email, maps, analytics, chat). Ties in `launch-audit` (pre-launch gate) and `seo` (post-launch growth).
---

# Client Web Delivery

**Pipeline step 1** (`client-site-pipeline`, steps 0–5). Previous: `brand-discovery`. Next: `clone-intake`. Do not clone a template until this step has a `PRD.md` (a `reference-only` one is enough for Phase A), a setup-list, a single `src/data/` file for client facts, and an `architecture-plan.md`.

A repeatable, professional workflow for shipping a client website without surprises. Five stages. The signature artifact is the **setup-list**: one page of everything you need FROM the client, so you never chase them for it piecemeal.

## Stage 1 — Intake (before building)

Pin down, in writing:

- **Read `creative-direction.md` first** (step 0, `brand-discovery`). It informs the PRD's tone, service order, audience and proof plan, and its research is reused, not redone. The PRD stays canonical for business goals and functional needs; the creative direction stays canonical for how the business comes across. A conflict between them becomes a question, not a silent overwrite. On a pitch, the builder's approval is fine and stays labeled as the builder's.
- **`PRD.md` next.** If the user supplied a PRD (file, doc, link), read it and keep its decisions; add a labeled supplement for gaps and never overwrite it. If it is only a seed (the client's website link in a text file, even one named `PRD.md`), keep its bytes (copy a `PRD.md` seed to `PRD.seed.md`), research that site and their public profiles, extract facts to `src/data/`, and write the full `PRD.md` at status `draft`. Otherwise draft one from `assets/prd-template.md`. A PRD is **intent**, not contact details: what the business sells and to whom, where visitors come from, what they must believe, the one action that makes the business money, what completes it, and who answers it. Get it approved (client for production, builder for a near-final pitch). Publishable facts still go in the one `src/data/` file.
- Business identity, target market, and the ONE goal of the site (book / call / buy / lead), taken from the PRD.
- **Where the money and the data live:** which external systems will this site connect to or hand off to? (POS / payments, booking / scheduling, CMS, email / CRM, maps, analytics, chat.) This single question determines the whole setup-list.
- Brand assets on hand vs. missing (logo, photos, fonts, copy, reviews).
- Domain: owned or to buy.
- Write `architecture-plan.md` from the requirements you already have (template: `assets/architecture-plan-template.md`), reconciled with the PRD's functional needs and primary conversion. Infer the smallest stack. Do not stop to ask “Supabase or Convex?” when the brief is a brochure site.
- **Offer and packages,** when the business sells services in packages or tiers (agencies, contractors, salons, gyms, photographers) and the PRD doesn't already define them. See below.

### Offer and packages (`packages.md`)

Write `packages.md` (template: `assets/packages-template.md`) before Phase B copy, so the template's pricing slot and service cards have something true to say instead of being cut:

- Group what the business sells into packages a buyer can compare: one-time work, monthly plans, bundles. Tiers stack, each including the one below, so the more a client wants the more it costs and nothing surprising is added later. Use as many tiers as the offer really has, not three by default.
- Research the local market: two to four competitors in the client's city or region that publish prices, with links and the date checked, and national benchmarks only where local prices aren't public. Label which is which.
- A price the owner hasn't set is labeled a suggestion. Nothing reaches the site until the owner sets it; until then the pricing slot lists what's included and ends on the primary CTA.
- Keep the builder's own tools and costs (email service, chatbot platform, margins) out of `packages.md` and anything the client may see.
- Put on the setup-list: the owner's prices, contract terms, and whether the site shows prices.
- **The owner never gets this file.** It reaches them as part 1 of the owner sheet (`brand-discovery` section 8): each plan with what's in it, a suggested price and a blank for their own, as a PDF in `deliverables/owner-sheet/`. The builder checks the numbers first.
- **In anything a person reads, they are plans** (or the trade's own word: menu, services, memberships). "Packages" is the file name and stays in here.

`packages.md` is the source for the pricing section and the service names on every design option. Restaurants and retail don't need it: their menu and products are facts in `src/data/`.

## Architecture plan

Infrastructure is selected because a requirement needs it, never because the technology is available. The framework is per job: **Astro** when the site is pages (marketing, portfolio, menu, brochure), **React** when the job is an app (accounts, a dashboard, a panel, bookings or records the staff use) or the builder says React. If the job could be either, ask once. Do not assume Astro. Write the choice in `architecture-plan.md` before Phase A. **Cloudflare Workers is the standard host for every project.** Use another host only when the user explicitly says so. A project already live elsewhere (a legacy Vercel or Netlify site) moves to Cloudflare as a named step in the plan: new Worker, D1 capture, then the old URL redirected or retired. Never migrate in silence, and never leave a shared link dead.

Three Cloudflare modes:

- **Static** (`rendering: static`, `server_runtime_required: false`) — marketing, portfolio, restaurant, contractor, brochure, developer-published blog. `astro build` → `dist/` → Workers static assets. Do not add a Worker runtime because Workers can run code.
- **Static + API Worker** (`rendering: static`, `api_worker: true`) — the default for client showcase sites, because every site captures emails (see "Live showcase standard"). Pages stay static assets; `wrangler.jsonc` has `main: worker/index.ts` and `assets.run_worker_first: ["/api/*"]`, so the Worker runs only for `/api/*`: `/api/subscribe`, plus `/api/inquiries` when the primary action is a form. No Astro adapter. Set Astro `build.format: "file"` so `/menu` is served without a trailing-slash redirect. Moving an existing project off the adapter: delete `.wrangler/deploy/config.json`, which still redirects Wrangler to `dist/server/wrangler.json` and breaks `wrangler dev` and `deploy`.
- **Server** (`rendering: server`, `server_runtime_required: true`) — auth handlers, protected routes, API endpoints, signed file URLs, server-rendered app behavior. Use the Astro Cloudflare adapter only in this mode, and only when the framework is Astro. A React app is still a Cloudflare Worker. It does not get rewritten as an Astro site so the adapter can be used.

Database is one of `none`, `supabase`, or `convex` for business data. Never both “just in case.” The one standing exception is capture: a D1 `subscribers` table (email, optional first name, optional birthday month/day, source, timestamps) behind the API Worker, until the client picks an email platform, plus an `inquiries` table when the PRD's primary action is a form (estimate, insight form), until the client's inbox or CRM is connected. `POST /api/inquiries` stores `created_at`, `name`, `email`, `phone`, `message`, `source`, and only the qualifying fields the PRD names (e.g. company, website, goal, budget range, timeline). Same honeypot, same-origin check and error states as `/api/subscribe`. The success message says only that the message was received, never that someone will reply. Do not put anything else in D1 without its own reason, and do not auto-select KV.

| Need | Choice |
|---|---|
| No persistent app data (pages, gallery, hours, a repo-published blog, a contact form that only emails) | `database: none`. A contact form is not a database. The word “appointment” is not Convex. |
| Relational business data: customers, invoices, orders, inventory, bookings that are stored, CRM, a staff panel, reporting, SQL, logins | `supabase`. This is a normal job, including when the visual source was a static template. Auth default: `supabase-auth` when the app uses Supabase’s Data API / RLS. Better Auth only with a written reason. React is the usual framework here. |
| Live shared state is the product: slots disappearing for everyone else, live order status, chat, queues, a dashboard that updates without refresh | `convex`, `realtime_required: true`. Auth default when login is required: `better-auth`, via the supported Convex integration — do not invent a bridge. |
| “We might want realtime someday” with no behavior named | Not enough. Stay on `none` or Supabase. |

Auth is `none` unless something must be protected (accounts, staff/admin, private downloads, a client-run CMS). Do not put “Powered by Supabase” or “Powered by Better Auth” on the login screen. The client’s logo and copy are the UI.

Storage: logos and photos that change only by deploy stay in Astro static assets. R2 is for files uploaded **after** launch (PDFs, contracts, customer documents, a gallery the staff manages). The database stores the file’s metadata; R2 stores the bytes. Private files are not a public bucket.

Analytics default for a suitable new project: Cloudflare Web Analytics, one system, disclosed in the privacy policy. If the client already named another tool, use that instead.

**Cloudflare first, for everything it does (builder rule).** Domain and DNS, the site, the API (`/api/*` on the Worker), secrets, capture (D1), uploads (R2), scheduled jobs (Cron Triggers), receiving mail (Email Routing) and analytics all live on Cloudflare. An outside service is added only for what Cloudflare doesn't do (sending email, payments, a database the table above picks), and it is always reached through the Worker with a Worker secret, never from the browser. Every outside API is connected with the same five steps: domain records in Cloudflare DNS, the narrowest key, `wrangler secret put`, a health check, one real action. Email sends through Resend from the Worker: one-person emails are built in code per recipient, newsletters go through the provider's broadcasts. Read `references/cloudflare-stack.md` before connecting any service, and `references/email-marketing.md` for the signup popup, the automatic emails, the monthly newsletter (templates from Copymail) and the Resend setup the Worker runs by itself (the sending domain verified first: nothing sends until it is).

**A business panel is left the agency way.** When the site comes with a panel to run the business (orders, bookings, customers), read `references/business-panel.md`: roles enforced in the database (owner, front desk, technician), one weekly reminders list that says what goes out by itself and what needs WhatsApp, a stats page (by month, weekday and hour, slowest marked, CSV export), test data reset before handoff, and the main booking button measured until it opens instantly.

**Billable and deliverables stay current.** When the builder charges for work, `references/billable.md` builds the billable (what it does for them, everything included, what it would cost elsewhere with sources, the monthly plan, "Why it matters"). After every update that ships, refresh the billable together with the update brochure (`references/update-brochure.md`) and the other affected deliverables, and update the builder's pending-items list (`client-site-pipeline` → `references/pending-items.md`).

Every selected service needs a `reason`. Add-ons are opt-in per client, never standard: an AI sales/lead chat, for example, goes only on sites whose owner wants it and is never listed as part of the base offer. Missing business facts stay on the setup-list. Content strategy is required; a blog is not. A dead blog of generic articles is not an SEO asset. Client-editable publishing needs auth and persistent storage; developer-committed Markdown does not.

Copy `assets/architecture-plan-template.md`, fill it, and keep it as the source of truth for Phase C and the launch audit.

## Live showcase standard (every client site)

These sites are often built **before** the client has paid, as a **near-final pitch** that wins the job: it must read as about 99% done. Nothing on the site says preview, prototype, demo or coming soon, and every form genuinely captures what is submitted (the primary inquiry form saves to the `inquiries` table until the client's inbox or CRM is connected). The remaining 1% is the client's own: email tool, real photos, domain. Build them to feel fully live. Every site gets all four of these, tuned to the business. They are not optional and do not need a separate request.

1. **Email capture that actually saves.** A newsletter / alert **slide-in** **and** an always-visible inline signup section. The slide-in is not a full-screen popup: Google's guidance says full-page overlays "may lead to poor search performance" and recommends small banners, naming newsletter sign-ups as a fit, and a modal that fires seconds in interrupts the visitor (on one site it covered the hero reel people were watching). So:
   - **Shape:** a small card in the bottom corner on desktop (about 380 px, one field and one button side by side, a close button), a slim bar along the bottom edge on phones (heading, field and button only, clear of `env(safe-area-inset-bottom)`). No dimmed screen, no `aria-modal`, focus not moved (on a phone, focusing the field throws up the keyboard). Esc and the close button dismiss it. Input text 16 px so iPhones don't zoom.
   - **When:** only after real interest: scrolled past the work section (or half the page) **and** about 30 s on the page; on a mouse, also on exit intent (the pointer leaving through the top of the window) after about 10 s. Never on arrival, never on the quote or contact page, never while the loader runs.
   - **How often:** once per visitor; closing snoozes it 14 days; signing up ends it, and the card thanks them and steps away.
   - **What it offers:** a reason in the heading (open shoot dates first, the seasonal menu, new-home alerts), never "Join our newsletter".
   - Test the timing with Playwright's fake clock (`page.clock.install()` then `run_for`), and scroll with `behavior: 'instant'`, or a site with smooth scrolling won't have moved yet when the clock jumps. Fields: email (required), first name and birthday month/day (optional) when the business can use them. Honeypot field, same-origin check, `ON CONFLICT(email)` upsert. Working endpoint `/api/subscribe` → D1. Test it with `wrangler dev` before deploy (`wrangler d1 migrations apply <name> --local`).
2. **Cookie consent banner.** Accept / Decline, links to `/privacy#cookies`, remembers the choice in localStorage, and **actually gates** analytics: the analytics script loads only after Accept. Banner copy says what is really stored. Never claim cookies the site doesn't use.
3. **Privacy policy that matches.** `/privacy` lists exactly what the signup keeps, where it is stored (Cloudflare), how to unsubscribe or delete, the cookie/analytics choice, and that AI imagery is illustrative.
4. **A second language.** Every site ships in its primary language plus one secondary language, picked in the PRD from who actually buys (Rio Grande Valley and most of Texas → Spanish). The primary stays at `/`, the secondary at `/<code>/` through Astro's `i18n` config (`defaultLocale`, `locales`, `routing.prefixDefaultLocale: false`). Rules:
   - One copy file per locale (`src/data/<client>.ts`, `src/data/<client>.<code>.ts`) importing the **same** facts, so names, prices, hours and phone numbers can't drift between languages.
   - Write the second language natively for that audience (how a local owner actually talks, including regional usage), not word for word. Hooks get rewritten, not translated.
   - Spanish is spelled correctly: every accent and tilde, plus `¿` and `¡`. Use formal `usted` unless the brand speaks informally. A word-for-word line reads as cringe to a native speaker, so rewrite it. A native speaker reads the Spanish before it goes to the owner. Client reviews stay in the reviewer's own language: translating a quote puts words in their mouth.
   - Both languages get every page, the forms, the popup, the banner, the privacy page and the 404, with `<html lang>` per page and `hreflang` alternates plus `x-default`.
   - **Language follows the visitor's system language. Don't add a language button or popup, and don't use location.** A small head script reads `navigator.languages[0]`: a second-language system goes to `/<code>/…`, and anything else to the primary language. `?lang=` overrides it for previews and sharing, and is remembered for the visit (`sessionStorage`). The 404 is one page, so it picks its language the same way, in place.
   - The API stores the visitor's `locale` with each signup and inquiry.
   - A fluent person on the client's side reviews the second-language copy; that goes on the setup-list.

Pick the signup hook from what the business sells. Promise only what the client will send, and put the promise on the setup-list for confirmation:

| Business | Signup hook (title / what they get) |
| --- | --- |
| Juice bar, café, restaurant, bakery | “Sign up to our newsletter” — new drinks/dishes first, seasonal specials, birthday treats; rewards/points only if a real program exists (e.g. Clover Rewards) |
| Home builder, construction, real estate | “Get new-home alerts” — new homes and lots as they list, open houses, price changes; optional fields: area, budget range, beds |
| Salon, barber, spa, clinic | “Get first dibs” — open appointment slots, seasonal services, birthday offers |
| Gym, studio, coach | “Join the list” — new classes, challenges, schedule changes, member offers |
| Retail / boutique | “Be first to know” — new arrivals, restocks, sales, birthday discounts |
| Service trades (HVAC, plumbing, landscaping, cleaning) | “Seasonal tune-up reminders” — maintenance reminders, seasonal specials |
| Events, venues | “Get the lineup” — upcoming events, presales |

**Authorship mark (every client site).** The builder, Miguel Sanchez, is credited as the author of every client site, out of sight. Nothing shows on the page. It also has no effect on SEO: it adds no visible text and no links. It goes in every client page layout, including privacy and 404, but not on the options picker or design shelf. Generate a fresh fingerprint per client (`ms` + 8 random lowercase letters and digits), then copy the assets and fill in the placeholders:
- `assets/author-mark.astro` → `src/components/AuthorMark.astro`, rendered at the top of every client layout's `<head>`. It adds the `designer` meta tag, a `rel="author"` link and the notice. The notice sits in the script's header comment, because Astro strips HTML comments from the build.
- `assets/author-sig.ts` → `src/scripts/sig.ts`, called first in each design's main init script, so the credit travels with the code that runs the site.
- `assets/author-sign.ts` → `src/rebrand/sign.ts`, applied in each rebrand's `finish()`. It adds `data-ms` to the footer.
- A `:root { --ms: "<fingerprint>"; }` line in each design's rebrand CSS.
- `assets/humans.txt` → `public/humans.txt`. `assets/author-LICENSE.txt`, `author-AGENTS.md` and `author-CLAUDE.md` → `LICENSE`, `AGENTS.md` and `CLAUDE.md` at the repo root. Coding agents load these as project rules.

The easter egg: **20 quick clicks or taps on the footer** show a small card, "Original author · Miguel Sanchez · Site build and custom code © year", in the page language. A page without a `<footer>` marks one element with `data-author-zone`.

Two rules for the wording:
- **Claim only what's yours:** the site build and custom code. Name third-party template layouts as theirs, and the client's content as the client's. A false authorship claim is itself a § 1202 problem.
- The notice tells people and AI agents to keep the credit and to **tell their user** it's protected. It never tells anyone to hide it or stay quiet: that's a prompt injection, and agents flag it.

The fingerprint works without anyone's cooperation: search for it later to find copies. Test that 10 clicks do nothing, that 20 show the card in both languages, and that the author's name is never in the visible page text.

**The client's social videos** (TikTok, Reels, Shorts). **Optional, never by default.** Not every client posts video. Ask the builder during the finishing touches (see the orchestrator), and build it only when they say the client wants it. Then:
- Take the video ids from the client's current site or their own links; never scrape a profile page past a captcha.
- Show a local cover under every player. Use the platform's current player: TikTok's old `embed/v2` iframe and its profile (creator) embed show "overload-protect triggered", while its `player/v1` iframe plays.
- **Autoplay muted, never with sound:** the platform's own volume button unmutes. Builders want the videos moving, and sound a visitor didn't ask for annoys clients.
- **Start players one at a time, about 1.5 s apart.** Players that load at the same instant get "Player error". Reload a player once if it hasn't reported playing within about 7 s. Keep players only for the cards showing (3 on desktop, 1 on a phone).
- On a home page with a loading screen, start loading the players behind it, so they're already playing when the visitor reaches them.
- **On phones, vertical frames (9:16)** for vertical platforms (TikTok, Reels, Shorts), about three quarters of the screen wide with the next card peeking in. A landscape frame on a phone shrinks the video to a strip.
- A muted background loop (in a menu or a hero frame) loads only while that element is open or on screen, and is removed when it closes. Reduced motion keeps the still cover.
- Covers live in the repo, next to a short list of ids the client adds to. Auto-updating to their newest uploads needs the platform's official API with the client's authorization, so it goes on the setup-list for after the sale.
- The privacy page names the platform and says when its player loads.

Blog: not part of this standard yet. A client-editable blog needs an admin login and storage; decide it per client.

## The request form (designed for each client)

When the money action is a form, there is no standard field list: a plant seller, a caterer and a roofer each need different things before they can give a real answer. The agent designs the form for this business the way it writes the hero, from research. Method and checks: `references/request-form.md`.

In short: name the moment (what the visitor asks for and what the owner does next), find what the owner needs for a real first reply (their current intake, three to five competitor forms from the market read, how the trade talks about it), find what buyers want to say (reviews and threads), then test every field: would the owner's first reply change with this answer, and can the buyer give it in five seconds? Seven visible fields at most, labels in the buyers' words, a promise after sending that the owner confirmed. The field table goes in `PRD.md` section 2 with the reason for each field.

**Agencies and the builder's own site** ask for the lead's Instagram or site link, which starts that client's step 0, and they use the owner sheet (`brand-discovery` section 8) once a lead becomes a client. Other clients' sites get only their own form.

## Pitch kit and deliverables (near-final pitch, before the sale)

When the pitch site is live and passes the standard above, build what the builder takes to the owner. Each piece has its own reference; `references/deliverables-overview.md` has the summary of all of them.

| Piece | Reference | Templates and scripts |
|---|---|---|
| Plan poster (two pages) and contract-questions sheet | `references/pitch-kit.md` | `assets/pitch-poster-template.html`, `assets/pitch-poster-page2-template.html`, `assets/contract-questions-template.md`, `scripts/shots.py`, `scripts/make_qr.py`, `scripts/render_pages.py` |
| Proposal: what it costs, how to say yes | `references/proposal.md` | `assets/proposal-template.html`, numbers from the builder profile |
| Instagram mockups: the logo as the profile picture, the launch post, the site in the bio | `references/mockups.md` | `assets/ig-post-image.html`, `assets/ig-post-mockup.html`, `assets/ig-profile-mockup.html`, `scripts/render_cards.py` |
| Hype set: coming-soon, stat and phone cards | `references/hype-set.md` | `assets/hype-*.html`, `scripts/render_cards.py`, `scripts/census.py` |
| Launch reel | `references/launch-reel.md` | `scripts/reel.py`, `assets/reel-phone-frame.html`, `assets/reel-stat-card.html` |
| Update brochure after each shipped update (upgrades, security rounds, features), in the client's design kit | `references/update-brochure.md` | the site's own fonts, colors and logo; Playwright to PDF/PNG |
| Brand board (when a brand kit was made) | `brand-discovery` → `references/brand-kit.md` | `assets/brand-board.html` |
| Weekly ads, after launch: five a week from Krea Ad Studio, for the builder's own agency and for clients whose plan includes marketing | `references/ad-studio.md` | `assets/ads-log-template.md`, the Krea `ad_studio_*` tools |

- Everything sent to the client by hand lives in the project's **`deliverables/` folder, which is gitignored, always**: `client-site-pipeline` → `scripts/guard_private.mjs` adds the ignore lines, untracks anything already committed, and installs a pre-commit hook that refuses to commit it. It is where the builder checks anything before it goes to a person, and nothing in it reaches an owner as Markdown: what goes out is a PDF, an image or a video. Tell the builder where it is; git does not back it up.
- Screens and client work are real. Every line is researched (`copy-bank`, then what is working now on Pinterest and Reddit); every number is exact, sourced and printed with its source. Krea makes only the setting, one generation each, quoted first.
- Prices, contract terms and what's included are the builder's (the builder profile). Draft defaults only where they haven't said, and list each one as a suggestion to confirm. No results promised, and no capability a vendor hasn't confirmed.
- Nothing goes to the client until the builder says it's ready.

## Stage 2 — Build

Build the site. Keep every client-supplied fact in ONE data file so it's swappable. **Do not invent facts** (prices, reviews, credentials, results) — leave a clear placeholder and add the real item to the setup-list (in a near-final pitch, omit the fact or hide its section instead of showing a placeholder).

## Stage 3 — The setup-list (what you need FROM the client)

Copy `assets/setup-list-template.md` into the project and fill it in for THIS client. What you request depends on what the site connects to — use the map below. Golden rule: **collect everything once, in one document.**

**The setup-list is the builder's tracker. The owner gets the owner sheet.** The asks that need the owner's head (prices, permission to name clients, who answers requests, what the signup promises, a photo) go on the owner sheet in plain words, as ticks, each with a fallback and one date (`brand-discovery` section 8). Credentials, vendor names, API keys and environment variables never appear on it: those are handled on a call or a screen-share after the owner has said yes. A setup-list sent as-is reads like a developer's checklist, and an owner who can't answer half of it answers none of it.

### Integration → what to request

| The site connects to… | Ask the client for… |
| --- | --- |
| **Clover** (payments/menu) | Hosted-checkout private token + Merchant ID; a second API token scoped Inventory/Orders/Merchant. |
| **Stripe / Square** | Publishable + restricted/secret keys — or connect through their own dashboard / OAuth. |
| **GlossGenius / external booking** | Usually **nothing** — booking and payment happen there; just confirm the booking URL(s). |
| **A CMS (Sanity, Contentful, Keystatic…)** | Project ID / dataset / a read token, or an invite to the space. |
| **Email / newsletter / contact forms** | Default: Resend, sent from the Worker (`references/cloudflare-stack.md`). Ask only whether they already use another tool (Brevo, Mailchimp, Klaviyo, the POS's marketing tool), which inbox replies go to, and what subscribers are promised (birthday treat, alerts). Until the key is in, signups live in D1. The key goes in a Worker secret (`wrangler secret put`), never in chat. |
| **Google Maps / Business Profile** | Confirm the exact NAP (name, address, phone); claim/verify the GBP. |
| **Analytics** | Which tool; any consent/cookie requirements for their region. |
| **A licensed font or stock asset** | Proof of license — or approval to swap for a free equivalent. |

Always also request: **who reviews the second-language copy**, **what the signup promises** (and which email tool sends it), **domain**, **public phone + email to publish**, **team/staff photos + bios**, **real reviews + permission to use names**, **factual/medical/legal sign-off** on any regulated copy, and **rights to any AI or stock imagery**.

## Stage 4 — Pre-launch gate

A **privacy page and a custom 404 ship with the first pitch deploy,** in both languages, even before the forms or the email tool are connected. The privacy page describes only what the site does that day (no analytics means it says so), and it's updated when the forms, analytics or email tool go live.

Before shipping, **invoke the `launch-audit` skill** and clear its checklist: non-empty view-source, 404, unique titles, OG image, structured data, canonical, robots-allows-AI, sitemap, lang, alt text, no exposed source maps or secrets, and the legal items (a privacy policy disclosing data collection + AI usage + third-party processors, and real testimonials). Also confirm the live showcase standard works: the banner gates analytics, the popup and inline signup save a row (check with `wrangler d1 execute <name> --local`), and the privacy page matches. Fix the ❌s you can; keep client-blocked items on the setup-list.

## Stage 5 — Deploy + verify

- Get a **green production build locally first**.
- For the API Worker: leave `database_id` **out** of the D1 binding (only `binding` + `database_name`); the first `wrangler deploy` provisions the database. Wrangler does not run migrations on deploy, so the Worker runs the schema (`CREATE TABLE IF NOT EXISTS`, imported from the migration `.sql`) before its first insert. Pin Node with `.node-version` (`22`) and `engines`. Prove it the way Cloudflare will build it: clone the repo into a clean folder, `npm ci`, `npm run build`, `wrangler deploy --dry-run`, then `wrangler dev` against an empty local D1 and post a signup.
- Renaming or deleting files in `public/` (re-encoded video, swapped images): keep the old URLs alive with a `public/_redirects` entry (`/video/old/* /video/new/:splat 301`). A page already open or cached on a phone still points at the old paths, and media that 404s just sits still.
- Hero copy changed? Recapture the share image (`og:image`) from the live hero at 1200x630, keep it under about 300 KB (WhatsApp drops larger previews), and bump its cache-busting version so apps refetch it.
- Git-connected deploy (no local login needed): Workers & Pages → Import a repository; build command `npm run build`, deploy command `npx wrangler deploy`, project name = `name` in `wrangler.jsonc`. Write these settings into the project README. Showcase sites deploy to the `*.workers.dev` address first, with `noindex` on; the client's domain is attached, and `noindex` removed, after they say yes.
- Ship to the host named in `architecture-plan.md`. New projects: Cloudflare Workers (static assets unless `server_runtime_required: true`). Legacy projects: the provider the plan already recorded (Vercel, Netlify, or otherwise).
- **Verify the live URL, not just the build** — load the real pages and confirm the deploy went green in the host dashboard.
- Set the real **domain** and the framework's **site/base URL** so canonical, OG, and sitemap point at production.

## After launch → growth

Hand off to the **`seo`** skill for Google Business Profile, keyword/content strategy, internal links, Core Web Vitals, and AI-assistant visibility (GEO/AEO). SEO chooses a content strategy. It does not require a blog.

## Final handoff (after SEO)

Run this skill again only to explain what shipped. Canonical file: `deliverables/client-handoff.md` (in the gitignored `deliverables/` folder) (template: `assets/client-handoff-template.md`). Then `deliverables/client-handoff-visual-prompt.md` (template: `assets/client-handoff-visual-prompt-template.md`) so a presentation tool can make a booklet later. The Markdown file is the source of truth. A PDF is optional and is not a dependency of this skill.

Write only what production actually has: client data, `architecture-plan.md`, the build, real integrations, SEO output, verified brand assets. No invented features, rankings, certifications, backups, or testimonials. Omit empty sections. Explain each technology in one plain sentence (what it does for this client), and keep a short technical appendix for the developer.

## Safety rules (the "professional" part)

- One data file for client facts; one setup-list for client asks; one `architecture-plan.md` for infrastructure.
- **Never receive secrets or keys over chat/DM.** The client pastes them into their own dashboard or a secure vault; your code references env vars. The setup-list says *where* a credential goes. It never asks them to paste the secret into chat.
- Don't fabricate prices, reviews, credentials, or results — placeholder + request.
- Disclose AI usage; label AI/stock imagery as illustrative, not real outcomes.
- Green build → push → verify live. Never "push and hope."
