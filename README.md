# sunstone-site

Marketing site for **Sunstone Developers LLC** — an independent software studio.
Single-page static site showcasing three apps: **Meros**, **Plant Mixer**, and **Kerf**.

## Stack
Plain HTML + CSS. No build step. Fonts (Newsreader + Figtree) load from Google Fonts.
Design: "Warm Editorial" — cream background, terracotta/amber accents, editorial serif headlines.

## Local preview
Open `index.html` in a browser, or serve it:
```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy (Cloudflare Pages)
This repo is built to deploy on Cloudflare Pages with **no build configuration**:
- Framework preset: **None**
- Build command: *(leave blank)*
- Build output directory: `/`

Pages will auto-create the DNS record for the custom domain `sunstonedevelopers.com`.

## To do before launch
- Replace striped **app-screen placeholders** with real screenshots (Meros, Plant Mixer, Kerf).
- Replace gradient letter **app icons** (m. / P / K) with real icons when available.
- Optionally self-host fonts instead of loading from Google Fonts.

## Notes
- All email CTAs point to `carter@sunstonedevelopers.com`.
- `meros.kitchen →` links out to the Meros site.
- Nav + footer links are in-page smooth-scroll anchors.
