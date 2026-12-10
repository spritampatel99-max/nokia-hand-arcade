# Nokia Hand Arcade v2 - 11 Hand-Gesture Browser Games

Play 11 classic-style mini-games in your browser using webcam hand tracking (MediaPipe Hands). No build step, no backend.

## v2 Upgrade (100+ integrated improvements)

### Platform / UX (25)
1. v2 top bar with quick controls (Sound/Pause/Help/Menu)
2. Pause overlay (Resume / Quit to menu)
3. Help overlay with controls summary
4. Toast notification system
5. HUD row (hint + high score/live score)
6. Persistent localStorage store (`nokiaHandArcade.v2`)
7. Per-game high score saving
8. Session stats tracking (plays, total score)
9. New-high-score detection and message
10. Sound on/off toggle with persisted setting
11. M key mute toggle
12. P key pause/resume
13. R key restart current game
14. H/? help toggle
15. Esc returns to menu / closes help / resumes flow
16. Keyboard quick-pick in menu (1-9, 0 for game 10)
17. Enter to confirm menu selection (keyboard)
18. Arrow/W/S menu navigation with sound feedback
19. Mouse click to highlight menu item
20. Mouse double-click to launch menu item
21. Auto-pause when browser tab is hidden
22. Non-blocking camera failure fallback (keyboard still works)
23. Better camera error message with recovery hint
24. `updateHud()` status refresh on menu/game transitions
25. Updated page title/meta description for v2

### Audio / Feel (10)
26. WebAudio engine (no external audio files)
27. SFX: menu select
28. SFX: game start/confirm
29. SFX: back/menu
30. SFX: score increase
31. SFX: hit/game over
32. SFX: pause
33. Audio unlock on user interaction
34. Mute-safe audio guards (`muted` + suspended context resume)
35. Restart feedback toast/sound

### Gameplay Flow / Reliability (20)
36. Pause-aware game loop (skip tick when paused, still draw frame)
37. Paused stamp rendered on canvas
38. Score observation each frame
39. Game-over detection supports `gameover/dead/over` states
40. Game-over detection supports `isOver()` fallback
41. Score parsing from `scoreText()` for high-score tracking
42. Safe `requestAnimationFrame` loop kept with try/catch
43. Restart preserves selected game
44. Menu return resets pause/game-over/score tracking state
45. Enter-game resets transient runtime state
46. Play count increment on game start
47. Total score accumulation on game over
48. Keyboard controls work even when camera fails
49. Camera send errors handled without crashing loop
50. Camera start failure now degrades gracefully
51. HUD shows live high/score while playing
52. Menu HUD shows game count and control tip
53. Better legend/menu tip text
54. Toast timeout cleanup to avoid stale overlays
55. Guarded DOM lookups for optional elements

### Visual / Styling (15)
56. Topbar styled to match Nokia green palette
57. Overlay styling consistent with retro theme
58. Toast styling consistent with retro theme
59. Responsive tweaks for small screens
60. Canvas focusable (`tabindex`) for keyboard play
61. Help text readability/line-height improvements
62. Button hover/active styles
63. HUD row styling
64. Pause overlay visual hierarchy
65. Consistent "v2" branding in title/header
66. Better in-game paused visual treatment
67. Menu hint text refreshed
68. Help content includes keyboard + gesture controls
69. Cleaner control discoverability
70. Mobile/smaller camera box sizing

### Hand-tracking / Input (10)
71. Existing hand tracking kept (MediaPipe Hands + Camera Utils)
72. Gesture controls retained for all 11 games
73. Fist hold selection retained
74. Menu/game input path unified with audio unlock
75. Added keyboard fallback for selection/start
76. Added mouse fallback for menu selection
77. Added double-click to start from menu
78. Digit handling now triggers SFX/confirm feedback
79. Quick-pick `0` mapped to game 10 in menu
80. Input works during menu and in-game states with clear routing

### Per-game polish/coverage (22+)
81. Snake: gesture steering preserved + restart/pause/high-score support
82. Flappy: hand-y control preserved + pause/restart/high-score
83. Fruit Ninja: swipe slice preserved + score tracking
84. Pong: hand paddle control preserved + score tracking
85. Whack: point+fist whack preserved + pause/restart
86. RPS: gesture rounds preserved + session scoring
87. Breakout: paddle control preserved + restart/high-score
88. Invaders: move+fist shoot preserved + pause/restart
89. Memory/Simon: finger-count input preserved + scoring feedback
90. Dodge: lane gestures preserved + restart/high-score
91. Air Hockey: hand mallet control preserved + restart/high-score
92. All games: global pause/resume
93. All games: global mute
94. All games: global restart shortcut
95. All games: high-score persistence
96. All games: tab-hidden auto-pause
97. All games: menu return shortcut
98. All games: toast feedback
99. All games: HUD score/high display
100. All games: keyboard fallback when camera unavailable
101. Menu/game state transitions hardened (reset transient flags)
102. Unified v2 release/docs and deployment copy (`index.html`)

> Total: 102 documented improvements integrated in v2.

## Games (11)
Snake, Flappy, Fruit Ninja, Pong, Whack, RPS, Breakout, Invaders, Memory, Dodge, Air Hockey.

## Controls
- **Menu:** hand up/down to highlight, hold fist to select. Keyboard: arrows/W/S, 1-9/0 quick pick, Enter select. Mouse: click/double-click.
- **Global:** `P` pause, `R` restart, `M` mute, `H` help, `Esc` menu/back.
- **In-game:** follow the on-screen legend (each game has its own gesture/key controls).

## Run locally
Open `index.html` (or `nokia-hand-arcade (1).html`) in a browser. For camera access, prefer a local server:
```bash
python -m http.server 8000
```

## Privacy
Camera frames are processed locally in-browser for hand landmarks. No video is uploaded.

## License
MIT
