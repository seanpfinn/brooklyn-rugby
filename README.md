# Brooklyn Rugby Club — redesign proposal

[![Brooklyn Rugby social preview: the crest and the headline One borough. One club. land beside a Hyenas ball carrier, a biplane tows a No tryouts banner, the ticker scrolls and the mobile tab bar rises](og/og-preview.gif)](og/og-video.mp4)

<sub>Social preview video, 1200×630 at 60 fps. Click for the full-quality mp4.</sub>

A single-file concept homepage for **brooklynrugby.com**, the website of Brooklyn Rugby Club (est. 2007), the sole rugby union club in the borough. Replaces the current WordPress + Elementor theme.

**Live:** https://brooklyn-rugby.vercel.app

## Concept

**One borough. One club.** The crest already has a biplane flying over the Brooklyn Bridge, and Coney Island summers mean banner planes over the beach. So the page's set piece is a chalk-lined, mowed-stripe map of Brooklyn where that biplane flies the club's week from field to field, towing the session on its banner: **Tue** Dust Bowl Park → **Thu** Sunset Park → **Sat** match day at Kaiser Park, Coney Island → **Sun** youth rugby in Red Hook and Grand Army Plaza (Greenpoint forming). A day selector (`role=tablist`) drives the map and a readout with address, trains (D/N/R, D/F/N/Q), buses and who's there. When it scrolls into view the plane flies the whole week once. The same plane tows "No tryouts · Just come out" across the hero on load.

**Page order:** photo hero → numbers band → teams (tabs) → Rugby for all → events (Spelling Bee, Beach 5s) → your first practice → the week map → youth neighborhood teams → sponsors → FAQ, contacts and form.

**Carried over from the live brand:** the real vector crest (`Brooklyn-Rugby-Logo-Vector.svg`, cleaned), navy `#263B80` with silver and near-black, the site's own type (Oswald display, Open Sans body), the club's photos, the four youth crests, and its own lines ("No tryouts required, just come out to practice", "Find your community", "Rugby for all", "All are welcome"). Added: Zilla Slab 600/700 italic as the accent serif, kit royal blue and a bee-gold accent `#F5C518` (from the Spelling Bee art).

## Audit summary (live site, December 2026)

