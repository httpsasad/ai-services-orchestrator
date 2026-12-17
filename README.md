<div align="center">

# 🤖 KhidmatAI
### Live Agentic Service Orchestrator

[![Status](https://img.shields.io/badge/Status-Active-success.svg)](https://github.com/)
[![Platform](https://img.shields.io/badge/Platform-Flutter%20%7C%20Web-blue.svg)](https://flutter.dev/)
[![Backend](https://img.shields.io/badge/Backend-FastAPI%20%7C%20Python-green.svg)](https://fastapi.tiangolo.com/)
[![AI](https://img.shields.io/badge/AI-Google%20Gemini-orange.svg)](https://ai.google.dev/)
[![License](https://img.shields.io/badge/License-MIT-purple.svg)](LICENSE)

**An intelligent multi-agent AI platform that matches natural language service requests to real-world providers using Google Places, Gemini AI, and OpenStreetMap.**

[Features](#-features) • [Architecture](#-architecture) • [Tech Stack](#️-tech-stack) • [Setup](#️-local-setup) • [Docker](#-docker) • [API Docs](#-api-reference)

</div>

---

## 🌟 Overview

**KhidmatAI** lets users find nearby service providers simply by typing in their own words — in English or Urdu (e.g., *"mujhe AC mechanic chahiye"* or *"I need a plumber urgently"*). The backend orchestrates multiple specialized AI agents that extract intent, query live maps, match the best provider, and commit the booking — all in real time.

The project ships a **FastAPI backend** with an embedded glassmorphic web UI, a **Flutter mobile app** with an interactive live map, and full **Firebase Firestore** persistence.

---

## ✨ Features

- 🧠 **Gemini-Powered NLP** — deep intent extraction, urgency detection, and optimal search term generation via Google's Gemini API
- 🤖 **Multi-Agent Orchestration** — five specialized agents work together:
  - **Linguist Agent** — parses context and urgency from the user query
  - **Matchmaker Agent** — determines optimal provider criteria
  - **Planner Agent** — checks schedule availability and resolves conflicts
  - **Executor Agent** — commits transactions and bookings to Firestore
  - **Concierge Agent** — triggers UI updates and user notifications
- 🌍 **Live Geospatial Routing** — real-world businesses fetched from **Google Places API** and **OSM Overpass** with distance calculation
- 📱 **Cross-Platform UI**:
  - Flutter mobile app with `flutter_map`, one-tap WhatsApp / phone redirects
  - FastAPI web interface (glassmorphic, Leaflet.js maps) served directly from the backend
- 📅 **Automated Booking Engine** — appointment booking with Firebase Firestore persistence
- 🐳 **Docker Ready** — single command to containerize and deploy
- 🔐 **Secure Tunneling** — Cloudflared integration for local-to-public HTTPS routing

---

## 🧠 Architecture

```mermaid
graph TD
    A["User Query: 'AC Mechanic kal subah'"] --> B[Linguist Agent]
    B -- Extracts Intent & Urgency --> C[Matchmaker Agent]
    C -- Queries Real APIs --> D[Google Places API / OSM Overpass]
    D -- Returns Candidates --> E[Planner Agent / Availability Engine]
    E -- Filters via Decision Tree --> F{Slot available?}
    F -- Yes --> G[Executor Agent]
    F -- No --> H[Fallback to Next Provider]
    H --> G
    G -- Commits Transaction --> I[Firebase Firestore]
    G --> J[Concierge Agent]
    J -- Generates Notifications --> K[Real-time UI Updates]
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python 3.10+, FastAPI, Uvicorn |
| AI Engine | Google Generative AI (Gemini) |
| Database | Firebase Firestore |
| Maps / Geo | Google Places API, OSM Overpass, Haversine formula |
| Mobile App | Flutter (Dart), `flutter_map`, `geolocator` |
| Web UI | HTML5, Vanilla CSS (Glassmorphism), Leaflet.js |
| Deployment | Docker, Cloudflared Tunnel |

---

## ⚙️ Local Setup

### Prerequisites

- Python 3.10+
- Flutter SDK (for mobile app)
- A Google Cloud project with **Places API** and **Gemini API** enabled
- A Firebase project with Firestore enabled

---

### 1 — Backend & Web Interface

```bash
# Clone the repo
git clone https://github.com/httpsasad/ai-services-orchestrator.git
cd ai-services-orchestrator

# Create and activate virtual environment
python -m venv .venv
source .venv/bin/activate        # macOS/Linux
# .venv\Scripts\activate         # Windows

# Install dependencies
pip install -r requirements.txt
```

Create a `.env` file in the project root:

```env
GOOGLE_API_KEY=your_google_places_api_key_here
GEMINI_API_KEY=your_google_gemini_api_key_here
```

> **Firebase Auth:** Place your `serviceAccountKey.json` in the project root for local Firebase authentication (never commit this file).

Run the server:

```bash
uvicorn main:app --reload
```

The web interface is now live at **`http://127.0.0.1:8000`**.

---

### 2 — Expose Backend via Cloudflare Tunnel (for Flutter)

```bash
cloudflared tunnel --url http://127.0.0.1:8000
```

Copy the generated `https://<your-tunnel>.trycloudflare.com` URL — you'll need it for the Flutter app.

---

### 3 — Flutter Mobile App

```bash
cd lib   # or your Flutter project root

flutter pub get

# Update the backend URL in lib/main.dart with your tunnel URL, then:
flutter run
```

---

## 🐳 Docker

Build and run the backend as a container:

```bash
docker build -t khidmatai .
docker run -p 8000:8000 --env-file .env khidmatai
```

The API is available at `http://localhost:8000`.

---

## 📡 API Reference

Interactive Swagger docs are auto-generated at **`http://127.0.0.1:8000/docs`**.

Key endpoints:

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/query` | Submit a natural language service request |
| `GET` | `/providers` | List matched providers for a query |
| `POST` | `/book` | Create a booking with a provider |
| `GET` | `/bookings/{id}` | Retrieve booking status |

---

## 🔒 Security

- **Never commit** `.env` or `serviceAccountKey.json` — both are in `.gitignore`
- API keys are loaded at runtime via `python-dotenv`
- For production, use verified named Cloudflare Tunnels or deploy on **Google Cloud Run** for managed HTTPS

---

## 📁 Project Structure

```
KhidmatAI/
├── main.py                  # FastAPI app — agents, routes, web UI
├── requirements.txt         # Python dependencies
├── Dockerfile               # Container definition
├── .env                     # API keys (not committed)
├── .gitignore
├── lib/
│   └── main.dart            # Flutter mobile app
└── android/
    └── app/src/main/
        └── AndroidManifest.xml
```

---

## 🤝 Contributing

Pull requests are welcome! For major changes, please open an issue first to discuss what you'd like to change.

1. Fork the repository
2. Create your branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

<div align="center">
  <i>Built with ❤️ using Google Gemini AI</i>
</div>
