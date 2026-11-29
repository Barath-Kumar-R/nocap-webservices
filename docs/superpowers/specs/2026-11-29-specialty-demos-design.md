# NoCap Specialty Demos: Design

Date: 2026-11-29
Branch: `main-ag7yrd`

## Goal

Show prospects that NoCap builds for every kind of doctor, not only dentists. Add **15 new demo sites**, three each for dentistry, women's health, dermatology, paediatrics and eye care. Each is an original rebuild whose layout idea, mood and colour direction come from popular, well-regarded clinic sites, with all code, copy and artwork written from scratch.

## What "rebuilt" means (and what it must never mean)

- **Inspired, not copied.** Take the layout idea and mood. Change the content order, section shapes and details so no page reads as a clone.
- **No real names or references anywhere in the repo.** That covers page text, titles, comments, alt text, class names, file names, README, this spec, tool config and commit messages. No real clinics, doctors, hospitals, brands, templates, marketplaces or source websites. Every clinic and doctor on the new pages is invented.
- **Own artwork.** No photos and no stock imagery. Where the inspiration used photography, translate it to CSS and inline SVG illustration (the existing rule for the 22 demos).
- **Own colour values.** Use the source's palette family only as a mood. Pick fresh hex values for every page.
- The research that led here (names, links, screenshots) stays outside the repo.

## Scope

- 15 new single-file demos, `23-…` to `37-…`.
- Integrate them into `index.html`: a specialty filter, new cards, updated counts and wording.
- Register them in `tools/demos.json`, run the shared polish, shoot screenshots and thumbnails, update the checkers and README.
- Out of scope: changing the 22 existing demos beyond giving their cards a specialty tag; backends; real photography; non-medical categories.

## Constraints

Everything in `2026-10-27-portfolio-upgrade-design.md` still applies to every new page: static HTML/CSS/JS in one self-contained file, Google Fonts only, one signature moment, calm everywhere else, a mobile call/book bar, 16px body text, AA contrast, visible focus, content visible without JS, `prefers-reduced-motion` respected, plain specific copy, banned words, no AI tells. In addition:

- **Unique type pairing across all 37 demos.** No two share a heading and body pair; avoid reusing a heading font where a fresh one works.
- **Healthcare copy:** no cure or result guarantees, no "best" or "number one" claims, no before-and-after of real people (illustrated or abstract only), modest placeholder numbers, no drug or device brand names.
- **Clinical content is illustrative, never advice.** Use general, widely accepted descriptions only: no dosages, no named vaccines or drugs, no diagnostic or treatment advice. Where a page shows a schedule or a procedure (the age-by-age visit path, a "one visit" story), describe it as typical and add a plain note that the doctor confirms the details. The pages are design samples and nobody should rely on them medically.
- **Fictional but familiar:** clinics, doctors and prices are made up; phone numbers are placeholders; follow the contact conventions already used by the existing demos (the same `+9198XXXXXXXX` style).
- **Name check:** before building, each invented clinic name is searched on the web. A name that matches a prominent real clinic is replaced.
- The pages must not look like one skeleton with different colours. Layouts differ in structure, not just styling.

## The 15 pages

Palettes and fonts are proposals: the builder may change them but must keep all 37 font pairs unique. Signature moments must stay distinct from the 22 existing ones and from each other.

| # | Clinic (invented) | Specialty | Direction | Layout idea | Signature moment | Proposed fonts |
|---|---|---|---|---|---|---|
| 23 | Arcade Dental Studio | Dentistry | Art-gallery playful: flat colour-block geometry | Hero is a field of semicircles in 4 brand colours; press-style quote strip; case carousel of illustrated smiles | Shape field drifts with the pointer | DM Serif Display / Hanken Grotesk |
| 24 | Sandalwood Dental Studio | Dentistry | Spa-calm, warm cream and soft gold | Editorial: five-point reassurance list, two treatment families, one big patient quote | Slow dawn-light sweep across the hero, once | Newsreader / Albert Sans |
| 25 | Dr. Rao's Dental Clinic | Dentistry | Clean, solo-dentist, calm cool tones | Doctor's first-person intro, 3-step visit, FAQ, repeating booking band | Treatment cost estimator (price range per treatment, in Rs) | Onest / Literata |
| 26 | Willow Women's Health | Women's health | Boutique soft: light serif with one italic word, lavender and olive | Split hero card; doctor profile; services as a calm list | Botanical line vine that grows as you scroll | Bodoni Moda / Mulish |
| 27 | Saffron Women's Clinic | Women's health | Friendly single doctor: off-white, deep navy, hand-drawn accent | "About me" block, treatment tiles (PCOS, menopause, pregnancy care), FAQ | Booking form with a live "your request" summary card | Gabarito / Be Vietnam Pro |
| 28 | Rosemary Women's Practice | Women's health | One-page blush and sage, dusty-rose serif | Services grouped by life stage; closure ticker strip | Life-stage picker that highlights the matching services | Spectral / Mukta |
| 29 | Umber Skin Clinic | Dermatology | Warm cream and brown serif, trust-first | Floating trust badge and patient quote in the hero; treatment bento; lead doctor | Bento tiles that expand to details | Gloock / Instrument Sans |
| 30 | Ember Skin & Laser | Dermatology | Terracotta full-bleed magazine feel, pill nav | Big short headline; a three-card strip that overlaps the hero; popular treatments list | Strip slides under the hero as you scroll | Familjen Grotesk / Schibsted Grotesk |
| 31 | indigo skin. | Dermatology | Dark, bold, oversized lowercase wordmark | Utility strip (hours, forms), Medical / Surgical / Aesthetic split, "your first visit" + practical FAQ | Wordmark weight shifts with pointer or scroll | Urbanist / Rubik |
| 32 | Skipping Stones Paediatrics | Paediatrics | Navy and sunshine yellow on cream, rounded | Age-by-age visit path from newborn upward; sick visit kept apart from routine booking | Milestone path: choose an age, see what that visit covers | Lilita One / Lexend |
| 33 | Bluebell Children's Clinic | Paediatrics | Pastel one-colour band, very short page | Huge calm headline, three expertise panels, WhatsApp and call | Hand-drawn doodle animals that peek and wiggle | Poppins / Hind |
| 34 | Jellybean Paediatric Centre | Paediatrics | Saturated colour panels, flat illustrated characters | Three age bands up front; one colour per section; friendly character set | Panel colours change as you scroll (no scroll hijack) | Comfortaa / Noto Sans |
| 35 | Verity Eye Studio | Eye care | Dark editorial, high-contrast serif, eye-chart vocabulary | Eye-chart line list, one-visit 3-step story, upfront price table | Chart letters sharpen from blur as you reach them | Young Serif / Inter Tight |
| 36 | Amberlight Eye Centre | Eye care | Cinematic warm amber and espresso | Illustrated iris hero, one promise line, numbered services | Light slider that makes the pupil contract | Epilogue / Overpass |
| 37 | Skyline Laser Vision Clinic | Eye care | Flat saturated blue with a highlighter accent | Booking form built into the hero; treatments; prices and finance; the surgeon | Highlighter sweep on the key word, with a clear form confirmation | Josefin Sans / Open Sans |

