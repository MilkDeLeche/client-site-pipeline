---
name: clone-workflow
description: Phase A ports a licensed template (Temlis, Envato HTML/CSS/JS, MotionSites, Webflow, Framer) into Astro or React. The only change is framework syntax. Class names, CSS values, DOM, copy, colors, fonts, images, and the template's motion scripts stay. Phase B rebrands that port later, only when the builder asks, guided by the PRD (references/intent-aware-rebrand.md), then Phase C connects only what architecture-plan.md names. Use when handed a template, a DOM dump, a screenshot, or a motion video. A Temlis or marketplace demo with named clients is still the licensed template. Do not study it, restyle it, or start Phase B during the port.
---

# Template Clone Workflow

**Pipeline step 3** (`client-site-pipeline`, steps 0–5). Previous: `clone-intake`. Next: `launch-audit`. If the live URL, repo `.txt` dump, or motion video is missing, go back to `clone-intake` first. Do not start Phase C without `architecture-plan.md`.

Turn a real website into a client-ready mockup for a different business, in Astro,
at near-100% visual fidelity — then swap the content.

## The idea

The reason this works is that **no single input is enough on its own.** Each
input carries information the others are missing:

| Input | What it carries | What it CAN'T tell you |
|---|---|---|
| **Code** (computed-style DOM dump, `.txt` in the repo) | Exact structure, spacing, sizes, radii — at the scroll/hover freeze you copied | Fonts, motion, original JS/`data-*` hooks |
| **Live URL** | Source HTML, CSS, JS (`data-tilt`, scrub, real class names) | Exact computed px at a given scroll |
| **Screenshot** | Typeface, true colors | Precise measurements, anything animated |
| **Motion video** | Every animation, transition, scroll behavior | Precise measurements |

> **The key insight, in the client's words:** *"most of the styles that I want are
> rendered — they are not in the code."*
> A DOM dump is a snapshot of one frozen moment. Hover states, scroll reveals, nav
> transformations, marquees, parallax — none of it is in there. That's why the
> video exists, and why it is not optional.

If the user supplies only one or two of the three, say which one is missing and
what will be guessed without it, then proceed.

**Fourth input (new, required):** the **live URL**. The dump is a freeze of
computed sizes. It is not the site's source. Fetch the page and its CSS/JS for
`data-*` hooks, tilt/scrub math, and real class names. TypeUI DESIGN.md files
are tokens only — they do not replace the URL or the video.

**If the template turns out to be a live site you can fetch** (most are), the
fetched HTML + CSS is not "one more input among four" — it is the **primary
source**, ranked above the DOM dump and above your own judgment. See the gate
below before writing a single line of your own CSS.

---

## The non-negotiable gate: Phase A is a port. Phase B is a rebrand.

Phase A and Phase B are different jobs. Doing both in one pass is a failed clone.

**Phase A — port the licensed template into Astro or React.** You are a porter. You are not the designer. The builder already bought the design (Temlis, Envato, MotionSites, Webflow, Framer, or another marketplace). Your job is to rewrite that HTML/CSS/JS in the framework this job needs, so the page can be picked apart later. Astro when the job is pages. React when the job is an app or the builder says React. If `architecture-plan.md` already names the framework, use that. If it could be either, ask once. Do not assume Astro. Do not add Supabase during the port. Supabase is Phase C, when the plan says this job stores records or needs logins.

**Phase B — rebrand.** Swap copy, images, links, logo, and brand colors. It does not start in the same pass as Phase A. It starts only after Phase A is verified and the builder asks for the rebrand. "Clone it," "I'll rebrand later," and "I need it so I can pick and pull" are Phase A. They are not permission to begin Phase B.

Before the first line of framework code, write this and then follow it:

`Phase A port. Source: <files or URL>. Framework: Astro or React. Phase B: not started.`

### What counts as the source

| The builder handed you | What it is | What you do |
|---|---|---|
| HTML/CSS/JS files (an Envato zip, a Temlis export, a Webflow export) | The licensed template | Port those files. They outrank the live URL, a screenshot, and your judgment. |
| A URL they say they bought or licensed, including a demo on its own domain | The same template, staged to look finished | Fetch its HTML/CSS/JS into `reference/template/` and port that. |
| Some other company's live site, and they did not say they own a license | A reference brand | Study only. Do not port it. |

