# 🐍 Neuro Snake: Chaos Protocol

A cyberpunk-themed Snake game built with vanilla HTML/CSS/JavaScript, packaged for Android using Capacitor.

---

## 🎮 Gameplay

Control a glowing neon snake on a dark grid. Eat pink food squares to grow and score points. Avoid hitting walls or your own body. You have **3 lives** — crash once and respawn, crash three times and it's game over.

Speed increases with every food eaten, making the game progressively harder. Chain quick eats for **combo multipliers** (×2, ×3, ×4...).

---

## 🌈 Difficulty Modes

| Mode   | Start Speed | Ramp    | Max Speed | Power-up Rate |
|--------|-------------|---------|-----------|---------------|
| EASY   | Slow        | Minimal | Low       | High          |
| NORMAL | Medium      | Moderate| Medium    | Medium        |
| HARD   | Fast        | Steep   | High      | Low           |
| CHAOS  | Fast        | Fast    | High      | Very High + random events |

Best scores are saved **per difficulty** on your device.

---

## ⚡ Power-Ups

| Icon | Name        | Color  | Effect |
|------|-------------|--------|--------|
| `!`  | Speed Boost | Orange | Increases speed for 8 seconds |
| `S`  | Slow Down   | Yellow | Reduces speed for 6 seconds |
| `O`  | Ghost Mode  | Purple | Walls become passable for 6 seconds (wrap-around) |
| `<`  | Reverse     | Pink   | Instantly reverses snake direction |
| `+`  | Split       | Green  | Splits snake into two — control with Arrow Keys + WASD |
| `*`  | Shrink      | Cyan   | Cuts snake body length in half |
| `X`  | CHAOS!      | Pink   | Speed + Reverse + Split + Ghost all at once |

---

## 🕹️ Controls

| Input           | Action              |
|-----------------|---------------------|
| Arrow Keys      | Move Snake 1        |
| W A S D         | Move Snake 2 (split)|
| On-screen D-Pad | Touch controls      |
| Swipe on arena  | Touch swipe         |
| Space / Escape  | Pause / Resume      |

---

## 🏗️ Tech Stack

- **Frontend:** Vanilla HTML5, CSS3, Canvas API (no frameworks)
- **Mobile:** [Capacitor](https://capacitorjs.com/) v8 for Android packaging
- **Storage:** `localStorage` for high scores and session tracking

---

## 📁 Project Structure

```
snake/
├── www/
│   └── index.html       # Full game (single-file, self-contained)
├── android/             # Capacitor Android project
├── capacitor.config.json
├── package.json
└── README.md
```

---

## 🚀 Running Locally

Open `www/index.html` directly in any modern browser — no server needed.

```bash
# Or serve it locally
npx serve www
```

## 📱 Building for Android

```bash
npm install
npx cap sync android
npx cap open android   # Opens in Android Studio
```

---

## ✨ Features

- 📱 Fully responsive — works on mobile, tablet, and desktop
- 🎨 Cyberpunk CRT aesthetic with neon glow effects
- 💥 Particle explosion effects on food/power-up collection
- 🔀 Split-snake mechanic with dual D-pad support
- 👻 Ghost mode with wrap-around wall traversal
- 🏆 Per-difficulty high score persistence
- ⏸️ Pause/resume with overlay
- 📊 Combo scoring system

---

*Built with ❤️ and neon lights*
