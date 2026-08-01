# Raktas — Web Design Studio

Single-page marketing site for Raktas, a Vilnius-based web design & digital growth agency.

## Stack

- Static single-file `index.html` (HTML/CSS/vanilla JS)
- GSAP 3.12.5 + ScrollTrigger (CDN, with vanilla-JS fallbacks if the CDN is blocked/slow)
- Google Fonts: Inter, Space Grotesk, Instrument Serif
- Bilingual (LT/EN) via a JS `I18N` dictionary + `data-i18n` attributes, auto-detected from `navigator.language`, manual toggle in the header

## Structure

```
.
├── index.html        # entire site — markup, styles, and script in one file
└── images/
    ├── photo-design.png
    └── photo-code.png
```

## Local development

No build step. Open `index.html` directly, or serve the folder with any static file server, e.g.:

```bash
python3 -m http.server 8000
```

## Deployment

Deployed via [Vercel](https://vercel.com), auto-deploying on every push to `main`. No build command needed — Vercel serves the static files as-is.

## Notes

- The "Darbai / Work" portfolio section embeds five illustrative concept mini-sites via `<iframe>`, hosted separately, plus one real client project (cleenz.lt).
- Custom cursor is disabled on touch devices (`pointer: coarse`) and the native cursor is hidden on precision-pointer devices only.
