# Sensa Legal Documents

This repository hosts the public legal documents for [Sensa](https://github.com/mikhailgigolaev/sensa-legal) — a mobile application for self-reflection and emotional awareness.

## Documents

- **Privacy Policy** — [Russian](https://mikhailgigolaev.github.io/sensa-legal/privacy/ru.html) · [English](https://mikhailgigolaev.github.io/sensa-legal/privacy/en.html) · [Georgian](https://mikhailgigolaev.github.io/sensa-legal/privacy/ka.html)
- **Terms of Use** — [Russian](https://mikhailgigolaev.github.io/sensa-legal/terms/ru.html) · [English](https://mikhailgigolaev.github.io/sensa-legal/terms/en.html) · [Georgian](https://mikhailgigolaev.github.io/sensa-legal/terms/ka.html)

## Landing page

`index.html` defaults to English and switches between EN / RU / KA client-side.
On first visit the language is detected from the browser, then remembered in
`localStorage` (key `sensa-legal-lang`). The document pages themselves are
static per language.

## Brand assets

Per Sensa Brandbook v1.0:

- `sign-light.svg` — full-colour light version of the mark, used in the header
  (light backgrounds, documents, website)
- `favicon.svg` — single-colour version (#7C7196), mark only, per the rule for
  favicons at 16–32 px
- `favicon-32.png` — raster fallback for older browsers
- `apple-touch-icon.png` — 180×180, opaque, no rounding (iOS masks it itself)
- `og-image.png` — 1200×630 link preview: mark only on the brand gradient
- `golos-text-latin.woff2` — Golos Text variable (latin subset), self-hosted,
  used only for the wordmark at weight 550. SF Pro is not used in the logo:
  Apple's licence permits it in app interfaces but prohibits it in logos and
  trademarks.

**On moving to a custom domain:** the absolute URLs in the `og:url` and
`og:image` tags of all seven pages must be updated.

Both SVGs are derived from the approved 1024 master (`sensa_icon_light.svg`);
the geometry is not redrawn.

## Credits

- Mark and wordmark: Sensa Brandbook v1.0
- [Golos Text](https://github.com/googlefonts/golos-text) by Paratype — SIL Open Font License 1.1, see `golos-text-OFL.txt`
- Landing page icons: [Tabler Icons](https://tabler.io/icons) — MIT, embedded inline

No external requests are made from any page of this site: no CDN, no web fonts
from third parties, no analytics.

## Hosting

These documents are hosted via GitHub Pages from this repository.
Live URL: https://mikhailgigolaev.github.io/sensa-legal/

## Versions

Current revision: **1.1** (4 August 2026) — Georgian language added.

All language versions are equally authentic. In case of discrepancy,
the version in the language in which the user accessed the document prevails.

## Contact

For privacy and legal inquiries: privacy.sensa@gigolaev.com

---

© 2026 Mikhail Gigolaev. Tbilisi, Georgia.
