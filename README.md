# 🕹️ Nokia Hand Arcade

A single-file, browser-based arcade of 11 classic games — controlled entirely by **hand gestures** via your webcam, styled as a realistic Nokia 3350-style phone. No build step, no dependencies to install — open one HTML file and play.

![status](https://img.shields.io/badge/status-playable-9be564) ![type](https://img.shields.io/badge/type-single--file%20HTML-33375c) ![no build](https://img.shields.io/badge/build-none%20required-c3dc4e)

> Built on Google's [MediaPipe Hands](https://google.github.io/mediapipe/solutions/hands.html) for real-time, in-browser hand tracking — no server, no ML backend, everything runs client-side.

---

## ✨ What it is

A phone-and-console layout: a realistic Nokia-style phone shell sits beside a bigger functional "console" screen where the actual gameplay, camera preview, and gesture-guide live. Every game has its **own gesture language** (shown live in the legend panel) plus full keyboard / on-screen-keypad fallback, so it's playable even without a webcam.

## 🎮 Games & Controls

| # | Game | Gesture Control | Keyboard / Keypad Fallback |
|---|------|------------------|------------------------------|
| 1 | 🐍 **Snake** | 1/2/3/4 fingers = up/right/down/left | Arrow keys, keypad 2/4/6/8 |
| 2 | 🐦 **Flappy Bird** | Hand height = bird height | Space to flap |
| 3 | 🍉 **Fruit Ninja** | Fast swipe slices fruit, avoid bombs | Mouse click + drag |
| 4 | 🏓 **Hand Pong** | Hand height = paddle height | ↑ / ↓ |
| 5 | 🔨 **Whack-a-Mole** | Hand aims a 3×3 zone, fist = whack | Keypad 1–9 (matches phone layout) |
| 6 | ✂️ **Rock Paper Scissors** | Hold your shape when it says "SHOOT!" | Keys 1/2/3 |
| 7 | 🧱 **Brick Breaker** | Hand left/right = paddle | ← / →, keypad 4/6 |
| 8 | 🚀 **Space Invaders** | Hand X = ship, quick fist = fire | ← / → + Space |
| 9 | 🧠 **Simon Says** | Watch the arrow sequence, repeat with 1–4 fingers (return to fist between inputs) | Arrow keys or keypad 1–4 |
| 10 | 🏃 **Lane Dodge** | Hand position picks 1 of 3 lanes | ← / →, keypad 4/6 |
| 11 | 🏒 **Air Hockey** | Full 2D hand position = mallet | Arrow keys |

**Universal controls (every game):**
- ✊ **Fist held ~0.4s** = start / restart / confirm
- **`*`** or the phone's **↩** softkey = back to menu
- **⚙** softkey / **`#`** = toggle the camera preview on/off
- At the menu: browse with hand height or ↑/↓, jump straight to a game with number keys **1–9** (game 10 via **0**), fist / Enter / Space to select

## 🚀 Getting started

Hand tracking requires camera permissions, which most browsers **block on `file://` pages**. Serve the folder locally instead:

```bash
# Python 3
python3 -m http.server 8000

# or Node
npx serve .
```

Then open **http://localhost:8000/nokia-hand-arcade.html** and click **"Turn on camera."**

No `npm install`, no bundler, no backend — it's one HTML file with everything (markup, styles, game logic, and the MediaPipe CDN scripts) inline.

## 🧠 How it works

- **One shared hand-tracking pipeline.** A single MediaPipe `Hands` instance processes the webcam feed. Each frame produces one `handData` object — finger count, per-finger extension pattern, mirrored hand position, a fist-transition flag, and fingertip position — which is dispatched to whichever game is currently active.
- **Games as isolated modules.** Each game is a factory function (`makeSnakeGame()`, `makeFlappyGame()`, etc.) that returns an object implementing a small common interface:
  ```js
  {
    id, name, icon, legend: { gestures: [...], keys: [...] },
    state,                       // 'ready' | 'playing' | 'gameover'
    init(), confirmGesture(),    // lifecycle
    onHandFrame(handData),       // gesture input while playing
    onKeyDown(code), onDigit(n), // keyboard / keypad fallback
    tick(now), draw()            // game loop
  }
  ```
  Internal state lives in closures, so nothing leaks between games sharing the same script scope.
- **Everything renders to one `<canvas>`.** Ready screens, game-over screens, and countdowns are drawn directly on canvas via a shared `drawPrompt()` helper — no per-game DOM overlays to manage.
- **Best scores persist** per game via `localStorage`.

## 🛠️ Tech stack

- Vanilla JavaScript, HTML5 Canvas — no framework
- [MediaPipe Hands](https://google.github.io/mediapipe/solutions/hands.html) + Camera Utils (loaded from `cdn.jsdelivr.net`)
- Google Fonts: `Press Start 2P` for the retro LCD look

## ⚠️ Troubleshooting

- **"No hand" never changes to detected:** check the browser console for errors. The most common cause is an ad-blocker or firewall blocking `cdn.jsdelivr.net` (MediaPipe's model files are fetched from there).
- **Camera won't turn on:** you're likely opening the file directly (`file://`). Serve it locally (see *Getting started*) — browsers require a proper origin for camera permissions.
- **Gestures feel unreliable:** make sure your whole hand (wrist to fingertips) is visible, well-lit, and reasonably close to the camera.

## 📄 License

MIT — do whatever you'd like with it. Attribution appreciated but not required.

## 🙏 Credits

- Hand tracking: [MediaPipe](https://google.github.io/mediapipe/) by Google
- Design inspiration: the Nokia 3310 / 3350 and its legendary built-in Snake game
