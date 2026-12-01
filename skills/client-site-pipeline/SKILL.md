---
name: client-site-pipeline
description: Ordered end-to-end workflow for a client site clone — brand discovery (creative direction), client setup-list, architecture plan, clone intake, clone/build, launch audit, security test, then SEO, then a client handoff. Use when starting a client website (including from a seed PRD that is just the client's current site link, or as a near-final pitch built before the sale), cloning a template, choosing hosting/database/auth, or when the user mentions brand-discovery, clone-intake, clone-workflow, client-web-delivery, launch-audit, client-site-security, pentest, or seo together. Required order; do not skip ahead. When the builder says "start the pipeline", say the Phase A port line first, then ask whether reference/ exists. That folder must hold the template link and the template code. A licensed template, from any marketplace, is ported into Astro or React. Do not rebrand or redesign it in that pass.
---

# Client site pipeline

Seven skills, steps 0–5 plus 4b, plus `copy-bank`, the shared hook library that steps 0 and 3 use (it is not a step of its own). Run the steps **in this order**. Each one produces an artifact the next one needs. If that artifact is missing, stop and do the earlier skill — do not improvise.

| Step | Skill | When | Done when |
|---|---|---|---|
| 0 | `brand-discovery` | Start of the job, before the PRD and before a template is settled | Yes / Skip for now chosen (a skip saves `creative-direction.md` as `deferred`, resumable); vibe read written; every link sorted into template or reference brand, with the quality each reference is admired for; the front door checked (the social page or listing visitors see first); the ask-first list asked (or carried to the pitch meeting); what leads recorded next to the evidence that exists; `market-read.md` written (the place, the competition screen by screen, how buyers search, tags, what heroes lead with, three sourced numbers) with its template search brief from the design scout; directions named and one recommended; the owner sheet built in `deliverables/owner-sheet/` (the plans, the design veto, the open facts, a fallback for each), sent with an outbound pitch or before the build for an inbound client; `creative-direction.md` saved with its alignment statement and approval record; `language-bank.md` §1–4 started with the buyers' own words (`copy-bank`) |
| 1 | `client-web-delivery` | Start of the job | `PRD.md` read (if supplied) or drafted, and approved, with the site's intent: who buys, what they must believe, the one action that makes money; setup-list exists; client facts live in **one** `src/data/` file; `architecture-plan.md` exists with a reason for every service; `packages.md` exists when the business sells packaged services (prices the owner hasn't set are labeled suggestions; the owner sees them as plans on the owner sheet); when the money action is a form, its fields are designed for this business from research and recorded in the PRD; no invented phone/reviews/prices or infrastructure |
| 2 | `clone-intake` | Before any clone build | Template vetted against `creative-direction.md`; live template URL + repo `.txt` dumps (scrolled to the section) + motion video |
| 3 | `clone-workflow` | After intake passes | Template cloned at fidelity (Phase A), then rebranded from the data file only, mapped to the PRD's intent and the approved creative direction section by section by the senior room, from a media-truth inventory, until the first screen speaks to the target buyer with real proof and hero lines the owner picked from a `language-bank.md` shortlist, with every template slot kept or its cut approved and reported, and the responsive audit clean in Chromium and WebKit at every width (Phase B), then only the functionality named in `architecture-plan.md` is connected (Phase C), **including the live showcase standard** |
| 4 | `launch-audit` | After build, **before** public launch | Production build audited; privacy / 404 / titles / no fake testimonials; remaining asks stay on the setup-list |
| 4b | `client-site-security` | After launch-audit, before public launch and before SEO | Outside checks pass on the host that actually answers for the domain; insider checks are enforced in the database (RLS, column grants, definer functions, triggers), not only on the screen; every migration applied and re-tested |
| 5 | `seo` | After it is live (or on a rebuild, snapshot URLs **before** step 3) | Crawlable HTML, GBP/NAP if local, no `noindex` left on, redirects if replacing an old site |

