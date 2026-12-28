<!--
┌──────────────────────────────────────────────────────────────┐
│  @RajTewari01 · Biswadeep Tewari                             │
│  Japanese Minimalist Software Engineering Profile (Light)    │
└──────────────────────────────────────────────────────────────┘
-->

<!-- ▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀  HERO BENTO CARD (WASHI LIGHT)  ▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀ -->
<!-- Upload hero-shoji.svg to ./assets/hero-masthead.svg -->

<div align="center">
  <img src="./assets/hero-masthead.svg" alt="Biswadeep Tewari — Software Engineer" width="100%"/>
</div>

<br/>

<!-- ▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀  MODERN LINK DOCK  ▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀ -->
<!-- Upload btn-portfolio.svg, btn-linkedin.svg, btn-email.svg, btn-instagram.svg to ./assets/ -->

<div align="center">
  <a href="https://biswadeep.vercel.app"><img src="./assets/btn-portfolio.svg" alt="Portfolio — biswadeep.vercel.app" height="40"/></a>&nbsp;
  <a href="https://www.linkedin.com/in/biswadeep-tewari-9a93212a3"><img src="./assets/btn-linkedin.svg" alt="LinkedIn — biswadeep-tewari" height="40"/></a>&nbsp;
  <a href="mailto:tewari765@gmail.com"><img src="./assets/btn-email.svg" alt="Email — tewari765@gmail.com" height="40"/></a>&nbsp;
  <a href="https://www.instagram.com/biswadeep._dieu?dmpr=cnNyMW9lajY4NHF4"><img src="./assets/btn-instagram.svg" alt="Instagram — biswadeep._dieu" height="40"/></a>
  <br/><br/>
  <img src="https://komarev.com/ghpvc/?username=RajTewari01&style=flat&color=141413&labelColor=f7f5f0&label=PROFILE+VIEWS" height="20"/>
</div>

<br/>

<!-- ▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀  KYOTO ZEN TEMPLE & GARDEN BANNER  ▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀ -->
<!-- Upload zen-garden.svg to ./assets/kyoto-scroll.svg -->

<div align="center">
  <img src="./assets/kyoto-scroll.svg" alt="Kyoto Zen Garden — Software Engineering Craft" width="100%"/>
</div>

<br/>

<!-- ▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀  SELECTED PROJECTS (XYZ FORMAT)  ▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀ -->

<img src="./assets/divider-ma.svg" width="100%" alt=""/>

### `〇一 · Selected Projects`

<table>
<tr>
<td width="50%" valign="top">

<sub>`一 · AI MODEL SERVING`</sub>
<h4><a href="https://github.com/RajTewari01/neural_citadel">Neural Citadel</a></h4>

**Cut hardware cost by ~94%** against comparable cloud GPU instances by orchestrating **40+ AI models** (diffusion, LLMs, segmentation, speech) across **12 isolated engines** on a single **GTX 1650 (4GB VRAM)** using a centralised GPU mutex (`ResourceManager`), subprocess isolation, and a 13-router FastAPI `asyncio` gateway—running in production since 2025 with no manual intervention.

Built a 6-stage vision pipeline (`GroundingDINO → SAM2 → SegFormer → CatVTON → SCHP → inpainting`), published on Zenodo and indexed on OpenAIRE (**341 views**, **306 downloads**).

<br/>

<a href="https://doi.org/10.5281/zenodo.19187986"><img src="https://img.shields.io/badge/DOI-10.5281/zenodo.19187986-c43225?style=flat&labelColor=f7f5f0" height="20"/></a>
<img src="https://img.shields.io/badge/Python-ece8df?style=flat" height="20"/>
<img src="https://img.shields.io/badge/FastAPI-ece8df?style=flat" height="20"/>
<img src="https://img.shields.io/badge/PyTorch-ece8df?style=flat" height="20"/>

</td>
<td width="50%" valign="top">

<sub>`二 · AUTOMATION & DISTRIBUTED QUEUES`</sub>
<h4><a href="https://github.com/RajTewari01?tab=repositories">Social Management Agent</a></h4>

**Automated Instagram, X, LinkedIn, and Facebook workflows without SaaS subscription fees** by building a bring-your-own-key multi-agent system on **Celery**, **Redis**, **FastAPI**, and **LangChain**, instrumented end-to-end with **OpenTelemetry** and a live **Grafana** dashboard tracking GPU, VRAM, API latency, and engagement.

Built spam and content filtering by training a 4-model `VotingClassifier` ensemble (TF-IDF, logistic regression, linear SVM, multinomial naive Bayes) on a **300k-row** synthetic dataset alongside a custom regex rule builder.

<br/>

<img src="https://img.shields.io/badge/Celery_%2B_Redis-ece8df?style=flat" height="20"/>
<img src="https://img.shields.io/badge/OpenTelemetry-ece8df?style=flat" height="20"/>
<img src="https://img.shields.io/badge/LangChain-ece8df?style=flat" height="20"/>
<img src="https://img.shields.io/badge/Flutter_%2B_Kotlin-ece8df?style=flat" height="20"/>

