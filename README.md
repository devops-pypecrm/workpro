# ProHostix — Portfolio

A one-page portfolio for ad campaign traffic, separate from the corporate site (`../ProHostix`).

Sections, in order: **Intro → Our work → Contact**.

- **Our work → Our products:** Pype ERM, Pype CRM, SkillDad (story + stats + features)
- **Our work → Built for clients:** Edufolio, Edumentora, TIMS Education, IRPS, MIU (challenge → what we built → today)

Design: dark green theme, condensed display type (Anton), pill buttons and card layout inspired by a SaaS landing-page reference.

Plain static HTML: no build step, no dependencies. Open `index.html` or deploy the folder as is (Vercel, Netlify, S3, any static host).

## Editing

- **Works:** each project is one `<article class="proj">` block in `index.html` (screenshot, story, three Challenge/Built/Today cards); delete the block to remove it, and remove its name from the strip under the hero (`<nav class="strip">`).
- **Screenshots:** `assets/works/` (16:10 JPEG, ~1200px wide).
- **Contact number:** search for `8921393646` (`tel:` and `wa.me` links and visible text).
- IRPS and MIU were marked "probable" by the client; confirm before going live.
- Ajinorah (ajinorah.com) was left out: the site shows a WordPress critical error and archived copies contain injected spam.