Named clients, a team, a phone number, and a custom domain are normal on a Temlis or marketplace demo. Those signs do not flip a licensed template into a reference brand. Do not answer with what you would take from it. License settled that question: reproduce the template.

### The only edits Phase A allows

The framework requires a syntax change. Nothing else changes.

- `.html` becomes `.astro` or `.jsx` / `.tsx`.
- `<style>` and `<script>` move into that framework's slots.
- Class names, CSS rules, DOM nesting, breakpoints, and pixel values are copied. Do not rename classes. Do not invent tokens. Do not replace a size with `clamp()` or a fluid scale.
- Copy, colors, fonts, and images stay the template's, even when a PRD or client data file already exists.
- Motion stays the template's own scripts (GSAP, Lenis, Splide, or whatever shipped in the zip). A hand-rolled fade-in is a different design. If a script cannot run, stop and name the script before you replace it.
- Image paths may be retargeted so the copied assets load.
- **The template seller's tracking comes out.** This is required on every port, and it is not a redesign. Remove pixels, analytics snippets, and domain-verification tags whose account is the seller's. A Meta/Facebook pixel (`fbq`, `fbevents.js`), a `facebook-domain-verification` meta tag, and a third-party analytics tag such as visitors.now are the usual ones. Search the source for any other tag manager or verification ID that is not this client's. Tell the builder what you removed: those tags are tied to the seller's accounts and would send this client's visitors' data to the seller. Motion scripts stay. This client's own analytics is added later, from `architecture-plan.md`, behind the cookie banner.

A new component library, a cleaned-up layout, a dropped section, or a "faithful impression" is a redesign. Reset to the source files.

Place the port at `/` while nothing else exists, or at `/design-1/` / `/template/` once other routes exist. If a rebrand already exists, move it to `/wip/`. Do not build the port on top of it.

**Phase A is done when the running page matches the template section by section** (screenshot and video, step 3 below). A successful build is not done.

**Phase B — Rebrand. Starts only after Phase A is verified** against the screenshot and video, and the builder asks for it. The first action, on every template, is `copy-bank`: research Reddit, forums, reviews, and the web for how this niche writes headlines and taglines, and save the buyer words, before any line is written. An existing trade file does not skip that research. Phase B then changes **content only** — copy, images, links, logo, and brand colors once the client's identity calls for it. Fonts stay the families and weights the template loads unless the builder directs a brand font. It does **not** touch layout, spacing, or DOM structure inherited from Phase A unless the builder explicitly asks for a structural change. When the PRD shows a need the inherited layout can't meet (a missing CTA, a section the funnel needs, a section with no truthful content), propose it in the rebrand plan and build it only from the template's own grammar: its button variants where it places buttons, its fonts, its spacing, an existing section pattern. See `references/intent-aware-rebrand.md`.

### Red flags that mean you skipped the gate

Catch these in your own work before the user has to:

- You wrote new CSS class names instead of reusing the fetched stylesheet's.
- You built a `clamp()`-based fluid type scale instead of transcribing the
  source's actual sizes at each breakpoint.
- Brand colors, fonts, or client copy appear in the same commit/pass as the
  initial clone.
