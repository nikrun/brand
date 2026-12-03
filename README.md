<p align="left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://nikrun.dev/brand/nikrun-lockup-dark-mono.svg">
    <img alt="Nikrun" src="https://nikrun.dev/brand/nikrun-lockup-light.svg" height="52">
  </picture>
</p>

# Nikrun Brand Assets

[![License: GPL-3.0-or-later](https://img.shields.io/badge/license-GPL--3.0--or--later-blue.svg)](./LICENSE)
[![Website: nikrun.dev](https://img.shields.io/badge/website-nikrun.dev-0b0e14)](https://nikrun.dev)

> **Official logos, icons, favicons, and social preview cards for the Nikrun ecosystem.**

[nikrun.dev](https://nikrun.dev) · [CLI](https://github.com/nikrun/cli) · [SDKs](https://github.com/nikrun/sdk) · [VS Code Extension](https://github.com/nikrun/vscode) · [GitHub Action](https://github.com/nikrun/github-setup) · [Website](https://github.com/nikrun/web) · [Examples](https://github.com/nikrun/examples)

---

**Nikrun Brand Assets** serves as the canonical Single Source of Truth for **Nikrun** vector marks, horizontal wordmark lockups, multi-resolution application icons, favicons, the `nikrun-icons` icon font, and OpenGraph / GitHub social preview cards.

It is consumed as a Git submodule (`brand/`) across [`nikrun/cli`](https://github.com/nikrun/cli) (embedding `ico/nikrun.ico` into `nik.exe`), [`nikrun/vscode`](https://github.com/nikrun/vscode) (Marketplace icon, file icons & `font/nikrun-icons.woff`), and [`nikrun/web`](https://github.com/nikrun/web) (hosted at `https://nikrun.dev/brand/*`).

---

## Overview

- **`svg/` — Canonical Vector Masters:**
  - `nikrun-icon-light.svg` — Pure negative-space emblem (`#111111`) for light surfaces.
  - `nikrun-icon-dark-mono.svg` — Dark-surface emblem (`#0b0e14` interior with `#f1f5f9` contour & highlights).
  - `nikrun-favicon.svg` & `favicon.svg` — Tight-cropped small-viewport vector mark (`16×16`–`32×32`) and adaptive `prefers-color-scheme` browser favicon.
  - `nikrun-lockup-light.svg` & `nikrun-lockup-dark-mono.svg` — Horizontal lockups with outlined **Nikrun** wordmark (`Cascadia Code Bold`, OFL-1.1).
  - `nikrun-icon-dark-color.svg` & `nikrun-lockup-dark-color.svg` — Optional accent-color variants.
- **`ico/` — Application & Browser Icon:**
  - `nikrun.ico` — Multi-resolution icon (`16`, `24`, `32`, `48`, `256 px` 32-bit PNG frames) for Windows executables and browser favicons.
- **`font/` — Icon Font:**
  - `nikrun-icons.woff` — Single-glyph WOFF 1.0 icon font (family `nikrun-icons`, glyph at `U+E001`) compiled from `nikrun-icon-light.svg` for VS Code `contributes.icons`.
- **`png/` — Deterministic Raster Exports & Social Cards:**
  - `nikrun-icon-256.png` (`256×256` transparent PNG for VS Code Marketplace), `apple-touch-icon-180.png` (`180×180`), and `nikrun-avatar-512.png` (`512×512` GitHub organization avatar).
  - `nikrun-lockup-light.png` & `nikrun-lockup-dark-mono.png` — `2×` Retina lockups for surfaces restricting external SVGs (such as VS Code Marketplace).
  - `og-image-1200x630.png` — Website OpenGraph social preview card (`1200×630`).
  - `github-social-{nikrun,cli,sdk,vscode,web,brand,build-lib}.png` — GitHub repository Social Preview cards (`1280×640`).

---

## Quick Start

Regenerate all derived `.ico`, `.png`, and `.woff` assets deterministically from the canonical `svg/` masters (the icon font step needs [Node.js](https://nodejs.org) on `PATH`):

```powershell
.\scripts\generate.ps1
```

To regenerate only the icon font:

```powershell
node scripts/generate-icon-font.js
```

---

## Repository Structure

```text
brand/
├── font/
│   └── nikrun-icons.woff          # Single-glyph U+E001 icon font for VS Code contributes.icons
├── ico/
│   └── nikrun.ico                 # Multi-frame 16/24/32/48/256 px Windows & favicon icon
├── png/                           # Generated icons, 2x lockups, OpenGraph & GitHub social cards
├── scripts/
│   ├── generate-icon-font.js      # SVG -> TrueType -> WOFF 1.0 icon font generator (Node.js)
│   └── generate.ps1               # Deterministic SVG -> ICO/PNG/Social Card/WOFF generator
└── svg/                           # Canonical hand-tuned vector master files
```

---

## License

Copyright (c) 2026 The Nikrun Contributors.

Licensed under the **GNU General Public License v3.0 or later** (`GPL-3.0-or-later`) — see [LICENSE](./LICENSE).
