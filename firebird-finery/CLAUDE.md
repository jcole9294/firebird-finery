# Firebird Finery — website

Handmade jewelry by **Ciarra** (maker). Live at **https://www.firebirdfinery.com**.

## How it's hosted
- Plain static site: one `index.html` + `images/`, all inside the `firebird-finery/` folder (Vercel Root Directory = `firebird-finery`). No framework, no build step.
- Repo: GitHub `jcole9294/firebird-finery` (branch `main`) → auto-deploys on **Vercel** (framework preset "Other", no build command).
- Domain `firebirdfinery.com` is registered on Vercel and attached to this project.
- **Workflow:** edit → `git add . && git commit -m "…" && git push` → live in ~1 minute.

## Structure of index.html
Single page; "pages" are `<section class="page">` shown by URL hash: `#home`, `#drops`, `#gallery`, `#custom`, `#about`. A small script at the bottom toggles them.

- **Fixed background scene** (`.scene`): sage-green sky, red ground strip, cream cigarette, off-white smoke curling up to the word "Firebird". Content scrolls over it with transparent cards.
  - Smoke is animated with CSS (`.sway`, `.flow`, `.haze`); respects `prefers-reduced-motion`.
  - Intro: on first visit to #home, "Firebird" bursts into flames (`.fire-intro`, `body.ignite`) then cools to off-white. Runs once per page load.
  - Side flame columns (≥1240px, `.flames`/`.sf`): ONE continuous single-color (#D4B26E tan) flame chain per side, after the free-font flame border inspo — each link has a forked tip that flicks outward and a tongue-shaped cutout; links alternate direction; a slow wave travels up the chain. Keep it single-color and calm.
- **Home:** four outlined pill buttons — Drops, Gallery, Custom Order, About.
- **Drops:** "First drop coming January 2027" + email "Notify me" form.
- **Gallery:** four collapsible `<details class="year">` sections (2027, 2026 (open by default), 2025, 2024), each with its own grid of `<figure class="piece">`. Empty years show "Pieces coming soon." (auto-hidden once a piece exists). Each piece = cover `<img class="shot">` + extra photos inside `<div class="more-photos" hidden>`. Script adds ‹ › arrows, swipe, and a "1 / N" counter on the tile itself (no pop-up).
- **Custom Order:** form (name, email, piece type, budget $100/$200/$300, idea).
- **About:** Ciarra's photo, two paragraphs in her own words, Instagram / TikTok / YouTube buttons.

## Design tokens
- Colors: sage green `#ABC29E` (bg), vintage red `#A64A40`, ink `#2E2A24`, cream `#F1E8D2`, smoke off-white `#F4F1EA`, flame tan `#D4B26E`.
- Fonts (Google Fonts): **Fruktur** for display/headings, **Courier Prime** for body.
- Style: vintage western/desert, outlined (transparent) buttons and cards, rounded pills.

## Personality layer (Nov 2026 redesign)
- **Intro inferno:** on first visit to #home a full-screen wall of print-style flames (`#inferno`, `.ft` groups, `body.inferno-on`) roars up with embers, then "Firebird" glows and cools. Flame palette = site palette: ink #2E2A24 outline, red #A64A40 off-register edge, Tuscany #C24B27, Brandy #DD8632, cream-gold #F0D79A core. Tap skips; respects reduced motion.
- **Ticker** strip across the top (Rye font), **paper grain** over the scene, teal off-register shadow on `.display` headings.
- **Match-strike buttons:** `.btn`/`.solid` fill red with a tiny flickering flame on hover/tap (`.lit` on touch).
- **Doodles:** original red line art (firebird, rattlesnake, hand-with-eye) as inline SVG `.doodle`, gently swaying.
- **Gallery:** each piece is a numbered flash card ("No. 01"…, numbered in page order); years ordered 2027 → 2024, 2026 open by default.
- **Drops:** "ADMIT ONE" lucky ticket with countdown to Jan 1 2027 (`#cd-d/h/m`), then a "Lucky Draw" giveaway card (`.raffle`): name + email → Formspree (subject "giveaway entry + mailing list"); prize = 50% off one ring from the first drop; free entry, no purchase necessary; ENTERED stamp on success. Called a giveaway, not a raffle (paid raffles are nonprofit-only in Arizona).
- **Custom Order:** lined "work order" card; a red RECEIVED stamp thumps on after a successful Formspree submit.
- **About:** Ciarra's photo in an oval mirror frame (`img.mirror`).
- **Easter egg:** tap the cigarette 3× to flick the ash (`#ash`).
- Fonts: Fruktur (display), Rye (labels/tags), Courier Prime (body).

## Motion budget
Home is alive; inner pages are calm. On Home: smoke, bobbing doodles, intro fire. Off Home (`body:not(.on-home)`): smoke fades to 40% and pauses, side flames and doodles hold still (doodles wiggle on hover/tap), ticker runs at half speed and pauses on hover. Triggered motion (buttons, card hover, stamp, ash flick) is fine everywhere. Don't add new always-on motion to inner pages.

## Brand mark
Ciarra's own Firebird Finery logo (firebird with flame wings, turquoise body). Files in `images/`: `firebird-mark.png` (bird only, transparent), `firebird-logo.png` (bird + "Firebird Finery · Phoenix, Arizona"), `favicon.png`, `apple-touch-icon.png`. Used in the header next to the wordmark, on Home (bobbing, replaces the old drawn firebird doodle), next to the Gallery title, and as a sign-off on About. Prefer her mark over any drawn firebird.

## Forms
Both forms POST via fetch to Formspree `https://formspree.io/f/xwlojpon` (Ajax, JSON accept header), show inline success/error text. Hidden `_subject` fields distinguish "custom order request" vs "drop sign-up".

## Links
- Instagram: https://www.instagram.com/firebird.finery/
- TikTok: https://www.tiktok.com/@ciarra_skye
- YouTube: https://www.youtube.com/@firebirdcreative

## Adding a gallery piece
1. Save photos to `images/<name>-1.jpg`, `-2.jpg`… (resize to ~900px long edge, JPEG ~q75, aim ≤100 KB each).
2. Copy an existing `<figure class="piece">` block in `#gallery`, update: cover `src`, `alt`, `object-position` (crop focus for the square tile), the extra `<img>`s in `.more-photos`, the name (`.piece-name`) and the `Materials · Year` line (`.accent`).
3. Put it in the right year: new pieces go just above that year's `<!-- GALLERY 2025 PIECES GO HERE -->` marker (one per year). Pieces appear in document order.

Current pieces:
- 2024: Chloride (Moonstone), Wickenburg (White Buffalo), Jerome (Turquoise), Oatman (Rhodonite), Prescott (Turquoise earrings), Vulture (Turquoise)
- 2025: Page, Parker, Winslow (Turquoise), Crown King (lighter case: White Buffalo, Sterling Silver & Copper), Lowell (Turquoise necklace), Goldfield (Royston Turquoise), Flagstaff (Turquoise)
- 2026: Tombstone (Dino Bone), Bisbee (Sterling Silver), Cleator (Turquoise tie bar), Two Guns (White Buffalo pendant), Ruby (Ruby pendant)
- 2027: none yet — section shows a "New work in the fire" coming-soon card (class `empty-note`, auto-hidden once a piece exists)

## Open to-dos
- More gallery pieces (2025 work).
- Payments before the January 2027 drop: Stripe or Square payment links → "Buy" buttons on Drops.
- Optional: short video clips in gallery slideshows (separate .mp4 files) or YouTube embeds.
- Keep everything simple — the owners edit from a phone and prefer minimal tooling.

## Style: tattoo flash (Nov 2026)
Unifying style is western / American-traditional flash with a feminine touch: ink outlines (#2E2A24), flat fills.
Lipstick-print cigarette, inked single-color side flame chain, ribbon banner with desert roses on the ground band, inked snake + hand doodles. Smoke stays the one soft element.

Side flame columns removed (Nov 2026). Home doodles: sunbird tattoo (Ciarra's), snake, horseshoe, saguaro, flame pair, sparkles. Home has a "Fresh off the bench" photo grid below the hero.

## Gallery flip cards
Tapping a gallery card flips it to an inked Arizona map with a red star on the town. In the script: TOWNS = {name: [lat, lon]} (new pieces need an entry or they will not flip) and FACTS = {name: "fact"} (shown in teal; blank shows "Town fact coming soon"). Keep facts under ~140 characters.

## Background art (Dec 2026)
Ciarra's own artwork (hand + cigarette, smoke spelling Firebird, side flames) is the site background: built from layers so the title stays pinned at the top and the hand at the bottom on any screen: art-title.jpg, art-smoke.jpg (stretched between), art-hand.jpg (enlarged), art-flame-l-tile/r-tile.jpg (her flames with the ends blended so they repeat seamlessly down the edges). Sized in vw on portrait, vh on landscape. No doodles on Home. Full strength on Home, 30% on other pages. The drawn smoke SVG, title, cigarette, red band and ribbon banner are hidden (display:none) but still in the HTML.
Intro animation: smoke (img.a-smoke) is unmasked bottom to top from the cigarette (4.2s), then Firebird (img.a-title) blooms outward from where the trail meets the letters (radial mask + blur-to-sharp and slight rise on .a-title-wrap, starts 2.7s, 5.4s long), then both drift slowly through an SVG turbulence filter (#smokewarp). Paused off Home; off for reduced motion.

Drops (Dec 20 2026): first drop date is "to be announced" (countdown removed). Giveaway removed at Ciarra's request; that card is now a plain mailing-list signup ("Get first word").
