# 🚲 Rickshaw Rage BD

> **Arriving is the only win condition.**  
> A fast-paced, single-file HTML5 Canvas 2D arcade game set on the chaotic, colorful streets of **Dhaka, Bangladesh**.

---

## ✨ Features

- **Dual Camera Modes**: Switch seamlessly between **Rider POV** (3D pseudo-perspective) and **Chase Cam** (`C`).
- **Authentic Dhaka Traffic**:
  - 🛺 **Realistic 3-Wheeler CNG** with mustard-yellow canvas canopy, protective rear grille, and Dhaka Metro plate.
  - 🚌 **Dhaka Local Buses** with roof luggage racks, backlit destination boards (`DHAKA LOCAL` / `MIRPUR - 10`), and tail lights.
  - 🚗 Cars, motorcycles, pedestrians, cows, and potholes.
- **Dynamic Weather**: Toggle **Monsoon Rain** (`T`) with raindrop streaks anytime during a ride.
- **Street Power-Ups**: Collect **Cha (চা)** for a Speed Boost, **Brass Bell** for a Shield, and **Bonus Fare** for extra Taka (`+৳১০০`).
- **Interactive Dhaka Route Map**: View your journey from **Sadarghat** to **Mirpur, Uttara, Dhanmondi, Gulshan**, and more (`V`).
- **Bangla In-Game HUD & Controls**: Clear Bangla status messages, glassmorphic HUD, live boost/shield badges, and clickable **Mute** (`🔊`) & **Pause** (`⏸`) buttons.
- **Zero Build Step**: Pure HTML5, CSS, and Canvas 2D in a single `index.html` file.

---

## 🎮 Controls

| Key / Action | Function |
| :--- | :--- |
| `A` / `D` or `←` / `→` | Steer Left / Right |
| `W` or `↑` | Pedal (Accelerate) |
| `S` or `↓` | Brake |
| `H` or `Shift` | Honk Horn |
| `C` | Switch Camera (Rider POV / Chase Cam) |
| `V` | Open / Close Dhaka Route Map |
| `T` | Toggle Monsoon Rain Weather |
| `P` or `Esc` | Pause / Resume |
| `R` | Quick Restart (when paused) |
| `M` | Mute / Unmute Sound |

> **Touch / Mouse**: Drag the road to steer, pull down to brake, or use the on-screen HUD buttons.

---

## 🚀 How to Run

### Option 1: Open Directly
Simply double-click `index.html` or run in PowerShell:
```powershell
start index.html
```

### Option 2: Local Server (Recommended)
Using Python:
```powershell
python -m http.server 8000
```
Then open `http://localhost:8000` in your browser.

---

## 🛠️ Tech Stack

- **HTML5 Canvas 2D** (Custom 3D pseudo-perspective projection + 2D chase renderer)
- **Vanilla JavaScript** (No frameworks or build tools required)
- **Web Audio API** (Synthesized horn, bell, and traffic sound effects)
