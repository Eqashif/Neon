<div align="center">

# NEON DODGE 3D
### Abyssal Silksong Edition

**Dodge the void. Parry the impossible. Break the dreadnought.**

A neon-soaked 3D arcade starfighter game featuring precision combat, high-speed survival, escalating sectors, and multi-phase boss encounters.

[**▶ PLAY THE GAME**](#-play) · [Controls](#-controls) · [Features](#-gameplay) · [Setup](#-run-locally)

</div>

---

## Game Overview

Fly through a hostile neon dimension in **NEON DODGE 3D**. Survive increasingly dangerous sectors, collect shards, build Silk Spool through combat, and take down colossal enemies with timing-based defensive and offensive abilities.

The game combines arcade dodging with precision mechanics: perfect parries, mid-air pogo-vaults, phase dashes, weapon arts, and stagger windows. Every run is a chance to push your score, improve your combat rhythm, and earn credits for upgrades.

## Gameplay

- **3D Starfighter Action** — chase-camera flight through a neon sci-fi arena.
- **Precision Parry** — reflect incoming projectiles and build stagger with a well-timed parry.
- **Pogo-Vault** — strike while airborne to bounce and refresh your dash.
- **Silk Spool** — earn combat energy through fighting and parrying.
- **Needle Lance** — pierce armor and stagger dangerous targets.
- **Stasis Nova** — clear dense projectile curtains.
- **Phase Dash** — evade threats with a quick dimensional shift.
- **Overdrive** — unleash a temporary triple-cannon power surge.
- **Multi-Phase Bosses** — learn telegraphs, fill the stagger meter, and punish break windows.
- **Progression & Hangar** — earn credits, unlock starfighter options, and invest in permanent tech.
- **Multiple Run Styles** — Standard, Hyperdrift, Zen Cruise, and optional Steel Soul challenge.
- **Run Records** — track high score, sectors, kills, shards, parries, and combo performance.

## Controls

| Action | Keyboard | Mouse / Touch |
|---|---|---|
| Steer | `A` / `D` | — |
| Jump / Double Jump | `Space` / `W` | On-screen Jump |
| Air Pogo-Vault | `S` (in air) | On-screen Pogo |
| Fire | `F` | Left-click / Fire button |
| Perfect Parry | `X` | Right-click / Parry button |
| Bind / Heal | `H` | — |
| Needle Lance | `1` | — |
| Stasis Nova | `2` | — |
| Phase Dash | `Shift` | On-screen Dash |
| Overdrive | `E` | On-screen Overdrive |
| Auto-Fire Toggle | `R` | — |
| Camera Toggle | `C` | — |
| Pause | `P` | Pause button |

> Tip: Watch enemy telegraphs. A well-timed parry can turn defense into a stagger opportunity, while pogo-vaulting and phase dashing help you stay mobile.

## Play

### Run locally
1. Download or clone this repository.
2. Open `index.html` in a modern browser.
3. Keep an internet connection available so the Three.js CDN dependency can load.

For a local web server (recommended):
```bash
python -m http.server 8000
```
Then visit **http://localhost:8000**.

### Publish with GitHub Pages
1. Push the repository to GitHub.
2. Open **Settings → Pages** in the repository.
3. Select **Deploy from a branch**.
4. Choose your default branch and the `/ (root)` folder.
5. Save, then open the Pages URL shown by GitHub.

## Tech

- HTML5
- CSS3
- Vanilla JavaScript
- [Three.js](https://threejs.org/) — 3D rendering (loaded from CDN)

## Repository

```text
neon-dodge-3d/
├── index.html       # Complete game: UI, styles, game logic, and 3D scene
└── README.md        # Game overview, controls, and setup guide
```

The current build is intentionally self-contained in one HTML file, making it simple to host as a static site.

## Notes

- Best experienced in a modern desktop browser with hardware-accelerated WebGL.
- The game loads Three.js from a CDN, so first launch requires internet access.
- If the 3D scene does not appear, check browser WebGL support and network access to the CDN.

## Credits

Created as **NEON DODGE 3D — Abyssal Silksong Edition**.

This project references the name “Silksong” as part of its edition/theme title; it is not an official Hollow Knight: Silksong product. Any third-party trademarks and libraries remain the property of their respective owners.

---

<div align="center">

**ENTER THE ABYSS · SURVIVE THE NEON · CLAIM THE CREST**

</div>
