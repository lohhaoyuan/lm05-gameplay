# CENTAD Reward Display

Infant-facing contingent reward display for the CENTAD crawling rehab device.
A cartoon dog runs across a scrolling background; how fast it moves is driven
by one number, `drive` (0.0–1.0), meant to eventually come from a force
sensor on the crawling rig. No hardware, no Bluetooth — this repo is just the
visuals and audio.

## Run locally

No build step. Either:

- Open [index.html](index.html) directly in a browser, or
- Serve it (needed for the service worker / offline caching to register):

```
python3 -m http.server 5173
```

then visit `http://localhost:5173`.

Tap the screen to start (browsers block audio until a user gesture).

## Debug mode

Add `?debug=1` to the URL, e.g. `http://localhost:5173/?debug=1`.

| Key | Effect |
| --- | --- |
| Space (hold) | Ramp `drive` up toward 1.0; release to ramp back to 0 |
| `0`–`9` | Jump `drive` straight to 0.0–0.9 |
| `C` | Toggle contingency on/off (control condition — same animation, ignores `drive`) |
| `M` | Mute/unmute audio |

A small overlay in the corner shows live `drive`, contingency state, and FPS.
None of this exists when debug is off.

## Programmatic control

```js
window.setDrive(0.7)     // clamp to 0..1, smoothed internally
window.getDrive()        // last commanded value
window.setContingency(false)  // true = follow drive, false = fixed moderate rate
```

A real sensor bridge can call `setDrive()` at ~20 Hz; nothing else in the
code needs to change.

## Deploy to Vercel

```
vercel deploy --prod
```

It's a static site — `index.html`, `manifest.json`, `sw.js`, and the icon
PNGs are all that's needed. `vercel.json` sets cache headers so `index.html`
and `sw.js` are always revalidated (so updates roll out) while icons are
cached long-term.

To launch full-screen from an iPad home screen, add the deployed URL to the
home screen via Safari's share sheet — the manifest and Apple meta tags
handle the rest.
