<div align="center">
  <img src="./banner.webp" width="100%" style="height: auto; border-radius: 8px;" alt="Header banner"/>
  <br/><br/>
  <a href="https://github.com/bocchisad">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&pause=1000&color=58A6FF&center=true&vCenter=true&width=700&lines=Hi!+I'm+bocchisad;Building+software+tools;Systems+%26+creative+work" alt="Hi! I'm bocchisad — building software tools"/>
  </a>
  <br/><br/>
  <a href="#projects">Projects</a> ·
  <a href="#toolbox">Toolbox</a> ·
  <a href="#contact">Contact</a>
</div>

<br/>

### About

Student developer building practical software, from offline test selection to creative desktop tools. My projects also explore computer vision and real-time systems.

---

### Achievements

**AI Challenge** — Main Stage participant in the international youth AI competition.<br/>
[![XERJ Corpus Hub contributor](https://hub.xerj.org/contributors/bocchisad/badge.svg)](https://hub.xerj.org/contributors/bocchisad)

---

### Projects

#### [TestPilot](https://github.com/bocchisad/TestPilot)

*Developer tooling · In progress · [Project site](https://bocchisad.github.io/TestPilot/)*

Offline toolkit for selecting a budgeted set of tests after a code change.

**Features**
- Collects Git, JUnit, and pytest history locally in SQLite.
- Ranks a budgeted test subset, with safe mode to keep broad runs when selection is uncertain.
- Includes a pytest plugin, GitHub Action, and an optional LightGBM training pipeline.

[![Rust](https://img.shields.io/badge/Rust-CE422B.svg?style=flat-square&logo=rust&logoColor=white)](https://github.com/bocchisad/TestPilot)
[![pytest plugin](https://img.shields.io/badge/pytest-plugin-0A9EDC.svg?style=flat-square&logo=pytest&logoColor=white)](https://github.com/bocchisad/TestPilot)
[![GitHub Action](https://img.shields.io/badge/CI-GitHub--Action-2088FF.svg?style=flat-square&logo=githubactions&logoColor=white)](https://github.com/bocchisad/TestPilot)

---

#### [Handwriting Studio](https://github.com/bocchisad/handwriting-studio/tree/codex/m1-profile-geometry)

*Creative software · In progress*

Native C++23 and Qt desktop studio for creating SVG handwriting profiles and editable documents offline.

**Features**
- Draw and edit SVG glyph paths, metrics, profile variants, and ligatures.
- Compose multi-page documents and adjust individual placements in the preview.
- Work locally and export pages as SVG, PDF, or PNG.

[![C++23](https://img.shields.io/badge/C%2B%2B-23-00599C.svg?style=flat-square&logo=cplusplus&logoColor=white)](https://github.com/bocchisad/handwriting-studio/tree/codex/m1-profile-geometry)
[![Qt 6](https://img.shields.io/badge/Qt-6-41CD52.svg?style=flat-square&logo=qt&logoColor=white)](https://github.com/bocchisad/handwriting-studio/tree/codex/m1-profile-geometry)
[![SVG](https://img.shields.io/badge/Format-SVG-FFB13B.svg?style=flat-square)](https://github.com/bocchisad/handwriting-studio/tree/codex/m1-profile-geometry)

---

#### [screen-stream](https://github.com/bocchisad/screen-stream)

*Real-time systems · Go · WebRTC*

Low-latency peer-to-peer screen streamer built with Go and WebRTC.

**Features**
- Captures through native macOS, Linux, and Windows screen APIs.
- Streams over a local WebRTC hub to one or more viewers; supports data-channel and hardware H.264 modes.
- Can pin peer identities and optionally scan for PII/OCR patterns.

[![Go](https://img.shields.io/badge/Go-00ADD8.svg?style=flat-square&logo=go&logoColor=white)](https://github.com/bocchisad/screen-stream)
[![WebRTC](https://img.shields.io/badge/WebRTC-333333.svg?style=flat-square&logo=webrtc&logoColor=white)](https://github.com/bocchisad/screen-stream)
[![P2P](https://img.shields.io/badge/Network-P2P-39796B.svg?style=flat-square)](https://github.com/bocchisad/screen-stream)

---

#### [cv-desk](https://github.com/bocchisad/cv-desk)

*Computer vision · macOS*

macOS menu-bar app that turns hand gestures into system actions.

**Features**
- Maps gestures to media keys, volume, Mission Control, App Exposé, and desktop switching.
- Uses per-app profiles to enable or disable action groups.
- Saves a screenshot to the desktop with a gesture.

[![Python](https://img.shields.io/badge/Python-3776AB.svg?style=flat-square&logo=python&logoColor=white)](https://github.com/bocchisad/cv-desk)
[![MediaPipe](https://img.shields.io/badge/MediaPipe-0097A7.svg?style=flat-square&logo=google&logoColor=white)](https://github.com/bocchisad/cv-desk)
[![macOS 13+](https://img.shields.io/badge/macOS-13%2B-000000.svg?style=flat-square&logo=apple&logoColor=white)](https://github.com/bocchisad/cv-desk)

---

### More projects

- [bin2img-classifier](https://github.com/bocchisad/bin2img-classifier) — classify malware families from executable files. **Features:** PE/ELF/Mach-O parsing, entropy maps and GLCM/LBP features, CatBoost predictions with risk scoring and a FastAPI UI.
- [bridge](https://github.com/bocchisad/bridge) — LAN-first file transfer between macOS and Linux. **Features:** mDNS discovery, PIN pairing, direct or relayed TLS, and CLI/menu/tray workflows for files and folders.
- [hand-draw](https://github.com/bocchisad/hand-draw) — webcam drawing controlled with hand gestures. **Features:** dual-hand palette, layers and editing tools, face gestures, and optional voice commands. [Live demo](https://bocchisad.github.io/hand-draw/)

---

### Toolbox

**Languages**<br/>
![Rust](https://img.shields.io/badge/Rust-CE422B.svg?style=flat-square&logo=rust&logoColor=white)
![C++23](https://img.shields.io/badge/C%2B%2B-23-00599C.svg?style=flat-square&logo=cplusplus&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8.svg?style=flat-square&logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB.svg?style=flat-square&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E.svg?style=flat-square&logo=javascript&logoColor=black)

**Machine learning & computer vision**<br/>
![CatBoost](https://img.shields.io/badge/CatBoost-FFCC00.svg?style=flat-square)
![MediaPipe](https://img.shields.io/badge/MediaPipe-0097A7.svg?style=flat-square&logo=google&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8.svg?style=flat-square&logo=opencv&logoColor=white)

**Frameworks & realtime**<br/>
![Qt 6](https://img.shields.io/badge/Qt-6-41CD52.svg?style=flat-square&logo=qt&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC.svg?style=flat-square&logo=pytest&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688.svg?style=flat-square&logo=fastapi&logoColor=white)
![WebRTC](https://img.shields.io/badge/WebRTC-333333.svg?style=flat-square&logo=webrtc&logoColor=white)

**Tools**<br/>
![Docker](https://img.shields.io/badge/Docker-2496ED.svg?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032.svg?style=flat-square&logo=git&logoColor=white)

---

### GitHub language stats

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api/top-langs/?username=bocchisad&layout=compact&hide_border=true&langs_count=8&theme=transparent&title_color=FFFFFF&text_color=E6EDF3&v=4" />
    <img src="https://github-stats-extended.vercel.app/api/top-langs/?username=bocchisad&layout=compact&hide_border=true&langs_count=8&theme=transparent&title_color=24292F&text_color=24292F&v=4" alt="Top languages in bocchisad repositories" />
  </picture>
</div>

---

### Contact

[![Portfolio](https://img.shields.io/badge/Portfolio-bio-181717.svg?style=flat-square&logo=github&logoColor=white)](https://bocchisad.github.io/bio/)
[![Telegram](https://img.shields.io/badge/Telegram-26A5E4.svg?style=flat-square&logo=telegram&logoColor=white)](https://t.me/gothscum)
[![GitHub](https://img.shields.io/badge/GitHub-bocchisad-181717.svg?style=flat-square&logo=github&logoColor=white)](https://github.com/bocchisad)