</td>
</tr>
<tr>
<td width="50%" valign="top">

<sub>`三 · GESTURE CONTROL ENGINE`</sub>
<h4><a href="https://github.com/RajTewari01/Spatial_tracer">Spatial Tracer</a></h4>

**Achieved touchless OS control at native camera frame rate** with zero training data or specialized hardware by building a deterministic kinematic engine over **21 3D hand joints** and **478 facial landmarks** using **MediaPipe**.

Shipped across **3 independent platforms** with GitHub Actions CI/CD: a Python/PyQt5 desktop app, an Android/Kotlin app using `AccessibilityService` for system-wide input injection, and a WebAssembly/Three.js web app running a **4,000-particle** physics simulation.

<br/>

<img src="https://img.shields.io/badge/MediaPipe-ece8df?style=flat" height="20"/>
<img src="https://img.shields.io/badge/WebAssembly-ece8df?style=flat" height="20"/>
<img src="https://img.shields.io/badge/Kotlin-ece8df?style=flat" height="20"/>
<img src="https://img.shields.io/badge/Three.js-ece8df?style=flat" height="20"/>

</td>
<td width="50%" valign="top">

<sub>`四 · DIFFUSION INFERENCE`</sub>
<h4><a href="https://github.com/RajTewari01/image-generation">Image Gen Lite</a></h4>

**Enabled local Stable Diffusion inference on 4GB VRAM consumer GPUs** by implementing a decoupled registry pattern, subprocess memory isolation, and dynamic lazy model loading with **PyTorch** and **Diffusers**.

<br/>

<img src="https://img.shields.io/badge/Python-ece8df?style=flat" height="20"/>
<img src="https://img.shields.io/badge/PyTorch-ece8df?style=flat" height="20"/>
<img src="https://img.shields.io/badge/Diffusers-ece8df?style=flat" height="20"/>

</td>
</tr>
<tr>
<td width="50%" valign="top">

<sub>`五 · DESKTOP SOFTWARE`</sub>
<h4><a href="https://github.com/RajTewari01/galaxy-qr-generator">Galaxy QR Generator</a></h4>

**Shipped a cross-platform desktop QR generator supporting 10 UI themes and 10 data formats** by combining **PyQt5**, gradient color masks, rounded modules, `argparse` CLI flags, and automated **PyInstaller** + **GitHub Actions** CI/CD builds.

<br/>

<img src="https://img.shields.io/badge/PyQt5-ece8df?style=flat" height="20"/>
<img src="https://img.shields.io/badge/PyInstaller-ece8df?style=flat" height="20"/>
<img src="https://img.shields.io/badge/GitHub_Actions-ece8df?style=flat" height="20"/>

</td>
<td width="50%" valign="top">

<sub>`六 · WEB ENGINEERING`</sub>
<h4><a href="https://github.com/RajTewari01/portfolio">Portfolio</a> · <a href="https://biswadeep.vercel.app">Live ↗</a> &nbsp;|&nbsp; <a href="https://github.com/RajTewari01/link_tree">Link Tree</a> · <a href="https://link-tree-delta-three.vercel.app">Live ↗</a></h4>

**Replaced commercial link-in-bio services and third-party trackers** by building a personal software engineering portfolio and self-hosted link directory with **TypeScript** and **Next.js** on **Vercel**.

<br/>

<img src="https://img.shields.io/badge/TypeScript-ece8df?style=flat" height="20"/>
<img src="https://img.shields.io/badge/Next.js-ece8df?style=flat" height="20"/>
<img src="https://img.shields.io/badge/Vercel-ece8df?style=flat" height="20"/>

</td>
</tr>
</table>

<br/>

<!-- ▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀  CREDENTIALS & LEADERSHIP  ▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀ -->

<img src="./assets/divider-ma.svg" width="100%" alt=""/>

### `〇二 · Credentials & Community`

<table>
<tr>
<td width="50%" valign="top">

**Certifications**

