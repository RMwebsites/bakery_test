---
version: alpha
name: Oura Analysis (adapted for Pastelaria Lomar)
source: https://getdesign.md/oura/design-md
colors:
  primary: "#7a2e1f"      # Lomar bordeaux — replaces Oura's action blue. The ONLY CTA colour.
  primary-active: "#5f2217"
  on-primary: "#ffffff"
  stone: "#4a4741"        # workhorse neutral: secondary pills, outlines, links
  clay: "#6b443d"
  espresso: "#39221e"     # dark band (visit/hours)
  gold: "#af751b"         # caramelised-nata gold: accents, illustration, data — never buttons
  ochre: "#bc924c"
  gold-soft: "#ddaa61"
  gold-pale: "#ddbe78"
  canvas: "#f7f1e8"       # warm paper — default background
  surface: "#ffffff"
  ink: "#1c1b1a"
  ash: "#838280"
  mute: "#a8a5a0"
  hairline: "#e1dcd3"
  ink-band-soft: "#19191c" # footer
typography:
  display: "Fraunces 300 (substitute for Editorial New), opsz 144, italic for the emphasised line"
  body: "Hanken Grotesk 400/500/600 (substitute for AkkuratLL)"
  scale: display clamp(48px, 8vw, 112px) / h2 clamp(34px, 4.4vw, 60px) / lead 24px Fraunces 300 / body 18px / ui 14px / eyebrow 12px 600 +0.14em uppercase
rounded: { xs: 4px, sm: 8px, md: 12px, lg: 24px, xl: 40px, full: 9999px }
spacing: { xxs: 4px, xs: 8px, sm: 12px, md: 16px, lg: 24px, xl: 32px, section: 128–160px }
---

## Kept from Oura
- Warm-paper canvas, never white backgrounds. White only for elevated cards.
- Serif for feeling (thin, large), grotesque for facts. Scale — not weight — makes hierarchy.
- One decisive action colour (here **bordeaux**), everything else stone/cream pills. Full pills, `lg` cards, `xl` product images.
- Earth-tone accents (gold, clay) as bands/illustration, never buttons.
- Three surface worlds: cream editorial → espresso band (hours/visit) → near-black footer.
- Long vertical silences between sections; hairline rules instead of shadows.

## Changed for the bakery
- Accent: Lomar bordeaux #7a2e1f (from the client's prototype palette) instead of action blue. White on bordeaux = 9.4:1 (AAA).
- Gold ramp reads as caramelised custard — used for the rotating seal, numbers, the "aberto agora" dot.
- Fonts: Fraunces + Hanken Grotesk (open-source substitutes the analysis recommends).

## Layout reference
Dribbble — "Patisserie Website" by Codevely: hairline + issue-style eyebrow, serif headline with italic second line, outline pill + text link, stat row, big photo with a circular badge. Structure only.

## Motion
GSAP 3 + ScrollTrigger. Calm, editorial, never bouncy:
- Load: headline lines rise out of a mask (0.9s, power3.out, 0.08s stagger); hero photo un-clips from the bottom while scaling 1.12→1 (1.4s, power3.out); seal fades in and rotates slowly (60s/turn).
- Scroll: fade + 24px rise for blocks; the manifesto paragraph lights up word by word with scroll; history images cross-fade as each chapter becomes active; gentle parallax on large photos (≤ 8%).
- Hover: image zoom ≤ 1.04, arrow nudge 4px, underline draws left→right.
- Everything disabled under `prefers-reduced-motion`; content is fully visible if GSAP fails to load.


## v3 (dez 2026) — current
- **Palette:** Bordeaux #7A0F1C · marigold #E8A317 · white. No beige, cream or pastel backgrounds.
- **Typography:** Fraunces 800 SOFT 100 (1970s pastry-shop lettering) + Instrument Sans.
- **Slogan policy:** only the client's own words from Instagram. None (empty bio) → "Pastelaria Lomar, desde 1976".
- Section titles are plain labels (Áreas, Como funciona, Horário & morada) — no invented taglines.
- Motion unchanged: calm GSAP reveals, no bounce/spin, off under reduced motion (`?motion` to preview).

## v4 (20 dez 2026) — current
- Instagram @pastelaria.lomar checked: no consistent brand palette (photos only), so the v3 palette stays.
- **SEO (googleopt):** canonical, Open Graph complete, JSON-LD (only confirmed facts), `sitemap.xml`, `robots.txt`, width/height on every image. `noindex` is ON while the client hasn't approved the prototype — remove it at launch.
- **60fps:** no backdrop blur on sticky/fixed bars; inline GSAP tuned (rAF nav, diffed word reveal, force3D, scrub .4 parallax, rail bar moved by transform only, seal no longer rotates).

## v5 (22 dez 2026)
Current design. Now uses the shared motion.js. Original lettering kept (Fraunces 800 with the thin gold italic "desde 1976") beside one large nata photo; the page is much shorter. The outlined gold "Lomar" in the footer slides with the scroll exactly as before (asked for by Rafael). Vitrine is a plain list with one photo. Signature motion: "desde 1976" is written once, left to right.
