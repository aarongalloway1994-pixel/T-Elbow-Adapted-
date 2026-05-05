# 🦇 Batman Arkham — Tennis Elbow Adapted Programme PWA

## Deploy to Netlify

1. Go to https://app.netlify.com
2. Click "Add new site" → "Deploy manually"
3. Drag the entire contents of this folder into the deploy box
4. Wait for deploy to complete — you'll get a URL like https://yoursite.netlify.app

## Add to iPhone Home Screen

1. Open the Netlify URL in **Safari** on your iPhone
2. Tap the **Share** button (box with arrow pointing up)
3. Scroll down and tap **"Add to Home Screen"**
4. Tap **"Add"** — the app icon appears on your home screen
5. Open from home screen — it runs **fullscreen, independent of Safari**

## Features

- ✅ Both Phase 1 and Phase 2 — all 10 sessions complete
- ✅ Every exercise with sets, reps, tempo, rest, notes
- ✅ Upload images & videos per exercise — stored permanently on device (IndexedDB)
- ✅ Delete or replace media at any time
- ✅ Works offline after first load (Service Worker cached)
- ✅ No crashes — standalone PWA mode bypasses Safari tab memory limits
- ✅ Search across all exercises in both phases
- ✅ Universal rules & adaptation reference table
- ✅ Dark theme optimised for gym lighting

## Icon

Replace icon-192.png and icon-512.png with your own bat icon images (192x192 and 512x512 PNG).
A placeholder icon is not included — Netlify will still deploy without it but the home screen icon
will use a default. Add your own images with those exact filenames.

## Notes on Media Storage

Images are compressed to max 1080px and stored as JPEG (0.82 quality) in IndexedDB.
Videos are stored as-is — keep individual videos under 100MB for best performance.
All media is stored locally on your device, not uploaded to any server.
