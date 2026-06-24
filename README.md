<h1 align="center">Sandeep Vinay Senthil Kumar</h1>

<p align="center">
  <b>Computer Science + Machine Learning @ Carnegie Mellon</b><br/>
  🔬 ML Researcher @ <a href="https://autonlab.org">CMU Auton Lab</a> &nbsp;·&nbsp; 🚀 Founder @ Labyrnt &nbsp;·&nbsp; 📍 Pittsburgh, PA
</p>

<p align="center">
  I build AI systems end-to-end — from multimodal deep learning for hospital outbreak detection,<br/>
  to real-time anomaly detection at the edge, to developer tools that make ML <i>reliable</i>.
</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
  <img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white"/>
  <img alt="CUDA" src="https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white"/>
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/>
  <img alt="Kafka" src="https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white"/>
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white"/>
  <img alt="React" src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB"/>
</p>

---

## 💼 Experience

**🔬 [CMU Auton Lab](https://autonlab.org) — Undergraduate ML Researcher** &nbsp;<sub>Mar 2026 – Present</sub>
Extending a **CHIL 2025**–published multimodal deep-learning framework (PyTorch) to cluster **4,924 hospital bacterial isolates** across 18 species for automated outbreak detection — **+11% macro-F1** across 453K isolate pairs by fusing MLP encoders over time-windowed EHR data with CNN encoders on MALDI mass spectra; **0.896 detection AUC**.

**🚀 Labyrnt — Founder** &nbsp;<sub>Jan 2025 – Present</sub>
Built a multivariate anomaly-detection engine (River ML, Half-Space Trees + ADWIN drift) across **68 sensors over 4 cold-chain warehouses**, cutting false-positive alerts **35%**; architected a 3-tier LLM + RAG multilingual reporting pipeline that trimmed estimated energy costs **15%**.

**⚙️ Asta Innosys (Singapore) — Backend Engineer Intern** &nbsp;<sub>May – Aug 2025</sub>
Redesigned real-time telemetry ingestion for a **1,300-room, 5,000-sensor IoT** deployment — per-room filtering latency **800ms → 85ms** (hierarchical MQTT schema), message loss **8% → <0.1%** (RabbitMQ queueing), sensor-to-actuator latency **3–5s → <1s**.

---

## 🚀 Featured Projects

### 🧭 AgentDiff &nbsp;·&nbsp; <sub>*capstone*</sub>
**Behavioral regression testing for Python AI-agent systems — any LLM provider, any framework, none required.**

When you change an agent's prompts, model, or routing code, the output often still *looks* fine while the **internal behavior silently shifts**. AgentDiff captures **every** LLM call at the transport layer (httpx/requests monkey-patching + SDK shims, deduped via ContextVars) and maps each behavioral delta back to the **exact code or prompt change** that caused it — **100% causal-attribution accuracy across 50 controlled scenarios, <1 ms capture overhead, 8 LLM providers.**

`Python` · `HTTP-level capture` · `SQLite` · `deterministic git-diff causal engine` · `React + TypeScript dashboard`

> 🚧 **Launching soon** — polished dashboard + full demo in the works.

---

### 🦺 [anomalai](https://github.com/Svkayy/anomalai) &nbsp;·&nbsp; computer-vision workplace-safety platform
Real-time hazard analysis: **SAM2 parallel-grid segmentation → CLIP zero-shot labeling → safety classification → Gemini hazard reports** grounded in OSHA via RAG.

`Python` · `CoreML SAM2` · `CLIP` · `Gemini VLM` · `RAG` · `Flask`

<a href="https://github.com/Svkayy/anomalai"><img src="https://raw.githubusercontent.com/Svkayy/anomalai/main/docs/demo/segmentation.png" width="520" alt="anomalai segmentation demo"/></a>

---

### 💃 [moveify](https://github.com/Svkayy/moveify) &nbsp;·&nbsp; AI dance-sync coach
Upload two dance clips → it **audio-aligns** them, scores every limb frame-by-frame with **MediaPipe pose estimation**, and returns a **Gemini coaching review**.

`Python` · `MediaPipe pose` · `librosa / scipy audio DSP` · `OpenCV` · `Gemini`

<a href="https://github.com/Svkayy/moveify"><img src="https://raw.githubusercontent.com/Svkayy/moveify/main/docs/demo/demo.gif" width="520" alt="moveify dance-sync demo"/></a>

---

### 🛰️ SmartMonitor &nbsp;·&nbsp; real-time spatial safety monitor
Live camera feed → **YOLOv8 detection → DINOv2 zone localization → per-zone threat → WebSocket → 3D floor-plan dashboard**, with a Gemini VLM that auto-analyzes escalations and an assistant grounded in live state.

`Python` · `YOLOv8` · `DINOv2` · `FastAPI + WebSocket` · `React + Smplr.js 3D`

> 🔒 Private — available on request.

---

## 🛠️ Tech Stack

**Languages** &nbsp; Python · C · Java · SQL · JavaScript / TypeScript · OCaml
**AI / ML** &nbsp; PyTorch · scikit-learn · HuggingFace · Sentence-Transformers · CLIP · SAM2 · YOLOv8 · DINOv2 · MediaPipe · CUDA · NumPy · W&B
**LLMs / Agents** &nbsp; Gemini · OpenAI · Anthropic · RAG · River ML · HTTP-level tracing
**Backend / Infra** &nbsp; FastAPI · Kafka · RabbitMQ · Redis · MQTT · Docker · AWS · PostgreSQL · MongoDB · Supabase · WebSockets · Git
**Frontend** &nbsp; React · Vite · Tailwind · Smplr.js

---

## 📊 GitHub

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=Svkayy&show_icons=true&hide_border=true&theme=tokyonight&include_all_commits=true&count_private=true"/>
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Svkayy&layout=compact&hide_border=true&theme=tokyonight&langs_count=8"/>
</p>

---

## 🤝 Connect

📫 &nbsp;**sandeepvinay03@gmail.com** &nbsp;·&nbsp; 💼 &nbsp;[linkedin.com/in/sandeepvinay-sk](https://www.linkedin.com/in/sandeepvinay-sk) &nbsp;·&nbsp; 🔬 &nbsp;[CMU Auton Lab](https://autonlab.org)
