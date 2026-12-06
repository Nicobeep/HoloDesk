# HoloDesk

**A personal holographic-style desktop display for everyday ambience, science and interactive exploration.**

![Version](https://img.shields.io/badge/version-4.9.19-36b894) ![Platform](https://img.shields.io/badge/platform-Web%20%2F%20PWA-blue) ![Dependencies](https://img.shields.io/badge/npm%20install-not%20required-brightgreen)

[Launch HoloDesk](https://nicobeep.github.io/HoloDesk/) · [Client Preview](https://nicobeep.github.io/HoloDesk/preview.html)

## Overview

HoloDesk turns a browser-equipped display into an interactive collection of ambient gadgets, virtual ecosystems, clocks, scientific visualizations and mathematical simulations. Use it as a desk companion, a visual learning tool or a continuously rotating ambient display.

The interface is optimized for a dark background and a nominal 11 × 7.5 cm display aspect ratio (440 × 300 logical canvas). HoloDesk can run on an ordinary screen or serve as the image source for a compatible reflective display. It does not generate true volumetric holograms by itself.

## Gadget library

The table also shows the fixed AutoCycle order.

| # | Gadget | Experience | AutoCycle selection |
|---:|---|---|---|
| 1 | Aquarium | Animated aquatic ecosystem | Existing scene |
| 2 | Clock | Minimal glowing clock | Existing scene |
| 3 | Focus | Focus timer and statistics | Existing scene |
| 4 | Weather | Sunny, cloudy, rain, snow, thunderstorm and clear night | Random scene |
| 5 | Pet | Interactive virtual companion with care, play and local memory | Existing scene |
| 6 | Universe | Solar system, black hole, wormhole observation/travel and Earth | Random scene |
| 7 | Anatomy | Interactive tooth meshes with arch and tooth selectors | Random tooth |
| 8 | Matrix | Animated digital rain | Existing scene |
| 9 | Terrarium | Bonsai, rainforest, succulent garden and enchanted forest | Random garden |
| 10 | Particles | Particle sphere, fluid flow, quantum wave and particle network | Random scene |
| 11 | Audio | Circular spectrum, bars, waveform and pulse orb | Random visualization |
| 12 | HoloLab | Interactive mathematics and physics simulations | Random scene |

## AutoCycle — v4.9.19

AutoCycle presents one scene from each gadget before advancing to the next gadget in the fixed sequence. It wraps from HoloLab back to Aquarium.

- Choose **Off**, **30 seconds** or **2 minutes** in Device settings.
- For gadgets with multiple registered scenes, one scene is selected randomly on entry.
- When alternatives exist, the previous AutoCycle selection for that gadget is excluded from the next selection during the same page session.
- A full uninterrupted rotation contains 12 gadget presentations, taking approximately 6 or 24 minutes at the two available intervals.
- Manual gadget and scene controls remain available. Manual navigation can change the current position in the sequence.

The repeat-prevention history is held in memory and resets when the page reloads. Random selection is not a shuffle bag: it does not guarantee that every scene appears before an earlier scene returns.

## HoloLab

Explore falling sand, a chaotic double pendulum, prime numbers, Conway's Game of Life, digits of π, the three-body problem and projected 4D geometry. Interact with the simulations using touch or pointer input. Prime and π computations support local checkpoints and bounded computation; progress is not computed in the background while the gadget is inactive.

These are educational visualizations, not validated scientific or clinical analysis tools.

## Getting started

### Online

Open [HoloDesk](https://nicobeep.github.io/HoloDesk/) in a modern browser. Select a gadget from the library, adjust its controls and choose **Display mode** for ambient viewing. Use Device settings to configure the shared display preferences.

### Run locally

Clone or download the repository and extract the files.

```bash
git clone https://github.com/Nicobeep/HoloDesk.git
cd HoloDesk
python -m http.server 8000
```

Open <http://localhost:8000>. On Windows, `START_WINDOWS.bat` provides a shortcut using the Python launcher (`py`). Python is needed only for this local server method; no npm installation or build step is required. Avoid opening `index.html` directly through a `file://` URL because JavaScript modules and service workers require an appropriate serving context.

### Display hardware

HoloDesk can be used with a phone, tablet, computer monitor or small HDMI display connected to a browser-capable device. A Pepper's ghost reflector can create a floating-image illusion with suitable screen placement and lighting. Use rotation, mirror and scale settings to align the image with the optical setup. Specialized light-field displays may require additional rendering or vendor integration; native support is not claimed.

## Display preferences

| Setting | Function |
|---|---|
| Brightness | Adjusts rendered image brightness |
| Eco mode | Reduces the shared canvas update frequency |
| Rotation | 0°, 90°, 180° or 270° |
| Mirror display | Horizontally flips the image |
| AutoCycle | Off, 30 seconds or 2 minutes |
| Display scale | Adjusts rendered image size |
| Display mode | Presentation-oriented view with screen wake-lock request where supported |

## Offline use and privacy

HoloDesk includes a web app manifest and service worker for caching core assets. After a successful initial online load and cache installation, supported bundled scenes can be used offline. Offline availability depends on browser storage and successful caching; live network features may be unavailable. Install or add to the home screen where supported by the browser.

Preferences and supported gadget progress are stored locally in the browser. Clearing site data can erase them, and they are not automatically synchronized across devices. The Audio gadget offers a demo mode and optional microphone access; microphone use requires browser permission and a supported secure context. Live weather may require an internet connection.

## Technical architecture

```text
HoloDesk/
├── index.html          # Library, workspace and device settings
├── app.js              # Navigation, rendering, AutoCycle and shared controls
├── style.css           # Responsive visual styling
├── manifest.json       # Web app metadata
├── sw.js               # Offline asset cache
├── preview.html        # Client-facing product preview
├── gadgets/            # Individual gadget modules and bundled assets
├── START_WINDOWS.bat   # Local Windows launcher
└── README.md
```

Built with HTML, CSS and native JavaScript ES modules, using Canvas 2D, WebGL for selected Universe renderers, Web Audio and browser storage. The app uses hash-based gadget navigation and can be hosted on GitHub Pages without a backend build pipeline.

## Release notes — v4.9.19

- Replaced sequential intra-gadget AutoCycle traversal with one randomized scene per gadget visit.
- Preserved the existing 12-gadget order and timing choices.
- Added in-session consecutive-repeat prevention for multi-scene gadgets.
- Updated the displayed version and service-worker cache version.

## Limitations and compatibility

Browser, mobile and physical display performance can vary. WebGL, audio permissions, wake lock, installation and offline behavior depend on browser support. Some visualizations are simplified models. Anatomy is intended for education, not diagnosis or treatment planning. The client preview and live deployment should be checked independently after publishing updates.

## Credits and licensing

Third-party components and assets retain their respective license terms. See `gadgets/KABADI-LICENSE.txt` for the black-hole renderer, `gadgets/ELLIS-LICENSE.txt` for the Ellis wormhole implementation, and `gadgets/tooth-license/ATTRIBUTION.md` and accompanying license files for tooth assets. Earth imagery uses bundled Natural Earth-derived geography. No new project-wide license is declared by this README.

---

**HoloDesk · Personal holographic-style display · v4.9.19**
