# Sugar Flap

A cute, brutally hard candy-land flapper inspired by Flappy Bird. Tap to flap a little cartoon bird through peppermint-striped candy pillars, grab shield bubbles, and earn bronze, silver and gold medals as the sky turns from day to sunset to night to dawn.

It's a single-page, no-build web game that installs as an app (PWA) and plays fully offline.

![Icon](icons/icon-192.png)

## Play

- **Tap** anywhere (or click, or press **Space** / **↑**) to flap.
- Fly through the gaps. Touching a pillar or the ground ends the run.
- **Shield bubbles** sometimes float between pillars. Grab one to survive a single hit.
- **Medals:** bronze at 10, silver at 20, gold at 30. The sky changes every 10 points.
- Your best score is saved on your device.

## Install as an app

- **Android / Chrome / Edge:** tap the **Install** button on the title screen (or use the browser's "Install app" menu item).
- **iPhone / iPad:** open the game in Safari, tap **Share**, then **Add to Home Screen**. The Install button shows these steps too.

Once installed, it launches full-screen in portrait and works with no internet connection.

## Project structure

```
index.html              The whole game (HTML, CSS, canvas JS)
manifest.webmanifest    PWA manifest (name, colours, icons, screenshots)
sw.js                   Service worker: offline cache for the game shell
vercel.json             Vercel headers (no-cache service worker, manifest type, font caching)
fonts/                  Self-hosted Lilita One + Nunito (SIL OFL, see fonts/OFL.txt)
icons/                  App icon: SVG master, any + maskable PNGs, Apple touch icon, favicons
screenshots/            Screenshots shown in the install dialog on supporting browsers
```

## Run locally

Any static server works. Service workers need `http://localhost` or HTTPS, so don't open the file directly.

```bash
npx serve .
# or
python3 -m http.server 8080
```

## Deploy to Vercel

This is a static site with no build step.

1. In Vercel, choose **Add New → Project** and import this GitHub repo.
2. Framework preset: **Other**. Leave the build command empty and the output directory as the repo root.
3. Deploy. Every push to `main` redeploys automatically.

Or from the command line:

```bash
npm i -g vercel
vercel --prod
```

## Shipping updates

When you change any file, bump `VERSION` in `sw.js` (for example `sugar-flap-v2`). Installed players get the new version the next time they open the game while online.

## Tuning the difficulty

The constants at the top of the game script in `index.html` control the feel:

| Constant  | Default | What it does                         |
|-----------|--------:|--------------------------------------|
| `GAP`     | 122     | Height of the gap between pillars    |
| `SPACING` | 212     | Horizontal distance between pillars  |
| `SPEED`   | 150     | Scroll speed (px/s)                  |
| `G`       | 1550    | Gravity                              |
| `FLAP`    | -450    | Upward kick per flap                 |

## Credits

Fonts: [Lilita One](https://fonts.google.com/specimen/Lilita+One) by Juan Montoreano and [Nunito](https://fonts.google.com/specimen/Nunito) by The Nunito Project Authors, both under the SIL Open Font License 1.1.
