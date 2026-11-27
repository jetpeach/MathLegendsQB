# 🏈 Gridiron Legends QB: Math Edition

**Gridiron Legends QB: Math Edition** is a single-file, browser-based top-down American football game that combines real-time quarterback gameplay, custom play design, and selectable **1st–9th grade** math challenges. Pick any team (or build your own franchise), choose a math grade level before kickoff, call plays from a full playbook, and answer pre-snap **Math Huddle** questions to supercharge your offense with Turbo Boosts and On-Fire streaks.

---

## ✨ Features

### 🏟️ Authentic Top-Down Football Gameplay
- **11-on-11 Animated Players:** Every player is rendered on an HTML5 Canvas with team-colored helmets, facemasks, shoulder pads, stripes, legible jersey numbers, animated stride cycles, and a live indicator ring beneath the player you control.
- **Full Quarterback Control:** Drop back in the pocket, scramble past the line of scrimmage, throw bullet passes or high lobs to any eligible receiver, hand off to your running back, or dive/juke for extra yardage.
- **Complete Game Flow:** Four-quarter games with a TV-style broadcast scoreboard HUD, downs and distance, 4th-down Punts and Field Goals, Post-Touchdown Extra Points or 2-Point Conversions, an interactive **Kick Meter**, quick opponent drive summaries, and a final Box Score.
- **Synthesized Stadium Audio:** Built-in Web Audio API sound effects (snaps, throws, kicks, crowd cheers, whistles, and math chimes) with a quick mute toggle.
- **Desktop & Touch Support:** Full keyboard/mouse controls plus an on-screen virtual joystick and tap controls for touch devices.

### 🎨 Team Selection & Custom Franchise Creator
- **12 Pro-Style Franchises:** Pick your team and opponent (or roll a random matchup).
- **Custom Team Builder:** Design your own team's city, mascot, abbreviation, QB jersey number (`1`–`19`), and helmet, jersey, trim, and pants colors with a live uniform preview.
- **Smart Uniform Contrast:** Opponent jerseys automatically switch to contrasting away uniforms when team colors clash.

### 📋 Full Playbook & Chalkboard Play Designer
- **Pass Plays:** Spread the field and target any of your 4 receivers.
- **Run Plays:** Crisp handoffs to your RB with dynamic offensive line blocking.
- **QB Plays:** Includes **QB Sneak** (with an aggressive O-line wedge surge), **QB Bootleg Right**, **QB Draw**, and **QB Option Scramble**.
- **Make A Play (Interactive Chalkboard):** Create and save your own custom plays to the playbook. Assign quick preset routes (*Streak, Slant, Out, Dig/In, Post, Corner, Curl, Drag, Wheel, Flat,* or *Block*) or draw multi-point custom routes directly onto the field.

### 🧮 Selectable 1st–9th Grade Math System
Choose a grade level before each game to power the pre-snap **Math Huddle**:
- **Correct Answer — Play Turbo Boost:** Grants faster player speed, stronger O-line blocking and QB sneak push, sharper passes, wider receiver catch radius, and a wider green sweet spot on the Kick Meter.
- **3+ Streak — On Fire Mode:** Unlocks a glowing fiery aura, speed trails, and an upgraded Mega Turbo Boost.
- **Missed Answer — Defense Blitz Alert:** Displays the correct answer with a concise explanation so you can learn on the fly, then lets you hike anyway against an aggressive defensive blitz.
- **Post-Game Math Report Card:** Tracks Grade Level, Questions Correct/Total, Accuracy Percentage, and Best Streak alongside your passing, rushing, and touchdown stats.

#### Included Grade-Level Topics

