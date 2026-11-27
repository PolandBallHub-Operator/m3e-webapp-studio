<div align="center">

# 🧉 Matech Expressive Studio

**Where UI design tool meets App build tools — for the Open Web.**  
**Design Material 3 Expressive UIs visually, wire up Activity navigation, blocks & real JavaScript, and export zero-build single-file HTML.**

[![License](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](#license)
[![Powered by Matecha](https://img.shields.io/badge/Powered%20by-Matecha%203.7.0-6750A4.svg)](https://github.com/PolandBallHub-Operator/mateui-expressive/)
[![Design](https://img.shields.io/badge/Material%203-Expressive-E8DEF8.svg?labelColor=6750A4)](#powered-by-matecha-expressive-web)
[![Dependencies](https://img.shields.io/badge/Runtime%20Dependencies-0-brightgreen.svg)](#why-matech-expressive-studio)
[![Build Step](https://img.shields.io/badge/Build%20Step-None-orange.svg)](#quick-start)
[![FOSS](https://img.shields.io/badge/100%25-Free%20%26%20Open%20Source-ff69b4.svg)](#license)

[🚀 Live Demo](https://polandballhub-operator.github.io/m3e-webapp-studio/) · [📖 日本語 README](./README_JA.md) · [🧉 Matecha UI Library](https://github.com/PolandBallHub-Operator/mateui-expressive/) · [🐛 Report Bug](#)

<!-- Replace with your studio screenshot or GIF -->
<!-- ![Matech Expressive Studio Demo](./docs/hero-demo.gif) -->

</div>

---

## 💡 Stop Translating Mockups Into Code.

Every web project hits the same wall:
1. Designers draw static pictures in design tools.
2. Developers manually rewrite every pixel into HTML/CSS.
3. Visual/no-code builders trap you the moment you need real JavaScript or custom architecture.

**Matech Expressive Studio breaks that wall.**  
Built on top of [**Matecha Expressive Web (v3.7.0)**](https://github.com/PolandBallHub-Operator/mateui-expressive/) — a from-scratch, dependency-free, `@material/web`-compatible Web Components library — it lets you build real, tactile Material 3 Expressive web apps directly in your browser and export clean, production-ready HTML with **zero build tools and zero vendor lock-in**.

---

## ✨ Why Developers & Designers Love It

| Feature | Static Design Tools | Closed No-Code Tools | 🧉 Matech Expressive Studio |
| :--- | :---: | :---: | :---: |
| **Visual Drag & Drop UI** | ✅ | ✅ | ✅ **40+ M3 Expressive Components** |
| **Live Interactive Preview** | ⚠️ Click-through only | ✅ | ✅ **Instant `Run` Mode (Variables, Logic, JS)** |
| **Android-style `Activity` & Back Stack** | ❌ | ❌ | ✅ **Built-in Transitions & Auto Split View** |
| **Visual Block Logic (`Materatch`)** | ❌ | ⚠️ Limited | ✅ **Variables, Conditionals, Loops, Dialogs, Events** |
| **Write Real JavaScript & Custom HTML** | ❌ | ❌ Locked in | ✅ **Inline JS + WebView Bridge + Export Hook** |
| **Clean HTML Export (Zero Build)** | ❌ Handoff only | ❌ Proprietary | ✅ **Single-file Web Components HTML** |
| **Price & Privacy** | Paid / Cloud | Paid / Cloud | ✅ **100% Free FOSS · Local IndexedDB** |

---

## 🔥 Core Highlights

### 1. Unified `Design` · `Run` · `Code` Workspace
Switch between editing, live execution, and generated HTML with a single click. Every component you drop onto the canvas maps directly to real Material Web Components (`<md-filled-button>`, `<md-navigation-bar>`, `<md-bottom-sheet>`, `<md-pull-to-refresh>`, etc.) with a live **Component Tree**, **Undo/Redo**, **Alignment Toolbar**, and **Dynamic HCT Seed Color & Dark Mode** preview.

### 2. Android-style `Activity` Architecture & Automatic Split View on the Web
Organize multi-screen web apps cleanly with `MainActivity`, `DetailActivity`, and beyond:
- **Built-in Back Stack & Transitions**: Slide, fade, slide-up, and scale animations out of the box.
- **Responsive Split View**: Check one toggle to pair a master list (left pane) with a detail view (right pane) — automatically switching to dual-pane on screens `≥ 600px` and single-pane navigation on mobile.
- **8 Device Presets + Rotation**: Preview instantly across Phone, Pixel, Small, Foldable, Tablet (Portrait/Landscape), Wear, and TV.

### 3. No-Code Speed × Pro-Code Freedom
Most M3 design tools stop at visuals. Matech Expressive Studio gives you three seamless layers of logic:
1. **1-Click Actions**: Navigate Activities, open overlays (Dialog / Bottom Sheet / Drawer / Top Popup / Snackbar), toggle dark mode, or trigger toasts.
2. **Materatch (Block Programming)**: Visually wire variables, `{@componentId}` input bindings, `if/else`, loops, timers, prompt dialogs, and custom event messages.
3. **Pro-Code Escape Hatches**:
   - Run custom JavaScript directly on clicks or inside Materatch blocks (with full access to `Activity`, `MateCha`, and `Vars`).
   - Embed custom HTML/JS in a **WebView (`iframe`)** that communicates with the host app via `Matecha.go()`, `Matecha.toast()`, `Matecha.setVar()`, and `Matecha.runJS()`.
   - Export a standalone HTML file complete with a dedicated `/* YOUR LOGIC HERE */` hook to plug in APIs, auth, or backend SDKs immediately.

### 4. Ready in 30 Seconds — 22 Built-in Templates & Local-First Storage
Jumpstart your app from the **Template Store** (Login, Dashboard, E-Commerce, Chat, Split View Inbox, ToDo, Media Player, Quiz, Onboarding, Browser, and more). Everything auto-saves locally in **IndexedDB** with instant `.m3es` project backup & import.

---

## 🧉 Powered by Matecha Expressive Web

Matech Expressive Studio is powered by [**Matecha Expressive Web**](https://github.com/PolandBallHub-Operator/mateui-expressive/) (`matecha-3.7.0-all.js`):

- **Drop-in API Compatible**: Implements the public API surface of `@material/web` v2.5.0 (44 standard elements + 38 Expressive additions = **82 components**).
- **Material 3 Expressive Motion & Craft**: Spring easing, shape morphing on press, wavy linear/circular progress & sliders, detached-handle sliders, pull-to-refresh, search views, and built-in HCT dynamic color schemes (`tonal` / `expressive` / `vibrant`).
- **Zero Runtime Dependencies**: Written from scratch in plain Web Components — no Lit, no tslib, no bundler required.

> **Disclaimer**: Neither Matech Expressive Studio nor Matecha is affiliated with, endorsed by, or sponsored by Google LLC. "Material Design" and "Material Web" are trademarks of Google LLC, referenced solely to describe API compatibility.

---

## 🚀 Quick Start

1. **Open Matech Expressive Studio** in any modern browser (Chrome/Edge 111+, Safari 16.4+, Firefox 113+).
2. Pick a template from the **Template Store** (or start blank).
3. Drag & drop components, tweak your **Seed Color**, and test live in **Run** mode.
4. Click **Export HTML** to download a self-contained web app:

Tip for Production: Pin the Matecha CDN URL to a specific release tag or self-host matecha-3.7.0-all.js for deterministic deployments.

🗺️ Roadmap
[x] Visual M3 Expressive Editor (40+ palette widgets, Component Tree, Alignment Toolbar)

[x] Activity stack, transitions & automatic Tablet Split View

[x] Materatch block engine + inline Custom JS + WebView JS bridge

[x] 22 Template Store starters + Local IndexedDB + .m3es backup

[ ] Full round-trip HTML re-import (preserving custom developer JS blocks)

[ ] Fetch / JSON API blocks for instant full-stack MVPs

[ ] One-click shareable preview URLs

🤝 Contributing
Contributions, templates, bug reports, and ideas are warmly welcome!

If you like this project, please consider giving both Matech Expressive Studio and mateui-expressive a ⭐ on GitHub!

📄 License
Released under the Apache License 2.0. See LICENSE for details.