Do not run 1 on a new client without 0 (`reference-only` skips 0). Do not run 3 without 2. Do not run 4 on the dev server — it needs `npm run build`. Do not run 4b against a write-up or the repo alone — it needs the host that answers for the domain and the live database. Do not run 5 as a substitute for 4 or 4b. DESIGN.md / TypeUI files are tokens only; they are not a step, and they encode a chosen direction without choosing it.

## Start here

When the builder says "start the pipeline", do `references/kickoff.md` section 0 before the profile, before prospecting, and before any other question. Say the Phase A port line, then ask whether `reference/` exists. The words to say are in that section. Do not paraphrase them into a study of the site.

## Phase A is a port. Phase B is a rebrand.

The builder buys the design. A licensed template is the same job for every client, whichever marketplace it came from (Temlis, Envato, MotionSites, Webflow, Framer, or another). Sometimes the files are HTML/CSS/JS. Sometimes the demo is a live site that looks like a real agency. Both are the same job.

**Phase A.** Port that HTML/CSS/JS into the framework this job needs. Astro when the job is pages. React when the job is an app (accounts, a dashboard, a panel, stored bookings) or the builder says React. If it could be either, ask once. Do not assume Astro. The only change during the port is the syntax that framework requires, plus one required removal. Class names, CSS values, DOM nesting, copy, colors, fonts, images, and the template's own motion scripts stay. Follow the port contract in `clone-workflow`. Before writing code, state: `Phase A port. Source: <files or URL>. Framework: Astro or React. Phase B: not started.`

**Strip the template seller's tracking on every port.** Pixels, analytics snippets, and domain-verification tags in the template belong to the seller's accounts. Copying them sends this client's visitors to the seller. Remove them during Phase A and say what you removed. Look for a Meta/Facebook pixel (`fbq`, `fbevents.js`), a `facebook-domain-verification` meta tag, and third-party analytics the template shipped with (visitors.now and the same kind of tag). Those names are examples of the kind of tag, not the whole list. Also remove any other analytics, tag manager, or verification tag whose ID is the seller's. Leave motion libraries (GSAP, Lenis, Splide). Analytics for this client is chosen later in `architecture-plan.md` and gated by the cookie banner. It is never the seller's snippet.

**Phase B does not run in that pass.** Rebrand starts when the builder asks to rebrand. Until then the port stays the template, so the builder can pick a section and pull it.

**Every rebrand starts with `copy-bank`.** This is every template and every client, including when `industries/` already has that trade. Before any headline, tagline, or supporting line, research how buyers in this niche talk and which headline shapes fit them: Reddit, forums, reviews, and the open web, in every language the site uses. Save the quotes with links. The most-used lines in the niche are generic and go to `banned.md`, not onto the page. Then write the candidates. A rebrand that writes lines from the template's copy or from memory, with that research skipped, is not done.

A licensed demo with named clients is still Phase A. Do not relabel it a reference brand. Do not write what you would take from it. Do not invent a layout. The "real company, study only" test applies only when the builder does not own a license for that site.

The source for that port is this project's `reference/` folder. It needs the template URL and the template code (HTML/CSS/JS, a zip, or a code dump). File names are not fixed. Nothing in the folder is reused from another client.

## Changing the pipeline (this rule is never skipped)

This is about editing the pipeline's own skill files. It does not change how a site is built.

The builder often says "I like this, add it to the pipeline" about something built for one client. The pipeline is used for every kind of site, and each one has its own brand colors, design and vibe; the orchestrator picks what each site gets. So when writing it into the skills:

- **Add the feature, not that client's look.** Write what the feature is and that it is designed from each site's own brand kit and design. Don't copy the one site's colors, timings or motion into the rule. Example: one bike shop's loader hand-off used a black screen because its brand is black. The pipeline says the loader's background and transition come from each site's brand and design; a blue brand gets blue, a calm design a soft transition, a loud one a bolder one.
- **The client it came from can be named as an example**, marked "example, not a template", so the rule itself stays open.
- **Fixed values are fine only where they are the same for every site:** legal, privacy, security, accessibility, the builder rules, and real bugs with their checks.

