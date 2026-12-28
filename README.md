# Particle Rose Bouquet

An interactive, procedural 3D particle bouquet of **36 red roses** rendered in real time with WebGL, Three.js, React Three Fiber, and custom GLSL shaders. Built entirely from **~460,000 smooth round particles**—with zero meshes, textures, images, or text overlays—in a cinematic portrait **1080 × 1920 (9:16)** stage with built-in frame-exact MP4 video export.

---

## Highlights

- **Procedural Parametric Roses** — 36 roses arranged across concentric dome rings (`1 + 6 + 11 + 13` = 31 blooming roses, plus 5 tucked-in buds). Each rose consists of **22 phyllotaxis-arranged petals** (golden angle), 5 sepals, and a hip.
- **GPU-Evaluated Blooming** — Each particle stores only its petal identity and surface coordinates `(u, v)`. The vertex shader reconstructs the exact petal geometry every frame so blooming and wind animate entire petals coherently without scattering.
- **Staged 30-Second Choreography** — Driven by GSAP: buds gather from the center outward, stems and leaves unfold, outer petals open before inner ones with curling rims (25 full-bloom, 6 half-open, 5 buds), and a slow cinematic camera orbit continues indefinitely after 30 s.
- **Physically Inspired Shading & Post-Processing** — Surface normals are derived analytically via finite differences in the vertex shader for key/fill lighting and rim highlights across a burgundy-to-scarlet palette, finished with mipmap Bloom and Vignette post-processing.
- **Organic Wind Simulation** — Layered sine waves with periodic gusts give every rose, leaf, and stem independent sway and flutter phases.
- **Frame-Exact MP4 Export** — Renders offline frame-by-frame directly to `1080 × 1920` H.264 MP4 via WebCodecs and `mp4-muxer` (with an automatic real-time `MediaRecorder` fallback).

---

## Quick Start

### Option 1: Zero Install (Standalone HTML)
Double-click [`rose-bouquet-standalone.html`](./rose-bouquet-standalone.html) to open it directly in a modern Chromium browser (Chrome or Edge).

### Option 2: Run Locally with Vite
```bash
git clone https://github.com/ganeshkaity/rose-bouquet.git
cd rose-bouquet
npm install
npm run dev
```
Open the local URL printed by Vite in your browser.

> **Tip:** To both install dependencies and launch with the browser automatically, run `npm start`.

---

## Controls & URL Options

The viewport is intentionally clean with no on-screen UI. All controls are available via keyboard:

| Key | Action |
| --- | --- |
| `E` | Export **1080 × 1920 MP4** (30 fps, 30 s) — a thin crimson bar at the bottom tracks progress |
| `Shift + E` | Export **1080 × 1920 MP4** at **60 fps** |
| `R` | Restart the 30-second animation |
| `Space` | Pause / resume |
| `F` | Toggle fullscreen |

### Query Parameters

| Parameter | Example | Description |
| --- | --- | --- |
| `t` | `?t=21` | Freeze the animation at a specific timestamp (seconds) |
| `q` | `?q=0.5` | Scale particle density (`1` = full density, `0.5` = half for lower-end GPUs) |
| `xfps` | `?xfps=60` | Override export frame rate when pressing `E` |
| `m`, `az`, `el`, `ty` | `?m=0.8&az=0&el=10&ty=1.5` | Manual camera distance multiplier, azimuth, elevation, and target height override (enabled when `m` is set) |

---

## Build Commands

| Script | Command | Output |
| --- | --- | --- |
| Development | `npm run dev` | Local HMR dev server |
| Production build | `npm run build` | Standard Vite bundle in `dist/` |
| Single-file build | `npm run build:single` | Self-contained HTML bundle in `dist-single/` |
| Preview | `npm run preview` | Serve the production build locally |

---

## Architecture

The entire bouquet renders in just **three `THREE.Points` draw calls** (roses, foliage, and floating dust).

```text
rose-bouquet/
├── index.html                      # Entry HTML (portrait canvas mount)
├── rose-bouquet-standalone.html    # Pre-built single-file HTML bundle
├── vite.config.js                  # Vite + optional single-file plugin config
├── package.json
└── src/
    ├── main.jsx                    # React root mount
    ├── App.jsx                     # 9:16 stage sizing, keyboard shortcuts, export trigger
    ├── Scene.jsx                   # Backdrop shader, timeline sync, post-processing, export loop
    ├── styles.css                  # Full-viewport stage & export progress bar styling
    ├── timeline.js                 # GSAP 30 s master story, wind/dust ramps, camera keyframes
    ├── exporter.js                 # WebCodecs H.264 -> MP4 exporter (MediaRecorder fallback)
    ├── bouquet/
    │   ├── layout.js               # Dome geometry, 36 rose specs, 47 leaves, cubic-bezier stem paths
    │   └── particles.js            # Deterministic typed-array buffer generation (~460k particles)
    ├── components/
    │   ├── Bouquet.jsx             # Three.js Points draw calls (foliage, roses, additive dust)
    │   └── CameraRig.jsx           # Responsive bounding-box framing & post-30 s slow orbit
    └── shaders/
        └── bouquetShaders.js       # Parametric petal reconstruction, bloom, wind, lighting, dots
```

### Timeline Breakdown

| Window | Sequence |
| --- | --- |
| `0 – 11 s` | Initial buds gather; stems grow downward and leaves unfold as the camera pulls inward |
| `11 – 17 s` | Remaining outer roses assemble and the bouquet dome expands into shape |
| `17 – 25 s` | Staged blooming from center outward; outer petals unfurl before inner spirals |
| `25 – 30 s` | Full bouquet sways in stronger gusts as the camera completes its reveal sweep |
| `> 30 s` | Ambient breeze and gentle orbital camera motion loop continuously |

### Particle Composition (`q=1`)

- **Roses:** 36 × 10,200 ≈ **367,200** particles (22 petals, 5 sepals, and hip per rose)
- **Foliage:** 47 leaves (40 dome + 7 collar), 36 stems (700 particles each), and 144 thorns
- **Ambient Dust:** **1,800** additive floating motes

---

## Tech Stack

- **Rendering:** [Three.js](https://threejs.org/) (`0.169`), [React Three Fiber](https://docs.pmnd.rs/react-three-fiber/), [@react-three/postprocessing](https://github.com/pmndrs/react-postprocessing) (`Bloom`, `Vignette`)
- **Animation:** [GSAP](https://gsap.com/) (`3.15`)
- **Video Export:** WebCodecs `VideoEncoder` + [mp4-muxer](https://github.com/Vanilagy/mp4-muxer) (`MediaRecorder` fallback)
- **UI & Tooling:** [React](https://react.dev/) (`18.3`), [Vite](https://vitejs.dev/) (`5.4`), `vite-plugin-singlefile`

---

## License

This project is licensed under the **ISC License** (see `package.json`).
