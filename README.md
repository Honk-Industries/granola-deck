# Granola Deck

**An experimental research visualization by Honk Industries.**

An original portrait infotainment concept for a 2024 Subaru Crosstrek Sport 11.6-inch head-unit platform, built from things the factory software actually says. It is a concept sketch, a visualizer, and a small playground for audio routing and dashboard ideas. It is not a product, not a production HMI, and not affiliated with or endorsed by Subaru, Denso, or Apple.

## View it

Open [`index.html`](index.html) directly in a browser. It is a single self-contained file with no build step, no external assets, no analytics, and no network requests.

To serve the folder locally:

```bash
cd demos/granola-deck
python3 -m http.server 8000
# open http://localhost:8000/
```

It is ready to host as a static `index.html` on any site.

## What is in it

- A responsive, full-width dashboard built around four instruments: playback, benchmark results, spectrum analysis, and ALSA audio routing. A simulated Granola gauge sits with playback and is labeled as such.
- An optional **Portrait demo** mode that presents the same instruments as a portrait infotainment concept; Dashboard remains the default desktop layout.
- Collapsible **Research notes** containing the data provenance, real-versus-simulated breakdown, keyboard shortcuts, factory quirks, and study disclaimer.
- Readable desktop typography: 17 px body text, 14 px minimum secondary text, 44 px primary controls, WCAG AA contrast, and visible focus outlines. The layout reflows for phone widths and browser zoom.
- Four sources (Radio, SXM, AUX, Mic) mapped to station names and routing controls.
- Switch fabric values from AudioManager's `alsa.xml`: four sources route to `SpOutBase` / `BASE_playback` at 48 kHz, 2 ch, with the shipped buffer, prefill, priority, and soft-ramp numbers.
- A 440 Hz 16-band spectrum and a 32-band pink-noise spectrum captured with GStreamer 1.10.2 inside an offline factory Linux guest.
- A local Web Audio monitor preview with distinct voices per source: 440 Hz calibration tone, filtered pink noise, a slow Deck drone, and quiet Mic room tone. It is browser-synthesized preview audio, not captured guest audio.

## What is real, what is play

**Real lab captures:** the `alsa.xml` routing names and timing values; the 440 Hz (16 bands) and pink-noise (32 bands) spectra captured from GStreamer in the offline guest; the baseline numbers (5.57 s spawn-to-listener, 5,000/5,000 sequential OPTIONS, 15.14 MB steady RSS, 14 file descriptors at rest over five runs).

**Simulated for the concept:** the Granola gauge; the Deck and Mic spectrum bars; the route switches (they redraw the local topology, they do not send commands anywhere); the station names; the local monitor synth. The clock is the viewer's local time. All audio is synthesized in the browser after a user click.

## Controls

- Click a source name, or press `1`–`4`, to switch the active source.
- Click a `Routed` / `Bypassed` switch, or press `R` to restore all four routes.
- Click **Monitor** or press `Space` to toggle the local browser audio.
- Use **Dashboard** / **Portrait demo** to switch presentation modes, and **Research notes** to open the provenance panel.
- Keyboard focus is visible; motion respects `prefers-reduced-motion`.

## Provenance

Built from an independent, offline research study of the factory head-unit software (no vehicle access, no network connection during capture, factory images untouched and snapshot-only). The full research dossier lives in the Granola Missile project; this folder is the standalone public visualization.

## Layout verification

Checked at 1512×982 and 1512×850 CSS px (14-inch MacBook Pro logical viewport), 1024×768, 768×1024, 390×844, 320×700, and compressed CSS viewports equivalent to 150% (1008×655) and 200% (756×491) browser zoom. No horizontal overflow; no rendered text below 14 px; primary controls meet the 44 px target; keyboard tab order and focus outlines verified; Research notes open with Enter; source, route, monitor, and mode controls exercised.

## Status

Experimental research visualization. Expect rough edges, opinionated color, and a 440 Hz tone that refuses to leave your head.