## Required companion skills and tools (set up before step 0)

The pipeline needs two outside skill packs. Check that they are installed before doing anything else; they are not optional.

| Skill | From | Used for |
|---|---|---|
| `copywriting` | `coreyhaines31/marketingskills` | Phase B copywriter: the hook bank, headlines, CTAs, in both site languages |
| `antislop` (core) + `antislop-copywriting`, `antislop-ui`, `antislop-layoutmobile`, `antislop-human` | `miqdadbadjuber/anti-slop` | The slop filter on every line of copy and every UI addition; the redline; the launch audit's contrast and delivery checks |

**Run the setup yourself; the user doesn't install anything.** At the start of a job, run:

```bash
node ~/.claude/skills/client-site-pipeline/scripts/setup.mjs
# project install: node .claude/skills/client-site-pipeline/scripts/setup.mjs
```

It checks Node 18+, both companion packs, ffmpeg (motion contact sheets), the PDF kit's Python packages (optional) and Playwright's Chromium and WebKit browsers (the responsive audit), installs whatever is missing (`npx skills add … -g -a claude-code -y`, winget or Homebrew, `pip`), and prints a summary. It also checks the Cloudflare sign-in, Git and the GitHub CLI. On a new computer or after a break, read `references/builder-toolkit.md`: how the builder works (everything through the terminal, Cloudflare first, copy from research, templates from the builder's libraries) and the accounts the script can't install. A companion pack installed during this session loads in the next one; until then, read its `SKILL.md` from the skills directory directly and follow it. **Stop only when the summary still says `MISSING`:** tell the user what failed and the command that failed, and don't continue the job without the companion skills. If Node itself is missing, install the LTS (`winget install OpenJS.NodeJS.LTS` / `brew install node`), then run the setup.

**How the pipeline uses them, and what wins:**
- **Phase B writes with these skills, in antislop's DURING mode.** The copywriter drafts every line through `copywriting` and `antislop-copywriting`, and the UX lead builds every addition through `antislop-ui`, `antislop-layoutmobile` and `antislop-human`, from the first draft. They are how Phase B writes, not a cleanup pass afterward. antislop asks once per session; answer *during* for pipeline work, and follow its own mode and pointer-block rules. Phase B ends with the **responsive and cross-browser audit** (`clone-workflow` → `references/responsive-audit.md`: every page at six widths in Chromium and WebKit, Safari's engine, each finding confirmed by a screenshot and fixed at its cause), then antislop's Delivery Gate report.
- **No character that a phone can turn into an emoji, ever** (builder rule). Arrows (↗ → ↘), stars, checks, play signs, hearts and other symbol characters become color emoji on iOS. Never put one in copy, buttons, labels or CSS `content`, in any language: icons are inline SVG. The responsive audit flags any that slip through.
- **Everything written sounds like a person** (builder rule): site copy, owner sheets, handoffs, update brochures and emails. Before writing, look up how real customers and owners talk about the topic (Reddit threads, `copy-bank` research, `deep-research`), write in their words and the owner's language, and pass the draft through `humanizer` / `antislop-copywriting`. Only measured or sourced claims.
- antislop wants design direction (`DESIGN.md`). In this pipeline **`creative-direction.md` is the strategy and the cloned template is how it looks**: point antislop at both, the chosen direction and the design-grammar inventory in `section-purpose-map.md`. antislop filters what we add and write. It never restyles the Phase A clone; a finding against the inherited template goes into the rebrand plan as a proposal, not an edit.
- `copywriting` drafts; `antislop-copywriting` filters. Neither overrides the ban on invented facts: reviews, prices, contact details and results still come only from the facts file.
- **`copy-bank` (part of this pipeline) supplies what they draft from:** the buyers' own words found by research, hook patterns with credited real examples, the lines owners rejected, and the lines owners picked. Every hero and hook starts there, and every owner pick or rejection is logged back into it, so the bank grows with each client.

## Live showcase standard (every site, Phase C)

