# Needle Studio

An in-browser music app that **composes and plays original instrumentals live**. No streaming, no accounts, no API keys — every track is generated and synthesized on your device.

## Play it

Open `index.html` in any modern browser, or visit the GitHub Pages URL once published:

```
https://<your-username>.github.io/<repo-name>/
```

Tap a style (Lo-fi, Synthwave, Ambient, Bollywood, and more), or type a vibe like *"rainy late-night lo-fi"* and hit **Compose**. Use ⏮ / ⏯ / ⏭ to control playback; every track loops as a full multi-section arrangement.

## How it works

- **Audio** is synthesized in the browser with [Tone.js](https://tonejs.github.io/) (loaded from a CDN). Melodies, chords, basslines, and drums are generated from music-theory rules per style — so nothing is copyrighted and nothing is streamed.
- **Text composing** uses the Claude API *when running inside the Claude app*. On a normal website (like GitHub Pages) it automatically falls back to a built-in local generator, so typing a vibe still works everywhere.

## Files

- `index.html` — the whole app (single file).
- `README.md` — this file.

## Credits

Sound engine: Tone.js (MIT). Everything else is original.
