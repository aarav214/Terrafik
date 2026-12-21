<!-- <h1 align="center">mapcn</h1>

<p align="center">
  Free & open-source, ready-to-use, customizable map components for React.<br/> 
  Zero config. One command setup. Built on <a href="https://maplibre.org/">MapLibre GL</a>, styled with <a href="https://tailwindcss.com/">Tailwind</a>, works seamlessly with <a href="https://ui.shadcn.com/">shadcn/ui</a>.
</p>

<p align="center">
  <a href="https://mapcn.dev/docs">Get Started</a> ·
  <a href="https://mapcn.dev/docs/installation">Installation</a> ·
  <a href="https://mapcn.dev/docs/basic-map">Components</a>
</p>

<br />

<p align="center">
  <a href="https://vercel.com/oss">
    <img alt="Vercel OSS Program" src="https://vercel.com/oss/program-badge.svg" />
  </a>
</p>

<p align="center">
  <img src="public/banner.png" alt="mapcn banner" />
</p>

## Features

- 🎨 **Theme-aware** — Automatically adapts to light/dark mode
- 🎯 **Zero config** — Works out of the box with sensible defaults
- 📦 **shadcn/ui compatible** — Uses the same patterns and styling conventions
- 🗺️ **MapLibre GL powered** — Full access to MapLibre's powerful mapping capabilities
- 🧩 **Composable** — Build complex map UIs with simple, declarative components
- 📍 **Markers & Popups** — Rich marker system with popups, tooltips, and labels
- 🛤️ **Routes** — Draw routes and paths on your maps
- 🎮 **Controls** — Zoom, compass, locate, and fullscreen controls

## Basemap Terms of Service

