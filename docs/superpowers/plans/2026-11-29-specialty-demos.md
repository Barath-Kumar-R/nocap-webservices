# NoCap Specialty Demos Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add 15 original specialty demo sites (23 to 37: dentistry, women's health, skin, children, eyes) and a specialty filter on the portfolio page, with no real names or references anywhere in the repo.

**Architecture:** Each page is a single self-contained HTML file written from a brief by a Haiku implementer, gated by `tools/check.cjs`, reviewed by the coordinator, then committed. The coordinator alone edits shared files (`tools/demos.json`, `index.html`, `tools/check-index.cjs`, `README.md`). After all pages exist: screenshots and thumbnails, then portfolio integration, then final verification.

**Tech Stack:** Static HTML/CSS/JS, Google Fonts, Node 22 with the pre-installed Playwright (CommonJS scripts), Python 3 with Pillow.

**Spec:** `docs/superpowers/specs/2026-11-29-specialty-demos-design.md` (the 22-demo rules live in `docs/superpowers/specs/2026-10-27-portfolio-upgrade-design.md`).

## Global Constraints

- One self-contained HTML file per demo (inline CSS/JS); the only external resource is the Google Fonts link. No photos or stock imagery: CSS and inline SVG only. Front-end only, no backend.
- **No real names or references anywhere in the repo:** page text, titles, comments, alt text, class names, file names, README, specs, plans, tool config, commit messages. Every clinic and doctor is invented. The research stays outside the repo.
- Own colour values (use a source's palette only as a mood). Own copy. Own artwork.
- All 37 heading+body font pairs unique; the first two `family=` values in the Google Fonts link equal the pair pinned in `tools/demos.json`.
- Exactly one `data-signature` element per page; one primary CTA per screen; at most 6 distinct nav links (logo and CTA excluded); at most 7 `h2`.
- Mobile: sticky call/book bar (`.nc-bar` from the polish block); tap targets at least 44x44 at 390px; no horizontal scroll at 320, 390, 1280, 1920.
- Body text at least 16px; every `p` at least 14px; any paragraph over 80 characters at least 16px; any text element at least 14px; WCAG AA contrast; visible keyboard focus.
- Content visible without JS (`h1` and every `h2` visible with JS off); `prefers-reduced-motion`: no infinite animation and at most 3 `requestAnimationFrame` calls a second when idle; transitions 600ms or less; no autoplay sound; no scroll hijacking; offline (fonts blocked) shows no uncaught error and a visible `h1`.
- Copy: banned words elevate, unlock, seamless, cutting-edge, revolutionize, "smile journey"; no emoji (inline SVG icons); short plain sentences; Rs prices, Indian phone format `+9198XXXXXXXX`, WhatsApp `https://wa.me/9198XXXXXXXX`; locality names as location labels.
- Healthcare copy: no cure or result guarantees, no "best" or "number one" claims, no before-and-after of real people, no dosages, named vaccines or drug brands, no advice; schedules and procedures are described as typical with a note that the doctor confirms the details.
- Work on `main-ag7yrd`, one commit per page, push there. No pull request and no push to `main` without explicit approval. Commit trailers: `Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>` and `Claude-Session: https://claude.ai/code/session_01Nt7bK1ArPE9mdjWdJ8kMT8`.

## Review Focus

1. A specialty filter combined with a style filter that has no cards (for example Eyes with Tech): expected a visible "No demos match" line and a "Show all" button, never an empty gap. Tested in Task 8 (`specialty` check).
2. JS off: the content inside each signature widget (price list, life stages, age stops, chart rows) is still readable. Tested per page in each batch review (JS-off read of the signature region).
3. A visitor opens one page offline or with Google Fonts blocked. Covered by the `offline` check in every batch.
4. 320px phones and 1920px monitors: covered by the `overflow` check in every batch.
5. An invented name that resembles a real clinic, or a real name that slips in through copy or code. Tested in Task 0 (name search) and by `leakscan.sh` before every commit.

---

## Page Contract (given verbatim to every implementer)

You are building ONE demo page for NoCap Webservices, a design portfolio. The clinic is fictional. Read these existing pages first for structure and tone: `02-still-dental-minimal.html` and `14-clarity-dental-modern.html`. Then write your page from your brief.

1. File: the exact file name in your brief, in the repo root. One file, inline `<style>` and `<script>`.
2. `<html lang="en">`; `<meta charset>`; `<meta name="viewport" content="width=device-width, initial-scale=1.0">`; `<title>{Clinic name} · {Locality}</title>`; `<meta name="description" content="{Clinic name}, a fictional {what it is} in {Locality}. Design portfolio piece, not a live business.">`.
3. Fonts: `preconnect` links plus one Google Fonts `css2` link with `display=swap`. The FIRST family is your heading font and the SECOND your body font, exactly as in your brief. Give each a fallback stack.
4. Structure: one `h1`; at most 7 `h2`; a `<nav>` with at most 6 links besides the logo and the booking button; a contact section with `id="contact"` holding the hours, locality and Chennai address line, a `tel:+9198XXXXXXXX` link and a `https://wa.me/9198XXXXXXXX` link.
5. Exactly one element with `data-signature="{id}"` (id from your brief). It must behave as the brief's "Observable" says, work by keyboard, leave the page fully readable, and fall back to readable static content with JS off or reduced motion.
6. Type and tap: body 16px or more; every paragraph and every text element 14px or more; paragraphs over 80 characters 16px or more; buttons, CTAs, phone and WhatsApp links at least 44x44 at 390px; strong contrast; visible focus.
7. Motion: only the signature moves. Nothing loops forever under reduced motion; no requestAnimationFrame loop; transitions 600ms or less. Reveal-on-scroll styles must never hide an `h1` or `h2` when JS is off.
8. Look and copy: asymmetric, varied section layouts; designed mobile layout (not just stacked); inline SVG illustration instead of photos, specific to the specialty (no generic avatar figures); no emoji; no purple-to-blue gradients, gradient-text headlines or rows of identical shadowed cards as the whole page; short specific copy with invented but plausible local detail; banned words never; healthcare rules from the plan's Global Constraints.
   - **Labels:** no small all-caps or letter-spaced label above a heading that repeats the heading, and no numbered labels ("01 ·") unless the content really is a sequence. The hero may carry one small label when it holds real information, such as the locality.
   - **Headlines:** no single-word italic or colour accent inside any `h2`. At most one accent in the whole page, in the hero, on a phrase of three or more words.
   - **Services:** do not default to a grid of equal bordered boxes with a small icon each; vary the form (list with prices, bento, rows, tabs, stacked bands) to suit the page.
8a. Phone (390px): the `h1` and the primary booking button are both visible in the first screen above the sticky bar; no illustration comes before the `h1` in the order of the page; the navigation fits in one row (or is compact); the header's own Book button is hidden on phone because the sticky bar already carries Book.
8b. The first `<p>` in the document must be a body-text paragraph set in the body font (`tools/shoot.cjs` checks the fonts on the first `h1` and the first `p`). Use a `div` or `span` for small labels, not a `p`.
8c. Contact numbers are placeholders only: `tel:+9198XXXXXXXX`, `https://wa.me/9198XXXXXXXX`, displayed as `+91 98XXX XXXXX`. Never write invented digits (they may be a real person's number).
8d. Never put the `hidden` attribute in the markup of content that script later reveals (a tab panel, a stop, a stage): with JS off it would stay hidden. Show everything in the markup and let the script hide what it must. Content that only works with script (tab buttons, sliders) is hidden without script instead.
8e. Do not add your own `<noscript><style>` block before applying the polish (the script writes into the page's last `<style>` and adds its own noscript fallback).
9. Never use a real clinic, doctor, brand, template or website name, in any form, anywhere in the file.
10. Last step: `node tools/apply-polish.cjs <file> --bg=<dark brand colour> --fg=<light colour> --accent=<primary button colour> --book=#contact`. Then `node tools/check.cjs <file>` until every line is PASS (fix the page, not the checker).
11. Touch only your page file. Do not run git. Do not edit `tools/`, `index.html` or any other page.
12. Final reply, short: file name, the check.cjs summary line, anything you could not make pass and why, and the card line for the portfolio (style tag, one sentence, a badge of at most 3 words, locality).

## Review checklist (the coordinator runs this on every page)

- [ ] `node tools/check.cjs <file>` all PASS
- [ ] `/tmp/claude-0/-home-user-nocap-webservices/d1c72f1a-16ac-5878-a63a-6bfcf078be45/scratchpad/leakscan.sh <file>` prints `leak scan clean`
- [ ] Risky-claim grep prints nothing: `grep -inE "guarantee|\bcure[sd]?\b|best (dentist|clinic|doctor)|number one|#1|100%|\b[0-9]+ ?mg\b|dosage" <file>`
- [ ] Screenshots viewed (1280 wide and 390 phone): `node tools/shoot.cjs <file> --out=<scratch dir>`
- [ ] Placeholders only: `grep -noE "(tel:|wa\.me/)\+?[0-9X]+" <file>` shows only `+9198XXXXXXXX` and `9198XXXXXXXX`
- [ ] The signature exercised once with Playwright (pointer, click or keyboard) and the "Observable" confirmed
- [ ] JS-off read of the signature region (Playwright with `javaScriptEnabled: false`): its content is readable
- [ ] No AI tells (labels, numbered markers, single-word accents, icon-box grids); layout visibly differs from the other pages in its batch; copy plain and specific
- [ ] Phone shot: `h1` and Book visible in the first screen, nav on one row, no illustration before the `h1`

If a page fails, send the implementer one concrete fix list. After two rounds, the coordinator rewrites the page.

---

## Task 0: Preflight (names, fonts, tooling)

**Files:**
- Modify (only if a name changes): this plan, the spec, the briefs below

**Interfaces:**
- Produces: confirmed clinic names and file names used by Tasks 1 to 5.

- [ ] **Step 1: Search each of the 15 names.** A Haiku worker runs a web search for each invented clinic name with "clinic" and Chennai, and reports for each: no match, a small unrelated match, or a prominent real clinic with that name. The coordinator judges. Expected: no prominent match. On a prominent match use the fallback in this table, and update spec, plan, file name and `data-signature` text accordingly:

| 23 | 24 | 25 | 26 | 27 | 28 | 29 | 30 |
|---|---|---|---|---|---|---|---|
| Tessera Dental Studio | Cedar and Cream Dental | Dr. Rao's (rename doctor) | Fernwood Women's Health | Turmeric Women's Clinic | Peony Women's Practice | Clay Skin Clinic | Kiln Skin and Laser |

| 31 | 32 | 33 | 34 | 35 | 36 | 37 |
|---|---|---|---|---|---|---|
| slate skin. | Hopscotch Paediatrics | Marigold Children's Clinic | Gumdrop Paediatric Centre | Optotype Eye Studio | Golden Hour Eye Centre | Harbour Laser Vision Clinic |

- [ ] **Step 2: Confirm all 30 font families exist on Google Fonts.** Run:
  `for f in "DM+Serif+Display" "Hanken+Grotesk" "Newsreader" "Albert+Sans" "Onest" "Literata" "Bodoni+Moda" "Mulish" "Gabarito" "Be+Vietnam+Pro" "Spectral" "Mukta" "Gloock" "Instrument+Sans" "Familjen+Grotesk" "Schibsted+Grotesk" "Urbanist" "Rubik" "Lilita+One" "Lexend" "Poppins" "Hind" "Comfortaa" "Noto+Sans" "Young+Serif" "Inter+Tight" "Epilogue" "Overpass" "Josefin+Sans" "Open+Sans"; do printf "%s " "$f"; curl -s -o /dev/null -w "%{http_code}\n" "https://fonts.googleapis.com/css2?family=$f&display=swap"; done`
  Expected: every line ends 200. Replace any family that fails with a similar one that returns 200 and is not used by any pair in `tools/demos.json`.
- [ ] **Step 3: Confirm the tooling runs.** Run: `node tools/check.cjs 02-still-dental-minimal.html` Expected: ends with a SUMMARY line and every check PASS. Run: `/tmp/claude-0/-home-user-nocap-webservices/d1c72f1a-16ac-5878-a63a-6bfcf078be45/scratchpad/leakscan.sh` Expected: `leak scan clean`.
- [ ] **Step 4: Commit** any rename: `git commit -m "Plan: final clinic names"` (skip if nothing changed).

---

## Task 1: Dentistry batch (pages 23 to 25)

**Files:**
- Create: `23-arcade-dental-geometric.html`, `24-sandalwood-dental-calm.html`, `25-dr-rao-dental-solo.html`
- Modify: `tools/demos.json` (coordinator)

**Interfaces:**
- Produces: three pages that pass `tools/check.cjs`; entries in `tools/demos.json` (shape `"file.html": { "fonts": ["Heading", "Body"], "signature": "id" }`); card lines for Task 8.

- [ ] **Step 1: Write the failing check.** Run: `node tools/check.cjs 23-arcade-dental-geometric.html` Expected: error "is not listed in tools/demos.json".
- [ ] **Step 2: Register the pages** (coordinator) by adding to `tools/demos.json`:
  `"23-arcade-dental-geometric.html": { "fonts": ["DM Serif Display", "Hanken Grotesk"], "signature": "shape-field" },`
  `"24-sandalwood-dental-calm.html": { "fonts": ["Newsreader", "Albert Sans"], "signature": "dawn-sweep" },`
  `"25-dr-rao-dental-solo.html": { "fonts": ["Onest", "Literata"], "signature": "cost-estimator" },`
  Run step 1 again. Expected: error "does not exist".
- [ ] **Step 3: Dispatch three Haiku implementers in parallel** (`Agent` with `model: haiku`), one per brief below, each prompt = the Page Contract + that brief.
- [ ] **Step 4: Verify and review** each page with the Review checklist. Expected: all boxes ticked.
- [ ] **Step 5: Commit and push.** One commit per page: `git add <page> && git commit -m "Demo 23: ..."` (and 24, 25), plus one for `tools/demos.json`. Run `leakscan.sh` first. `git push origin main-ag7yrd`.

#### Page 23 · `23-arcade-dental-geometric.html`
- Clinic: Arcade Dental Studio, Adyar, Chennai. Dr. Nisha Varghese. Fonts DM Serif Display / Hanken Grotesk. Style filter: bold.
- Mood: art-gallery playful. Warm off-white page; four flat colours (blush, burnt orange, cobalt, white) used as a brand device; one teal booking button. Left-aligned bold serif headline about a dental studio that looks like a gallery.
- Nav: Treatments, Cases, About, Visit + Book button. Sections: hero; "Words from patients" (three short invented quotes, no press logos); "Smile cases" (three illustrated tooth cases, previous/next buttons, no real people); "Treatments" (2x2); "Meet Dr. Nisha"; contact.
- Signature `shape-field`: hero holds at least 12 semicircles and quarter-circles in the four colours; each shifts up to 12px and rotates up to 6 degrees against the pointer, eased by CSS transitions of 400ms or less (pointer devices only, no rAF loop). Observable: moving the pointer across the hero moves the shapes; static on touch and reduced motion.
- Copy seeds: scaling Rs 1,200; filling from Rs 1,500; whitening Rs 6,000; Mon to Sat 10 to 8.
- Card: tag "Trendy & Bold"; "A dental studio that looks like a gallery, built from flat colour shapes."; badge "Pointer shapes"; locality Adyar.

#### Page 24 · `24-sandalwood-dental-calm.html`
- Clinic: Sandalwood Dental Studio, Mylapore. Dr. Kamala Sundar. Fonts Newsreader / Albert Sans. Style filter: luxury.
- Mood: spa-calm. Pale sandstone page, deep walnut text, muted brass button; thin elegant serif headline; generous space; an SVG illustration of a quiet treatment room (window light, armchair) instead of a photo.
- Nav: Care, Treatments, Dr. Kamala, Visit + Book. Sections: hero; "How we look after you" (five short reassurance lines, plain list, no numbers); "Treatments" in two families, Everyday care and Signature care, with Rs prices; one large patient quote; contact.
- Signature `dawn-sweep`: once on load a warm light gradient sweeps left to right across the hero over about 1.2 seconds (one CSS animation, one iteration) and rests. Observable: the overlay moves once, then stays; no repeat; static under reduced motion; text always readable.
- Copy seeds: check-up Rs 500; polish Rs 1,000; veneer consult Rs 800; Tue to Sun 9 to 6.
- Card: tag "Luxury & Premium"; "A calm, spa-like studio in warm sandstone and brass."; badge "Dawn light"; locality Mylapore.

#### Page 25 · `25-dr-rao-dental-solo.html`
- Clinic: Dr. Rao's Dental Clinic, Tambaram. Dr. Arvind Rao. Fonts Onest / Literata. Style filter: modern.
- Mood: clean solo practice. Pale cool grey-blue page, deep teal-ink buttons, sand accent. Split hero: headline and phone and booking buttons on the left, an abstract SVG portrait of the doctor on the right.
- Nav: About, Treatments, Prices, Questions + Book. Sections: hero; "I'm Dr. Arvind" (first-person intro); "Treatments" 2x2; "Your visit" in three steps; "Prices" with the cost estimator; "Questions" (details accordion); contact band.
- Signature `cost-estimator`: a group of treatment radio buttons (check-up, scaling, filling, root canal, crown, whitening) shows a price range such as "Rs 500 to 800" and the note "Confirmed after your exam." Observable: choosing a treatment changes the range text; arrow keys move between options; with JS off a full price table is visible.
- Copy seeds: Rs prices per treatment (check-up 500 to 800, scaling 1,000 to 1,500, filling 1,200 to 2,500, root canal 4,500 to 8,000, crown 5,000 to 9,000, whitening 5,000 to 7,000); Mon to Sat 9 to 7.
- Card: tag "Modern & Minimalist"; "A one-dentist practice with a price estimator on the page."; badge "Cost estimator"; locality Tambaram.

---

## Task 2: Women's health batch (pages 26 to 28)

**Files:**
- Create: `26-willow-womens-botanical.html`, `27-saffron-womens-friendly.html`, `28-rosemary-womens-blush.html`
- Modify: `tools/demos.json` (coordinator)

**Interfaces:**
- Produces: as Task 1.

- [ ] **Step 1: Write the failing check.** Run: `node tools/check.cjs 26-willow-womens-botanical.html` Expected: "is not listed in tools/demos.json".
- [ ] **Step 2: Register the pages** by adding to `tools/demos.json`:
  `"26-willow-womens-botanical.html": { "fonts": ["Bodoni Moda", "Mulish"], "signature": "vine-grow" },`
  `"27-saffron-womens-friendly.html": { "fonts": ["Gabarito", "Be Vietnam Pro"], "signature": "request-summary" },`
  `"28-rosemary-womens-blush.html": { "fonts": ["Spectral", "Mukta"], "signature": "stage-picker" },`
  Re-run step 1. Expected: "does not exist".
- [ ] **Step 3: Dispatch three Haiku implementers in parallel** as in Task 1.
- [ ] **Step 4: Verify and review** each page with the Review checklist.
- [ ] **Step 5: Commit and push** as in Task 1 (`Demo 26`, `27`, `28`, registry).

#### Page 26 · `26-willow-womens-botanical.html`
- Clinic: Willow Women's Health, Anna Nagar. Dr. Revathi Krishnan. Fonts Bodoni Moda / Mulish. Style filter: luxury.
- Mood: boutique soft. Off-white page, lavender and olive pill buttons, blush-peach botanical line art; a light high-contrast serif headline with italic emphasis on a clause.
- Nav: Care, Doctor, Visit + Book. Sections: hero (a text card overlapping an SVG illustration of the doctor); "Care we offer" calm list; "Dr. Revathi" profile; "Find a time"; contact.
- Signature `vine-grow`: a decorative SVG vine runs down the left margin (screens 1024px and wider only) and its stroke is drawn in proportion to scroll progress, via a throttled scroll listener (no rAF loop). Observable: 0 percent drawn at the top and fully drawn at the bottom; fully drawn and static under reduced motion; hidden on phones.
- Copy seeds: consultation Rs 700; antenatal package from Rs 2,500; Mon to Sat 10 to 6.
- Card: tag "Luxury & Premium"; "Soft serif type and a botanical vine that grows as you scroll."; badge "Growing vine"; locality Anna Nagar.

#### Page 27 · `27-saffron-womens-friendly.html`
- Clinic: Saffron Women's Clinic, Porur. Dr. Sangeetha Pillai. Fonts Gabarito / Be Vietnam Pro. Style filter: warm.
- Mood: friendly single doctor. Warm off-white page, deep navy primary button, bright blue accent, one hand-drawn orange squiggle under a headline phrase (static drawing). Centred hero headline above a wide rounded SVG illustration of a doctor with a patient.
- Nav: About, Care, Questions, Visit + Book. Sections: hero; "About me" with a reviews badge (modest invented figure); "Care we offer" six tiles (check-ups, fertility advice, menopause, pregnancy care, minor procedures, PCOS and endometriosis); "Questions" (accordion); "Book a visit" form.
- Signature `request-summary`: the booking form (name, phone, treatment select, day buttons, time) updates a "Your request" card live beside it; Submit shows a confirmation card in place, no network. Observable: typing and choosing change the card text immediately; with JS off the form area shows the clinic's call and WhatsApp links.
- Copy seeds: consultation Rs 600; ultrasound Rs 900; Mon to Sat 9 to 5.
- Card: tag "Warm & Family"; "A friendly one-doctor clinic whose booking form summarises your request as you fill it."; badge "Live summary"; locality Porur.

#### Page 28 · `28-rosemary-womens-blush.html`
- Clinic: Rosemary Women's Practice, Velachery. Dr. Meenakshi Raman. Fonts Spectral / Mukta. Style filter: warm.
- Mood: one-page blush and sage. Very pale blush background, dusty-rose serif headlines, sage green buttons, light small sans. Hero stacks two offset rounded SVG panels (the doctor, a bright room). A static notice bar for holiday closure (no scrolling ticker).
- Nav: Care, Doctor, Visit + Book. Sections: hero; "Care for every stage" with the stage picker; "Dr. Meenakshi"; "Visit us"; contact.
- Signature `stage-picker`: four life-stage tabs (Teens, Pregnancy, 40s and beyond, Menopause; `role="tablist"`) reveal that stage's services; arrow keys move between tabs. Observable: choosing a tab swaps the service cards; with JS off all four stages are listed in order.
- Copy seeds: consultation Rs 500; pap smear Rs 800; Mon to Sat 10 to 1 and 4 to 7.
- Card: tag "Warm & Family"; "A blush and sage one-pager that sorts care by life stage."; badge "Life stages"; locality Velachery.

---

## Task 3: Dermatology batch (pages 29 to 31)

**Files:**
- Create: `29-umber-skin-cream.html`, `30-ember-skin-terracotta.html`, `31-indigo-skin-wordmark.html`
- Modify: `tools/demos.json` (coordinator)

**Interfaces:**
- Produces: as Task 1.

- [ ] **Step 1: Write the failing check.** Run: `node tools/check.cjs 29-umber-skin-cream.html` Expected: "is not listed in tools/demos.json".
- [ ] **Step 2: Register the pages** by adding to `tools/demos.json`:
  `"29-umber-skin-cream.html": { "fonts": ["Gloock", "Instrument Sans"], "signature": "bento-expand" },`
  `"30-ember-skin-terracotta.html": { "fonts": ["Familjen Grotesk", "Schibsted Grotesk"], "signature": "strip-slide" },`
  `"31-indigo-skin-wordmark.html": { "fonts": ["Urbanist", "Rubik"], "signature": "weight-shift" },`
  Re-run step 1. Expected: "does not exist".
- [ ] **Step 3: Dispatch three Haiku implementers in parallel** as in Task 1.
- [ ] **Step 4: Verify and review** each page with the Review checklist.
- [ ] **Step 5: Commit and push** as in Task 1 (`Demo 29`, `30`, `31`, registry).

#### Page 29 · `29-umber-skin-cream.html`
- Clinic: Umber Skin Clinic, Nungambakkam. Dr. Divya Ramesh. Fonts Gloock / Instrument Sans. Style filter: warm.
- Mood: warm and trust-first. Light cream page, chocolate-brown serif headlines, floating pill nav. Centred hero headline between a floating credentials badge (generic, for example "MD Dermatology") and a patient quote card; wide abstract SVG skin-texture illustration under it (warm gradients, freckle dots).
- Nav: Treatments, Doctor, Questions, Visit + Book. Sections: hero; "Treatments" bento of four tiles (acne and skin health, injectables, laser, anti-ageing care); "Dr. Divya"; "Patient words"; "Questions"; contact.
- Signature `bento-expand`: each bento tile is a native `<details>`; opening one expands it in place (height transition 300ms or less) to show what it covers. Observable: clicking or pressing Enter on a tile opens it; with JS off the tiles still open natively.
- Copy seeds: consultation Rs 800; acne programme from Rs 2,500; Mon to Sat 11 to 7.
- Card: tag "Warm & Family"; "A cream and chocolate clinic whose treatment tiles open in place."; badge "Expanding tiles"; locality Nungambakkam.

#### Page 30 · `30-ember-skin-terracotta.html`
- Clinic: Ember Skin and Laser, T. Nagar. Dr. Harini Subbu. Fonts Familjen Grotesk / Schibsted Grotesk. Style filter: bold.
- Mood: terracotta magazine. Full-bleed terracotta hero with one huge short headline and an SVG skin-and-hair illustration; floating cream pill nav; blush-cream sections.
- Nav: Treatments, Results, Questions, Visit + Book. Sections: hero; overlapping three-card strip (About, Services, News); "Popular treatments" list; "Credentials"; "Questions"; contact.
- Signature `strip-slide`: the three-card strip overlaps the hero's lower edge and rises into place over the first 300px of scroll (throttled scroll listener); at rest it already sits at its final position. Observable: scrolling 0 to 300px moves the strip from 40px lower to its place; static under reduced motion.
- Copy seeds: laser hair removal session from Rs 1,500; peel from Rs 2,000; Mon to Sat 10 to 8.
- Card: tag "Trendy & Bold"; "A terracotta, magazine-style skin clinic with a strip that slides under the hero."; badge "Sliding strip"; locality T. Nagar.

#### Page 31 · `31-indigo-skin-wordmark.html`
- Clinic: indigo skin., Kilpauk. Dr. Karthik Anand. Fonts Urbanist / Rubik. Style filter: bold.
- Mood: dark and bold. Blue-black page, an oversized lowercase wordmark "indigo skin." with a pale-blue square full stop, light headline weight, SVG skin illustration on the right. A slim utility strip (hours, forms, pay online). Contrast must meet AA.
- Nav: Medical, Surgical, Aesthetic, Team + Book. Sections: hero; "What we treat"; "Dr. Karthik"; "Your first visit"; "Questions" (referral, cost, what to bring); contact.
- Signature `weight-shift`: the wordmark's variable font weight follows the pointer's horizontal position between 300 and 800 (pointer devices only, eased); fixed at 700 otherwise. Observable: moving the pointer left to right changes the wordmark's weight; always readable.
- Copy seeds: consultation Rs 700; skin biopsy Rs 2,000; Mon to Sat 10 to 6.
- Card: tag "Trendy & Bold"; "A dark clinic page with a giant wordmark that changes weight under your pointer."; badge "Variable weight"; locality Kilpauk.

---

## Task 4: Paediatrics batch (pages 32 to 34)

**Files:**
- Create: `32-skippingstones-kids-path.html`, `33-bluebell-kids-pastel.html`, `34-jellybean-kids-panels.html`
- Modify: `tools/demos.json` (coordinator)

**Interfaces:**
- Produces: as Task 1.

- [ ] **Step 1: Write the failing check.** Run: `node tools/check.cjs 32-skippingstones-kids-path.html` Expected: "is not listed in tools/demos.json".
- [ ] **Step 2: Register the pages** by adding to `tools/demos.json`:
  `"32-skippingstones-kids-path.html": { "fonts": ["Lilita One", "Lexend"], "signature": "milestone-path" },`
  `"33-bluebell-kids-pastel.html": { "fonts": ["Poppins", "Hind"], "signature": "doodle-peek" },`
  `"34-jellybean-kids-panels.html": { "fonts": ["Comfortaa", "Noto Sans"], "signature": "colour-panels" },`
  Re-run step 1. Expected: "does not exist".
- [ ] **Step 3: Dispatch three Haiku implementers in parallel** as in Task 1.
- [ ] **Step 4: Verify and review** each page with the Review checklist, plus a check that the age path copy is general and carries the "your doctor confirms" note.
- [ ] **Step 5: Commit and push** as in Task 1 (`Demo 32`, `33`, `34`, registry).

#### Page 32 · `32-skippingstones-kids-path.html`
- Clinic: Skipping Stones Paediatrics, Medavakkam. Dr. Selvi Murugan. Fonts Lilita One / Lexend. Style filter: warm.
- Mood: navy hero on a cream page, sunshine-yellow buttons, rounded shapes, a row of round stepping-stone dots as a footer motif. Big pill buttons.
- Nav: Visits, Sick today, Doctor, Visit + Book. Sections: hero holding the milestone path; "Sick today?" (a separate same-day button and a plain emergency note: go to the nearest emergency room for urgent signs); "Dr. Selvi"; "Questions"; contact.
- Signature `milestone-path`: a dotted path of eight stops (newborn, 2 months, 4, 6, 9, 12, 18 months, 2 years). Choosing a stop (radio-style, arrow keys) swaps one card: "What this visit usually covers" (three general items), "Parents often ask" (one line) and Book this visit. A note says visit ages are examples and the doctor confirms the schedule. Observable: selecting a stop changes the card; with JS off all eight stops are listed stacked.
- Copy seeds: well-child visit Rs 500; same-day visit Rs 400; Mon to Sat 9 to 8.
- Card: tag "Warm & Family"; "A children's clinic with an age-by-age visit path."; badge "Milestone path"; locality Medavakkam.

#### Page 33 · `33-bluebell-kids-pastel.html`
- Clinic: Bluebell Children's Clinic, Chromepet. Dr. Padma Natarajan. Fonts Poppins / Hind. Style filter: tactile.
- Mood: very short pastel page. A lavender-blue band carries the brand; a huge dark-green headline about gentle care for every child; one pill Contact button; an SVG nursery wall (bunting, balloons, hand-drawn animals) in place of photos.
- Nav: Care, Doctor, Visit + Contact. At most four `h2`. Sections: hero; "What we help with" three tall panels; "Dr. Padma"; contact with call and WhatsApp.
- Signature `doodle-peek`: four hand-drawn SVG animals peek in from the hero edges; each wiggles once (600ms or less) on hover, focus or tap. Observable: hovering or tapping an animal plays one short wiggle; no idle motion.
- Copy seeds: consultation Rs 450; growth check Rs 300; Mon to Sat 10 to 7.
- Card: tag "Artistic & Tactile"; "A tiny pastel page with hand-drawn animals that wiggle when touched."; badge "Doodle animals"; locality Chromepet.

#### Page 34 · `34-jellybean-kids-panels.html`
- Clinic: Jellybean Paediatric Centre, Perambur. Dr. Ashwin Menon. Fonts Comfortaa / Noto Sans. Style filter: bold.
- Mood: saturated colour panels in coral, sky, mint and butter yellow, each with a giant rounded headline; a flat 2D illustrated character set (a friendly doctor and children); floating pill nav with the phone number and a coral Book button.
- Nav: Ages, Care, Doctor, Visit + Book. Sections: hero; "Ages" three columns (0 to 1, 1 to 3, 3 to 12); "What we treat"; "Dr. Ashwin"; contact.
- Signature `colour-panels`: as each panel enters the viewport the page background eases to that panel's colour (IntersectionObserver, 400ms, no snapping, no scroll hijack). Observable: scrolling changes the page background colour panel by panel; with JS off each panel keeps its own colour.
- Copy seeds: consultation Rs 500; Mon to Sat 9 to 7, Sun 10 to 1.
- Card: tag "Trendy & Bold"; "Four bright colour panels and an illustrated cast for a children's centre."; badge "Colour panels"; locality Perambur.

---

## Task 5: Eye care batch (pages 35 to 37)

**Files:**
- Create: `35-verity-eye-chart.html`, `36-amberlight-eye-iris.html`, `37-skyline-laser-vision.html`
- Modify: `tools/demos.json` (coordinator)

**Interfaces:**
- Produces: as Task 1.

- [ ] **Step 1: Write the failing check.** Run: `node tools/check.cjs 35-verity-eye-chart.html` Expected: "is not listed in tools/demos.json".
- [ ] **Step 2: Register the pages** by adding to `tools/demos.json`:
  `"35-verity-eye-chart.html": { "fonts": ["Young Serif", "Inter Tight"], "signature": "chart-focus" },`
  `"36-amberlight-eye-iris.html": { "fonts": ["Epilogue", "Overpass"], "signature": "pupil-light" },`
  `"37-skyline-laser-vision.html": { "fonts": ["Josefin Sans", "Open Sans"], "signature": "highlighter-sweep" },`
  Re-run step 1. Expected: "does not exist".
- [ ] **Step 3: Dispatch three Haiku implementers in parallel** as in Task 1.
- [ ] **Step 4: Verify and review** each page with the Review checklist.
- [ ] **Step 5: Commit and push** as in Task 1 (`Demo 35`, `36`, `37`, registry).

#### Page 35 · `35-verity-eye-chart.html`
- Clinic: Verity Eye Studio, Guindy. Dr. Rohini Chandran. Fonts Young Serif / Inter Tight. Style filter: luxury.
- Mood: dark editorial. Warm black page, off-white serif display, a periwinkle accent button; eye-chart vocabulary as the layout device.
- Nav: Eye tests, Frames, Doctor, Visit + Book. Sections: hero; "Read the chart" (six rows of letters in shrinking size, in the page's own type); "One visit" in three steps; "Prices" table; "Dr. Rohini"; contact.
- Signature `chart-focus`: each chart row starts blurred (CSS blur about 6px) and sharpens over 500ms as it reaches the middle of the viewport (IntersectionObserver). Observable: rows sharpen as you scroll to them; with JS off or reduced motion all rows are sharp.
- Copy seeds: eye test Rs 400; frames from Rs 1,500; contact lens fitting Rs 600; Mon to Sat 10 to 8.
- Card: tag "Luxury & Premium"; "A dark editorial studio where eye-chart letters come into focus as you scroll."; badge "Chart focus"; locality Guindy.

#### Page 36 · `36-amberlight-eye-iris.html`
- Clinic: Amberlight Eye Centre, Thiruvanmiyur. Dr. Gayathri Mohan. Fonts Epilogue / Overpass. Style filter: luxury.
- Mood: cinematic amber and espresso. A large SVG iris illustration as the hero, one short promise line, one booking button.
- Nav: Care, Doctor, Questions, Visit + Book. Sections: hero; "Eye care we offer" (refraction, cataract, vision correction, retina checks; a plain list, no numbering); "Dr. Gayathri"; "Questions"; contact.
- Signature `pupil-light`: a labelled range slider "Room light" (dim to bright) changes the pupil radius (about 34 down to 14 in the SVG) and the iris glow. Observable: dragging or pressing arrow keys changes the pupil size; mid value by default; with JS off the iris is static and the slider is hidden.
- Copy seeds: eye exam Rs 500; cataract consultation Rs 600; Mon to Sat 9 to 6.
- Card: tag "Luxury & Premium"; "A cinematic amber page with an iris whose pupil follows the room light."; badge "Pupil slider"; locality Thiruvanmiyur.

#### Page 37 · `37-skyline-laser-vision.html`
- Clinic: Skyline Laser Vision Clinic, Pallavaram. Dr. Imran Sheikh. Fonts Josefin Sans / Open Sans. Style filter: modern.
- Mood: flat and saturated. Full-bleed blue hero, oversized light-weight white headline with a lime highlighter block behind the key phrase "vision correction", a white rounded booking card in the hero, lime primary button.
- Nav: Treatments, Prices, Surgeon, Visit + Book. Sections: hero with the booking form; "Treatments"; "Prices and instalments" (invented, modest); "Dr. Imran"; contact.
- Signature `highlighter-sweep`: the highlighter block sweeps behind the key phrase once on load (about 1 second, one CSS animation). The hero form validates name and phone inline, and shows a confirmation message in place on submit (no network). Observable: the highlight draws once; submitting an empty form shows messages next to the empty fields; a valid submit shows "Request received" in the card; with JS off the highlight is already drawn and the form shows the call and WhatsApp links.
- Copy seeds: consultation free of charge; vision correction from Rs 30,000 per eye (illustrative); Mon to Sat 9 to 6.
- Card: tag "Modern & Minimalist"; "A flat blue clinic page with the booking form built into the hero."; badge "Hero form"; locality Pallavaram.

---

## Task 6: Screenshots and thumbnails

**Files:**
- Create: `assets/shots/23-…jpg` to `37-…jpg`, the matching `-m.jpg` and `-640.jpg` files (15 pages x 3)

**Interfaces:**
- Consumes: the 15 pages and their `tools/demos.json` entries (Tasks 1 to 5).
- Produces: `assets/shots/<name>.jpg` (1280 wide, under 225KB), `<name>-m.jpg` (390 phone, under 150KB), `<name>-640.jpg` (thumbnail, 92,160 bytes or less), used by the cards in Task 8.

- [ ] **Step 1: Write the failing check.** Run: `python3 -I tools/make-thumbs.py --check` Expected: still passes for the 22 (no new files yet); run `ls assets/shots | grep -c "^2[3-9]\|^3[0-7]"` Expected: `0`.
- [ ] **Step 2: Shoot the 15 pages.** Run: `node tools/shoot.cjs 23-arcade-dental-geometric.html 24-sandalwood-dental-calm.html 25-dr-rao-dental-solo.html 26-willow-womens-botanical.html 27-saffron-womens-friendly.html 28-rosemary-womens-blush.html 29-umber-skin-cream.html 30-ember-skin-terracotta.html 31-indigo-skin-wordmark.html 32-skippingstones-kids-path.html 33-bluebell-kids-pastel.html 34-jellybean-kids-panels.html 35-verity-eye-chart.html 36-amberlight-eye-iris.html 37-skyline-laser-vision.html` Expected: every line OK and `SUMMARY` with no failures (a failure for fallback fonts means Google Fonts is unreachable: fix access, do not commit fallback shots).
- [ ] **Step 3: Make thumbnails.** Run: `python3 -I tools/make-thumbs.py` then `python3 -I tools/make-thumbs.py --check` Expected: all thumbnails up to date.
- [ ] **Step 4: Look at the results.** Build a contact sheet of the 15 desktop shots in the scratchpad and view it. Expected: fifteen visibly different layouts, no popups, no blank heroes.
- [ ] **Step 5: Commit and push:** `git add assets/shots && git commit -m "Screenshots and thumbnails for demos 23 to 37"`; `git push origin main-ag7yrd`.

---

## Task 7: Registry and pair uniqueness

**Files:**
- Verify: `tools/demos.json`

**Interfaces:**
- Consumes: the 37 entries.

- [ ] **Step 1: Run the all-demos check.** Run: `node tools/check.cjs` Expected: 37 file blocks, every check PASS, `SUMMARY` with no failures.
- [ ] **Step 2: Prove pair uniqueness.** Run: `node -e "const d=require('./tools/demos.json');const k=Object.values(d).map(v=>v.fonts.join('|'));const s=Object.values(d).map(v=>v.signature);console.log(Object.keys(d).length,new Set(k).size,new Set(s).size)"` Expected: `37 37 37`.
- [ ] **Step 3: Commit** only if a fix was needed.

---

## Task 8: Portfolio integration (`index.html` and `tools/check-index.cjs`)

**Files:**
- Modify: `tools/check-index.cjs` (constants at lines 25 to 57; `checkFilters` near line 471; new `checkSpecialty`; the `CHECKS` table near line 1625)
- Modify: `index.html` (title and meta lines 6 to 18; hero lines 471 to 475; strip lines 491 to 495; gallery heading and filters lines 603 to 615; cards from line 618; capability counts lines 589 to 595; process line 961; CSS comment line 240; JS `applyFilter` near line 1021)

**Interfaces:**
- Consumes: the 15 pages and their shots (Tasks 1 to 6) and card lines from the implementers.
- Produces: `.spec-filters` row with buttons `.spec-btn[data-spec]` for `all`, `dental`, `women`, `skin`, `kids`, `eyes`; each `.g-card` gains `data-spec`; a hidden `#noMatch` paragraph with a `#noMatchReset` button (visible only when no card matches); `applyFilter(f)` keeps working and a new `applySpec(s)` combines with it.

Pinned values: `CARD_COUNT = 37`; `STATS = ['37', '0', '48 hrs']`; `STRIP_NAMES = 37`; filters pinned as
`modern: 01 02 03 14 15 25 37`; `bold: 04 05 06 18 19 23 30 31 34`; `tech: 07 08 09`; `tactile: 10 11 33`; `luxury: 12 13 24 26 35 36`; `warm: 16 17 27 28 29 32`; `3d: 20 21 22`.
Specialties pinned as `SPEC_CARDS = { dental: 01 to 25, women: 26 27 28, skin: 29 30 31, kids: 32 33 34, eyes: 35 36 37 }`.

- [ ] **Step 1: Update the pinned constants and write the failing specialty check** in `tools/check-index.cjs`: set the values above; add `async function checkSpecialty(browser)` registered as `specialty` in `CHECKS`. Assertions: (a) the `.spec-btn` data-spec values equal `[all, dental, women, skin, kids, eyes]`; (b) clicking each shows exactly its `SPEC_CARDS` (compared by file number) and exactly one `.spec-btn` is active; (c) for every pair of a specialty button and a style button (6 x 8), the cards shown equal the intersection of the two pinned lists, and `#noMatch` is visible exactly when that intersection is empty (for example `eyes` with `tech`); (d) clicking `#noMatchReset` after an empty pair shows all 37 cards and hides `#noMatch`; (e) with JS off the spec row is hidden and all 37 cards show.
- [ ] **Step 2: Run it to see it fail.** Run: `node tools/check-index.cjs` Expected: FAIL lines for cards, filters, stats, strip and specialty.
- [ ] **Step 3: Edit `index.html`:**
  - Title, `og:title`, `twitter:title`: `NoCap Webservices · 37 website styles for clinics`. The three descriptions: `NoCap Webservices portfolio: 37 demo websites for fictional clinics, from dentistry to eye care, each in its own design style, from minimal to WebGL.`
  - Hero button `Browse all 37 styles`; stat `data-count="37"` and text `37`; strip `aria-label="The 37 styles in the library"` and both lists extended with these names after 22: `23 Colour blocks`, `24 Spa calm`, `25 Solo practice`, `26 Botanical line`, `27 Friendly navy`, `28 Blush one-pager`, `29 Cream and brown`, `30 Terracotta`, `31 Giant wordmark`, `32 Milestone path`, `33 Pastel band`, `34 Colour panels`, `35 Eye chart`, `36 Cinematic amber`, `37 Flat blue`.
  - Gallery heading `Thirty-seven styles. Pick the one that's you.`; add the sentence `Every clinic shown is fictional.` to the paragraph under it; button `All 37`; process line `Browse the 37 demos above`; CSS comment text "all 37 cards".
  - Capability counts: modern 7, bold 9, tech 3, tactile 3, luxury 6, warm 6, 3d 3.
  - Add `<div class="spec-filters reveal" role="group" aria-label="Specialty">` before the style filters, with a visible label `Specialty` and buttons `All specialties`, `Dentistry`, `Women's health`, `Skin`, `Children`, `Eyes` (`.spec-btn`, `data-spec`, `aria-pressed`); a visible label `Style` before the existing filter row. Style `.spec-filters` and `.spec-btn` with the same rules as `.filters` and `.filter-btn` (add the selectors to those rules; scroll sideways inside the row on phones; same hiding without JS as `html:not(.js) .filters`).
  - Add `data-spec` to every card: `dental` for 01 to 25, then `women`, `skin`, `kids`, `eyes` as pinned. Append cards 23 to 37 after card 22 in the existing markup, using each page's card line (tag, sentence, badge, locality), `data-cat` from the pinned filter mapping, the image paths `assets/shots/<name>.jpg` with the `-640.jpg` srcset exactly as the existing cards do, and `alt="<Clinic name> website preview"`.
  - JS: a second state variable for the specialty; one function recomputes every card's visibility from both states (`style === 'all' || cat === style` and `spec === 'all' || dataset.spec === spec`), toggles `#noMatch` when nothing is visible, and `#noMatchReset` resets both. `applyFilter(f)` keeps its name and its button handling so the capability links still work.
- [ ] **Step 4: Run the check until it passes.** Run: `node tools/check-index.cjs` Expected: every line PASS and a `SUMMARY` with no failures.
- [ ] **Step 5: Check the page by eye.** Shoot `index.html` at 1280 and 390 to the scratchpad and view it: two filter rows read clearly, 37 cards load, the empty state looks fine. Run `leakscan.sh`.
- [ ] **Step 6: Commit and push:** `git add index.html tools/check-index.cjs && git commit -m "Portfolio: 37 demos, specialty filter, empty state"`; `git push origin main-ag7yrd`.

---

## Task 9: README and final verification

**Files:**
- Modify: `README.md` (lines 3 to 8: the "22 demo websites for fictional dental clinics" line, the checks line "checks all 22")

**Interfaces:**
- Consumes: everything above.

- [ ] **Step 1: Update README.** The demo line reads `01-...html` to `37-...html`: 37 demo websites for fictional clinics (dentistry, women's health, skin, children, eyes), one design style each, with the existing sentence about placeholders unchanged; the checks line says "checks all 37". Add no names or references.
- [ ] **Step 2: Run everything.** `node tools/check.cjs` (Expected: SUMMARY with no failures); `node tools/check-index.cjs` (Expected: SUMMARY with no failures); `python3 -I tools/make-thumbs.py --check` (Expected: all thumbnails up to date); `leakscan.sh` (Expected: `leak scan clean`, which scans the whole tree and every commit message on the branch).
- [ ] **Step 3: Whole-branch review.** A fresh reviewer (Haiku first pass) reads the full branch diff against the spec and lists any rule broken; the coordinator reads the findings and fixes real ones.
- [ ] **Step 4: Show the user.** Publish a screenshot gallery of the 15 new pages and the updated portfolio page; ask whether to merge or open a pull request.
- [ ] **Step 5: Commit and push:** `git add README.md && git commit -m "README: 37 demos"`; `git push origin main-ag7yrd`.