- A section from the reference is missing, simplified, or "improved" with no
  note explaining why (e.g. the content genuinely doesn't apply to the client
  — that's a Phase B decision, not something to pre-decide in Phase A).
- The motion feels like a generic fade-in-on-scroll rather than what the video
  actually shows.

If you notice any of these in progress, stop and say so — don't quietly
continue and hope it reads as "close enough."

### If you're reviewing another agent's clone and it failed this gate

Say exactly what's wrong, not just "try again":

> Stop. You redesigned. Reset to the fetched source in `reference/template/`
> (or the live URL if that doesn't exist), keep the template's own colors/
> fonts/copy, and don't touch client styling until template QA passes against
> the screenshot and video.

### Do not delegate Phase A

Never hand Phase A — the verbatim clone (markup, CSS, DOM nesting) and its
section-by-section screenshot QA — to a subagent. Checking a subagent's work
afterward is the backup plan, not the plan: reviewing a redesign still burns
the context the delegation was supposed to save, and then you rebuild it
anyway once it fails the gate. **The parent agent ports the fetched source
and diffs it, in this conversation.**

Subagents may still do mechanical work that carries no fidelity judgment:
downloading images, ffmpeg compression, scaffolding an empty Astro project,
fetching live HTML/CSS into `reference/template/`. "Faithfully reproduce this
layout" is not a valid subagent prompt — it is exactly the instruction a
subagent will quietly "improve" into a redesign.

Context pressure is not an exception. If the page is huge, clone it section
by section in this thread. Do not offload the layout to another model to
"save context" — that is how a redesign gets shipped as done.

### "Verified" is evidence, not a claim

You may not tell the user Phase A is done unless you — personally, in this
conversation — compared:

- Header/nav structure against `reference/template/` or the live URL, not
  against another agent's description of it.
- One screenshot crop per major section against the running clone.
- The red-flag list above: invented class system, `clamp()` type, client
  content mixed in, missing/simplified sections.

A green `astro build` does not count. "No fake testimonials" does not count.
Another agent's "I verified it" does not count. If you didn't open the source
and look, you didn't verify.

---

**Where you sit when you copy the dump matters for numbers, not for whether
the HTML exists.** A top-of-page copy of `<main>` often includes later
sections as tags, but cards still off-screen may dump as `clip-path: inset(100%)`
or `opacity: 0`. For a section redline, scroll until that section looks
settled, then save a `.txt` in the repo (chat truncates). See `clone-intake`.

---

## Intake (do this before step 1)

Follow the `clone-intake` skill. Do not start cloning until you have, or have
named as missing:

1. Live URL
2. JSX/HTML dump as a repo `.txt` (full page and/or per-section, scrolled there)
3. Motion video

---

## The steps

### 1. PRD first

If the supplied file is only a URL (or a URL plus a few notes), it is a seed, even
when named `PRD.md`: keep its bytes (copy it to `PRD.seed.md`), research, and write
`PRD.md` at status `draft`. If a full PRD was supplied, read it and keep it; never
overwrite it. Otherwise research
the target business (their site, Instagram, delivery listings, review sites,
local directories) and write `PRD.md` from `client-web-delivery` →
`assets/prd-template.md`: what they sell and to whom, what visitors must believe,
the one action that makes money, real differentiators, tone.

Do it **first** so the rebrand pass is a lookup, not an invention. The PRD never
changes Phase A.

Put every business fact in **one data file** (see `src/data/`), never inline in
components. Phone, address, map link, ordering URLs — one source of truth.

### 2. Port the template from the code

This is Phase A above, and only Phase A. Read the licensed HTML/CSS/JS and write the same document in Astro, or in React when that is the project framework. Copy the class names, CSS rules, DOM nesting, and measured values. Do not restructure. Do not improve. Do not re-derive sizes through a new class or type system. The page should look like the template, not like an interpretation of it.

### 3. Verify against the screenshot, and fix

This step is not optional and it is where the real errors surface. On the project
this workflow came from, the screenshot revealed:

- The display font was a **Didone serif**, not the light sans the dump implied
  (dumps carry no `font-family` at all)
- Exact colors, sampled per-pixel rather than guessed
- A footer that was dark, not cream
- Sections that existed but weren't in the truncated paste

### 4. Apply the motion from the video

See "Reading a motion video" below. Do this **last** — animating a layout that's
still wrong is wasted work.

### 5. Rebrand

This is **Phase B** — do not start it until Phase A (step 3's verification) has
passed and, ideally, the user has said the template matches. Swap content only:
copy, images, links, logo, brand colors and fonts. **Never touch layout or DOM
structure** unless explicitly asked. If the client says "only replace images,
not the template," that means the `<style>` blocks stay byte-identical — prove
it by only editing frontmatter and markup.

Swapping content is how you *implement* Phase B. It is not the definition of
done: Phase B is done when someone in the client's target buyer group sees, on
the first screen, that the site is for them, what they'd get, and real proof of it.

**Phase B strategy gate.** Before the first substitution, read `PRD.md`,
`creative-direction.md`, the facts file and `architecture-plan.md`, and open
`references/intent-aware-rebrand.md`. Run it as the senior room it describes
(strategist, copywriter, art director, UX lead). Open every client file and
write `media-inventory.md`: what is really in frame, never judged by the
filename. Inventory the template's design grammar and write
`section-purpose-map.md`: each inherited section and CTA mapped to its
business purpose, approved copy, real proof, fitting media and the action it
drives. Present a short rebrand plan, and build structural changes only after
approval. If the PRD or `creative-direction.md` is missing, client-facing
Phase B is blocked. A draft of either still allows the research, the media
inventory and the rebrand plan; the plan is how they get approved. When the
clone's look conflicts with the approved direction, raise it as a `CONFLICT`
in the rebrand plan (a better template, or an approved controlled change),
never as a silent restyle.

### 5b. Responsive and cross-browser audit (end of Phase B)

Before the Delivery Gate, on the production build: every page at 320, 360,
390, 768, 1024 and 1440 in Chromium and in **WebKit (Safari's engine)**, the
second language at the phone widths, with `scripts/responsive_audit.py`. It
scrolls like a person (smooth-scroll libraries undo `scrollTo`), then flags
pages wider than the screen (and names the culprit), blank bands it confirms
with a screenshot, any character a phone may draw as an emoji (iOS turns ↗,
★, ✓ and the like into color emoji: icons are always inline SVG), and the
site's own errors. Diagnose each one (Phase A copy
first: ours or the port?), fix it at its cause, scoped to its breakpoint, and
re-run the whole matrix. Method, causes seen so far and the done-when:
`references/responsive-audit.md`. Re-run it after Phase C and whenever the
builder reports something on a phone.

### 6. Connect functionality — Phase C

Starts only after Phase B. Read `architecture-plan.md` and implement **only** what it selected: database, auth, R2, booking, API routes, admin, CMS, forms, integrations. If the plan says `none`, do not add that system.

Phase C does not redesign the visual system. A verified booking card may be wired to Convex or Supabase. It does not become a different layout because a modal would “look better.” Layout, spacing, and DOM inherited from Phase A stay unless the user explicitly asks for a structural change.

A contact form that only sends email does not get a database. Runtime uploads go to R2; build-time images stay in static assets. Private files are authorized before they are served. Secrets stay in env vars / the host’s secret store, never in the browser bundle or chat.

---

## Reading a motion video

Requires ffmpeg (`winget install Gyan.FFmpeg`, once per machine, forever).

Reading frames one at a time is slow and burns context. **Tile them instead** —
survey wide, then zoom narrow.

```bash
# 1. SURVEY — whole video at 1fps as a 6x4 grid. One image, entire timeline.
ffmpeg -i motions.mp4 -vf "fps=1,scale=300:-1,tile=6x4" -frames:v 1 contact.png

# 2. ZOOM — one moment at 10fps, cropped to the region that matters.
ffmpeg -ss 18.2 -t 2.6 -i motions.mp4 \
  -vf "fps=10,crop=1884:420:0:0,scale=440:-1,tile=4x6" -frames:v 1 detail.png

# Probe first if you need duration / resolution:
ffprobe motions.mp4
```

`crop=W:H:X:Y` is worth learning — cropping to just the nav or just the hero
before tiling makes small motions readable at thumbnail scale.

### Writing the motion down before building it

For each animated element, record: trigger, properties, start → end, duration,
delay/stagger, easing, and **a confidence level**. Mark each as `high` (visible
directly in frames), `medium` (inferred), or `guess` (pattern-matching). Say what
you assumed on every guess. Three honest guesses beat nine confident fabrications.

### Motion implementation rules

1. **No new dependencies.** CSS + IntersectionObserver covers almost everything.
2. **One source of truth for timing** — a single `--motion-*` custom property
   block. The feel gets tuned there, not hunted across files.
3. **Animate `transform`, `opacity`, `filter`.** Never `top`/`left`/`width`/`height`.
4. **Fail visible.** The hidden start state must come from a class JS adds
   (e.g. `.motion-ready`), never baked into base CSS. If the script dies, content
   still reads instead of being stranded at `opacity: 0`.
5. **Respect `prefers-reduced-motion`** — land elements in their final state
   immediately, never stranded.
6. **Clean up** — disconnect observers, remove listeners on teardown.

### Motion hiding in the markup

Sometimes the code *does* encode the animation, and it's a gift. On one design every
headline word sat in its own `overflow: clip` wrapper containing an inner div —
that's a masked word-reveal, spelled out. The giveaway confirming it:

```css
@media (prefers-reduced-motion: no-preference) { .wrapper { padding-bottom: 3px } }
```

Padding added *only when motion is allowed* exists to stop descenders being shaved
mid-animation. If you see that pattern, you've found a mask reveal.

---

## Folder conventions

```
PRD.md                          business intent (who buys, the action that makes money); read, never overwritten
section-purpose-map.md          Phase B: design-grammar inventory + why each section says what it says
src/data/<client>.ts            every business fact, one place
reference/template/             fetched real HTML/CSS/JS, when the template is a live site — primary source for Phase A
src/pages/index.astro           concept picker (links every design) — or the Phase A template clone, before rebrand begins
src/pages/design-N/index.astro  one page per concept
src/pages/designs/index.astro   options shelf for the owner, finished designs only (references/design-options-shelf.md)
src/components/designN/         components, namespaced per concept
src/styles/designN.css          tokens + motion block, per concept
public/assets/designN/          that concept's art
assets/reference/               screenshots + videos (not served)
```

If a rebrand attempt already exists when you're asked to redo the template
clone properly, move it aside (e.g. `/wip/`) rather than deleting it or
overwriting it with the faithful clone — the user may still want to compare or
recover content from it.

Each design is fully self-contained, so concepts can't bleed into each other and
losing one never touches the others. Every design links back to the picker with a
button styled in **its own** design language.

Keep reference material out of `public/` — it ships to the CDN otherwise. One
project shipped a 179MB bundle that way; moving it out took it to 1.8MB.

---

## Gotchas paid for in real time

- **The 50k paste limit.** Big DOM dumps get truncated mid-file, usually inside a
  huge inline SVG. Don't re-paste — have the client save it to a `.txt` in the repo
  and read it from disk. Same for screenshots: a file path beats a chat attachment.
- **Media queries reveal truncated structure.** When a paste dies early, the
  `@media` block at the top still names IDs from sections you never received —
  carousel arrow positions, grid columns, footer layout. You can reconstruct a
  surprising amount from those rules alone.
- **`overflow-x: hidden` on `html`/`body` kills vertical scrolling.** Hidden on one
  axis forces the other to `auto`, making those elements scroll containers. Use
  `overflow-x: clip` — it contains horizontal bleed without creating one.
- **Percentage margins resolve against the containing block**, not the element. A
  negative-margin full-bleed trick computed against the wrong box silently becomes
  zero. Use absolute lengths or a CSS variable holding the resolved width.
- **Full-page screenshot tools break on scroll-driven sites.** Sections overlap,
  the bottom half comes back blank, and heroes get captured mid-transition — on one
  project that made a hero look like it had no text when it did. Trust the video
  over the screenshot for anything animated.
- **JSX whitespace leaks into rendered text.** `{value}\n{suffix}` renders as
  `730 +`, not `730+`. Use a single template literal.
- **Astro inlines small scripts and stylesheets** rather than emitting separate
  files. Don't conclude an asset "isn't shipping" because `dist/_astro/` looks
  empty — grep the HTML.
- **Fonts are never in a computed-style dump.** Always identify the typeface from
  the screenshot, zooming in on a heading if needed.

---

## Content integrity when rebranding

- Don't invent press credentials. If the reference has a Vogue/Forbes logo row and
  the client has none, swap it for something true — where they're actually
  reviewed, or their ordering partners.
- Don't fabricate named testimonials. Paraphrase praise that recurs in their real
  public reviews and attribute it to the platform, not to an invented person.
- Flag unverified facts rather than shipping them silently. Hours in particular
  tend to disagree across sources — mark them and confirm with the owner.
- Placeholder art should be dimension-exact so swapping in the real photo can't
  shift the layout. In a near-final pitch, use a labeled illustrative image or hide
  the slot; never ship visible placeholder art.
- AI images (e.g. Krea) may fill mood and gaps, styled like the template's
  photography, but never stand in for the client's own projects, team, results
  or reviews, and never hold a claim slot (hero, services, proof) when real
  client work exists for that claim. Label them illustrative where they could
  be mistaken for real work, and put "send your real photos" on the setup-list.
- A near-final pitch never says preview, prototype, demo or coming soon, in copy,
  alt text, titles or form messages.