File names follow the existing pattern (`23-arcade-dental-geometric.html`, and so on). Each page is mapped to one of the seven existing style filters: suggested 23 bold, 24 luxury, 25 modern, 26 luxury, 27 warm, 28 warm, 29 warm, 30 bold, 31 bold, 32 warm, 33 tactile, 34 bold, 35 luxury, 36 luxury, 37 modern. The mapping is visitor-facing (it decides which style filter shows the card), so each page must genuinely suit the filter it sits under.

## Portfolio page (`index.html`)

- **Specialty filter:** a second row of chips (All specialties, Dentistry, Women's health, Skin, Children, Eyes) that combines with the existing style filter. The 22 existing cards are tagged Dentistry. On a phone the row scrolls sideways inside its own container.
- **Cards:** 15 new gallery cards in the existing markup, with screenshots and thumbnails.
- **Counts and wording:** every "22" becomes 37 (hero stat and counter, "All 22" button, style strip, section copy, capability "· N demos" figures, page title and social tags); "dental clinics" becomes "clinics" or "dental and specialty clinics" where it names the whole library. Add one line saying all clinics shown are fictional.
- Existing behaviour stays: hero, featured-work cycler, capabilities strip, contact links, mobile and reduced-motion support.

## Approaches

**How the pages are made.**
1. *Original rebuild from a brief (chosen).* Each page starts from its brief above and is written fresh. Cost: more writing per page. Result: no IP exposure and no shared skeleton.
2. Clone a template and restyle. Rejected: it copies structure and likely assets, and you asked for no references.
3. One shared skeleton with themed variants. Rejected: pages end up alike, which is the AI look we are avoiding.

**How specialties appear on `index.html`.**
1. *A second filter row (chosen).* A visitor finds their own specialty first, and style filters still work. Cost: one more control; kept light on phones.
2. Spread the new demos through the existing style buckets with a text tag only. Rejected: a skin specialist cannot find their category at a glance.
3. A separate "Beyond dentistry" section. Rejected: duplicates the gallery and its filters.

**Who builds.** Haiku workers write each page from its brief, three at a time per specialty. I review every page myself (desktop and phone screenshots, the rules, the checker) and rewrite what falls short. A Haiku reviewer is a first pass only, never the last word. The trade-off is more of my review time in exchange for cheaper, faster drafts.

## Process

1. One batch per specialty, three pages in parallel. Implementers touch only their own page file. I own the shared files (`tools/demos.json`, `index.html`, README) and integrate after each batch.
2. Each page: `tools/apply-polish.cjs`, `tools/check.cjs`, a review against the rules, then screenshots at 1280px and 390px.
3. After all five batches: screenshots and thumbnails, `index.html` integration, `tools/check-index.cjs` constants updated to 37, README updated.
4. Commit per batch on `main-ag7yrd` and push there. No pull request and no push elsewhere without your say-so.

## Verification (before calling anything done)

- `tools/check.cjs`: all 37 demos pass. `tools/check-index.cjs` (updated to 37) passes.
- Zero console errors; no horizontal overflow at 390px and 1280px; reduced-motion checked on every new page.
- **Leak scan:** a list of every real name, domain and brand from the research (kept outside the repo, so it cannot be committed) is searched across the whole working tree and every commit message on the branch before each commit. The coordinator (not the page builders) runs it. Zero hits. The existing repo and its 76 commit messages already scan clean.
- All 37 font pairs unique; signature moments distinct; a side-by-side contact sheet of the 15 new pages shows 15 different layouts.
- Every specialty chip and style chip combination on the portfolio page shows the right cards.
- Screenshots of the results shown to you.

## Calls I made (change any of these)

- Numbering continues from 23, grouped by specialty.
- Three pages per specialty, using the shortlist's top picks.
- Locations follow the existing demos: invented clinics with a real locality name as the location label. Say if you would rather drop real place names.
- Doctor names are invented, common-sounding names; clinic names are invented words that might coincide with a real business by chance.
- The style filter mapping, palettes and font pairs above are proposals.
