# Chord Cellar

Find any guitar chord, hear it on a plucked-string synth, build a progression and strum along.

**Live site:** https://vadym-rogynskyi.github.io/chord-cellar/

![Screenshot of Chord Cellar](cover.jpg)

## What it does

- Voicing finder that searches the fretboard for playable shapes
- Plucked-string sound made with the Karplus-Strong method
- Progression builder with five strum patterns and tempo
- Five tunings including drop D and DADGAD
- Click the neck to name any shape

## How it is built

Plain HTML, CSS and JavaScript with no framework, no build step and no tracking. Fonts are open source and hosted in this repository. To run it locally, serve the folder (for example `python3 -m http.server`) and open `index.html`.

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and text |
| `style.css` | Layout, type and color |
| `app.js` | All the behaviour specific to this site |
| `kit.js` | Small helper functions |

Built by Vadym Rogynskyi with Claude.