- **IBM SkillsBuild** — *Generative AI in Action* (Dec 2026) · [Verify ↗](https://www.credly.com/badges/7d6403f4-515c-431c-a270-5c8ae8b256dd)
- **Google Cloud** — 30+ Skill Badges (ML APIs, AI Agents with ADK, Gemini Enterprise, BigQuery, Kubernetes)
- **Microsoft Azure** — Generative AI Agents with Azure AI Foundry + 3 GitHub Actions CI/CD certifications
- **NVIDIA** — Deploy Faster Generative AI Models · **Deloitte Australia** — Data Analytics Simulation

</td>
<td width="50%" valign="top">

**Leadership & Open Source**

- **Google Campus Ambassador** — MAKAUT (2026)
- **GSSoC Ambassador, Contributor & Chapter Lead** — GirlScript Summer of Code (2026)
- **Gatsby Open Source** — Authored Legacy Infrastructure PR #39522
- **Microsoft Agents League Hackathon** — AI Agents Track (06/2026)

</td>
</tr>
</table>

<br/>

<!-- ▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀  ENGINEERING STACK  ▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀ -->

<img src="./assets/divider-ma.svg" width="100%" alt=""/>

### `〇三 · Engineering Stack`

<table>
<tr>
<td width="25%" valign="top">
<strong>Languages</strong><br/><br/>
<code>Python</code> <code>C++</code><br/>
<code>Kotlin</code> <code>Dart</code><br/>
<code>TypeScript</code> <code>JS</code><br/>
<code>SQL</code> <code>Cython</code>
</td>
<td width="25%" valign="top">
<strong>Systems</strong><br/><br/>
<code>Subprocess Isolation</code><br/>
<code>IPC</code> <code>Mutex / Locks</code><br/>
<code>CUDA / VRAM</code><br/>
<code>asyncio</code> <code>WebAssembly</code>
</td>
<td width="25%" valign="top">
<strong>ML &amp; Vision</strong><br/><br/>
<code>PyTorch</code> <code>TensorFlow</code><br/>
<code>llama.cpp</code> <code>Stable Diffusion</code><br/>
<code>SAM2</code> <code>GroundingDINO</code><br/>
<code>MediaPipe</code> <code>OpenCV</code>
</td>
<td width="25%" valign="top">
<strong>Cloud &amp; Infra</strong><br/><br/>
<code>Docker</code> <code>Kubernetes</code><br/>
<code>Redis</code> <code>Celery</code><br/>
<code>FastAPI</code> <code>OpenTelemetry</code><br/>
<code>GCP (BigQuery, GKE, Vertex)</code>
</td>
</tr>
</table>

<br/>

<!-- ▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀  ACTIVITY (LIGHT WASHI PALETTE)  ▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀ -->

<img src="./assets/divider-ma.svg" width="100%" alt=""/>

### `〇四 · Contribution Activity`

<div align="center">

<picture>
  <source media="(max-width: 640px)" srcset="./assets/github-stats.svg" width="100%"/>
  <img width="49%" src="./assets/github-stats.svg" alt="GitHub Commits &amp; Overview — @RajTewari01"/>
</picture>
<picture>
  <source media="(max-width: 640px)" srcset="https://streak-stats.demolab.com?user=RajTewari01&background=ffffff&border=e3dfd7&ring=141413&fire=c43225&currStreakLabel=c43225&sideNums=1c1b18&currStreakNum=1c1b18&dates=7a7368&sideLabels=5c574f&stroke=e3dfd7" width="100%"/>
  <img width="49%" src="https://streak-stats.demolab.com?user=RajTewari01&background=ffffff&border=e3dfd7&ring=141413&fire=c43225&currStreakLabel=c43225&sideNums=1c1b18&currStreakNum=1c1b18&dates=7a7368&sideLabels=5c574f&stroke=e3dfd7" alt="GitHub Contribution Streak — @RajTewari01"/>
</picture>

<br/>

<picture>
  <source media="(max-width: 640px)" srcset="./assets/yearly-commits.svg" width="100%"/>
  <img width="49%" src="./assets/yearly-commits.svg" alt="Yearly Contribution Momentum (2024–2026)"/>
</picture>
<picture>
  <source media="(max-width: 640px)" srcset="./assets/top-languages.svg" width="100%"/>
  <img width="49%" src="./assets/top-languages.svg" alt="Language Footprint Across 44 Repositories"/>
</picture>

<br/><br/>

<img width="99%" src="https://ghchart.rshah.org/c43225/RajTewari01" alt="52-Week GitHub Contribution Heatmap — @RajTewari01"/>

<br/><br/>

<img width="99%" src="https://github-readme-activity-graph.vercel.app/graph?username=RajTewari01&bg_color=ffffff&color=5c574f&line=141413&point=c43225&area=true&area_color=f4f2ec&title_color=1c1b18&border_color=e3dfd7&custom_title=Contribution%20Activity" alt="30-Day Contribution Activity"/>

</div>

<br/>

<!-- ▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀  FOOTER  ▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀ -->

<div align="center">

<sub>
  <a href="https://biswadeep.vercel.app">Portfolio</a> &nbsp;·&nbsp;
  <a href="https://biswadeep.pythonanywhere.com">Archive</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/biswadeep-tewari-9a93212a3">LinkedIn</a> &nbsp;·&nbsp;
  <a href="https://www.instagram.com/biswadeep._dieu?dmpr=cnNyMW9lajY4NHF4">Instagram</a> &nbsp;·&nbsp;
  <a href="mailto:tewari765@gmail.com">Email</a> &nbsp;·&nbsp;
  <a href="https://www.buymeacoffee.com/biswadeep">Buy Me a Coffee</a>
</sub>

<br/><br/>

<sub>匠 · written with care.</sub>

</div>
