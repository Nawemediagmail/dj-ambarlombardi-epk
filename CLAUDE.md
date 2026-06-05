# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**dj-ambarlombardi-epk** is an Electronic Press Kit (EPK) single-page application for DJ Ambar Lombardi. It's a vanilla JS + HTML project deployed on Vercel with Supabase backend for data persistence and real-time sync.

- **Domain**: ambarlombardi.com (Vercel + Cloudflare DNS)
- **Live site**: https://ambarlombardi.com
- **Supabase project**: dj-ambarlombardi-epk (ID: qbpjuuesgsrotsagorcr)

## Architecture

### Data Layer (DL Pattern)
The application uses a hybrid persistence model:
- **LocalStorage**: Instant load and edit (key: `epk_ambar_v2`)
- **Supabase**: Backend sync for multi-device/user updates (table: `public.epk`, slug: `ambar-lombardi`)
- **Embedded JSON**: Raw EPK data baked into `<script id="epk-data">` for instant page render (SSG-like behavior)

**Flow**: Page render → load from localStorage/embedded → sync from Supabase if newer → admin edits go to both localStorage + Supabase.

### Single-Page Structure
`index.html` (1201 lines) contains:
- **CSS** (~300 lines): CSS variables (colors, fonts, spacing), layout system, component styles. All styled in `:root`.
- **HTML** (~150 lines): Navigation, hero, sections (bio, music, shows, gallery, presskit, footer), admin panel overlay.
- **JavaScript** (~750 lines):
  - Utility helpers: `$()` for getElementById, `esc()` for HTML escaping, date formatting
  - Render functions: `renderHero()`, `renderBio()`, `renderMusic()`, `renderShows()`, `renderGallery()`, `renderPressKit()`, `renderFooter()`, `renderAll()`
  - Admin panel: `showPanel()`, `renderTab(tab)`, `collectTab(tab)`, `saveAll()`, `exportHTML()`
  - Event handlers for navigation, modal management, form validation
  - Supabase integration: DL object with sync method

### State Object (EPK)
The `EPK` global object is the single source of truth:
```js
{
  artist: { name, tagline, location, contact, whatsapp, heroPhoto, bioPhoto, genres, stats },
  bio: { es, en, pt },  // multi-language
  shows: [{ id, date, venue, city, country, type, status, ticketUrl }],
  gallery: [{ id, url, caption, category, span }],
  music: [{ id, title, type, embedUrl }],
  presskit: { description, items: [{ id, name, size, format, url, icon }] },
  social: { instagram, soundcloud, youtube, facebook, spotify, tiktok },
  admin: { password }
}
```

Edits in admin panel update `EPK`, trigger `DL.save()` to persist, then `renderAll()` to reflect UI changes.

### Admin Panel
- Accessible via ⚙️ icon in nav
- Password: `ambarlombardi2026` (stored in EPK.admin.password)
- Tabs: artist, bio, shows, galeria, musica, presskit, config
- Changes persist immediately to localStorage + Supabase (DL.save)
- Export: generates standalone HTML with embedded EPK data

## Key Files

| File | Purpose |
|------|---------|
| `index.html` | Single-page EPK app (HTML + CSS + JS) |
| `vercel.json` | Vercel config: clean URLs, security headers, asset caching |
| `assets/` | Logos and editorial/press photos |
| `.git/` | Git repo (main branch deployed to Vercel) |

## Development Workflow

### Editing EPK Content
Changes go through the admin panel (⚙️ icon). No direct code edits for content.

For permanent style or layout changes:
1. Edit CSS variables in `:root` or component styles in `<style>`
2. Modify render functions if changing section structure
3. Test in browser (open index.html or visit https://ambarlombardi.com)
4. Commit and push to `main` (auto-deploys to Vercel)

### Adding a New Section
1. Add new property to `EPK` object in the embedded `<script id="epk-data">`
2. Create `function renderNewSection()` that returns HTML string using EPK data
3. Add to `renderAll()` array: `[renderHero(), ..., renderNewSection()]`
4. Add admin panel tab in `renderTab()` to allow editing if needed
5. Push to main

### Testing Locally
Open `index.html` in browser. LocalStorage persists edits across refreshes. Supabase sync happens automatically on load (non-blocking).

## Deployment

- **Host**: Vercel (linked to GitHub `nawemediagmail/dj-ambarlombardi-epk:main`)
- **Domain**: ambarlombardi.com (verified, DNS via Cloudflare)
- **SSL**: Vercel-issued, auto-renewed
- **www**: 308 redirect to apex
- **Deploy**: Push to `main` → Vercel auto-builds and deploys in ~60s

To trigger manual deploy:
```bash
git push origin main
```

## Supabase Setup

- **Project ID**: qbpjuuesgsrotsagorcr
- **Region**: us-east-2
- **Table**: `public.epk` (columns: slug, data JSONB, updated_at)
- **RLS**: Enabled with policies for public read + anon upsert
- **Keys** (in index.html):
  - Supabase URL: https://qbpjuuesgsrotsagorcr.supabase.co
  - Publishable key: sb_publishable_HG3_rBYqqHIZHSfXVlaARA_clc2nNOf

Admin panel password is stored client-side; no server-side auth (self-hosted EPK pattern).

## CSS Token System

Modify in `:root` to rebrand:
- `--pu`: Primary color (purple #c026d3)
- `--pu2`: Hover color (indigo #7c3aed)
- `--bg`, `--bg2`, `--bg3`: Background shades
- `--text`, `--muted`, `--faint`: Text colors
- `--d`, `--h`, `--s`, `--m`: Display, heading, sans, monospace fonts
- `--max`: Container max-width (1320px)
- `--gap`: Responsive spacing

## Cloning for a New DJ

To create a new EPK (e.g., for a different artist):
1. Create new Supabase project
2. Create `public.epk` table with schema: `slug text PRIMARY KEY, data jsonb, updated_at timestamptz`
3. Clone this repo and update `index.html`:
   - Change artist metadata in `<script id="epk-data">`
   - Update Supabase URL + key
   - Customize CSS variables in `:root`
   - Replace photos in `assets/`
4. Create new Vercel project linked to GitHub
5. Configure custom domain + Cloudflare DNS
6. Set admin password in EPK.admin.password

Use the `/dj-epk-new` skill in Claude Code — automates the full setup end-to-end.
Template repo: https://github.com/Nawemediagmail/dj-epk-template

## Notes

- No build step, no dependencies beyond Supabase CDN (optimized for quick deployment)
- Audio embeds (Soundcloud iframes) are embedded directly; add URLs in admin or edit musicEmbeds
- Multi-language support built-in (es/en/pt); add languages by extending bio object
- Export function creates a portable standalone HTML file with all data embedded
- Password is intentionally simple and visible in code; this is a self-managed admin pattern (not a public-facing secret)
