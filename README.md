<div align="center">

# ⚡ NEON DRIFT: INFINITE PURSUIT

<img src="https://img.shields.io/badge/Status-Live-6366f1?style=for-the-badge&logo=statuspage&logoColor=white"/>
<img src="https://img.shields.io/badge/Built%20With-Vanilla%20JS-f7df1e?style=for-the-badge&logo=javascript&logoColor=black"/>
<img src="https://img.shields.io/badge/Canvas-HTML5-e34f26?style=for-the-badge&logo=html5&logoColor=white"/>
<img src="https://img.shields.io/badge/License-MIT-a855f7?style=for-the-badge"/>

<br/>

> *"Dodge the barriers. Push the limit. Drift to infinity."*

<br/>

**A neon-drenched, high-octane endless runner built entirely with HTML5 Canvas & Vanilla JavaScript — no frameworks, no dependencies, pure adrenaline.**

[🕹️ **Play Now**](https://samaed-samee.github.io/NEON-DRIFT-INFINITE-PURSUIT/) &nbsp;•&nbsp; [⭐ Star This Repo](https://github.com/samaed-samee/neon-drift-infinite-pursuit) &nbsp;•&nbsp; [🐛 Report Bug](https://github.com/samaed-samee/neon-drift-infinite-pursuit/issues)

</div>

---

## 🎮 Gameplay Preview

```
  ┌──────────────────────────────────────────────────────────┐
  │  ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  │
  │  ░░  PULSE SCORE                                     ░░  │
  │  ░░  0 1 3 0 0  ←── Real-time neon score display    ░░  │
  │  ░░                                                  ░░  │
  │  ░░     ╔═══╗  ←── YOUR SHIP (rotates mid-air)      ░░  │
  │  ░░     ║ ◉ ║                                        ░░  │
  │  ░░     ╚═══╝                      ██  ██            ░░  │
  │  ░░════════════════════════════════════════════════  ░░  │
  └──────────────────────────────────────────────────────────┘
         Neon grid scrolls · Obstacles accelerate · JUMP TWICE
```

---

## ✨ Features

| Feature | Description |
|---|---|
| 🚀 **Double Jump** | Two-stage jump system — first jump & a mid-air boost with a stylish flip |
| 🌈 **Dynamic Neon Visuals** | Glowing obstacles, pulsing grid, and reactive color shifts |
| 🔥 **Particle System** | Burst effects on every jump and collision |
| 🏎️ **Speed Escalation** | Game progressively gets faster — survive as long as you can |
| 💾 **Persistent High Score** | Best score saved locally via `localStorage` |
| 📱 **Mobile Ready** | Full touch support — tap to jump on any device |
| 🎨 **Smooth Trail Effect** | Player leaves a glowing color trail that changes with jump state |
| 💥 **Game Over Explosion** | Dramatic red particle burst on collision |

---

## 🕹️ Controls

<div align="center">

| Platform | Action | Control |
|---|---|---|
| ⌨️ **Desktop** | Jump | `Space` or `↑ Arrow Up` |
| ⌨️ **Desktop** | Double Jump | Press **twice** in the air |
| 📱 **Mobile** | Jump | **Tap** the screen |
| 📱 **Mobile** | Double Jump | **Tap twice** in the air |

</div>

---

## 🚀 Getting Started

No build tools. No npm. No setup. Just open and play.

### Option 1 — Open Directly
```bash
# Clone the repo
git clone https://github.com/samaed-samee/neon-drift-infinite-pursuit.git

# Navigate into the folder
cd neon-drift-infinite-pursuit

# Open in your browser
start index.html         # Windows
open index.html          # macOS
xdg-open index.html      # Linux
```

### Option 2 — Live Server (Recommended for Dev)
```bash
# If you have VS Code, install the Live Server extension
# Then right-click index.html → "Open with Live Server"
```

### Option 3 — Host via GitHub Pages
1. Go to your repo **Settings** → **Pages**
2. Set source branch to `main` and folder to `/ (root)`
3. Visit `https://samaed-samee.github.io/NEON-DRIFT-INFINITE-PURSUIT/`

---

## 🏗️ Project Structure

```
neon-drift-infinite-pursuit/
│
└── index.html          # Everything lives here — self-contained single file
                        # ├─ HTML  :  Game container, HUD overlays
                        # ├─ CSS   :  Neon styling, animations, Tailwind CDN
                        # └─ JS    :  Canvas engine, physics, game loop
```

> The entire game is a **single, self-contained HTML file** — no dependencies to install, no bundler needed.

---

## 🧠 Technical Architecture

```
Game Loop (requestAnimationFrame)
├── update()
│   ├── Player Physics   (gravity, velocity, ground collision)
│   ├── Double Jump Logic (jumpCount tracking, rotation spin)
│   ├── Trail Recording  (last 12 positions)
│   ├── Obstacle Spawning & Cleanup
│   ├── AABB Collision Detection
│   └── Score & Speed Progression
│
└── draw()
    ├── Scrolling Grid Background
    ├── Glowing Ground Line
    ├── Player Trail (fading opacity)
    ├── Rotated Player (with neon core glow)
    ├── Obstacles (rounded, glowing)
    └── Particle System
```

### ⚙️ Game Constants

| Constant | Value | Effect |
|---|---|---|
| `GRAVITY` | `0.6` | Downward pull per frame |
| `JUMP_FORCE` | `-12` | Velocity on first jump |
| `DOUBLE_JUMP_FORCE` | `-10` | Slightly weaker mid-air boost |
| `GROUND_Y_OFFSET` | `100` | Distance from bottom of screen |
| Initial `gameSpeed` | `6` | Pixels obstacles move per frame |
| Speed increment | `+0.05` | Per obstacle cleared |

---

## 🎨 Visual Design System

| Element | Color | Hex |
|---|---|---|
| Player Glow (ground) | Indigo | `#6366f1` |
| Player Glow (double jump) | Purple | `#a855f7` |
| Obstacles | Neon Rose | `#f43f5e` |
| Background | Deep Navy | `#020617` |
| Ground Line | Indigo | `#6366f1` |
| Grid Lines | Indigo 10% | `rgba(99, 102, 241, 0.1)` |

---

## 📱 Responsiveness

- Canvas automatically resizes to **fill the full viewport** on any screen size
- Ground position recalculates dynamically on `window.resize`
- Touch events are handled with `{ passive: false }` to allow `preventDefault()` and prevent page scroll during gameplay
- Buttons are excluded from touch-jump logic so UI stays functional

---

## 🔮 Roadmap

- [ ] 🔊 Sound effects & background music
- [ ] 🏆 Online leaderboard integration
- [ ] 🌍 Multiple terrain themes (Cyber City, Lava World, Deep Space)
- [ ] 👾 Different obstacle types (moving, floating)
- [ ] 🎯 Combo multiplier system
- [ ] ⚡ Power-ups (shield, slow-motion)

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

1. **Fork** the repository
2. Create your feature branch: `git checkout -b feature/amazing-feature`
3. Commit your changes: `git commit -m 'Add some amazing feature'`
4. Push to the branch: `git push origin feature/amazing-feature`
5. Open a **Pull Request**

---

## 📄 License

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for more information.

---

## 👤 Author

<div align="center">

**Samaed Samee**

[![GitHub](https://img.shields.io/badge/GitHub-samaed--samee-6366f1?style=for-the-badge&logo=github&logoColor=white)](https://github.com/samaed-samee)

*Built with ❤️ and neon light*

</div>

---

<div align="center">

⭐ **If you enjoyed this game, give it a star!** ⭐

`Keep drifting. Keep surviving. Go infinite.`

</div>
