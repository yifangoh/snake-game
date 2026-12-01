# Neon Serpent

A synthwave take on Snake, built as an installable Progressive Web App. Plain HTML, CSS and JavaScript: no build step, no dependencies.

## Gameplay

- **Steer** by swiping anywhere on the screen, with the optional on-screen D-pad (✚ button), or with arrow keys / WASD on a keyboard.
- **Edges wrap around**, but the magenta neon walls end your run.
- **Food** gives +10 points, grows the snake and speeds it up.
- **The arena changes** to a new wall layout every 8 food (6 layouts, then they cycle).
- **Power-ups** sometimes appear after eating and vanish after 8 seconds:
  - **Slow-mo** (blue clock): slower snake for 6 seconds
  - **Ghost** (violet ghost): pass through walls and your own body for 5 seconds
  - **×2 points** (gold): double points for 8 seconds
- Endless play; the best score, mute setting and D-pad choice are saved on the device.
- Synth sound effects, screen shake, particles and vibration on Android. The speaker button mutes sound and vibration.

## Project layout

```
index.html              the whole game (markup, styles, script)
manifest.webmanifest    PWA manifest: name, colours, icons, portrait standalone display
sw.js                   service worker: caches the game so it works offline
vercel.json             headers for the service worker, manifest and icons
icons/                  app icon (SVG master + PNG sizes, maskable versions, Apple touch icon)
```

## Run locally

A service worker needs `http://localhost` or HTTPS, so serve the folder instead of opening the file:

```bash
npx serve .
# or
python3 -m http.server 8080
```

## Deploy to Vercel

1. Import `yifangoh/snake-game` in Vercel (**Add New → Project**).
2. Framework preset: **Other**. Leave the build command and output directory empty.
3. Deploy. Every push to `main` redeploys.

Or from the command line: `npx vercel --prod`.

## Install on your phone

- **Android (Chrome):** open the site and tap **Install app** on the start screen, or use the browser menu → *Install app*.
- **iPhone / iPad (Safari):** tap **Share → Add to Home Screen**.

Once installed it launches full screen in portrait and plays offline.

## Shipping an update

Change the files, then bump `VERSION` in `sw.js` (e.g. `neon-serpent-v2`) so installed copies drop the old cache and pick up the new version on next launch.
