# Firebird Finery — website

Handmade jewelry by **Ciarra** (maker). Live at **https://www.firebirdfinery.com**.

## How it's hosted
- Plain static site: one `index.html` + `images/`. No framework, no build step.
- Repo: GitHub `firebird-finery` → auto-deploys on **Vercel** (framework preset "Other", no build command).
- Domain `firebirdfinery.com` is registered on Vercel and attached to this project.
- **Workflow:** edit → `git add . && git commit -m "…" && git push` → live in ~1 minute.

## Structure of index.html
Single page; "pages" are `<section class="page">` shown by URL hash: `#home`, `#drops`, `#gallery`, `#custom`, `#about`. A small script at the bottom toggles them.

- **Fixed background scene** (`.scene`): sage-green sky, red ground strip, cream cigarette, off-white smoke curling up to the word "Firebird". Content scrolls over it with transparent cards.
  - Smoke is animated with CSS (`.sway`, `.flow`, `.haze`); respects `prefers-reduced-motion`.
  - Intro: on first visit to #home, "Firebird" bursts into flames (`.fire-intro`, `body.ignite`) then cools to off-white. Runs once per page load.
  - Tan-yellow flame columns up both sides on screens ≥1240px (`.flames`).
- **Home:** four outlined pill buttons — Drops, Gallery, Custom Order, About.
- **Drops:** "First drop coming January 2027" + email "Notify me" form.
- **Gallery:** four collapsible `<details class="year">` sections (2024 open by default, then 2025, 2026, 2027), each with its own grid of `<figure class="piece">`. Empty years show "Pieces coming soon." (auto-hidden once a piece exists). Each piece = cover `<img class="shot">` + extra photos inside `<div class="more-photos" hidden>`. Script adds ‹ › arrows, swipe, and a "1 / N" counter on the tile itself (no pop-up).
- **Custom Order:** form (name, email, piece type, budget $100/$200/$300, idea).
- **About:** Ciarra's photo, two paragraphs in her own words, Instagram / TikTok / YouTube buttons.

## Design tokens
- Colors: sage green `#ABC29E` (bg), vintage red `#A64A40`, ink `#2E2A24`, cream `#F1E8D2`, smoke off-white `#F4F1EA`, flame tan `#D4B26E`.
- Fonts (Google Fonts): **Fruktur** for display/headings, **Courier Prime** for body.
- Style: vintage western/desert, outlined (transparent) buttons and cards, rounded pills.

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
