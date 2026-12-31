# Air Strings

Play musical strings in mid-air with your webcam. Air Strings tracks both hands in real time, stretches five glowing strings between matching fingertips, and plays a note when you pluck one.

![Five glowing strings stretched between two hand skeletons, vibrating as each one is plucked](media/demo.gif)

**[Watch the demo with sound](media/demo.mp4)** (16 seconds). It was recorded with the app's own recorder, using simulated hand data instead of a live camera.

**[Play it in your browser](https://skrutz-z.github.io/air-strings/)** (needs a webcam; nothing to install)

Everything is in one `index.html`. There is no build step and nothing to install, and video is processed in the browser, never uploaded.

## Run it locally

Browsers only allow camera access on `localhost` or HTTPS, so serve the folder instead of double-clicking the file:

```bash
git clone https://github.com/Skrutz-Z/air-strings.git
cd air-strings
npx serve -l tcp://localhost:3000
```

Or, with Python:

```bash
python3 -m http.server 3000 --bind 127.0.0.1
```

Open <http://localhost:3000> and click the start button. The first run needs an internet connection to fetch the libraries and the hand model.

## How to play

Hold both hands up, palms to the camera. Holding still only forms the strings; a quick movement plays them.

| Gesture | Result |
|---|---|
| Flick one finger | Plays that finger's string |
| Pull your hands apart quickly | Strums all five strings |
| Swipe a fingertip through another string | Plays the string it crosses |

Faster plucks are louder and brighter. For cleaner plucks, angle your fingertips toward each other, as in the demo, so the strings fan out instead of overlapping.

## Controls

| Key | Action |
|---|---|
| `1` to `4` | Scale: Pentatonic, Major, Minor, Hirajoshi |
| `S` | Skeleton overlay on or off (off is a clean performance view) |
| `M` | Mirror mode |
| `R` | Start or stop recording, then download the video |
| `F` | Full screen |

The same actions are on the on-screen toolbar (full screen is hidden on small screens).

## How it works

1. **Tracking:** MediaPipe HandLandmarker finds 21 landmarks per hand, running only when the camera has a new frame. Positions are smoothed, and hands are matched between frames by wrist position so a flipped left/right label can't twist the strings.
2. **Pluck detection:** speeds are measured in palm lengths per second, so they don't depend on distance from the camera. Fingertip speed is relative to the palm, so waving a whole hand stays silent. Each string has a 150 ms cooldown.
3. **Sound:** each string has its own Tone.js `PluckSynth` (Karplus-Strong), with a filter and gain driven by pluck speed, then delay, reverb and a limiter. A half-sample correction offsets the synth's flat tuning.
4. **Recording:** camera and overlay are composited into an offscreen canvas and captured with the audio through MediaRecorder.

## Tuning

The constants are in `CFG` at the top of the script. The defaults are starting points and may need adjusting for your hands, camera and lighting.

| Problem | Change |
|---|---|
| Finger movement triggers extra notes | Raise `FLICK_SPEED` |
| Flicks are ignored | Lower `FLICK_SPEED` |
| Neighbouring fingers also fire | Raise `DOMINANCE` |
| Pulling apart is too sensitive | Raise `SPREAD_SPEED` and `SPREAD_DIST` |
| Crossing strings is too sensitive | Raise `CROSS_SPEED` |
| Notes double-trigger | Raise `COOLDOWN_MS` |
| Movement feels laggy | Raise `SMOOTH` |

Good lighting helps: a dim webcam drops frames and blurs fast flicks.

## Built with

- [MediaPipe Tasks Vision](https://www.npmjs.com/package/@mediapipe/tasks-vision) 0.10.21
- [Tone.js](https://tonejs.github.io/) 15.1.22
- Plain HTML, CSS and JavaScript
