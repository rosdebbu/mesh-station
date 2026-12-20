<div align="center">

# 📡 mesh-station

**Real-Time Browser Visitor Hub & Trading Post**

[![GitHub Pages](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-00e5ff?style=for-the-badge)](https://rosdebbu.github.io/mesh-station/)
[![CodeSandbox](https://img.shields.io/badge/Open%20in-CodeSandbox-151515?style=for-the-badge&logo=codesandbox)](https://codesandbox.io/p/github/rosdebbu/mesh-station/main)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

<a target="_blank" href="https://rosdebbu.github.io/mesh-station/">
  <img src="avs1.jpg" alt="mesh-station banner" style="width:100%; max-width:900px; border-radius:12px;" />
</a>

</div>

---

## Overview

**mesh-station** is a lightweight, zero-build, open-source visitor hub and trading post built by **[rosdebbu](https://github.com/rosdebbu)**. It runs directly in your web browser using `BroadcastChannel` for instant multi-tab sync (with an optional `HTTP_API_ENDPOINT` hook in `network.js` for backend sync).

Open the station to:
- See who is online in real time
- Chat and share clickable links in the public lounge
- Post, filter, and negotiate trades with threaded counter-offer chains
- Open draggable private **Signal** whisper windows right in your browser

<p align="center">
  <a target="_blank" href="https://rosdebbu.github.io/mesh-station/">
    <img src="avs2.jpg" alt="mesh-station overview" style="width:100%; max-width:900px; border-radius:10px;" />
  </a>
</p>

## Features

<p align="center">
  <a target="_blank" href="https://rosdebbu.github.io/mesh-station/">
    <img src="ss1.png" alt="mesh-station interface screenshot" style="width:100%; max-width:900px; border-radius:10px;" />
  </a>
</p>

### 📡 Draggable Signal Windows
- **Whisper to a Visitor:** Click any active user in the **Online Visitors** sidebar to open a private **Signal** window.
- **Multi-Window Chat:** Drag signal windows anywhere on screen and click to bring any window to the front.
- **Animated Connector Beams:** Live SVG beams connect visitors in the sidebar to their active signal windows.

### 🔄 Trading Post & Counter-Offers
- **List a Trade:** Enter what you are offering and what you are seeking in return.
- **Threaded Reply Chains:** Reply directly on any trade listing (`#1`, `#2`, `#3`...) to negotiate counter-offers.
- **Fast Filtering:** Search by keyword (item or user) and filter by **All Trades**, **Open Only**, **Accepted**, or **My Listings**.

### 💬 Lounge & Shared Items
- **Auto-Linked Messages:** Post notes, code snippets, or URLs—links automatically become clickable.
- **Smooth Live Presence:** Diff-based visitor updates keep the sidebar steady with no flickering.

### 🎨 Cyber-HUD Interface
- Semi-transparent gradient panels over station artwork (`avis-dl-station.jpg`).
- HUD corner brackets, live active signal counter, and toast notifications for station activity.

---

## Links

- **Repository:** [https://github.com/rosdebbu/mesh-station](https://github.com/rosdebbu/mesh-station)
- **Live Deploy (GitHub Pages):** [https://rosdebbu.github.io/mesh-station/](https://rosdebbu.github.io/mesh-station/)
- **Open in CodeSandbox:** [https://codesandbox.io/p/github/rosdebbu/mesh-station/main](https://codesandbox.io/p/github/rosdebbu/mesh-station/main)

## Running Locally

No build tools or package manager required—just open `index.html` in a browser (or serve the folder with any static server):

```bash
git clone https://github.com/rosdebbu/mesh-station.git
cd mesh-station
# Open index.html in two browser tabs to test real-time multi-tab sync
```

## License

**mesh-station** is open-source software licensed under the [MIT License](LICENSE).

<p align="left">
  <b>Created by <a href="https://github.com/rosdebbu">rosdebbu</a></b><br/>
  <sub>Copyright © 2026 rosdebbu. All rights reserved.</sub>
</p>
