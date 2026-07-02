# ⚔️ Elden Ring — Immersive Parallax Showcase

An immersive, high-performance dark fantasy landing page that utilizes modern CSS layouts and custom multi-layer JavaScript scroll mechanics. The project features asset alignment engines to eliminate overlapping, image clarity controls, and contextual thematic glows.

---

## 🌟 Key Features

* **Perfect Image Clarity:** Absolutely zero layout image stretching or pixel compression. Background assets (`background.jpg` and your section backdrops) are preserved perfectly at their native 1:1 original sizes.
* **Flawless Grid Architecture:** Replaced messy, overlapping absolute-positioned images with a stable, fully responsive **CSS Grid layout Matrix**. Text blocks and visual showcases sit in dedicated slots that never clash on resize.
* **Luminous Typography Positioning:** The landing title (**ELDEN RING**) and the grand finale header (**become the elden lord**) feature pure, clean white color grading with an intense volumetric golden text shadow. Content layers are offset vertically upward to guarantee the central background symbol remains beautifully visible.
* **Contextual Interactive Glows:** Clicking or hovering over any chronicle box activates a state-machine selector that shifts the viewport brightness, changes typography tones, and triggers an intense matching chromatic blur boundary (Gold, Amber, Blue, Grey, Crimson) unique to that section.

---

## 📂 Repository Structure & Asset Mapping

For the parallax path engine to execute seamlessly, your files must be arranged exactly like this:

```text
ELDEN-RING-PARALLAX/
├── images/
│   ├── 1.png             # Section 1 Backdrop (Malenia Ambient)
│   ├── 1c.jpg            # Section 1 Foreground Graphic
│   ├── 2.png             # Section 2 Backdrop (Leyndell Ambient)
│   ├── 2c.jpg            # Section 2 Foreground Graphic
│   ├── 3.png             # Section 3 Backdrop (Raya Lucaria Ambient)
│   ├── 3c.jpg            # Section 3 Foreground Graphic
│   ├── 4.jpg             # Section 4 Backdrop (Farum Azula Ambient - Maximized)
│   ├── 4c.jpg            # Section 4 Foreground Graphic (Untouched Raw Dimensions)
│   ├── 5.png             # Section 5 Backdrop (Shadow Realm Ambient)
│   ├── 5c.jpg            # Section 5 Foreground Graphic
│   └── background.jpg    # Header & Footer Core Elden Ring Symbol Backdrop
└── index.html            # Main Self-Contained Source File
