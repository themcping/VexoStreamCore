<p align="center">
  <img src="assets/logo.png" alt="VexoStream Core" width="160" />
</p>

<h1 align="center">VexoStream Core</h1>

<p align="center">
  <strong>High-speed Python media extraction, metadata normalization, and streaming backend powering the VexoStream platform.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10%2B-378eff?style=for-the-badge&logo=python&logoColor=white&labelColor=0b0d13" alt="Python 3.10+" />
  <img src="https://img.shields.io/badge/Role-Extraction%20Engine-51c672?style=for-the-badge&labelColor=0b0d13" alt="Role" />
  <img src="https://img.shields.io/badge/Deploy-Railway%20%7C%20Render%20%7C%20Docker%20%7C%20VPS-f5ae39?style=for-the-badge&labelColor=0b0d13" alt="Deploy" />
</p>

---

## Overview

VexoStream Core is the high-speed Python 3.10+ backend responsible for catalog discovery, metadata normalization, poster resolution, and playable stream extraction across the VexoStream ecosystem.

Designed to sit cleanly behind Cloudflare edge proxy workers, it delivers consistent JSON payloads with resilient upstream retry handling.

## Core Features

- **Python 3.10+ Compatible Async Runtime:** Verified across Python 3.10, 3.11, and 3.12 with FastAPI and Uvicorn.
- **Asynchronous Media Extraction:** Fast concurrent resolution of titles, episodes, artwork, and stream endpoints.
- **Edge-Ready JSON API:** Clean, predictable response schemas tailored for Cloudflare Worker caching and proxying.
- **Multi-Platform Deployment:** Ready out of the box for Railway (`railway.json`), Render (`render.yaml`), Docker / Docker Compose (`Dockerfile`, `docker-compose.yml`), and Linux VPS (`deploy/vexostream.service.example`).

## Quick Start

### Docker Compose
```bash
docker compose up -d --build
```

### Local / VPS (Python 3.10+)
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn server:app --host 0.0.0.0 --port 8000 --proxy-headers --forwarded-allow-ips='*'
```

## License & Maintainer

Created and maintained by **oryvexofficial** (`@TernuxPJ`) under the **Proprietary / Private License**.
