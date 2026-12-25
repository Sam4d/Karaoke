# Mehfil

A browser-based karaoke practice tool. Paste a supported YouTube link for playback or use the microphone to see the note you are singing. The pitch display works independently of the video.

![Listen → Measure → Compare](docs/workflow.svg)

## Run locally

Use Python 3 to serve the static files. No packages or API keys are required.

```bash
git clone https://github.com/Sam4d/Karaoke.git
cd Karaoke
python3 -m http.server 3000 --bind 127.0.0.1
```

Open http://localhost:3000. Wear headphones, enable the microphone and hold a steady note. The display shows frequency in hertz and distance from the nearest note in **cents**. A semitone is 100 cents.

## Check the behavior

- Play a 440 Hz test tone near the microphone. With a clear signal, the display should settle near A4.
- Stop microphone access and check that practice stops.
- With Node.js installed, run `npm run check` to check the JavaScript syntax.

Microphone processing runs locally. YouTube handles video playback, and some publishers disable embedding. The pitch display measures the current sound without grading it against a song.

[Interface](index.html) · [Pitch and playback logic](app.js) · [Styles](style.css)
