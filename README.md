# OpenRCT2 Style Manager

A comprehensive theme, multi-scheme track designer, and real-time aesthetic management plugin for [OpenRCT2](https://openrct2.io).

---

## 🌟 Credits & Acknowledgements

* **Author & Project:** Created by **[ReaLFoxy](https://github.com/ReaLFoxy)**.
* **AI Coding Assistance:** Developed with **Google Gemini 3.8 Flash (High)**.

---

## ⚙️ How It Works

**Style Manager** gives park builders unified control over ride color schemes, alternative track palettes, and live RGB Chroma effects from a three-tab FlexUI interface.

### Interface & Workflow

1. **Tab 1 — Themes & Custom Palette:**
   * **6 Curated Style Presets:**
     * **Cyber Neon:** Electric violet track with cyan rails and black supports.
     * **Classic Crimson:** Ruby red track with wine ties, white trim, and gold accents.
     * **Ocean Marine:** Deep navy track with bright aqua rails and crisp white supports.
     * **Forest Timber:** Forest green track with moss ties and dark timber supports.
     * **Sunset Sunrise:** Radiant dark orange track with sunny yellow rails and coral supports.
     * **Monochrome Stealth:** Matte black track with graphite rails and industrial grey supports.
   * **Custom Palette Designer:** 5 persistent Save/Load preset slots with OpenRCT2's full 32-color picker for Main (Track/Body), Sub (Rails/Trim), and Support (Pillars/Tertiary).
   * **Flexible Target Scope:** Apply to **Single Selected Ride** or **All Rides in Park**, with selective toggles for `Tracks`, `Vehicles`, `Stations`, and `Guests, Stalls & Staff`.
2. **Tab 2 — Alternative Track Schemes (Alt 1, Alt 2, Alt 3):**
   * **Automated Alt Scheme Generators:** One-click generation for **Inverted Accent**, **Darker Tones**, **Lighter Pastels**, and **Tri-Tone Complement**.
   * **Manual Alt Palette Designer:** Configure individual color palettes for **Alternative Scheme 1**, **Alternative Scheme 2**, and **Alternative Scheme 3**.
   * **Synchronization & Batch Apply:** Sync unused schemes with the main scheme or apply custom alt sets across a single ride or the whole park.
3. **Tab 3 — Real-Time Rainbow RGB Chroma FX:**
   * **Dual FX Modes:** **Smooth Breathing RGB** (32-step serpentine palette cycle) and **Classic Rainbow** (9-step spectrum cycle).
   * **Vehicle Animation Modes:**
     * **Per Car (Rainbow Cars):** Colors flow backward along each train dynamically across any train length (`1` to `N` cars).
     * **Per Train (Distinct Trains):** Each train cycles with a harmonized phase offset.
     * **All Same (Synchronized):** Synchronous train-wide color wave across the ride.
     * **Automatic In-Game Sync:** Updates OpenRCT2's `vehicleColourSettings` automatically to match the chosen mode.
   * **Multi-Target & Zero-Lag Engine:** Animates 12-slot track schemes, coaster/flat-ride vehicles, guest items, staff uniforms (Handyman, Mechanic, Security), and stall merchandise at **60 FPS** using direct in-memory `car.colours` updates, with `Slow (Chill Wave)`, `Normal (Classic Chroma)`, and `Fast (Hyper Gamer RGB)` speeds.

---

## 🚀 Features in v0.1.0-beta

* **Three-Tab Aesthetic Console:** Unified theme preset manager, Alternative Scheme 1–3 builder, and real-time 60 FPS RGB Chroma controller.
* **Custom Persistent Slots:** Save and load up to 5 custom Main/Sub/Support color palettes inside OpenRCT2 park/plugin storage.
* **Direct In-Memory Vehicle Updates:** Eliminates game action queue bottlenecks during live coaster animations.

---

## 📝 TODO

- [x] **Initial Beta Release (`v0.1.0-beta`)**
- [ ] **Preset Import/Export & Polish (`v1.0.0`)**
  - Finalize UI polish, add shareable theme export/import, and stabilize all multi-scheme sync workflows for v1.0.0.

---

## 📥 Installation

1. Download **`style-manager.js`** from [GitHub Releases](https://github.com/ReaLFoxy/openrct2-style-manager/releases). A repository copy is also available in [`dist/`](./dist/style-manager.js).
2. Move `style-manager.js` into your OpenRCT2 `plugin` folder:
   * **Windows:** `Documents\OpenRCT2\plugin\`
   * **macOS:** `~/Library/Application Support/OpenRCT2/plugin/`
   * **Linux:** `~/.config/OpenRCT2/plugin/`
3. Launch OpenRCT2 and open **Style Manager** from the top map menu dropdown.

---

## 🛠️ Development & Building from Source

### Prerequisites

* [OpenRCT2](https://openrct2.io) v0.4.0 or newer.
* [Node.js](https://nodejs.org/) (v18+) and `npm`.

### Build & Run

```powershell
# Clone the repository
git clone https://github.com/ReaLFoxy/openrct2-style-manager.git
cd openrct2-style-manager

# Install dependencies
npm install

# Build production bundle (outputs to dist/style-manager.js)
npm run build

# Build development bundle directly to your OpenRCT2 plugin folder
npm run build:dev

# Watch mode for active development
npm start
```

---

## 🔧 Troubleshooting

| Symptom | Suggested Action |
| --- | --- |
| Plugin does not appear in map menu | Confirm `style-manager.js` is inside the OpenRCT2 `plugin/` directory and reload your park or restart OpenRCT2. |
| Train cars all show one color in RGB mode | Check that **Per Car (Rainbow Cars)** is selected so `vehicleColourSettings` syncs per-car colors. |

---

## 📄 License

This project is licensed under the [MIT License](./LICENSE).  
Copyright (c) 2026 ReaLFoxy & Contributors.
