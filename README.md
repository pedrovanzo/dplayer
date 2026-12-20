# dplayer

A music player that turns sound into a light show in your browser. It shows equalizers, glowing particles and screen flashes that hit with the kick drum.

> **This is a fun, useless project.** It doesn't solve any problem. I built it because blinking bars that react to music are cool.

**▶ Try it live: https://pedrovanzo.github.io/dplayer/** (or the [demo beat](https://pedrovanzo.github.io/dplayer/?demo))

![LED equalizer](screenshots/led.png)

## The idea

Remember the old stereo equalizers with stacks of green, yellow and red LED blocks? This project brings those to the browser, then adds more:

- Play a **local audio file** or a **YouTube video**. The video can run in the background behind the effects.
- Draw the sound as **LED blocks, bars, a smooth line, a waveform or a radial burst**. You can stack several at once.
- **Flash the screen** when a beat hits: a bass kick, a power chord or a cymbal crash. Each band has its own color.
- Change everything from a **config panel**: brightness, glow, colors, sensitivity, layout and more.

Everything is a single `index.html`. There is no build step and nothing to install.

## Screenshots

| Mirrored spectrum bars | Radial + waveform (neon) |
|---|---|
| ![Bars](screenshots/bars-mirror.png) | ![Radial](screenshots/radial-neon.png) |

| Line with motion trail (fire) | Config panel with live beat meters |
|---|---|
| ![Line](screenshots/line-fire.png) | ![Config](screenshots/config-panel.png) |

*The screenshots use the built-in demo beat. Headless Chrome captured them with the `?demo&cfg=...` URL options.*

## How to use

1. Open the [live page](https://pedrovanzo.github.io/dplayer/) or a local `index.html` in **Chrome or Edge**. For the local file, double-clicking works.
2. Pick a source:
   - **Drop an audio file** onto the page, or click *browse*.
   - **Paste a YouTube link**, ID or embed code and click *Load*. Then click **Tab audio**, choose *this tab* and turn on **"Also share tab audio"**. The section below explains why.
   - **Mic** uses your microphone or line-in.
   - **Demo beat** plays a small built-in synth loop for testing.
3. Press **⚙** (or `C`) to open the config panel and play with the settings.

**Shortcuts:** `Space` play/pause · `C` config · `H` hide UI · `F` fullscreen

## How it works

**Stack:** plain HTML + JavaScript, [Tailwind CSS](https://tailwindcss.com) loaded from a CDN, the **Web Audio API** and **Canvas 2D**.

### Getting the sound

```
audio file ──► MediaElementSource ─┬─► speakers
                                   ├─► AnalyserNode (visuals, smoothed)
                                   └─► AnalyserNode (beat detection, raw)
```

- **Files** go through an `<audio>` element into the Web Audio graph.
- **YouTube** runs in a cross-origin iframe, so the browser won't let the page read its audio. To get around this, `getDisplayMedia()` captures the audio of the page's own tab, the same way you share a tab in a video call. This works in Chrome and Edge but not in Firefox.
- **Mic** uses `getUserMedia()`.

### Drawing the spectrum

On each frame, the analyser returns about 2000 frequency bins. These bins are grouped into **logarithmic bands**, which matches how we hear: an octave of bass gets as much screen space as an octave of treble. A *contrast* curve makes the bars more dynamic, and *treble boost* makes up for high frequencies being naturally quieter. Each visual reads the same band data and draws it in its own style.

### Beat detection

There are three bands, and you can change all of them:

| Band | Default range | Catches |
|---|---|---|
| Kick / bass | 40–120 Hz | kick drums, bass drops |
| Mids / chords | 250–2000 Hz | power chords, snares, stabs |
| Hi-hats | 6–14 kHz | cymbals, hats |

For each band, the page compares the current energy to its average over the last ~0.8 s. A **hit** is when the energy goes above `average × threshold`, and a minimum gap between hits stops double triggers. A hit fires a flash in that band's color, a zoom pulse and a burst of particles. The live meters in the config panel show each band's energy and its trigger point, which makes tuning easier.

### Effects

- **Glow:** a half-resolution copy of the canvas, blurred with CSS and blended on top in `screen` mode.
- **Flashes:** colored overlays blended in `screen` mode that fade out after each hit.
- **Settings** are saved in `localStorage`.

## URL options

| Option | What it does |
|---|---|
| `?demo` | Starts the demo beat on load. The browser may still need one click first. |
| `?panel` | Opens the config panel. |
| `?cfg={"led.on":false,"bars.on":true}` | Overrides settings for this visit only. |

## Known limits

- **YouTube error 153:** YouTube can refuse embeds on pages opened from `file://`. The [live page](https://pedrovanzo.github.io/dplayer/) doesn't have this problem. Locally, start a tiny server in the folder and open the page from there:
  ```
  python -m http.server 8000
  ```
  Then open http://localhost:8000.
- Some videos don't allow embedding.
- Beat detection is simple energy math, not machine learning. Some songs need the threshold sliders adjusted.
- Content from YouTube belongs to its owners. Check the rights before you show it in public.

## License

MIT. Do whatever you want with it.