Most of these sites go up before the client pays, as a **near-final pitch**: it must read as about 99% done. Nothing on it says preview, prototype, demo or coming soon, and every form really captures what is submitted (signups to `/api/subscribe`, the primary inquiry form to `/api/inquiries`). Every site ships with: a signup slide-in (a small corner card, a bar on phones, after real interest; never a full-screen popup on arrival) + inline signup that really save to D1 through `/api/subscribe`, a cookie banner that really gates analytics, a privacy page that matches, and a second language (Spanish for RGV / Texas clients) on every page, form and popup, picked automatically from the visitor's system language (no language button, no location), written natively with every accent in place. A privacy page and a custom 404 go up with the first pitch deploy, even before the forms are connected. The signup hook fits the business (juice bar → new drinks, seasonal specials, birthday treats; home builder → new-home alerts). Details and the hook table are in `client-web-delivery` → “Live showcase standard”. Put the promise on the setup-list. When the site is connected, the signups feed email marketing on Resend: the welcome and the service follow-ups go out by themselves, and the monthly newsletter is the builder's manual work inside the monthly plan (`client-web-delivery` → `references/email-marketing.md`, with the researched popup rules). Every client site also carries the builder's hidden authorship mark (`client-web-delivery` → "Authorship mark"). Showcase deploys go to `*.workers.dev` first, with `noindex`. Removing `noindex` belongs to step 5, after the client buys and the real domain is on.

**Extras, asked for near the end of Phase B** (`references/extras.md`): a motion-site template rebuilt for the client, a logo loading animation (coded or video) with its own transition into the hero, and the client's social videos. Ask the builder which ones this client gets; build only those.

**Generated images and video: one generation each.** This applies everywhere in the pipeline: heroes, illustrations, service images, scenes, loaders, clips. Write the strongest prompt up front, quote the cost with `preflight`, submit each asset once, and use what comes back. Don't run retake rounds, variants or "let's see if it's perfect" passes. The point is to keep credit spending low, not to settle for lower quality, so put the effort into the prompt and the start image. Fix small faults in code (crop, trim, mask, composite, color). A second generation happens only when the builder asks for one, after you've said what it costs. When an asset comes out weaker, say so plainly in the report and let the builder decide.

**Amateur check, before pause 2** (`references/amateur-check.md`): a look-for list run on the built page at phone and desktop width. What makes it look unfinished (no line to remember, no button on the first screen, a grid with empty cells, video in the wrong shape, a page in a different design) and what makes it sell weakly (a visitor can't say what they'd get). Findings go in the readiness report, sorted into fix now, ask the builder, and the owner's call.

**Which model does what** (`references/kickoff.md`, section 7): the strongest model does the thinking (research conclusions, the direction, the Phase B plan and copy, the amateur check, changes to this pipeline). Once a plan is approved, applying it is routine work the builder may hand to a cheaper model, through the Next actions list in `pipeline-state.md`.

**Deliverables around the pitch** (`references/extras.md` has the summary; each has its own reference in `client-web-delivery`): the pitch kit's plan poster and contract questions (`pitch-kit.md`), the proposal (`proposal.md`), Instagram mockups (`mockups.md`), the hype set (`hype-set.md`), the launch reel (`launch-reel.md`), and the owner sheet (`brand-discovery`). Screens and client work are always real; every line is researched; every number is exact and sourced; Krea makes only the setting. All of it lives in the gitignored `deliverables/` folder and goes out only when the builder says so.

## What each later skill actually is

**`launch-audit`** — ship / don’t-get-sued gate. Privacy policy on `/privacy` (what you collect including newsletter fields, cookie/analytics choice, AI use, font/analytics third parties), a signup that saves a row, a banner that gates analytics, real testimonials only, view-source not empty, custom 404, unique titles, OG image, schema, canonical, robots that allow AI crawlers, sitemap, alt text, no secrets in the build.

**`client-site-security`** — the gate launch-audit does not cover. Run it on the host that answers for the real domain, with the public key, before SEO. A previous pentest write-up, a committed migration or a role check in the UI is a claim until the database and the live response prove it. A static marketing site only needs its host and dependency checks.

