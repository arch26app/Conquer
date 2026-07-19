# 📱 Conquer on Archana's Galaxy S25 Ultra — 10-minute setup

Conquer installs as a real app on her phone: its own icon in the launcher,
fullscreen (no browser bars), works offline, and **remembers everything** —
level, stars, streak, XP — on the device itself.

It's a PWA (installable web app — same tech Starbucks/Twitter apps use), so it
needs to live at a web address once. Two free ways, pick either:

## Option A — Netlify Drop (fastest, ~3 min)
1. Go to **https://app.netlify.com/drop** (free account)
2. Drag this whole folder (the one containing `index.html`) onto the page
3. Netlify gives you a link like `https://arcquest-archana.netlify.app` — done.
   (Site settings → change the name to something cute.)

## Option B — GitHub Pages (~10 min, no ads forever)
1. Create a free GitHub account → **New repository** → name it `arcquest`, Public
2. **Add file → Upload files** → drag in ALL files from this folder → Commit
3. Repo **Settings → Pages** → Source: `main` branch, `/ (root)` → Save
4. Your link: `https://<username>.github.io/arcquest/` (live in ~2 min)

## Install on the S25 Ultra
1. Open the link in **Chrome** on her phone
2. Tap the **⋮ menu → Add to Home screen → Install** (Chrome may also show an
   "Install app" banner — even easier)
3. Conquer now sits in her app drawer with the bow-and-arrow icon. Open it —
   it runs fullscreen like any app, works offline (videos still need internet),
   and auto-saves after every action.

## Memory & backups
- Progress lives on the device (survives closing the app, restarting the phone).
- Uninstalling the app or clearing Chrome's site data erases it — so before a
  new phone: **⚙️ Settings → Export save**, then Import on the new device.
- The same link works on desktop too — use Export/Import to move progress.

## The accountability bit 📤
In ⚙️ Settings, put Venky's WhatsApp number (with country code, e.g. `91XXXXXXXXXX`)
under **Accountability partner**. Every "📤 Brag" button — after clearing a level,
beating a boss, or levelling up — fires the achievement card straight into his chat.

## Updating the app later
Replace `index.html` at your host with a newer version (drag-drop again on
Netlify / re-upload on GitHub). The app picks it up on next launch —
progress is untouched (it lives in the device storage, not the file).
