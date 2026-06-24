# Laocoön — Bronze and Time

A cinematic, scroll-driven WebGL landing page showcasing a semi-polished bronze horse sculpture.

## Features

- **3D WebGL Statue**: A glowing bronze statue rendered with custom Three.js lighting and PBR metallic materials.
- **Dynamic Camera Orbit**: A smooth, scroll-driven 360° camera flight around the sculpture.
- **Interactive Shader Background**: Liquid-bronze waves that shift colors from molten bronze (top) to sapphire blue (bottom) based on scroll progress.
- **Molten Forge Sparks**: Particle simulation representing rising sparks from the forge that react dynamically to scroll speed and mouse interaction.
- **Editorial Overlay**:
  - Typographic titles split into individual characters with stagger-delayed blur-up transitions.
  - Interactive grid line overlays, story progress dash indicators, and a floating coordinate grid.
  - Responsive, luxurious design themed with `Italiana` and `Outfit` fonts.
  - Double-ring custom cursor tracking.

## Technology Stack

- **HTML5 & CSS3**
- **JavaScript (ES Modules)**
- **Three.js** (r0.160 via unpkg CDN)
- **GLTFLoader**

## Development / Preview

Since this project consists of a single self-contained `index.html` file, you can preview it instantly by opening the file in your browser or running a simple local server:

```bash
# Preview using http-server or python
npx http-server -p 8080
```
