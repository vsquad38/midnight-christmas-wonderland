<div align="center">

![Midnight Christmas Wonderland 3D Banner](docs/images/wonderland-banner.svg)

# 🎄 Midnight Christmas Wonderland 3D

**A cozy, no-timer 3D nighttime Christmas exploration game built with Three.js & Web Audio API.**

[![Version](https://img.shields.io/badge/release-v1.0.0-e63946?style=for-the-badge)](RELEASE_NOTES.md)
[![Three.js](https://img.shields.io/badge/Three.js-r128-049ef4?style=for-the-badge)](https://threejs.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-2a9d8f?style=for-the-badge)](LICENSE)
[![Controls](https://img.shields.io/badge/Controls-Dual%20Joysticks%20%7C%20Gamepad%20%7C%20WASD-ffd97d?style=for-the-badge)](#controls)

</div>

---

## ✨ Overview

**Midnight Christmas Wonderland 3D** invites you to stroll at your own pace through a pitch-dark, snow-blanketed Christmas village and a seamless **4-room Holiday Mansion** illuminated by dramatic high-contrast Christmas lighting. Touch all **20 glowing presents** tucked indoors and outdoors to trigger a celebratory midnight fireworks show—all accompanied by five synthesized Christmas classics and procedural holiday ambience.

Zero build tools, zero external audio or texture files—just open `index.html` in any modern desktop or mobile browser and start exploring.

---

## 📸 Screenshots & World Preview

### 🏛️ Inside the 4-Room Holiday Mansion
Walk straight through the wreath-framed Grand Double Doorway from the snowy plaza into four seamlessly connected rooms: the **Grand Foyer**, **Fireplace Lounge** (with flickering hearth fire & crackling audio), **Santa's Toy Workshop**, and the **Banquet & Cocoa Hall**.

![Cozy Holiday Mansion Interior](docs/images/mansion-interior.svg)

### ❄️ Snowy Village, Dual Joysticks & Interactive Spots
Explore the moonlit village square under a shimmering Aurora Borealis, glide across the glowing **Frozen Skating Pond**, warm up at the **Hot Cocoa Stand** for a 20-second speed boost, or ring the bells at **Santa's Sleigh**.

![Midnight Village Gameplay & Dual Joystick HUD](docs/images/village-gameplay.svg)

---

## 🌟 Key Features

| Category | Highlights |
| :--- | :--- |
| **Dramatic Night Lighting** | Deep midnight darkness & cast moonlight shadows (`PCFSoftShadowMap`) contrasted with radiant additive light halos, flickering hearth firelight, warm frosted windows, crisscrossing fairy string lights, your handheld lantern, and a color-shifting Grand Tree glow. Toggle between **Dramatic Midnight** and **Bright Starlight** anytime. |
| **Indoor + Outdoor World** | Seamlessly transition between the snowy outdoor village (Grand Plaza Tree, pine forest, lampposts, snowmen, ice pond, cocoa stand, sleigh) and the 4-room wooden Holiday Mansion—with 3D snowfall automatically staying outdoors. |
| **20 Glowing Presents** | 8 hidden across the mansion's four rooms and 12 tucked around the village, pine grove, and frozen pond. Simply walk into any present to collect it with a 3D star burst and chime arpeggio. |
| **Dual Joysticks + Gamepad** | Dedicated **Move** (bottom-left) and **Look** (bottom-right) on-screen joysticks with touch & mouse drag support, canvas drag-to-look, full **WASD / Arrow** keyboard controls, and automatic **USB/Bluetooth Gamepad** support. |
| **Synthesized Holiday Audio** | Pure Web Audio API music box playing **5 Christmas songs** (*Jingle Bells*, *We Wish You a Merry Christmas*, *Silent Night*, *Deck the Halls*, *O Christmas Tree*) plus proximity-based **crackling fireplace** audio and surface-aware **snow, ice, and wood footsteps**. |
| **Interactive Holiday Spots** | **Frozen Skating Pond** (smooth low-friction ice glide), **Hot Cocoa Stand** (20-second speed boost), **Santa's Sleigh** (sleigh-bell cascade + sparkle burst), **Gift Sense** (golden guiding fireflies), and on-demand **3D Fireworks**. |

---

## 🕹️ Controls

| Action | On-Screen / Touch / Mouse | Keyboard | Physical Gamepad |
| :--- | :--- | :--- | :--- |
| **Move / Walk** | Left **MOVE** Joystick | `W` `A` `S` `D` or `↑` `↓` | Left Analog Stick |
| **Look / Turn** | Right **LOOK** Joystick or Drag Screen | `←` `→` or `Q` | Right Analog Stick |
| **Collect Present** | Walk into any glowing present | Walk into any present | Walk into any present |
| **Interact (Cocoa / Sleigh)** | Tap context prompt banner | `E` | `A` / Cross Button |
| **Gift Sense (Fireflies)** | Tap **✨ Gift Sense** button | `Space` | `X` / Square Button |
| **Launch Firework** | Tap **🎆 Firework** button | `F` | `Y` / Triangle Button |
| **Camera View** | Tap **👁️ 1st / 3rd Person** pill | — | — |
| **Music & Night Mode** | Top-right HUD pills (`🎶`, `🔊`, `🌙`) | — | — |

---

## 🚀 How to Play

### Play Locally
1. Clone or download this repository:
   ```bash
   git clone https://github.com/vsquad38/midnight-christmas-wonderland.git
   cd midnight-christmas-wonderland
   ```
2. Open `index.html` directly in Chrome, Safari, Edge, or Firefox—no server or build step required.

### Host on GitHub Pages
1. Go to **Settings → Pages** in this repository.
2. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, then click **Save**.
3. Your playable 3D game will be live at `https://vsquad38.github.io/midnight-christmas-wonderland/`.

---

## 📦 Releases

See [RELEASE_NOTES.md](RELEASE_NOTES.md) for full `v1.0.0` details.

---

## 📄 License

Released under the [MIT License](LICENSE).