**`seo`** — growth after launch. Classic search, Google Business Profile / “near me,” and getting cited by AI assistants. Never invent keyword volumes. If this is a rebuild of a live site, snapshot old URLs and rankings **before** step 3. Do not start SEO while step 4b is open.

## Agent rule

**Every session, first:** run `node scripts/guard_private.mjs` in the project. It makes sure git ignores `deliverables/` and `discovery/`, untracks anything already committed there, and installs a pre-commit hook that refuses to commit them. Then check the weekly ads (`client-web-delivery` → `references/ad-studio.md`): for each active brand in the builder profile's `ads.brands`, if its log's next due date has passed, say so in one line before anything else ("It's week 2 for Timeless Media: run five more?").

**When the builder says "start the pipeline":** follow `references/kickoff.md` section 0 first. Say the Phase A port line, then ask whether `reference/` exists and check it for the link and the code. Do that before the builder profile and before any other question. After that check, read the builder profile (`~/.client-site-pipeline/builder.json`) and never ask what it answers. Ask whether to find a business to pitch (`references/prospecting.md`) or they have one in mind only once the reference check is done. Take the brief, then run steps 0 to 3 and stop only twice: for the template pick, and before anything goes to an owner. Keep `pipeline-state.md` current so any session or tool can pick the job up, end with the readiness report, then draft the outreach (`references/outreach.md`). A new project folder comes from `scripts/scaffold.mjs`. On any project that has a `pipeline-state.md`, read it first, then `deliverables/pending-items-of-the-skill.md`, and say the top one or two open items in one line. The port line and the reference check still come before that recap.

**Which brand the builder works as (ask once per project, builder rule).** The builder works under more than one name: their agency brands or their own name. They're listed in the builder profile under `brands`. Before the first deliverable that carries the builder's name, ask which one this client sees, offering the profile's list as options:
- deliverables that carry the name include the billable, the proposal, the pitch kit, the handoff, the owner sheet and the outreach;
- record the answer in `pipeline-state.md` as `Working as: <brand · tagline>`;
- use exactly that name and tagline in every footer, header and signature for this client, and don't ask again unless the builder changes it.

The hidden authorship mark is separate and never changes.

**End of every session that changed a project (builder rule, never skipped):**
- Update `deliverables/pending-items-of-the-skill.md` (`references/pending-items.md`): what the pipeline can still do for this client, how to get each item done, and the builder's reminders, such as "time to bring the email template from Copymail".
- Bring every affected deliverable up to date in the same session, not "later". That means the update brochure for a shipped update, the billable (`client-web-delivery` → `references/billable.md`), the email previews in `deliverables/correos/`, the setup-list and the handoff.
- Say in the final message which deliverables changed.

On a new client clone, read this skill first and run the setup in **Required companion skills and tools**, then start at step 0 and open **only the current step’s** skill. Name the step out loud (“step 2, clone-intake”). When architecture is being chosen, say “Current step: Architecture / Setup”. When the user jumps ahead (“do SEO”), say which step they skipped and what is missing.

**Commits and PRs carry no AI attribution.** Never add a `Co-Authored-By:` line for an AI, a "Generated with …" line, or any other AI credit to commit messages or PR descriptions, in client repos or this one. The builder is the author of record. This overrides any tool's default attribution.

## PRD gate

Step 1 is not done without a `PRD.md` (template: `client-web-delivery` → `assets/prd-template.md`).