1. **The homepage is selling events that already happened.** The hero carousel still says "Kings County Spelling Bee — Tickets now available!" (the bee was Nov 11) and "Coney Island Beach 5s — June 6th, 2026, register today!" Five auto-advancing slides with no pause control (WCAG 2.2.2) bury the one thing a new player needs. → A fixed hero with the club's pitch and a "come to practice" path; events cards that date-gate themselves (built in).
2. **The calendar's time zone is UTC+6.** The calendar page's meta description reads "Events Calendar Timezone UTC+6 Timezone UTC+6": the plugin is set to Central Asia time, not New York, so event times can display hours off. The page is also JS-only, so search engines see an empty calendar. → Set the plugin to America/New_York; list upcoming fixtures as HTML.
3. **Practice details contradict each other, and no page gives a start time.** About → "Training: Sunset Park" says practice is at "historic Red Hook Park … from Smith-9th Street Station"; Join Us says Tuesdays at Dust Bowl Park (65th & 8th) and Thursdays in Sunset Park (44th & 6th). Neither page says what time practice starts. → One source of truth (the week map); add training times.
4. **Conflicting coach listings.** About lists Men's 15s coach Dean Hottum; Contact lists Men's Head Coach Toby Tornay. → Confirm (the redesign uses About's listing).
5. **Contact links go to the wrong people.** Janie Wade → `s.newman@`, Susu McGrady → `a.serenio@`, a raw "mailto:sslavin@…" string prints on the Contact page, and on Join Us the link text `j.wade@` points to `s.newman@`. → Role addresses only (the redesign routes Hyenas questions to `womenscaptain@`).
6. **Search & sharing.** Homepage title is just "Brooklyn Rugby Club" (no "rugby in Brooklyn, NY"); its description is cut mid-sentence ("…come to a practice and"); no `og:image` on the homepage, Contact, Announcements or Calendar, so shared links have no picture; the homepage carries blog metadata ("Written by Conor McGeehin · 3 minutes"); four `<h1>`s on the homepage; no structured data. → Full meta, OG video/image, JSON-LD (`SportsOrganization` with fields, teams, `FAQPage`).
7. **Inconsistent URLs.** Nav links the inclusion statement at `/announcements/inclusion-statement/`, About at `/2025/01/inclusion-statement/`; locations use legacy `goo.gl/maps` short links; mouthguard links are long Amazon tracking URLs.
8. **Accessibility.** Every content image and sponsor logo has empty alt text (sponsor links have no accessible name), the reCAPTCHA badge overlaps content, carousel can't be paused. → This build: **0 axe violations** (wcag2a/aa, 2.1aa, 2.2aa, best-practice) at 1440, 390 and 360px.
9. **Copy & freshness.** "the only rugby union side in the Brooklyn"; youth page hero image is from a 2017 recruitment post; Greenpoint Goblins still "COMING FALL 2026."

## What's in the redesign

- Photo hero (Hyenas ball carrier) with a staggered load: header slides down → headline lines rise out of padded masks → lede, CTAs, "Who's coming out?" chips → banner plane flies in → tab bar rises last.
- Numbers band (years computed from 2007, 3 adult 15s sides, 2 Sevens sides, 4 youth teams, 17 bees, 13 Beach 5s).
- Teams: four tabs (arrows/Home/End, `hidden` panels) with photo, division, coach, captain, season.
- Rugby for all band from the inclusion statement; link to the full statement.
- Events: Spelling Bee and Beach 5s cards that switch copy after their dates (New York time).
- First practice: 3 steps + a "what to bring" kit card with a "No experience needed" stamp.
- **The week:** SVG map from NYC borough outlines (Brooklyn filled, neighbors dashed), 6 pins, biplane + banner animated along quadratic flight paths, day tabs, `aria-live` readout with height reserved for its tallest state, and an in/off-season note computed from the club's "mid-February to mid-November" window.
- Youth: Mini (U10) and Youth (U14) program cards + four neighborhood crest cards with field and time.
- Sponsors as typographic wordmarks (logo files to come from the club), partnership mailto.
- FAQ (`details`), "who to ask" role contacts, contact form with interest chips in a `fieldset` (demo handler).
- **Mobile tab bar** (≤980px): crest · Teams · Week · Youth · **Join us** pill, scroll-spy (`aria-current="location"`, gold dot), visible from load through the footer.

## Spacing, type & performance

- Tokens 8/12/16/24/32/48/64px; section padding `clamp(64px,9vw,112px)`; `--lh-body:1.65`, `--track-label:.12em`; body 16–17px, uppercase micro-labels ≥12px.
- Images: the club's photos re-encoded as WebP with `srcset` (800–2000w), lazy below the fold; hero preloaded.
- One `backdrop-filter` (header), one rAF scroll handler (`getBoundingClientRect` for reveals, the map beat and scroll-spy), no blend modes, reduced motion shows final states and parks the plane.
- Phones: hero chips, team tabs, event cards and youth crests become snap-scrolling swipe rows; the week section reorders to intro → map → days → readout.
- Verified: no horizontal overflow at 1440/390/360, no console errors, no targets under 24px, keyboard (skip link first, menu focus + Escape, tabs), tab bar visible at every scroll position, one spy item per mapped section.

## Notes before launch

- **Photos** are the club's own, re-encoded from the current media library. Confirm photo rights/credits and move them with the site.
- **Crest** is the club's vector file, cleaned. The biplane icon is new artwork inspired by the crest.
- **No invented claims.** Every fact comes from the live site. Confirm: Men's 15s coach (Hottum vs. Tornay), training times, whether off-season trainings use the same fields, Greenpoint Goblins status, the next Spelling Bee and Beach 5s dates, B35 listed for both training and Kaiser Park.
- The contact form is a demo handler; wire it to the club's email or Clubforce.
- Sponsor logos: swap the wordmarks for the sponsors' approved files.

## Files

`index.html` · `logo.svg` · `favicon.svg` · `apple-touch-icon.png` · `icon-192.png` · `icon-512.png` · `site.webmanifest` · `img/` · `og/og-video.mp4` · `og/og-image.jpg` · `og/og-preview.gif` · `og/og-video.html` (+ `og/hero.jpg`) · `vercel.json`

## Social preview & metadata

`og:url` and the canonical point at **https://brooklyn-rugby.vercel.app** until launch, so Facebook and LinkedIn show this preview instead of re-scraping the old site. **At launch, find-and-replace `https://brooklyn-rugby.vercel.app` with `https://www.brooklynrugby.com`** in `index.html`, then run the URL through the Facebook Sharing Debugger.
