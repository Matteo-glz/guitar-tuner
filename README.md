[Français](README.fr.md)

# Guitar tuner

A tuner that listens through the microphone and installs on iPhone and iPad like a small app. It works offline after the first launch.

<img src="screenshot.png" width="260" alt="The tuner showing an A string that is too low">

## What it does

- Finds the string on its own, or stays on the one you pick
- 7 tunings: standard, drop D, half step down, whole step down, DADGAD, open G, open D
- Adjustable reference pitch, 430 to 450 Hz
- In English or French, with a button to switch
- Plays the reference note when you tap a tuning peg

Sound is analysed on the device. Nothing is recorded or sent.

## Install it on iPhone or iPad

1. Open the project's GitHub Pages address in Safari.
2. Share > Add to Home Screen.
3. Launch the app, press Start, allow the microphone.

## How it works

Everything is in `index.html`, with no dependencies. Pitch is found with a simplified version of the YIN algorithm.

- `manifest.json` and `icon-*.png`: the app's name and icon
- `sw.js`: offline mode

To test on a computer: `python3 -m http.server`, then http://localhost:8000. The microphone needs https or localhost.
