<div align="center">

# CycloneGuard

### Anticipate. Protect. Respond. 72 hours before landfall.

[![Next.js](https://img.shields.io/badge/Frontend-Next.js_14-black?style=for-the-badge&logo=next.js)](https://nextjs.org/)
[![FastAPI](https://img.shields.io/badge/Backend-FastAPI-009688?style=for-the-badge&logo=fastapi)](https://fastapi.tiangolo.com/)
[![PostGIS](https://img.shields.io/badge/Database-PostgreSQL_%2B_PostGIS-336791?style=for-the-badge&logo=postgresql)](https://postgis.net/)
[![Gemini](https://img.shields.io/badge/AI-Gemini_2.5_Flash-8E75B2?style=for-the-badge&logo=google)](https://aistudio.google.com/)

**An AI powered cyclone impact and infrastructure vulnerability forecaster for coastal communities.**

[Live Command Center](https://cycloneguard.vercel.app) &nbsp;|&nbsp; [Backend API Docs](https://cycloneguard-api.onrender.com/docs) &nbsp;|&nbsp; [Health Diagnostics](https://cycloneguard-api.onrender.com/api/v1/health)

</div>

## Overview

| | |
|:---|:---|
| Hackathon | Build with AI: Code for Communities, Second Edition |
| Team | Uday Mahajan and Pradnya Chaudhari |
| Production | [cycloneguard.vercel.app](https://cycloneguard.vercel.app) |
| Operating cost | $0 per month on free tier serverless infrastructure |

## The problem

During severe tropical cyclones in the Bay of Bengal and the Arabian Sea, infrastructure failures cascade hours before landfall.

* **Access isolation.** Bridges and roads feeding critical hospitals flood six to eight hours before landfall, cutting off ICU logistics.
* **Grid failure.** Unplanned submersion of 33 kV substations causes short circuits and statewide blackouts.
* **Relief delays.** Conventional disaster insurance and relief funds take more than 45 days after landfall to process claims.

## The approach

CycloneGuard moves disaster management from reactive relief to anticipatory defence.

1. **Hydrodynamic surge modelling** on NASADEM 30 m elevation data.
2. **PostGIS spatial intersection** of flood polygons with hospitals, substations, shelters and bridges.
3. **Grounded Gemini reasoning** that turns the exposure matrix into grid tripping schedules, evacuation priorities and multilingual bulletins.
4. **Parametric finance** that authorises relief payouts before landfall once physical thresholds are breached.

## Capabilities

### Geospatial and marine command

* Interactive 3D globe built with MapLibre GL and Deck.gl, centred on the Bay of Bengal
* Cyclone track trajectory, storm eye marker and 50 km to 200 km range rings
* 3D surge polygons masked by elevation, shaded by inundation depth
* Command Center and Live Marine Telemetry view modes
* Live cloud reflectivity and precipitation radar layers
* Landfall countdown with a colour coded severity banner
* Telemetry gauges for sustained wind, pressure drop, wave height and ocean currents

### Spatial engine and simulation

* Infrastructure risk pins for substations, hospitals, shelters and bridges
* Parametric re simulation sliders for wind speed (80 to 260 km/h) and central pressure (900 to 1000 hPa)
* PostGIS `ST_Intersects` exposure engine with depth calculation
* Grid tripping protocol manager that tracks each substation as live or isolated

### AI reasoning

* Gemini 2.5 Flash agent constrained to strict Pydantic JSON function calling
* Emergency public bulletins generated in English and Odia

### Response, finance and operations

* Common Alerting Protocol (CAP 1.2) XML message generator
* Alert dispatch through the Telegram Bot API and a live console feed
* Streaming telemetry terminal for surge extrusions, grid trips and buoy logs
* Parametric insurance evaluator for pre landfall payouts
* Responsive layout for field use on tablets and phones
* Public health check endpoint and interactive OpenAPI documentation

## Architecture

```mermaid
graph TD
    A[Public weather feeds<br/>Open Meteo, NOAA] -->|Async polling| B[FastAPI backend<br/>Render]
    C[Google Earth Engine<br/>NASADEM 30 m] -->|Surge polygon mask| B
    B -->|Async SQLAlchemy, asyncpg| D[(Supabase PostgreSQL<br/>with PostGIS)]
    D -->|ST_Intersects| E[Exposed asset matrix<br/>Substations, hospitals, shelters]
    E -->|Structured prompt and schema| F[Gemini 2.5 Flash]
    F -->|Structured JSON| B
    B -->|REST API| G[Next.js 14 frontend<br/>Vercel]
    B -->|Alerts| H[Telegram Bot API]
    B -->|CAP 1.2 XML| I[Command terminals]
    G -->|MapLibre, Deck.gl| J[Incident commander dashboard]
```

## Technology

| Component | Technology | Provider |
|:---|:---|:---|
| Frontend | Next.js 14 (App Router), TypeScript, MapLibre GL JS, Deck.gl, Tailwind CSS, shadcn/ui | Vercel |
| Backend | FastAPI (Python 3.11), Uvicorn, async SQLAlchemy 2.0, Pydantic v2, GeoAlchemy2 | Render |
| Database | PostgreSQL 15 with PostGIS | Supabase |
| AI reasoning | Gemini 2.5 Flash | Google AI Studio |
| Earth data | NASADEM 30 m, Open Meteo, NOAA IBTrACS | Google Earth Engine |
| Alerting | Telegram Bot API, CAP 1.2 XML | Telegram |

## API

| Method | Endpoint | Description |
|:---|:---|:---|
| GET | `/api/v1/health` | Diagnostic check for PostgreSQL, PostGIS and tables |
| GET | `/api/v1/storms/active` | Active cyclonic systems |
| POST | `/api/v1/storms/seed-demo` | Seed a synthetic cyclone approaching the Odisha coast |
| POST | `/api/v1/surge/simulate` | Run the surge polygon calculation |
| GET | `/api/v1/infrastructure/exposed/{sim_id}` | PostGIS exposure query for a simulation |
| POST | `/api/v1/infrastructure/seed-demo` | Seed ten critical assets |
| POST | `/api/v1/gemini/analyze` | Run the cascade risk reasoning engine |
| POST | `/api/v1/alerts/dispatch` | Send an advisory through Telegram and CAP |
| POST | `/api/v1/insurance/evaluate/{storm_id}` | Evaluate the parametric trigger and release a payout |

## Running locally

Prerequisites: Node.js 18 or later and Python 3.11.

```bash
git clone https://github.com/Uday-Mahajan-Dev/cycloneguard.git
cd cycloneguard
```

Backend:

```bash
cd backend
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env             # set DATABASE_URL, GOOGLE_AI_API_KEY and Earth Engine credentials
uvicorn main:app --reload --port 8000
```

The API runs at `http://localhost:8000`, with documentation at `http://localhost:8000/docs`.

Frontend:

```bash
cd frontend
npm install
echo "NEXT_PUBLIC_API_URL=http://localhost:8000" > .env.local
npm run dev
```

The dashboard runs at `http://localhost:3000`.

## Team

* **Uday Mahajan**, backend, spatial analysis engine and AI reasoning
* **Pradnya Chaudhari**, frontend and 3D command centre interface

Built for Build with AI: Code for Communities, Second Edition. Thanks to Google AI Studio, Supabase, Vercel and Render for the free tier infrastructure that makes anticipatory disaster defence accessible to every coastal community.
