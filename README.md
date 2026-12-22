# Bloom_BY_DM

<img width="512" height="512" alt="icon-512" src="https://github.com/user-attachments/assets/924574b0-9f39-43dc-8b70-95e33adf10cf" />

**Bloom** is a responsive, offline-first personal dashboard and Progressive Web App (PWA) built with zero external dependencies. Designed with an Apple-inspired frosted glass aesthetic, Bloom adapts seamlessly across phones, tablets, and desktops while keeping all user data, notes, photos, and videos strictly on-device.

---

## Table of Contents

- [User Guide](#user-guide)
  - [Dashboard & Navigation](#dashboard--navigation)
  - [Built-in Apps](#built-in-apps)
  - [Customization & Data Export](#customization--data-export)
  - [Keyboard Shortcuts & Gestures](#keyboard-shortcuts--gestures)
- [Technical Documentation](#technical-documentation)
  - [Project Structure](#project-structure)
  - [Architecture & UI System](#architecture--ui-system)
  - [Data Persistence & Storage Schema](#data-persistence--storage-schema)
  - [Offline Support & Service Worker](#offline-support--service-worker)
  - [Browser APIs Used](#browser-apis-used)
- [Installation & Deployment](#installation--deployment)

---

## User Guide

### Dashboard & Navigation

- **Mobile & Tablet (`< 900px`):** Swipe horizontally between two snap-scrolling pages—**Page 1 (Widgets)** and **Page 2 (App Launcher)**—indicated by pagination dots at the bottom.
- **Desktop (`≥ 900px`):** Displays a persistent left navigation sidebar (`236px`) alongside the main dashboard and windowed app views.
- **Live Status Pill:** A dynamic pill at the top-center of the screen displays active Focus session countdowns (tap to jump straight to Focus) and transient notifications (e.g., *Focus complete*, *Timer done*, *Added to Tasks*).

#### Interactive Dashboard Widgets
| Widget | Size | Description |
| :--- | :--- | :--- |
| **Daily Rings** | `2×2` | Tracks progress toward three daily goals: **Water** (`2,000 ml`), **Focus** (`60 min`), and **Tasks** (`100%` completed). |
| **Hydration** | `1×1` | Animated liquid wave gauge. Tap anywhere on the tile to log `+250 ml` of water. |
| **Inner Weather** | `1×1` | Tap to log your daily mood across five weather states: *Stormy*, *Rainy*, *Cloudy*, *Clear*, and *Radiant*. |
| **Smart Ticker** | `2×1` | Auto-cycles every 6 seconds through *Today’s spark* (daily prompt), your highest-priority *Next task*, daily *Focus* minutes, and total *Journal* entries. |
| **Gallery** | `2×1` | Previews your most recently added photo and total library count. |
| **Videos** | `2×1` | Resumes the last partially watched video with a visual progress bar. |
| **Recipes** | `4×1` | Spotlights your favorited (or first) recipe with prep time and serving count. |

---

### Built-in Apps

1. **Focus**
   - Choose from four session categories (**Work**, **Personal**, **Sleep**, **Mindful**) and three durations (**15**, **25**, or **45 minutes**).
   - Displays a circular countdown ring and updates the top Live Status Pill while you navigate other parts of Bloom.
   - Completed sessions automatically add to your daily focus total.

2. **Tasks**
   - **Smart Quick-Entry:** Type naturally in the input bar—Bloom automatically parses metadata:
     - End with `!` or include `urgent` to **flag** the task.
     - Include `today` or `tomorrow` to set a **due date**.
     - Keywords automatically assign categories and icons (**Work**, **Home**, **Health**, **Shopping**, **Study**, or **General**).
   - Includes one-tap suggestion chips, completion checkboxes, priority flags, and swipe-paginated lists.

3. **Journal**
   - Organize reflections across multiple notebooks (defaults to **Daily** and **Gratitude**, plus custom notebooks via `+`).
   - Offers context-aware writing prompts generated from your daily focus minutes and completed tasks, alongside optional mood tagging per entry.

4. **Gallery**
   - Import photos from your device (`Add`), filter between **All** and **Favorites**, and view images in a full-screen lightbox.
   - Includes a **3.5-second auto-advancing slideshow** mode, favorite hearting, deletion, and touch/keyboard navigation.

5. **Recipes**
   - Store recipes with prep time, base servings, ingredients, and step-by-step instructions.
   - **Dynamic Servings Scaling:** Adjust serving counts (`-` / `+`) to automatically recalculate ingredient quantities—including integers, decimals, fractions (`1/2`), and mixed numbers (`2 1/2`).
   - **Shopping List Integration:** Tap **Add to shopping** to push all scaled ingredients directly into **Tasks** under the *Shopping* category.
   - **Cook Mode:** Full-screen, distraction-free step-by-step viewer. Any step containing a minute duration (e.g., *"Bake for 20 min"*) automatically reveals a one-tap countdown timer button.

6. **Videos**
   - Import local video files with automatic thumbnail previews and playback progress bars.
   - **Smart Resume:** Remembers your exact playback timestamp (`> 3s` and `< duration - 5s`) and resumes from where you left off.
   - Full-featured custom player with `±10s` skip buttons, seek scrubber, playback speed toggle (`0.5x`, `1x`, `1.25x`, `1.5x`, `2x`), **Picture-in-Picture (PiP)**, fullscreen mode, auto-hiding HUD controls, and auto-advance to the next video.

7. **Breathe**
   - Guided **4–2–6 breathing** sessions (`4s` Breathe in → `2s` Hold → `6s` Breathe out) synchronized with an 8-petal expanding bloom animation and gentle haptic cues.
   - Supports **1**, **3**, or **5 minute** sessions and logs completed daily sessions.

---

### Customization & Data Export

Open **Settings** (gear icon on the dashboard or bottom of the desktop sidebar) to configure:
- **Accent Tint:** Switch between 6 system colors (*Blue*, *Green*, *Orange*, *Pink/Red*, *Purple*, *Sky Blue*).
- **Tinted Icons:** Apply your chosen accent tint uniformly across all launcher app icons.
- **Haptics:** Enable or disable tactile vibration feedback on supported devices.
- **Export Notes as Markdown:** Downloads `bloom-export.md` containing all your Tasks (with Markdown checkboxes and due dates), Journal entries, and Recipes.

---

### Keyboard Shortcuts & Gestures

| Context | Action | Input |
| :--- | :--- | :--- |
| **Global** | Close active app, modal sheet, or media viewer | `Esc` |
| **Lists & Grids** | Navigate between pages | Swipe left / right |
| **Bottom Sheets** | Dismiss sheet | Drag grabber down or tap backdrop |
| **Photo Viewer** | Next / Previous photo | Swipe left / right or `ArrowRight` / `ArrowLeft` |
| **Video Player** | Play / Pause | `Space` |
| **Video Player** | Seek forward / backward 10 seconds | `ArrowRight` / `ArrowLeft` |
| **Video Player** | Toggle fullscreen | `F` |

---

## Technical Documentation

### Project Structure

```text
├── index.html              # Single-file application: CSS design tokens, SVG icon set, UI views, state & IndexedDB logic
├── manifest.webmanifest    # PWA manifest (standalone / window-controls-overlay display, shortcuts, maskable icons)
├── sw.js                   # Service worker (bloom-v3) for app-shell pre-caching and offline runtime caching
├── icons/
│   ├── icon-192.png        # 192×192 maskable PWA icon
│   ├── icon-512.png        # 512×512 maskable PWA icon
│   └── apple-touch-icon.png# iOS Home Screen touch icon
└── README.md               # User and technical documentation
```

Architecture & UI System
Zero-Build Vanilla Stack: All markup, styles, custom SVG iconography (IC), and application logic live inside index.html with zero external frameworks, fonts, or bundlers.
Adaptive Theme & Glassmorphism:
Uses CSS custom properties (--bg, --card, --ln, --tk, --tx, --b) paired with @media (prefers-color-scheme: dark) for automatic light/dark adaptation.
Surfaces use backdrop-filter: blur(30px) saturate(1.8) over three slowly drifting ambient radial blobs (.bg i).
Viewport-Fitted Pagination (fit & fitG):
Instead of vertical scrollbars inside app windows, Bloom dynamically measures container dimensions (clientHeight / clientWidth) to compute exact row/column capacity per page and renders horizontal swipeable pages with dot indicators.
Motion & Accessibility:
App windows open with a hardware-accelerated clip-path: inset(...) Web Animations API transition originating from the tapped icon/widget's bounding box.
Honors @media (prefers-reduced-motion: reduce) by clamping animation and transition durations to 0.01s.
Data Persistence & Storage Schema

Bloom uses a hybrid client-side storage strategy so structured state remains instant while large binary media files never hit localStorage quota limits:

1. localStorage (Key: bloom3, migrates from bloom2)

Stores serialized JSON state (S):
```
{
  "water": { "2026-12-22": 1250 },
  "mood": { "2026-12-22": 4 },
  "foc": { "2026-12-22": 50 },
  "tasks": [
    { "t": "Buy milk", "flag": true, "due": "2026-12-23", "cat": "Shopping", "ci": "cart", "done": 0 }
  ],
  "je": [
    { "j": "Daily", "t": "Entry text...", "m": 4, "ts": 1766386800000 }
  ],
  "jn": ["Daily", "Gratitude"],
  "jc": 0,
  "fm": 0,
  "tint": 0,
  "hp": 1,
  "tinted": 0,
  "rc": [
    { "t": "Pancakes", "tm": 20, "sv": 2, "fav": 1, "ing": ["2 cups flour"], "st": ["Mix and cook for 5 min"] }
  ],
  "vp": {
    "1766386800000.12": { "t": 142.5, "d": 620.0 }
  },
  "br": { "2026-12-22": 2 }
}

```

2. IndexedDB (Database: bloom, Version: 1)

Stores binary media Blob objects locally and generates runtime URL.createObjectURL() references:

ph (Object Store, keyPath: 'id'): { id, blob, name, ts, fav? }
vd (Object Store, keyPath: 'id'): { id, blob, name, ts }
Offline Support & Service Worker

sw.js manages cache version bloom-v3:

Install: Pre-caches the core shell (./, ./index.html, ./manifest.webmanifest, and icon assets) and calls self.skipWaiting().
Activate: Purges outdated cache versions and claims active clients immediately (self.clients.claim()).
Fetch Strategy:
Navigation requests (request.mode === 'navigate'): Network-first, updating ./index.html in cache on success and falling back to cached ./index.html when offline.
Asset requests: Cache-first, falling back to network and dynamically caching newly fetched GET responses.
Browser APIs Used
IndexedDB API — Local binary storage for user-imported photos and videos.
Web Storage API (localStorage) — Synchronous persistence for app settings, tasks, journal entries, recipes, and playback progress.
Service Worker & Cache API — Full offline functionality and installability.
Web Animations API (Element.animate) — Window launch transitions, breathing petal choreography, and ticker transitions.
Picture-in-Picture API & Fullscreen API — Floating and fullscreen video playback.
Vibration API (navigator.vibrate) — Optional tactile feedback for controls, timers, and breathing phase shifts.
Installation & Deployment
Local Development

Service workers require a secure context (HTTPS or localhost). Serve the directory using any static HTTP server:
````
python3 -m http.server 8000
````
Open http://localhost:8000 in your browser.

Static Hosting & PWA Installation
Deploy the folder as-is to any HTTPS static host (GitHub Pages, Cloudflare Pages, Netlify Drop, or Vercel).
Install to your device:
iOS / iPadOS (Safari): Tap Share → Add to Home Screen.
Android (Chrome / Edge): Open the browser menu (⋮) → Install app or Add to Home screen.
Desktop (Chrome / Edge): Click the Install Bloom icon in the address bar.
