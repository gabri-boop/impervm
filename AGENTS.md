<!-- BEGIN:nextjs-agent-rules -->
# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing any code. Heed deprecation notices.
<!-- END:nextjs-agent-rules -->

## Goal
Complete a Next.js 16 documentation portal for a FiveM roleplay server with live server status, secret dev console, and all content pages.

## Constraints & Preferences
- Next.js 16 App Router, TypeScript, Tailwind CSS, Lucide React, Framer Motion
- FiveM server IP: `185.123.45.67:30120` — `/api/server-status` proxies `dynamic.json` + `info.json`
- Palette: `#071A2D` `#D4AF37` `#FFFFFF` `#A7B3C2`
- Glassmorphism, gold glow, gradients, backdrop blur, hover premium
- DevChat (F8 key) intercepts console methods and supports fun commands
- No placeholders, no TODO, no duplicate code

## Progress
### Done
- Built `/api/server-status/route.ts` — proxies `dynamic.json` + `info.json` from `185.123.45.67:30120`
- Updated `StatsGrid.tsx` on `/connect` to fetch live player count every 30s from API
- Built `DevChat.tsx` (global F8 component in layout.tsx): logs console, supports 14 commands
- Renamed `/nasone` → `/luca` (same handler, same home page exclusion from `/list`)
- Added `/antonio` command: 10 monkeys scattered across viewport with bananas + peels, plus a huge centered monkey with gold glow animation
- Navbar: removed "DOCUMENTAZIONE UFFICIALE" subtitle, links right-aligned, Discord inline SVG, diagonal arrows on hover
- `metadataBase: new URL("https://imperium-roleplay.it")` in layout.tsx
- Built `/guida` page: hero (logo centered → `motion.button` "Guida Server" with gold gradient span → "CLICCA PER LEGGERE" with diagonal arrow on hover). All section content, pills, prev/next, back-to-top removed.
- Built `/regolamento` page: hero (logo centered → `motion.a` "Regolamento" linking to Google Docs with fade-up and hover glow → "CLICCA PER LEGGERE" with diagonal arrow on hover). All section content, RuleCard, RapinaCard, data removed.
- Created `AudioPlayer.tsx` (global component in layout.tsx): fixed bottom-right, glassmorphism card, play/pause/stop/prev/next, mute toggle, volume slider, progress bar, song title, closes on click-outside or ESC
- AudioPlayer uses HTML5 `<audio>` with 10 tracks (Kid Yugi, Sfera Ebbasta, Tony Effe) via MP3 files in `public/music/`
- Build passes without errors for all routes

### In Progress
- (none)

### Blocked
- AudioPlayer songs don't play — `public/music/` is empty (user will handle later)

## Key Decisions
- `/guida` uses `motion.button` without href (waiting for user to provide link)
- `/regolamento` uses `motion.a` directly to Google Docs
- Both guide and regolamento pages now show only hero (logo + title + "CLICCA PER LEGGERE") — all section content removed per user request
- AudioPlayer uses standard HTML5 `<audio>` element with local MP3 files (not YouTube IFrame API)
- AudioPlayer volume includes both mute toggle and slider
- DevChat `/antonio` scatters monkeys randomly across viewport for full-screen effect

## Next Steps
- Add link to `/guida` button when user provides URL
- User will provide MP3 files for `public/music/` when ready

## Critical Context
- `/api/server-status` is dynamic (ƒ); all other routes are static (○)
- `DevChat.tsx` and `AudioPlayer.tsx` are imported in root `layout.tsx` and render on every page
- FiveM join link in StatsGrid uses `fivem://connect/cfx.re/join/e6eyy7b`
- Discord invite: `https://discord.gg/xv4FSvj3MK`
- Google Docs regolamento: `https://docs.google.com/document/d/1p_MZlN3l4mbbyjP6rXyi1Ou8FrvTiyz6t40cDIeUN8I/edit?usp=sharing`
- AudioPlayer playlist: Kid Yugi — Massafghanistan, Sfera Ebbasta — 15 piani, Tony Effe — Taxi sulla Luna, Kid Yugi — Eva, Sfera Ebbasta — Lamborghini, Tony Effe — Miu Miu, Kid Yugi — L'Anticristo, Sfera Ebbasta — Bottiglie Privè, Tony Effe — Sesso e Samba, Kid Yugi — Papparapa' (con Sfera)
- `public/music/`: empty directory — awaiting MP3 files from user

## Relevant Files
- `app/guida/page.tsx`: simplified hero-only guide page with `motion.button` + "CLICCA PER LEGGERE"
- `app/regolamento/page.tsx`: simplified hero-only regolamento page with `motion.a` → Google Docs
- `app/components/DevChat.tsx`: F8 dev console with 14 commands including `/antonio` and `/luca`
- `app/components/AudioPlayer.tsx`: global music player — glassmorphism, HTML5 `<audio>`, MP3 files, volume slider, closes outside
- `app/components/Navbar.tsx`: site nav without subtitle, Discord SVG, diagonal arrows on hover
- `app/api/server-status/route.ts`: proxy to `185.123.45.67:30120/dynamic.json` + `info.json`
- `app/layout.tsx`: metadataBase, Geist font, DevChat, AudioPlayer
- `public/music/`: empty directory — awaiting MP3 files