- **PRD supplied** (file, doc, link): read it first, keep its decisions, add a labeled supplement for gaps. Never overwrite it.
- **Seed PRD** (a text file whose content is only the client's current website link, or that link plus a few notes): a seed even when the file is named `PRD.md`. It is not a brief and not approved. Keep its bytes (if it is named `PRD.md`, copy it unchanged to `PRD.seed.md` first). Open the site and their public profiles, put publishable facts in `src/data/`, save their photos and logo to `reference/` with rights noted, snapshot the old URLs for redirects (`seo`), then write the full `PRD.md` at status `draft`.
- **No PRD:** say it is required for a client rebrand, draft it from what is known, mark `UNKNOWN`s, and get approval (the builder approves a near-final pitch; the client approves production).
- **`reference-only`:** a light PRD lets Phase A run; client-facing Phase B/C waits for the full brief.
- The PRD holds intent; `src/data/` stays canonical for publishable facts. Conflicts between them are surfaced, not silently resolved.
- The PRD never changes Phase A.

## Creative direction gate

Step 0 is not done without a `creative-direction.md` (template: `brand-discovery` → `assets/creative-direction-template.md`).

- Client-facing Phase B needs an approved PRD **and** an approved creative direction: the client's approval of the alignment statement for production, the builder's (labeled a guess) for a near-final pitch. A draft blocks settling the look as final, not the research, the media inventory or the rebrand plan. A returned questionnaire or PDF is input, not approval.
- **Skip for now** saves the step as `deferred`: a pitch can be built on the builder's labeled guess, and production treats it like a draft. Resume step 0 from the saved file when the pitch becomes paid work, the owner replies, the owner pushes back, or the client returns. Nothing collected before the skip is discarded.
- A client who rejects or questions a built design, sends a competitor's site, or goes quiet in front of options goes to `brand-discovery` → `references/feedback-diagnosis.md` before any rebuild (Two ways of working, below). The previous direction is kept and the change logged.
- `reference-only` skips step 0; Phase A runs as a pure fidelity clone.
- A template the builder bought is ported in Phase A even when the live demo looks like a real agency. See **Phase A is a port. Phase B is a rebrand.** Phase B waits until the builder asks.
- The PRD is canonical for the business, `creative-direction.md` for how it comes across. Conflicts between them become questions, never silent overwrites.
- A template the user loves is not an approved direction. `clone-intake` checks the fit before Phase A; the direction never changes Phase A.

## Two ways of working

**Outbound pitch (the usual one).** The builder goes to the owner with a site already built, so nobody can be asked first. The pipeline's job is to make the guess close and the pitch hard to ignore:

- **Research stands in for the interview.** Step 0's market read and design scout (`brand-discovery` → `references/market-read.md`, `references/design-scout.md`) cover who lives where the business sells, what the local competitors' first screens say and show, how buyers search, the tags in use, what heroes work in the trade, and where to find a template that fits, with the gallery filters to use.
- **The template and the number of options are the builder's call.** Templates from a subscription the builder already has (Envato, MotionSites) cost nothing to try. `clone-intake` vets whichever is chosen.
- **The pitch goes out with things to hold:** the pitch kit's plan poster, the hype set (coming-soon card, stat cards, phone cards; `client-web-delivery` → `references/hype-set.md`), and the owner sheet as the way to steer: "If this isn't it yet, fill this in and we'll get you there."

**Inbound client.** The owner came to the builder or has paid. Ask first: the owner sheet goes out before the build, and each tick carries a fallback and the sheet a date, so an open question can't hold a paid job.

**When the owner replies, in either mode.** A complaint, a competitor's link, a change of subject or "I'm scared to pick wrong" goes into `creative-direction.md` §9 as said, and feedback diagnosis names the wrong decision before the next round is designed. Check what the buyer gets before how the page looks: if a visitor can't tell from the page what they'd receive and what it's called, a new look won't fix it. When an owner stalls in front of several options, stop adding, recommend one and ask for a veto.

Everything that reaches an owner comes out of `deliverables/` as a PDF or an image, after the builder has opened it. Markdown, vendor names and keys stay with the builder.

## Sources of truth

| What | Where |
|---|---|
| The place, the competition, how buyers search, tags, heroes, sourced numbers, and the template search brief | `market-read.md` (step 0) |
| What the owner is asked, once: the plans and prices, the design veto, the facts only they have | `deliverables/owner-sheet/` (gitignored); returned copies and answers in `discovery/` |
| The builder's standing answers: way of working, antislop mode, second language, Krea budget, prices, private tools, where to look for trends | `~/.client-site-pipeline/builder.json` (private, outside every repo) |
| Where the job stands, what was guessed, what is owed | `pipeline-state.md` (project root, kept current) |
| Who was pitched, when, and what they said | the pitch tracker (path in the builder profile) |
| A brand built for an owner who had none: name, mark, colors, type, voice, each `found` or `proposed` | `brand-kit.md` (step 0b) and `deliverables/brand/` |
| What it costs and how to say yes | `deliverables/pitch/<client>-proposal.pdf`, numbers from the builder profile |
| The site moving on a phone, with animated cards | `deliverables/reel/` |
| Weekly ads: the brand kit and product IDs, every batch, its lines and cost, the next due date | `deliverables/ads/ads-log.md` in the brand's project |
| What gets the owner excited: coming-soon card, stat cards, phone cards, with the source of every line and number | `deliverables/hype/` (gitignored) |
| The logo and the site as Instagram posts and a profile page | `deliverables/instagram/` (gitignored) |
| The request form's fields and why each is there | `PRD.md` section 2 (`client-web-delivery` → `references/request-form.md`) |
| How the business should come across: impression, voice, look, motion, what leads, what to avoid, the alignment statement and its approval | `creative-direction.md` |
| Raw discovery answers, questionnaires, returned PDFs | the project's gitignored `discovery/` folder |
| Business intent and strategy | `PRD.md` |
| Client facts | one `src/data/` file |
| The offer: packages, what each includes, prices the owner set, local price research | `packages.md` (step 1, when the business sells packaged services) |
| The buyers' words, the hook candidates, the shortlist and the owner's picks | `language-bank.md` (started at step 0, finished in Phase B) |
| What lands and what doesn't, across every client | `copy-bank` (`approved.md`, `banned.md`, `industries/`) |
| What Phase B cut from the template, why, and who approved it | the cut log and template-vs-site report (Phase B, step 9) |
| Architecture | `architecture-plan.md` |
| Missing client facts | the setup-list |
| Visual reference | clone-intake evidence |
| What each client file actually shows | `media-inventory.md` (Phase B) |
| Why each section says what it says | `section-purpose-map.md` (Phase B) |
| Proof that conversions work | `conversion-acceptance.md` (launch-audit) |
| What was tested for security, what failed, what was fixed, what the user must set in dashboards | the setup-list's security section (step 4b) |
| What actually shipped | the source and the production build |
| What the owner is shown to buy (plan poster, QR, contract questions) | `deliverables/pitch/` (gitignored) |
| What the client is told | `deliverables/client-handoff.md` (gitignored) |

Do not invent a fact to fill the data file, and do not invent a service to fill the architecture plan. If a business answer would change the architecture and cannot be inferred, put that question on the setup-list in business language (“Should a booked time disappear for everyone else immediately?”), not as a vendor quiz (“Supabase or Convex?”).

## Architecture gate

Do not start Phase C, and do not provision a database, auth, object storage, or a server runtime, unless `architecture-plan.md` exists and names that system with a reason. The framework comes from the job, written in that plan before the port: Astro for pages, React for an app. Ask once when it could be either. Cloudflare Workers is the standard host for every project; a site already live elsewhere moves over as a named step in the plan, with the old URL redirected. A site that is only pages stays without a database. A job that stores records or needs logins uses Supabase, with the reason in the plan. Do not add Supabase because it is available, and do not skip it because the visual source was a static template. The standing capture exception is still the API Worker + D1 from the live showcase standard: a `subscribers` table, plus an `inquiries` table when the PRD's `primary_action` is a form. That capture table is not a substitute for Supabase when the job has real records.

## After step 5

**Every update after handoff ends with an update brochure** (`client-web-delivery` → `references/update-brochure.md`): what changed behind the scenes, the before and after, the security checks and how many passed, in the client's own design kit, saved to `deliverables/actualizaciones/`.

Return to `client-web-delivery` for the client handoff (`deliverables/client-handoff.md`, then the visual prompt). That is not a step you can run instead of the audit or SEO. The handoff describes only what production actually has.
