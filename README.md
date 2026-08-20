# Wavelength

A single-file audio visualizer built on the Web Audio API. Play a local
audio file or your microphone and watch the sound rendered live as bars,
a waveform, or a radial burst.

**Live demo:** replace with your GitHub Pages URL once deployed.

## Features

- Works with any local audio file you choose, nothing is uploaded, all
  playback and analysis happens in your browser
- Live microphone input as a second source
- Four visualization modes: bars, waveform, radial, and particles
- Four accent colors to match different moods
- No build step, no dependencies, one HTML file

## How it works

The `AnalyserNode` from the Web Audio API sits between the audio source
(an `<audio>` element for files, `getUserMedia` for the mic) and the
speakers. On every animation frame it hands back either frequency data
(`getByteFrequencyData`, used for bars, radial, and particles) or time
domain data (`getByteTimeDomainData`, used for the waveform), which gets
drawn straight to a canvas.

The particles mode spawns short-lived dots from the bottom edge whenever
a frequency bin crosses an amplitude threshold, louder bins spawn faster
and larger particles that drift upward and fade out over their lifespan.

Microphone input is analyzed but deliberately not routed back to the
speakers, to avoid feedback squeal.

## Run locally

Clone the repo and open `index.html` in a browser. No server required,
though some browsers are stricter about microphone permissions on
`file://` URLs, if the mic option does not prompt for permission, try
serving the folder locally instead (e.g. `python3 -m http.server`).

```bash
git clone https://github.com/<your-username>/wavelength.git
cd wavelength
open index.html
```

## Deploy to GitHub Pages

1. Create a GitHub repo (e.g. `wavelength`) and upload `index.html`,
   this README, and `LICENSE`.
2. Settings, Pages, Source: `Deploy from a branch`, Branch `main`,
   folder `/ (root)`, Save.
3. Live at `https://<your-username>.github.io/wavelength/` within a
   minute or two. GitHub Pages serves over https, so microphone access
   will prompt normally.

## License

MIT, see [LICENSE](LICENSE).
