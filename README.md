# Deluxe Reverb Rig

Starting-point settings for a Telecaster into a Fender Deluxe Reverb. Pick a sound, see the guitar and amp, and drag the knobs to tweak it.

**Use it:** [https://rig-settings.hckshr.workers.dev/](https://rig-settings.hckshr.workers.dev/)

The whole thing is one self-contained `index.html` (no dependencies). It's served by a tiny Cloudflare Worker. Custom presets are stored in the browser with `localStorage`.

## Presets

- **Clean country twang** — Bridge pickup, Vibrato channel, bright and snappy, a little 6G15 spring at Reverb 2.
- **Sparkly clean** — Vibrato channel, moderate volume, a little 6G15 spring at Reverb 2.
- **Edge of breakup** — Vibrato volume 5; clean until you dig in.
- **Crunchy rhythm** — Vibrato volume 10, treble 10, bass 1, a little amp reverb.
- **Surf drip** — Vibrato channel with the 6G15 spring at Reverb 5.
- **Swampy tremolo** — Slow, deep tremolo on the Vibrato channel (Intensity 5), neck pickup.
- **Warm neck clean** — Neck pickup, rolled tone, round blues/jazz clean with Reverb 3.
- **Lead** — Bridge pickup, Vibrato volume 6, enough gain and spring for solos to sing.

The guitar list is set up so more instruments can be added later. For now it's Telecaster only.

Reverb and tremolo on a Deluxe Reverb are only on the Vibrato channel. The Normal channel is dry.

The Deluxe Reverb Reverb and Vibrato settings are tuned for a custom v3 firmware (based on v2.0.42): a natural-onset 6G15 spring tank IR, Reverb taper t50 (audible from dial 2; surf drip around 4–5), and Vibrato Intensity taper t20r (tremolo from dial 2; a deep throb around 4–5). Volume, Treble, Bass, Speed, and the Normal channel are unchanged from stock.

## Run locally

Open `index.html` in a browser.

## Deploy

```sh
node build.mjs        # regenerate worker.js from index.html
npx wrangler deploy   # publish to Cloudflare Workers
```
