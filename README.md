# Halil Emre (`halilogia.github.io`)

> **Personal portfolio showcasing AI-powered developer tools, game engine agents, and 3D/TUI utilities.**

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg?style=flat-square)](LICENSE)
[![Live Site](https://img.shields.io/badge/Live-halilogia.github.io-c2410c?style=flat-square)](https://halilogia.github.io)
[![HTML5](https://img.shields.io/badge/HTML5-Single%20File-E34F26?style=flat-square&logo=html5&logoColor=white)](index.html)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero-brightgreen?style=flat-square)](index.html)

---

## Overview

A fast, zero-dependency, single-file static portfolio hosted on GitHub Pages at [halilogia.github.io](https://halilogia.github.io). Built with semantic HTML5 and modern CSS custom properties, supporting automatic light and dark themes (`prefers-color-scheme`) and responsive layouts for desktop and mobile.

## Featured Projects

- **[Godot AI Sidebar](https://github.com/halilogia/Godot-AI-Sidebar)** — In-editor AI agent for Godot 4 that reads the scene tree, edits scripts surgically with undo history, and inspects running games.
- **[Blender Copilot](https://github.com/halilogia/Blender-Copilot)** — Local AI agent inside Blender 5.2 for modeling, material/terrain generation, and single-step task undo.
- **[GravityGuard](https://github.com/halilogia/GravityGuard)** — Guardrail layer for coding agents that blocks leaked API keys, silenced tests, and silent error catching before files are written.
- **[GraviTUI](https://github.com/halilogia/GraviTUI)** — Zero-dependency Python terminal UI framework with 24-bit TrueColor, flicker-free diff rendering, software 3D rasterization, and particle effects.
- **[Glbify](https://github.com/halilogia/Glbify)** — Browser-based 3D model converter for previewing, converting, and DRACO-compressing FBX, OBJ, STL, and GLB assets.

## Screenshots

| Desktop (Light) | Desktop (Dark) | Mobile (Light) |
| :---: | :---: | :---: |
| ![Desktop Light](screenshots/desktop-light.png) | ![Desktop Dark](screenshots/desktop-dark.png) | ![Mobile Light](screenshots/mobile-light.png) |

## Tech Stack

- **Markup & Styling:** Semantic HTML5 + embedded CSS (CSS Grid, Flexbox, `prefers-color-scheme` light/dark tokens)
- **Assets:** Optimized `.webp` project previews and inline SVG icons
- **Hosting:** GitHub Pages (`halilogia/halilogia.github.io`)

## Local Preview

No build step or package manager is required. Clone the repository and open `index.html` in any browser, or serve it locally:

```bash
git clone https://github.com/halilogia/halilogia.github.io.git
cd halilogia.github.io

# Option 1: Open directly in your browser
# Option 2: Serve with Python's built-in HTTP server
python -m http.server 8000
```

## Project Structure

```text
.
├── index.html          # Complete portfolio page (markup, styles, responsive layout)
├── assets/             # WebP avatar and project card previews
└── screenshots/        # Desktop (light/dark) and mobile UI screenshots
```

## License

This project is licensed under the **GNU General Public License v3.0 (GPL-3.0)** — see [LICENSE](LICENSE) for details.
