<div align="center">

<img src="my_image.png" alt="Saptarshi Sadhu" width="120" style="border-radius: 50%; border: 2px solid #06b6d4; padding: 4px;" />

# Saptarshi Sadhu

### AI &amp; ML Researcher · IISc Bengaluru Research Intern · Systems Engineer

[![Portfolio v2](https://img.shields.io/badge/Portfolio_v2-saptarshisadhu.in-06b6d4?style=for-the-badge&logo=vercel&logoColor=white)](https://saptarshisadhu.in)
[![Classic Portfolio](https://img.shields.io/badge/Classic_v1-saptarshisadhu.co.in-0f172a?style=for-the-badge&logo=vercel&logoColor=white)](https://saptarshisadhu.co.in)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0009--7505--1973-A6CE39?style=for-the-badge&logo=orcid&logoColor=white)](https://orcid.org/0009-0009-7505-1973)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/saptarshi-sadhu/)
[![GitHub](https://img.shields.io/badge/GitHub-SAPTARSHI--coder-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/SAPTARSHI-coder)
[![HackerRank](https://img.shields.io/badge/HackerRank-4★_C_·_3★_C++-00EA64?style=for-the-badge&logo=hackerrank&logoColor=white)](https://www.hackerrank.com/)

</div>

---

## ⚡ Overview

Welcome to the source code of my personal portfolio. This repository is not just a digital resume — it is a **Dual-Mode Web Application** built from the ground up without heavy frameworks. It demonstrates frontend architecture, graphics rendering, performance optimization, and systems thinking.

> **Live Classic v1 →** [saptarshisadhu.co.in](https://saptarshisadhu.co.in) · **New 3D Portfolio v2 →** [saptarshisadhu.in](https://saptarshisadhu.in)

The portfolio captures my journey across full-stack engineering, machine learning research, and low-level systems programming. 

---

## 🚀 Dual-Mode Architecture

To serve different user preferences and network conditions, the portfolio features a unique dual-mode routing system accessible via the main landing portal (`index.html`).

### 1️⃣ 3D Interactive Mode (`3d.html`)
A cinematic, GPU-accelerated immersive experience.
- **3D Workstation:** Features a fully interactive developer room rendered using Google's `<model-viewer>` (WebGL), complete with orbit controls, realistic lighting, and environment maps.
- **Orbital Physics System:** A custom physics engine written in Vanilla JS where technology icons orbit along math-calculated spiral paths with dynamic light arcs and dust trails.
- **Parallax & Video Layers:** Composited `.mp4` background with screen-blend elements and responsive scroll observers.

### 2️⃣ High-Speed Static Mode (`static.html`)
A lightning-fast, high-contrast, editorial layout optimized for mobile and low-bandwidth connections.
- **Minimalist UI:** Clean glassmorphism, sharp typography, and instantaneous load times.
- **No WebGL Overhead:** Stripped of heavy 3D assets and complex physics loops while maintaining identical content parity with the 3D mode.

---

## 🧠 Integrated Dual-Mode Blog

The portfolio includes a fully integrated blogging system, echoing the dual-mode philosophy:
- **`blog.html` (Dynamic Router):** Uses a Vanilla JS routing engine to load Markdown-style HTML posts asynchronously, providing an SPA (Single Page Application) feel with a frosted-glass UI.
- **`static_blog.html` (Static Delivery):** Directly links to fully pre-rendered static HTML files (`static_blog_posts/`) for maximum SEO compatibility and immediate rendering.

---

## 🏗️ Technical Directory Structure

```
Portfolio/
├── index.html              # Main Gateway (Mode Selector)
├── index.css               # Global Gateway Styles
|
├── 3d.html                 # Complete 3D Immersive Portfolio
├── 3d.css                  # Styles for 3D Mode & Animations
├── script.js               # Orbital Physics, 3D Observer Engine
|
├── static.html             # High-Performance Static Portfolio
├── static.css              # Editorial Minimalist Styles
|
├── blog.html               # Dynamic SPA Blog Index
├── blog_posts/             # Async-loaded Blog Content
|
├── static_blog.html        # Fully Static SSR Blog Index
├── static_blog_posts/      # SEO-optimized Hardcoded Posts
|
├── port3d.glb              # High-Res 3D Developer Workstation
├── Background.mp4          # Cinematic Background Compositing Layer
└── sitemap.xml & robots.txt# Full Technical SEO Suite
```

**Zero Frameworks. Zero Bundlers.** 
This application is purely hand-authored HTML, CSS, and JS. This ensures maximum control over browser paint cycles, memory allocation, and DOM manipulation.

---

## 💻 Tech Stack

### Languages
<p>
  <img src="https://img.shields.io/badge/Python-Core-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/C-Core-A8B9CC?style=flat-square&logo=c&logoColor=black" />
  <img src="https://img.shields.io/badge/JavaScript-Core-F7DF1E?style=flat-square&logo=javascript&logoColor=black" />
  <img src="https://img.shields.io/badge/C++-Proficient-00599C?style=flat-square&logo=cplusplus&logoColor=white" />
  <img src="https://img.shields.io/badge/Java-Proficient-ED8B00?style=flat-square&logo=openjdk&logoColor=white" />
  <img src="https://img.shields.io/badge/TypeScript-Proficient-3178C6?style=flat-square&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/LaTeX-Proficient-008080?style=flat-square&logo=latex&logoColor=white" />
  <img src="https://img.shields.io/badge/Dart-Working-0175C2?style=flat-square&logo=dart&logoColor=white" />
</p>

### Web &amp; Mobile
<p>
  <img src="https://img.shields.io/badge/CSS3-Core-1572B6?style=flat-square&logo=css3&logoColor=white" />
  <img src="https://img.shields.io/badge/React-Proficient-61DAFB?style=flat-square&logo=react&logoColor=black" />
  <img src="https://img.shields.io/badge/Next.js-Proficient-000000?style=flat-square&logo=next.js&logoColor=white" />
  <img src="https://img.shields.io/badge/Tailwind-Proficient-06B6D4?style=flat-square&logo=tailwind-css&logoColor=white" />
  <img src="https://img.shields.io/badge/Vite-Proficient-646CFF?style=flat-square&logo=vite&logoColor=white" />
  <img src="https://img.shields.io/badge/Flutter-Working-02569B?style=flat-square&logo=flutter&logoColor=white" />
</p>

### Backend Architecture
<p>
  <img src="https://img.shields.io/badge/FastAPI-Proficient-009688?style=flat-square&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/Node.js-Proficient-339933?style=flat-square&logo=node.js&logoColor=white" />
  <img src="https://img.shields.io/badge/Express.js-Proficient-000000?style=flat-square&logo=express&logoColor=white" />
  <img src="https://img.shields.io/badge/Flask-Working-000000?style=flat-square&logo=flask&logoColor=white" />
</p>

### Databases, DevOps &amp; Cloud
<p>
  <img src="https://img.shields.io/badge/Supabase-Proficient-3ECF8E?style=flat-square&logo=supabase&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL%20/%20PostGIS-Working-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/MongoDB-Working-47A248?style=flat-square&logo=mongodb&logoColor=white" />
  <img src="https://img.shields.io/badge/Redis-Working-DC382D?style=flat-square&logo=redis&logoColor=white" />
  <img src="https://img.shields.io/badge/GitHub_Actions-Core-2088FF?style=flat-square&logo=github-actions&logoColor=white" />
  <img src="https://img.shields.io/badge/Linux-Proficient-FCC624?style=flat-square&logo=linux&logoColor=black" />
  <img src="https://img.shields.io/badge/Docker-Working-2496ED?style=flat-square&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/Cloudflare-Working-F38020?style=flat-square&logo=cloudflare&logoColor=white" />
</p>

### AI, ML &amp; GeoAI
<p>
  <img src="https://img.shields.io/badge/Scikit--Learn-Core-F7931E?style=flat-square&logo=scikit-learn&logoColor=white" />
  <img src="https://img.shields.io/badge/Pandas%20%26%20NumPy-Core-150458?style=flat-square&logo=pandas&logoColor=white" />
  <img src="https://img.shields.io/badge/PyTorch-Proficient-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" />
  <img src="https://img.shields.io/badge/XGBoost-Proficient-EC4899?style=flat-square" />
  <img src="https://img.shields.io/badge/Ollama_LLMs-Proficient-0F172A?style=flat-square" />
  <img src="https://img.shields.io/badge/Google_Earth_Engine-Proficient-4285F4?style=flat-square&logo=google-earth-engine&logoColor=white" />
</p>

---

## 🔬 Featured Research

- **IISc Bengaluru Residency (DESE / ZEN Lab, Oct 2026 – Apr 2027):** Engineering Semantic Communication Knowledge Graphs (`knowledge-graph-app`: FastAPI + Cytoscape.js + local Ollama LLMs) and Edge-AI Traffic Intelligence (`UVH-26`).
- **5 Sole-Authored Atmospheric &amp; GeoAI Manuscripts (3 in External Peer Review · 2 With Handling Editors · 4 Live Research Square DOIs):** Modeling **721,193 15-minute CAAQMS records** across 13 Kolkata–Howrah stations covering trans-Hooghly climatology, O₃/NOₓ MLE &amp; deterministic RF transfer, Landsat 8/9 Spatial CV inflation, BTEX health-risk vs. SAPRC-07 OFP decoupling, and geodesic graphs + persistent homology (TDA). See the full archive at [saptarshisadhu.in/research](https://saptarshisadhu.in/research).

---

## 🎓 Academic Record

| Level | Institution / Board | Score |
|---|---|---|
| Secondary (2022) | WBBSE | **93.7%** |
| Higher Secondary (2024) | WBCHSE | **89.6%** |
| B.Tech CSE (AI &amp; ML) | Adamas University | **9.24 / 10.00 CGPA** (SGPAs: `9.3 · 9.5 · 9.43 · 8.73`; Sem 2 Rank **#4 / 644**) |

---

## 🛠️ Running Locally

Because the project relies on dynamically loaded modules (for the 3D `.glb` model) and local file fetching (for the dynamic blog routing), opening the files directly using `file://` will cause CORS restrictions. **You must run a local HTTP server.**

```bash
# 1. Clone the repository
git clone https://github.com/SAPTARSHI-coder/Portfolio.git
cd Portfolio

# 2. Run a local server
# (Using Python 3)
python -m http.server 8080

# (Using Node/NPX)
npx serve .
```
Navigate to `http://localhost:8080` in your web browser.

---

## ⚖️ License

**Copyright © 2026 Saptarshi Sadhu. All Rights Reserved.**

This repository and all of its content (including source code, 3D models, graphics, and design assets) are the exclusive property of Saptarshi Sadhu. 
No part of this project may be copied, cloned, reproduced, modified, distributed, or transmitted in any form without prior written permission.

---

## 📬 Contact & Connect

I am actively open to software engineering internships, systems/ML research collaborations, and open-source opportunities.

| Network | Link |
|---|---|
| **ORCID / Scholar** | [ORCID 0009-0009-7505-1973](https://orcid.org/0009-0009-7505-1973) · [Google Scholar](https://scholar.google.com/citations?hl=en&user=CnV674wAAAAJ) |
| **LinkedIn** | [linkedin.com/in/saptarshi-sadhu](https://www.linkedin.com/in/saptarshi-sadhu/) |
| **GitHub** | [github.com/SAPTARSHI-coder](https://github.com/SAPTARSHI-coder) |
| **Email** | [saptarshisadhuofficial@gmail.com](mailto:saptarshisadhuofficial@gmail.com) |
| **Support** | [Buy Me a Coffee](https://buymeacoffee.com/saptarshisadhu) |

---

<div align="center">
  <br/>
  <i>Designing systems that operate at real-world scale.</i>
  <br/>
  <b>Made with ⚡ by Saptarshi Sadhu</b>
</div>
