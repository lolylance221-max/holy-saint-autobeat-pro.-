# Holy Saint AutoBeat Studio

An offline-capable browser prototype for recording vocals, estimating a pitch centre and pulse, generating a synthesized backing arrangement, balancing the mix and exporting WAV.

## Publish
Upload `index.html`, `sw.js`, and `manifest.webmanifest` to the root of a public GitHub repository. Enable GitHub Pages from `main` and `/(root)`.

## Important limitations
This is an early offline audio-engine prototype, not a professional DAW. It estimates a pitch centre using a simple zero-crossing method and tempo using an energy-onset autocorrelation. It creates a synthesized chord/rhythm backing, not a note-for-note transcription of the singer. It does not yet provide polyphonic chord recognition, true pitch correction, stem separation, commercial instrument samples, MP3 encoding, or guaranteed professional mastering. Test on Chrome for Android over HTTPS. Microphone permission is required.
