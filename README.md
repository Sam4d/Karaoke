# Mehfil

A responsive karaoke starter for phones and desktops. No npm dependencies or API keys.

## Run

From this directory run `npm start` (Python 3 required). The static server listens on port 3000. Use HTTPS for remote microphone access; localhost is also permitted by browsers.

## Features

- Curated Bollywood and English song cards and arbitrary YouTube karaoke search, opening externally.
- Official YouTube privacy-enhanced video embedding from pasted watch/share/Shorts/live URLs. Playback depends on publisher permissions and region. Lyrics are those provided in the video.
- Local microphone pitch practice displaying nearest note, frequency, and cents deviation. Audio is not recorded or uploaded. Use headphones. Not a song accuracy score.
- Responsive keyboard-accessible interface with reduced-motion support.

Spotify integration, automatic video matching, licensed catalogs, reference melodies, and song scoring are not implemented. The curated songs are search suggestions, not a licensed or verified playable catalog. No extraction or downloading of media is performed. Fonts load optionally from Google Fonts with system fallbacks.

## Validation

`npm run check` validates JavaScript syntax. Setup also exercised pitch detection with synthetic 110, 220, 440, and 880 Hz signals and silence, plus supported/rejected video URLs. Actual microphone quality and third-party playback need device testing.
