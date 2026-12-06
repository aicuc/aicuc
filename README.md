<div align="center">

# Interactive 3D & Spatial Open-Source Studio · `@aicuc`

**Turning complex, hard-to-visualize real-world knowledge into zero-dependency WebGL 3D atlases, interactive spatial simulators, embeddable Web Components, and structured open datasets.**

[![GitHub Followers](https://img.shields.io/github/followers/aicuc?style=for-the-badge&logo=github&color=f5cc7e)](https://github.com/aicuc)
[![License: MIT](https://img.shields.io/badge/Open_Source-MIT_Licensed-10b981?style=for-the-badge)](https://github.com/aicuc?tab=repositories)
[![Zero Runtime Deps](https://img.shields.io/badge/Architecture-Zero_Runtime_Dependencies-2dd4bf?style=for-the-badge)](https://github.com/aicuc?tab=repositories)

</div>

---

## 🌌 The Seven Open Interactive Atlases · 七大开源三维与可视化交互图谱矩阵

Every atlas below runs **100% client-side with zero external runtime dependencies**, supports **English / 中文 bilingual exploration (`?lang=en`)**, exports a framework-agnostic **Shadow DOM Web Component** + **deterministic JSON dataset**, and deploys straight from static files:

| Project | Highlights & Web Component | Live Studio | Stars & Repo |
| :--- | :--- | :---: | :---: |
| **🏺 [GuanXue · 观穴](https://github.com/aicuc/3d-acupoint-atlas)**<br>*3D Oriental Acupoint & Meridian Atlas* | 4 custom GLSL shaders (`jade`/`bronze`/`xray`/`ivory`), 152 3D acupoints with on-body proportional *cun* rulers, Ziwu Liuzhu compass & `<acupoint-3d-atlas>` | [**🌐 Live Demo**](https://aicuc.github.io/3d-acupoint-atlas/) | [![Stars](https://img.shields.io/github/stars/aicuc/3d-acupoint-atlas?style=flat-square&color=f5cc7e)](https://github.com/aicuc/3d-acupoint-atlas) |
| **⚡ [GuanTong · 观痛](https://github.com/aicuc/trigger-point-atlas)**<br>*3D Myofascial Trigger Point & Referred Pain Atlas* | Direct 3D skin-click reverse pain lookup, 44 Travell & Simons trigger points (`✕`), infrared thermography & spinal neuro GLSL shaders, 6 posture chains & `<trigger-point-atlas>` | [**🌐 Live Demo**](https://aicuc.github.io/trigger-point-atlas/) | [![Stars](https://img.shields.io/github/stars/aicuc/trigger-point-atlas?style=flat-square&color=00e5ff)](https://github.com/aicuc/trigger-point-atlas) |
| **🍵 [GuanCao · 观草](https://github.com/aicuc/herbal-tea-compass)**<br>*Oriental Botanical Tea & Thermal Balance Compass* | 64 bilingual botanicals, 10 constitutions (*Upper-Heat Lower-Cold*), Four-Qi × Five-Flavors × 24-Solar-Term alchemy compass, 1-click *shanghuo* rebalancer & `<herbal-tea-compass>` | [**🌐 Live Demo**](https://aicuc.github.io/herbal-tea-compass/) | [![Stars](https://img.shields.io/github/stars/aicuc/herbal-tea-compass?style=flat-square&color=c0392b)](https://github.com/aicuc/herbal-tea-compass) |
| **🏯 [GuanGou · 观构](https://github.com/aicuc/dougong-3d-atlas)**<br>*3D Ancient Timber, Dougong & Joinery Atlas* | Song Dynasty *Yingzao Fashi* 16-part *dougong* bracket, 5 imperial roofs & 10 ridge beasts, 6 mortise-tenon joints, 0–100% explode slider & `<dougong-3d-atlas>` | [**🌐 Live Demo**](https://aicuc.github.io/dougong-3d-atlas/) | [![Stars](https://img.shields.io/github/stars/aicuc/dougong-3d-atlas?style=flat-square&color=dfb160)](https://github.com/aicuc/dougong-3d-atlas) |
| **🚨 [PoMen · 破门](https://github.com/aicuc/ev-escape-atlas)**<br>*3D EV Emergency Release & Escape Atlas* | 36 global & ride-hail EVs (Tesla, Rivian, Xiaomi, BYD, IONIQ 5, EV6), 3D mechanical latch cutaway, tempered vs. laminated glass strike zones, 15s blackout drill & `<ev-escape-atlas>` | [**🌐 Live Demo**](https://aicuc.github.io/ev-escape-atlas/) | [![Stars](https://img.shields.io/github/stars/aicuc/ev-escape-atlas?style=flat-square&color=ff5a1f)](https://github.com/aicuc/ev-escape-atlas) |
| **🏠 [TouBi · 透壁](https://github.com/aicuc/home-xray-lab)**<br>*3D Home Plumbing, Odor & Hazard X-Ray Lab* | Multi-room architectural cutaway, animated odor/seepage particle plumes, 50mm U-trap vs. defect toggle, 15-min inspection scorecard & `<home-xray-lab>` | [**🌐 Live Demo**](https://aicuc.github.io/home-xray-lab/) | [![Stars](https://img.shields.io/github/stars/aicuc/home-xray-lab?style=flat-square&color=0ca678)](https://github.com/aicuc/home-xray-lab) |
| **💊 [BianYao · 辨药](https://github.com/aicuc/otc-conflict-radar)**<br>*OTC Medication Overlap & APAP Conflict Radar* | 70 global & household OTCs (*Tylenol, NyQuil, 999感冒灵*), bipartite molecule network, hidden western drug peel-back, live APAP liver threshold gauge & `<otc-conflict-radar>` | [**🌐 Live Demo**](https://aicuc.github.io/otc-conflict-radar/) | [![Stars](https://img.shields.io/github/stars/aicuc/otc-conflict-radar?style=flat-square&color=dc2626)](https://github.com/aicuc/otc-conflict-radar) |

---

## 🛠️ More Interactive 3D & Native Open-Source Projects

- **🏮 [Simiao · 云禅古寺 (Cloud Zen Temple)](https://github.com/aicuc/simiao)** ([Live 3D Sanctuary](https://aicuc.github.io/simiao/)) — Interactive 3D Zen Wishing Sanctuary built with React 19, Three.js & procedural Web Audio: walk through 5 candlelit halls, light incense, tap the cyber wooden fish & tuned singing bowls, draw fortune slips, and unbox celestial wish packs.
- **✨ [Sensy · 感官爽感沉浸模拟馆](https://github.com/aicuc/sensy)** ([Live](https://aicuc.github.io/sensy/)) — Interactive procedural audio-visual sensory simulation museum covering 415 tactile & acoustic micro-experiences.
- **🧹 [LightClean · 轻舟清理](https://github.com/aicuc/LightClean)** — Native SwiftUI macOS disk & developer cache cleaner built with zero bloat.

---

## 🤝 Contribute & Fork (`Good First Issues`)

Every repository above includes an **in-app Zero-Code Contributor Wizard** and bite-sized **`good first issue`** tickets: adding a new EV model, OTC medication, residential inspection node, myofascial trigger point, botanical recipe, historic timber joint, or 3D acupoint is a self-contained JSON/JS entry validated by zero-dependency `node --test` suites. Pull requests, translations (`en` / `zh` / `ja` / `ko`), and forks are warmly welcomed!