| Grade | Curriculum Topics |
| :--- | :--- |
| **1st Grade** | Addition & subtraction within 20, missing addends, adding/subtracting tens, number sense |
| **2nd Grade** | 2-digit addition & subtraction, skip counting, equal groups, coin values |
| **3rd Grade** | Multiplication (up to $12 \times 12$), division facts, 3-digit addition & subtraction, perimeter, unit fractions |
| **4th Grade** | Multi-digit multiplication & division, like-denominator fractions, equivalent fractions, rectangle area, factors |
| **5th Grade** | Order of operations (PEMDAS), decimals, unlike-denominator fractions, prism volume, powers of 10 |
| **6th Grade** | Ratios & unit rates, percentages, signed integers, 1-step equations, exponents, triangle area |
| **7th Grade** | 2-step equations, proportions, percent decrease, signed operations, circle area & circumference, probability |
| **8th Grade** | Multi-step equations, slope of a line, Pythagorean theorem, exponent rules, square & cube roots, scientific notation |
| **9th Grade (Algebra I)** | Factorable quadratic equations, evaluating functions $f(x)$, systems of equations, linear intercepts, binomial expansion, simplifying radicals |

---

## 🎮 Controls

### On the Field
| Action | Keyboard / Mouse | Touch / Mobile |
| :--- | :--- | :--- |
| **Snap Ball ("Hike!")** | `Space` | Tap **HIKE!** button |
| **Move Player (QB / Carrier)** | `W` `A` `S` `D` or `Arrow Keys` | On-screen virtual joystick |
| **Throw Bullet Pass** | Tap `1`, `2`, `3`, or `4` (or click receiver) | Tap receiver or quick-throw button |
| **Throw High Lob Pass** | Hold `1`, `2`, `3`, or `4` briefly (>180 ms) | Tap deep receiver |
| **Dive / Juke (While Running)** | `Space` | Tap **DIVE** button |
| **Lock Kick Meter (FG / PAT)** | `Space` or `Enter` | Tap **KICK NOW!** button |

### In the Math Huddle
| Action | Keyboard | Mouse / Touch |
| :--- | :--- | :--- |
| **Select Answer** | `1`, `2`, `3`, or `4` | Click / tap answer card |
| **Continue After Missed Question** | `Space` or `Enter` | Click / tap **HIKE ANYWAY** |

---

## 🚀 Getting Started

Because the entire game lives in a single HTML file, there is **no build step or package installation required**.

### Run Locally
1. Clone or download this repository:
   ```bash
   git clone https://github.com/your-username/gridiron-legends-qb.git
   cd gridiron-legends-qb
   ```
2. Open `gridiron_legends_qb.html` directly in any modern web browser (Chrome, Firefox, Edge, or Safari).

### Optional: Serve via Local Web Server
If you prefer running it over `localhost`:
```bash
python3 -m http.server 8000
```
Then visit `http://localhost:8000/gridiron_legends_qb.html`.

### Deploy with GitHub Pages
1. Push the repository to GitHub.
2. Rename `gridiron_legends_qb.html` to `index.html` (optional, for a clean root URL).
3. Go to **Settings > Pages**, select your main branch, and save. Your game will be live in moments.

---

## 📁 Project Structure

```text
.
├── gridiron_legends_qb.html   # Complete self-contained game (HTML, CSS, Canvas Engine, Math Engine, Audio)
└── README.md                  # Project documentation
```

---

## 🛠️ Tech Stack
- **HTML5 Canvas** — Real-time 2D field rendering, player animations, ball physics, and interactive chalkboard play drawing
- **Vanilla JavaScript (ES6+)** — Game loop, football AI, procedural 1st–9th grade math generator, and input handling
- **CSS / Tailwind Utility Styling** — Responsive broadcast HUD, modals, and grade/team selectors
- **Web Audio API** — Procedural stadium and feedback sound synthesis (no external audio assets required)

---

## 🤝 Contributing

Contributions, new plays, extra teams, and additional grade-level math question templates are welcome!
1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/new-plays`).
3. Commit your changes (`git commit -m "Add new trick plays"`).
4. Push to your branch (`git push origin feature/new-plays`) and open a Pull Request.

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).