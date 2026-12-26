# Say "00" Cam

A voice-activated AI camera in the browser. Say **"Say Cheese"** (or "Say Stone", "Say Candy") and the camera takes a photo, then transforms the main subject into that material or form.

**▶ Live demo: <https://say-00-cam.cowcowwow.kr>**

[![Live Demo](https://img.shields.io/badge/▶_Live_Demo-say--00--cam.cowcowwow.kr-ff375f?style=for-the-badge&logo=googlechrome&logoColor=white)](https://say-00-cam.cowcowwow.kr)
[![CI](https://github.com/mommocmoc/say-00/actions/workflows/ci.yml/badge.svg)](https://github.com/mommocmoc/say-00/actions/workflows/ci.yml)
[![Studio Cowcowwow](https://img.shields.io/badge/Studio-Cowcowwow-0a84ff?style=for-the-badge)](https://cowcowwow.kr)
[![Google ADK 2.0](https://img.shields.io/badge/Google_ADK-2.0_Graph-6366f1?style=for-the-badge&logo=google)](https://adk.dev)
[![Gemini AI](https://img.shields.io/badge/Gemini_AI-gemini--3.1--flash--lite--image-a855f7?style=for-the-badge&logo=google-gemini)](https://ai.google.dev)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.141-10b981?style=for-the-badge&logo=fastapi)](https://fastapi.tiangolo.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)

## Try it

Open <https://say-00-cam.cowcowwow.kr>, allow camera and microphone access, and say **"Say Cheese"**. Korean commands such as **"세이 치즈"** also work.

Speech recognition uses the Web Speech API, so Chrome, Edge, or Safari works best. Camera access requires HTTPS.

## Overview

Say "00" Cam is an iOS-style, voice-activated AI camera and a personal project by Studio Cowcowwow. When you say **"Say [subject]"**, it captures a photo and redraws the main subject in the requested form or material, keeping the original composition and background. It uses a Google ADK 2.0 graph workflow and Gemini multimodal image generation.

## Features

1. **Continuous voice activation.** The Web Speech API listens for "Say [subject]" in the background and triggers the shutter automatically. Only final recognition results count, so partial words don't cause repeated shots.
2. **Two-stage safety guardrail (ADK 2.0 graph node).** A local keyword blocklist rejects unsafe requests instantly, and an optional Gemini check reviews context before any image is generated.
3. **Subject transformation with Gemini.** `gemini-3.1-flash-lite-image` regenerates the main subject while preserving the composition and background.
4. **iOS-style camera UI and gallery.** Full-screen viewfinder, shutter ring, front/back camera switch, and a slide-up sheet to compare the original and transformed photos and download them. Thumbnails are compressed so the gallery stays within browser storage limits.

## Architecture

```mermaid
flowchart TD
    A["Webcam Feed + Mic Stream"] -->|Web Speech API| B{"Detect Say Keyword"}
    B -->|Trigger Detected| C["Auto Flash Shutter + Capture Frame"]
    C --> D["POST /api/transform"]
    
    subgraph ADK 2.0 Graph Workflow
        D --> E["1. Safety Guardrail Node"]
        E -->|Unsafe / Inappropriate| F["Return Block Reason Toast"]
        E -->|Safe| G["2. NanoBanana Transform Node"]
        G -->|Gemini 3.1 Flash Lite Image| H["Generate Transformed Image"]
        H --> I["3. Format Output Node"]
    end
    
    I --> J["iOS Slide-Up Sheet: Before & After View"]
    F --> K["iOS Camera Toast: Guardrail Alert"]
```

---

## Directory Structure

```text
say-00/
├── AGENT.md                       # Project agent specification & style guide
├── README.md                      # Documentation
├── LICENSE                        # MIT License file
├── requirements.txt               # Runtime dependencies
├── requirements-dev.txt           # Test & lint dependencies
├── pytest.ini                     # Pytest configuration (asyncio auto mode)
├── .env.example                   # Environment variable template
├── Dockerfile                     # Cloud Run production image
├── cloudbuild.yaml                # GCP CI/CD build & deploy pipeline
├── deploy.sh                      # One-click Cloud Run deploy (Secret Manager)
├── Procfile                       # Render / Heroku process definition
├── backend/
│   ├── main.py                    # FastAPI REST API & Static File Server
│   ├── agent.py                   # ADK 2.0 Agent Entrypoint (root_agent, runner)
│   └── services/
│       ├── safety_service.py      # ADK Guardrail Node (Blocklist & LLM Moderation)
│       ├── profanity_words.json   # 4-category bilingual blocklist dataset
│       └── nanobanana_service.py  # Gemini Image Engine (gemini-3.1-flash-lite-image)
├── frontend/
│   ├── index.html                 # iOS Native Camera UI Layout
│   ├── style.css                  # iOS Design System, Animations & Glassmorphism
│   └── app.js                     # Speech recognition, Camera controls & Sheet Modals
├── tests/
│   ├── conftest.py                # Offline fixtures (no Gemini call required)
│   ├── test_safety_service.py     # Blocklist guardrail coverage
│   └── test_agent_graph.py        # ADK graph edge-routing coverage
└── scripts/
    └── download_datasets.py       # Rebuilds the open-source blocklist dataset
```

---

## Quick Start

### 1. Virtual environment

```bash
cd say-00
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 2. Gemini API key

Copy `.env.example` to `.env` and add your own Gemini API key:

```env
GEMINI_API_KEY=your_gemini_api_key_here
```

### 3. Run

```bash
uvicorn backend.main:app --host 127.0.0.1 --port 8000 --reload
```

Open <http://127.0.0.1:8000>.

### 4. Tests and lint

```bash
pip install -r requirements-dev.txt
pytest          # 14 tests, fully offline, no API key needed
flake8 backend/ tests/
```

The tests never call Gemini. The blocklist guardrail short-circuits before any network call, and the ADK graph tests stub the service layer to verify edge routing, including that blocked keywords never reach the transform node.

## Project Info & License

- **Author:** JaeHwan So — [Studio Cowcowwow](https://cowcowwow.kr)
- **License:** [MIT](LICENSE)
