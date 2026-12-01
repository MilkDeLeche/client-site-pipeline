# Client Site Pipeline

**An opinionated, end-to-end workflow for cloning a website into a client-ready
build and shipping it without surprises — packaged as eight composable
[Claude Code](https://docs.anthropic.com/en/docs/claude-code) / Agent SDK skills.**

The pipeline takes a project from *"here's a template I like"* to *"it's live and
ranking"* in six ordered steps (0–5). Each step is a self-contained skill that
produces a concrete artifact the next step depends on. Skip a step and the next
one tells you what's missing.

<sub>Skills: 8 · Steps: 6 (0–5) · Dependencies installed automatically by the installer and the agent · Works with Claude Code and the Claude Agent SDK</sub>

---

## Why this exists

Cloning a site and rebranding it for a client is deceptively easy to do *badly*.
The common failure modes are always the same:

- The "clone" quietly becomes a redesign — new class names, a `clamp()` type
  scale, brand colors swapped in before the layout was ever verified.
- Facts get invented — a phone number, a review, a price, opening hours — and
  nobody notices until the client does.
- The site ships with an empty view-source, no privacy policy, fabricated
  testimonials, or a `robots.txt` that blocks the crawlers that matter.
- The site is correct and good-looking, and still wrong for the owner, because
  nobody asked how they want the business to come across. Their Instagram
  style gets read as their brand.
- SEO is treated as a launch checkbox instead of the practice it is, and a
  rebuild silently drops the rankings the old site had.

This pipeline encodes the guardrails for each of those into a step that has to
pass before the next one starts.

---

## The pipeline

| # | Skill | Runs | Done when |
|---|-------|------|-----------|
| **0** | [`brand-discovery`](skills/brand-discovery/SKILL.md) | Start of the job, before the PRD and the template (or **skipped for now** and resumed later) | A **vibe read** of their site and socials; every link sorted into **template** or **reference brand**, and what each one is admired for; a short **ask-first list** put to the owner by text, call or the **owner sheet** (one fillable PDF with the plans, the open decisions and a fallback and date for each; or carried to the pitch meeting); **what leads** next to the evidence that exists; a **market read** (the place, the competition screen by screen, how buyers search, tags, what heroes lead with) with a **template search brief** from the design scout; named **directions** with one recommended; a **`creative-direction.md`** with an alignment statement the client approved; a **`language-bank.md`** started with the buyers' own words |
| **1** | [`client-web-delivery`](skills/client-web-delivery/SKILL.md) | Start of the job | An approved **PRD** captures the site's intent (who buys, what they must believe, the one action that makes money); a **setup-list** exists; every client fact lives in **one** `src/data/` file; an **architecture-plan** exists and every service has a reason; a **packages** file with local price research when the business sells packaged services (the owner sees it as plans on the owner sheet, never as the file); a **request form** designed for this business from research when the money action is a form; **mockups** and a **hype set** (coming-soon, stat and phone cards) beside the pitch kit; nothing invented |
| **2** | [`clone-intake`](skills/clone-intake/SKILL.md) | Before any clone build | Template **vetted** against the approved direction; live template **URL** + repo `.txt` DOM dumps (scrolled to each section) + a **motion video** — or a written note of what's missing |
| **3** | [`clone-workflow`](skills/clone-workflow/SKILL.md) | After intake passes | Template cloned at fidelity **(Phase A)**, *then* rebranded from the data file only, mapped to the PRD section by section by a senior room (strategist, copywriter, art director, UX lead) from a media-truth inventory, until the first screen sells to the target buyer with real proof and hero lines the owner picked from a researched shortlist, built from the template's own design grammar, with every template slot kept or its cut approved and reported, and a **responsive audit** clean at six widths in Chromium and WebKit (Safari) **(Phase B)**, *then* only the functionality in the architecture plan is connected **(Phase C)**, including the **live showcase standard** (signup that saves to D1, cookie banner that gates analytics, matching privacy page, a second language) |
| **4** | [`launch-audit`](skills/launch-audit/SKILL.md) | On the production build, before go-live | Real SSR view-source, custom 404, unique titles, OG image, JSON-LD, canonical, AI-crawler-friendly `robots.txt`, sitemap, alt text, **no secrets**, a real privacy policy, a signup that saves a row, a banner that gates analytics, every enabled conversion proven end to end, **no fabricated testimonials** |
| **4b** | [`client-site-security`](skills/client-site-security/SKILL.md) | After the launch audit, before going public and before SEO | Tested on the host that really answers for the domain and in the live database: the public key reads no business table and calls no staff function; signups off; staff can't change state, money or stock except through the official functions; every write has a role decision enforced in the database, the server and the screen; uploads and signed URLs scoped to the shop; every migration **applied** and re-tested; `npm audit` at 0 or each remaining warning explained; an **update brochure** for the owner |
| **5** | [`seo`](skills/seo/SKILL.md) | After launch (snapshot old URLs *before* step 3 on a rebuild) | Crawlable HTML, GBP / NAP consistent if local, no stray `noindex`, redirects in place if replacing an old site |

```mermaid
flowchart LR
    Z["0 · brand-discovery<br/><i>vibe read + ask-first list + direction</i>"] --> A
    A["1 · client-web-delivery<br/><i>PRD + setup-list + architecture plan</i>"] --> B["2 · clone-intake<br/><i>URL + DOM dumps + video</i>"]
    B --> C["3 · clone-workflow<br/><i>A clone → B rebrand → C functionality</i>"]
    C --> D["4 · launch-audit<br/><i>ship / don't-get-sued gate</i>"]
    D --> S["4b · client-site-security<br/><i>prove a stranger and a staff member can't</i>"]
    S --> E["5 · seo<br/><i>rank + get cited by AI</i>"]
    E -.->|handoff booklet| A
    E -.->|rebuild: snapshot URLs first| C
```

**One start.** Say "start the pipeline" and the first message is the Phase A port line, then a check that `reference/` exists and holds the template link plus the template code. After that it reads the builder's saved answers, asks whether to find a business to pitch or use one already in mind, takes one brief, and runs to a finished pitch with two pauses: the template pick and the approval before anything goes out. Around the six steps it also carries weekly ads from Krea Ad Studio, a guard that keeps `deliverables/` out of git, prospecting, a brand kit for owners without one, mockups, a hype set, a launch reel, a proposal, an owner sheet, outreach drafts and a pitch tracker ([kickoff](skills/client-site-pipeline/references/kickoff.md)).

The orchestrator skill — [`client-site-pipeline`](skills/client-site-pipeline/SKILL.md) —
is what an agent reads first. It enforces the order, names the current step out
loud, and refuses to skip ahead.

---

## The skills

### 0 · `brand-discovery` — how the business should come across
Runs before the PRD. The agent does the homework (their site, socials, Google
profile, any brand they look up to) and writes a **vibe read** that keeps what
the owner said apart from what was observed and what is only a guess. Every
link is sorted into a **template** (a clone candidate once licensed) or a
**reference brand** (studied for its niche, promise, proof and buying path,
never copied). Then comes a short **ask-first list**: three to five questions
the builder can text the owner, each tied to what was found and naming what
the answer decides, using this-or-that picks and plain-word questions instead
of design jargon. The result is a set of named directions with one
recommended and an approved `creative-direction.md`
([template](skills/brand-discovery/assets/creative-direction-template.md)).
On a pitch with no interview, the builder approves a labeled guess and takes
the questions to the meeting.

The step opens with **Yes / Skip for now**. A skip saves the file as
`deferred` with everything gathered so far, and the step resumes from it when
the pitch turns into paid work or the client pushes back. Questions come from
a [question bank](skills/brand-discovery/references/question-bank.md) of
decisions every business has, with add-ons per industry. The bank also
separates *what should lead* (products, craft, deliverables, verified results,
credibility and more) from *the evidence that exists*, and decodes what a
reference is actually admired for. The client approves a short **alignment
statement**; a returned questionnaire is input, not approval. When a client
rejects a design, [feedback diagnosis](skills/brand-discovery/references/feedback-diagnosis.md)
finds which decision was wrong before anything is rebuilt, and the earlier
direction is kept.

**The owner sheet.** One fillable PDF the owner answers once, saved in the
project's `deliverables/` folder: the plans with a suggested price and a blank
for their own, the recommended design with a veto question, and the facts only
they have (who gets requests, permission to name clients, a photo). Every tick
has a fallback, so an open question can't hold a job for weeks, and the
options are lettered so "4C 5A" by text is a full answer. On an outbound
pitch it goes with the pitch as the way to steer it ("if this isn't it yet,
fill this in"); for a client who came to the builder it goes before the
build.

**Research that stands in for the interview.** Most of these sites are
pitched to owners who never asked, so step 0 reads the market for them
([market read](skills/brand-discovery/references/market-read.md)): who lives
where the business sells, the local competitors' first screens, forms and
offers, how buyers search, the tags in use, and what heroes lead with in the
trade. A [design scout](skills/brand-discovery/references/design-scout.md)
then finds reference sites and writes a template search brief: the Land-book
filters, Awwwards categories and neighbor trades that get the builder close
to the right template.

`scripts/discovery_pdf.py` builds it (any number of sending agencies, logo
optional, English or Spanish) and reads returned copies back, flagging blanks,
conflicts and flattened copies. It needs `pip install -r
skills/brand-discovery/scripts/requirements.txt`; nothing else in the
pipeline does. Nothing is hosted: you send the file yourself, and agency
profiles and client answers stay out of this repo.

### 1 · `client-web-delivery` — intake & handoff
A repeatable five-stage workflow for shipping a client site. It starts from a
**PRD** (read if supplied, never overwritten; drafted from
[`assets/prd-template.md`](skills/client-web-delivery/assets/prd-template.md)
otherwise) that records the site's business intent. Its signature
artifacts are the **setup-list** (everything you need *from* the client) and
the **architecture-plan** (the smallest stack that requirement actually needs:
Astro, Cloudflare static or Worker, database none / Supabase / Convex, auth,
R2 only for post-launch uploads). When a near-final pitch is live, it builds
the **pitch kit** the seller hands the owner: a two-page plan poster with a
logo QR to the live pitch, and a contract-questions sheet
([`references/pitch-kit.md`](skills/client-web-delivery/references/pitch-kit.md)).
After SEO it runs once more to write `deliverables/client-handoff.md`.
Everything in `deliverables/` is gitignored in the client project, so prices
and terms never reach the repo. Ships with templates in
[`assets/`](skills/client-web-delivery/assets/).

### 2 · `clone-intake` — the gate in front of cloning
A checklist. A DOM dump is a photo of one frozen moment — it carries no fonts,
no motion, no hover states. The live URL carries the real source; the video
carries the animation. This step refuses to start a clone until it has all
three, or an explicit note of what will be guessed without them.

### 3 · `clone-workflow` — clone, then rebrand, then connect — as verified phases
The core skill. **Phase A**: port the fetched source *close to verbatim* — same
class names, same CSS values, the template's own colors, fonts, copy and
images — at a clearly separate route, and verify it against the screenshot and
video section by section. **Phase B**: only then, swap content — copy, images,
links, logo, brand colors — with each section mapped to the PRD's intent in
`section-purpose-map.md` and any addition built from the template's own
buttons, fonts, spacing and section patterns
([`references/intent-aware-rebrand.md`](skills/clone-workflow/references/intent-aware-rebrand.md)).
It never restructures layout inherited from Phase A without approval.
**Phase C**: only then, connect what `architecture-plan.md` selected. Wiring a
form is not permission to redesign the card. Also covers reading motion out of
a video with `ffmpeg` contact sheets, and content-integrity rules for the
rebrand.

### 4 · `launch-audit` — ship / don't-get-sued gate
Runs on the **production build**, not the dev server. Two halves: technical
ship-readiness (non-empty view-source, 404, titles, OG, schema, canonical,
robots, sitemap, `lang`, alt text, no exposed source maps or secrets) and
legal (a privacy policy that discloses data collection + AI use + third-party
processors; testimonials that are actually real). Ships with
[`scripts/audit.sh`](skills/launch-audit/scripts/audit.sh).

### 4b · `client-site-security` — the security test
Runs after the launch audit, on the host that actually answers for the domain
and against the live database, never on a write-up or the repo alone. Proves
that a stranger with the public key and a staff member with a real login can't
do what the screens say they can't: RLS and column grants, security-definer
functions, triggers, rate limits, uploads and signed URLs, headers and CSP,
auth settings, and dependencies (upgrade instead of postponing). Insider tests
run inside a transaction that rolls back. Ends with the owner's update brochure.

### 5 · `seo` — growth after launch
Full SEO / local SEO / GEO-AEO practice across the three surfaces that now
matter equally: classic search, "near me" / Google Business Profile, and being
cited by AI assistants. Detailed references for
[technical](skills/seo/references/technical.md),
[schema](skills/seo/references/schema.md),
[content](skills/seo/references/content.md),
[links](skills/seo/references/links.md),
[local](skills/seo/references/local.md),
[GEO/AEO](skills/seo/references/geo-aeo.md) and
[measurement](skills/seo/references/measurement.md), plus a
[`google-index.js`](skills/seo/scripts/google-index.js) helper.

### `motion-template`: motion-site prompts, rebuilt for the client

Motion-site prompts are written for one fictional brand, with that brand's hosted images. [`motion-template`](skills/motion-template/SKILL.md) keeps the technique and swaps the rest:

- **Technique:** it reads the prompt and names the technique ([techniques](skills/motion-template/references/techniques.md)): layered cut-out scenes, a video cut into scroll frames, a video hero, stills with effects, shaders.
- **Asset plan:** it maps every asset to the client's own work and hands the builder an [asset plan](skills/motion-template/assets/asset-plan-template.md) with models and credit costs to approve.
- **Build:** it generates each asset once, rebuilds the engine and checks it ([build and check](skills/motion-template/references/build-and-check.md)).

It's used for the options shelf and for heroes, and it isn't a step.

### `copy-bank` — the hook library steps 0 and 3 write from
Not a step. Copywriters rarely invent a strong line from nothing: they find
how the buyer already talks, match the line to how aware the buyer is of the
problem, write far more lines than they need, and let the owner's ear pick.
[`copy-bank`](skills/copy-bank/SKILL.md) is that method plus a library that
grows with every client:
[hook patterns](skills/copy-bank/patterns.md) with credited real examples and
the awareness level each fits, a [banned list](skills/copy-bank/banned.md) of
category clichés, competitor lines and every line an owner rejected (with
why), the [lines owners approved](skills/copy-bank/approved.md), and
[buyer words by trade](skills/copy-bank/industries/) with sources. Step 0
starts a per-client `language-bank.md` from web research; Phase B writes 30+
candidates from it, filters them (counter, swap, payoff, picture, truth,
banned, trademark tests), and hands the owner a shortlist. Their picks and
rejections go back into the bank.

---

## Operating principles

These run through every skill:

- **One source of truth for facts.** Phone, address, hours, prices, ordering
  URLs — one `src/data/` file, never inline in components.
- **Never invent a fact.** No fabricated prices, reviews, credentials, results,
  or hours. Placeholder + a line on the setup-list instead.
- **Direction before template.** Ask how the owner wants to come across
  before a template is settled. A template the user loves is not an approved
  direction, and a client's Instagram style is not their brand.
- **Intent before content.** The PRD says who buys and what action makes the
  business money; Phase B places content to serve that, not at random.
- **Clone before you rebrand, and verify in between.** Reinterpreting a template
  into your own component library is a redesign, even when you're trying to be
  faithful.
- **Secrets never travel over chat.** The client pastes credentials into their
  own dashboard or a vault; code references env vars.
- **Smallest architecture that works.** Astro stays. New sites default to
  Cloudflare. No database, login, or R2 unless a real requirement needs it.
  Every selected service has a written reason.
- **Green build → push → verify the live URL.** Never "push and hope."
- **Disclose AI use.** Label AI or stock imagery as illustrative, not real
  outcomes.

---

## Install

The skills are plain folders with a `SKILL.md`. Drop them where your agent looks
for skills.

### What it needs (installed for you)

| Need | Why | Required |
|---|---|---|
| Node 18+ | Runs the setup, Astro builds, Wrangler, `seo/scripts/google-index.js` | Yes |
| [`copywriting`](https://github.com/coreyhaines31/marketingskills) skill | Phase B copy | Yes |
| [`antislop`](https://github.com/miqdadbadjuber/anti-slop) pack | Slop filter on copy, UI, mobile, contrast | Yes |
| ffmpeg | Contact sheets from template motion videos (`clone-workflow`) | Yes |
| Python 3.9+ with `reportlab`, `pypdf` | The discovery PDF kit only ([requirements](skills/brand-discovery/scripts/requirements.txt)) | No |

Nobody installs these by hand. The installers below run
[`setup.mjs`](skills/client-site-pipeline/scripts/setup.mjs) after copying
the skills, and the orchestrator tells the agent to run the same script at the
start of every job. It installs whatever is missing (`npx skills add`, winget
or Homebrew, `pip`) and stops the job only if a required item still fails.
Companion skills installed mid-session load in the next session.

```bash
node ~/.claude/skills/client-site-pipeline/scripts/setup.mjs           # check and install
node ~/.claude/skills/client-site-pipeline/scripts/setup.mjs --check   # report only
```

### Claude Code

```bash
# from a clone of this repo
./install.sh            # macOS / Linux  → ~/.claude/skills/, then setup
```

```powershell
# Windows PowerShell
./install.ps1           # → $HOME\.claude\skills\, then setup
```

`--no-setup` / `-NoSetup` copies the skills only. Or copy by hand, then run the
setup:

```bash
cp -r skills/* ~/.claude/skills/
node ~/.claude/skills/client-site-pipeline/scripts/setup.mjs
```

Project-scoped instead of global? Copy into `.claude/skills/` inside the repo
you're working in.

### Claude Agent SDK

Point your skills directory at `skills/`, or copy the folders into the location
your SDK setup scans. Each skill is self-describing via its `SKILL.md`
frontmatter (`name`, `description`) — no registration step.

---

## Usage

Once installed, an agent invokes them by name. The natural entry point is the
orchestrator:

```
/client-site-pipeline
```

or just describe the job — *"start the clone workflow for this client"* — and
the agent will pick up `client-site-pipeline`, then work through
`brand-discovery` → `client-web-delivery` → `clone-intake` → `clone-workflow` → `launch-audit` →
`client-site-security` → `seo`, one step at a time, in order.

---

## Repo layout

```
skills/
  client-site-pipeline/   orchestrator — read first, enforces the order
    scripts/setup.mjs     installs the tools and companion skills the pipeline needs
  brand-discovery/        step 0 — vibe read, ask-first list, creative direction
    assets/creative-direction-template.md
    assets/questions.example.json · assets/agency-profile.example.json
    references/question-bank.md · references/feedback-diagnosis.md
    scripts/discovery_pdf.py (+ tests, requirements.txt)   optional PDF kit
  client-web-delivery/    step 1 — intake, setup-list, architecture plan, handoff
    assets/prd-template.md
    assets/setup-list-template.md
    assets/architecture-plan-template.md
    assets/client-handoff-template.md
    assets/client-handoff-visual-prompt-template.md
    references/update-brochure.md   the owner's brochure after every shipped update
  clone-intake/           step 2 — the gate in front of cloning
  copy-bank/              hook library used by steps 0 and 3 — grows with every client
    patterns.md · banned.md · approved.md · industries/*.md
    assets/language-bank-template.md
  clone-workflow/         step 3 — clone (A), rebrand (B), connect (C)
    references/intent-aware-rebrand.md
    references/image-prompts.md
    references/design-options-shelf.md
  launch-audit/           step 4 — ship / don't-get-sued gate
    scripts/audit.sh
  client-site-security/   step 4b — prove a stranger and a staff member can't
  seo/                    step 5 — SEO / local / GEO-AEO
    references/*.md
    scripts/google-index.js
install.sh · install.ps1  copy skills into your agent's skills directory
CONTRIBUTING.md           how the skills are structured and edited
CHANGELOG.md
```

---

## License

Proprietary — see [LICENSE](LICENSE). All rights reserved.