This project uses [CARTO Basemaps](https://docs.carto.com/faqs/carto-basemaps) which are based on OpenStreetMap data.

- **Commercial use**: Requires a CARTO Enterprise license. [Request a demo](https://carto.com/request-live-demo) for pricing details.
- **Non-commercial use**: Free for CARTO grantees under their [basemap terms](https://carto.com/legal/bmap).
- **Alternative**: You can switch to [OpenStreetMap](https://www.openstreetmap.org/) tiles or any other MapLibre-compatible tile provider (MapTiler, Stadia Maps, etc).

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

MIT License - see the [LICENSE](LICENSE) file for details.

## Star History

<a href="https://www.star-history.com/#AnmolSaini16/mapcn&type=date&legend=top-left">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=AnmolSaini16/mapcn&type=date&theme=dark&legend=top-left" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=AnmolSaini16/mapcn&type=date&legend=top-left" />
   <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=AnmolSaini16/mapcn&type=date&legend=top-left" />
 </picture>
</a> -->

<div align="center">

# Terrafik

**A smart road-insight platform for discovering places, planning routes, and detecting road issues with machine learning.**

[![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=nextdotjs)](https://nextjs.org)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](https://react.dev)
[![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![MapLibre](https://img.shields.io/badge/MapLibre-GL-7B72E9)](https://maplibre.org)
[![Supabase](https://img.shields.io/badge/Supabase-Auth%20%26%20Data-3FCF8E?logo=supabase&logoColor=white)](https://supabase.com)

</div>

## Overview

Terrafik combines an interactive map experience with a FastAPI and PyTorch backend for civic road monitoring. The web application supports location search, map navigation, place popups, route visualization, and reusable map components. The backend authenticates users, runs road-image inference, stores prediction history, and prepares structured issue reports.

## Key Features

- **Interactive mapping** — MapLibre-powered navigation with zoom, location, compass, and fullscreen controls.
- **Place search** — Search OpenStreetMap locations through a debounced geocoding interface.
- **Directions** — Geocode a starting point, calculate a driving route with OSRM, and display distance and duration.
- **Road issue detection** — Classifies uploaded images as `garbage`, `potholes`, or `waterlogging` using a local PyTorch model.
- **Prediction history** — Persists authenticated prediction results in Supabase.
- **Issue reporting** — Creates location-aware complaint details and supports optional Groq-based report generation.
- **Secure API** — Supabase Bearer-token authentication, protected routes, CORS configuration, and request rate limiting.
- **Reusable component library** — Map, markers, popups, routes, controls, and ready-made registry blocks.

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | Next.js 16, React 19, TypeScript, Tailwind CSS v4, Radix UI, shadcn/ui |
| Maps | MapLibre GL JS, OpenStreetMap Nominatim, OSRM, reusable registry components |
| Backend | FastAPI, Pydantic Settings, Uvicorn |
| Machine Learning | PyTorch, Torchvision, Pillow, NumPy |
| Data and Auth | Supabase Auth, PostgreSQL, Row-Level Security |
| Optional AI | Groq chat completions for issue complaint generation |

## Architecture

```text
Browser / Next.js
    │
    ├── Place search ──────── OpenStreetMap Nominatim
    ├── Directions ────────── OSRM routing
    │
    └── API requests ───────► FastAPI
                                │
                                ├── Supabase Auth
                                ├── Road image ML inference
                                ├── Prediction storage
                                └── Optional Groq report generation
```

## Project Structure

```text
src/
├── app/                  # Next.js routes and API handlers
├── components/           # Search, map, navigation, and UI components
├── features/directions/  # Driving direction workflow
├── hooks/                # Search, route, and direction state hooks
├── registry/map.tsx      # Core reusable map component library
└── registry/blocks/      # Ready-to-use map examples and blocks

backend/
├── app/api/routes/       # Authentication and prediction endpoints
├── app/core/             # Environment and Supabase configuration
├── app/ml/               # PyTorch model loading and inference
├── app/services/         # Prediction and database workflows
├── app/schemas/          # API request and response models
├── migrations/           # Supabase database migration
└── models/               # Local road_model.pth model file
```

## Prerequisites

- Node.js 20 or newer
- npm
- Python 3.11 or newer
- A Supabase project
- Road model file at `backend/models/road_model.pth`

## Frontend Setup

From the repository root:

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). The main application is available at `/mymap`.

Useful commands:

```bash
npm run build          # Production build
npm run start          # Start a production build
npm run lint           # Run ESLint
npm run registry:build # Build shadcn registry assets
```

## Backend Setup

```bash
cd backend
python3 -m venv venv
source venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Create `backend/.env`:

```dotenv
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_ANON_KEY=your-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key
CORS_ORIGINS=["http://localhost:3000"]
GROQ_API_KEY=your-optional-groq-key
```

> Never expose `SUPABASE_SERVICE_ROLE_KEY` or `GROQ_API_KEY` in frontend code.

Apply the database migration in `backend/migrations/01_create_predictions_table.sql` through the Supabase SQL Editor. This creates the predictions table, indexes, and Row-Level Security policies.

Place the trained model here:

```text
backend/models/road_model.pth
```

Start the API:

```bash
cd backend
source venv/bin/activate
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

API documentation is available at [http://localhost:8000/docs](http://localhost:8000/docs).

## API Highlights

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/signup` | Create a Supabase account |
| `POST` | `/login` | Sign in and receive an access token |
| `GET` | `/me` | Return the authenticated user |
| `POST` | `/predictions/predict` | Upload a road image for classification |
| `GET` | `/predictions/history` | Retrieve prediction history for the current user |
| `POST` | `/report-issue` | Create a location-aware road issue report |

Protected endpoints require:

```http
Authorization: Bearer <supabase-access-token>
```

## Development Notes

- The frontend search and routing integrations use public Nominatim and OSRM services.
- The backend accepts JPEG and PNG images up to 10 MB.
- The ML service recognizes garbage, potholes, and waterlogging.
- The in-memory rate limiter is process-local and resets when the backend restarts.
- Run separate frontend and backend processes during local development.

## Troubleshooting

- **Model file not found:** Verify `backend/models/road_model.pth` exists.
- **Supabase connection failed:** Confirm the project URL and keys in `backend/.env`.
- **Prediction insert denied:** Run the SQL migration and verify Supabase RLS policies.
- **CORS error:** Include `http://localhost:3000` in `CORS_ORIGINS`.
- **Port already in use:** Stop the existing process or change the port in the relevant start command.

## Contributing

Contributions are welcome. Please create an issue describing the proposed change, fork the repository, add focused tests or validation where possible, and open a pull request.

## License

This project is available under the MIT License. See [LICENSE](LICENSE) for details.
