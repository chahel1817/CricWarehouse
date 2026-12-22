# CricWarehouse: End-to-End IPL Analytics Platform

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![PySpark](https://img.shields.io/badge/PySpark-4.1.2-E25A1C?logo=apachespark&logoColor=white)](https://spark.apache.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-REST%20API-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Next.js](https://img.shields.io/badge/Next.js-16.2.10-000000?logo=next.js&logoColor=white)](https://nextjs.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-3.4.17-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![License](https://img.shields.io/badge/Data%20Source-Cricsheet-blue)](https://cricsheet.org/)

Welcome to **CricWarehouse**, a full-stack data engineering and cricket analytics platform that ingests, transforms, and visualizes historical Indian Premier League (IPL) ball-by-ball data (**2008–2026**, 19 seasons).

It implements a **Medallion Data Architecture (`Bronze → Silver → Gold`)** using PySpark and Parquet, exposes high-speed analytical REST endpoints via **FastAPI**, and presents insights through an interactive **Next.js** web application.

---

## 📊 Dataset Overview

Processed from raw [Cricsheet](https://cricsheet.org/) IPL match JSON files across **19 seasons (2008–2026)**:

| Layer | Table / Dataset | Rows | Description |
| :--- | :--- | ---: | :--- |
| **Bronze** | `data/bronze/*.json` | 1,243 files | Raw Cricsheet ball-by-ball match JSONs (git-ignored) |
| **Silver** | `data/silver/matches` | 1,243 | Cleaned, normalized match metadata (one row per match) |
| **Silver** | `data/silver/deliveries` | 295,732 | Flattened ball-by-ball deliveries with wicket & extras columns |
| **Gold** | `data/gold/team_stats` | 166 | Per-team, per-season win/loss, titles, scores, boundaries, wickets |
| **Gold** | `data/gold/player_batting` | 2,959 | Per-player, per-season batting metrics (runs, SR, avg, 50s/100s) |
| **Gold** | `data/gold/player_bowling` | 2,201 | Per-player, per-season bowling metrics (wickets, economy, dots, maidens) |
| **Gold** | `data/gold/venue_stats` | 199 | Per-venue, per-season averages and chase vs. defend splits |
| **Gold** | `data/gold/head_to_head` | 90 | All-time team-vs-team matchup records |
| **Gold** | `data/gold/top_performers` | 866 | Player of the Match awards and season impact rankings |

---

## 🏗️ Architecture & Data Flow

```text
Cricsheet JSONs (Bronze)
        │
        ▼  PySpark ETL (pipeline/bronze_to_silver.py)
Cleaned Parquet (Silver: matches, deliveries)
        │
        ▼  PySpark Aggregations (pipeline/silver_to_gold.py)
Analytics Parquet (Gold: 6 pre-aggregated tables)
        │
        ▼  FastAPI + Pandas/PyArrow (api/)
REST API (Render / localhost:8000)
        │
        ▼  Next.js App Router (frontend/)
Interactive Web App (Vercel / localhost:3000)
```

### 1. Data Engineering (Medallion Architecture)
- **Bronze Layer:** Raw ball-by-ball IPL match JSON files from Cricsheet (`data/bronze/`).
- **Silver Layer:** Flattened, schema-validated **Parquet** tables (`matches` and `deliveries`). Early season strings (e.g., `"2007/08"`, `"2009/10"`, `"2020/21"`) are normalized to integer years, team rebrandings are standardized (`Royal Challengers Bangalore → Royal Challengers Bengaluru`, `Kings XI Punjab → Punjab Kings`, `Delhi Daredevils → Delhi Capitals`), and extras/wicket fields are cleanly typed.
- **Gold Layer:** Six pre-aggregated analytical Parquet tables built for fast dashboard queries (`team_stats`, `player_batting`, `player_bowling`, `venue_stats`, `head_to_head`, `top_performers`).

### 2. Backend (FastAPI)
- Loads Silver and Gold Parquet datasets into memory via **Pandas & PyArrow** (`api/data_service.py`).
- Computes dynamic on-the-fly queries such as career win contributions, player role classifications, bowling type filters (`Pacer` / `Spinner`), venue detail charts, and alias-aware team/player lookups.
- Exposes Swagger UI at `/docs` and ReDoc at `/redoc`.

### 3. Frontend (Next.js)
- Built with **Next.js 16 (App Router)**, **React 18**, **Tailwind CSS 3**, and **Lucide React**.
- Includes dedicated routes:
  - `/` — Landing page with Hero section, Medallion architecture visual, and Player Showcase
  - `/dashboard` — Overview dashboard with season filter, stat cards, and pipeline monitor
  - `/teams` — Team summaries, season-by-season history, titles, and head-to-head records
  - `/players` — Searchable batting/bowling leaderboards, sorting, filters, and deep-dive career profiles
  - `/venues` — Stadium behavior, chase vs. defend stats, toss insights, and venue detail charts
- Uses team logos (`frontend/public/teams/`) and player cutouts (`frontend/public/players/`).
- Includes fallback mock data in `frontend/app/api-client.js` if the backend API is unreachable.

---

## 📁 Project Structure

```text
CricWarehouse/
├── main.py                      # End-to-end pipeline orchestrator + verification report
├── requirements.txt             # Python dependencies (PySpark, FastAPI, Uvicorn, Pandas, PyArrow)
├── pipeline/
│   ├── bronze_to_silver.py      # Raw JSON -> cleaned Silver Parquet tables
│   ├── silver_to_gold.py        # Silver Parquet -> 6 Gold analytical tables
│   └── explore_silver.py        # Quick exploration helper for Silver layer
├── api/
│   ├── server.py                # FastAPI app, CORS setup, /health & /metadata routes
│   ├── data_service.py          # In-memory Parquet loader, alias resolver, query engine
│   └── routers/
│       ├── teams.py             # /teams endpoints
│       ├── players.py           # /players endpoints
│       ├── venues.py            # /venues endpoints
│       └── matches.py           # /matches endpoints
├── data/
│   ├── bronze/                  # Raw Cricsheet JSON files (ignored by Git)
│   ├── silver/                  # Cleaned Parquet datasets (matches, deliveries)
│   └── gold/                    # Pre-aggregated Parquet analytics tables
└── frontend/
    ├── app/
    │   ├── page.jsx             # Home / landing page
    │   ├── api-client.js        # Backend API client with fallback mock data
    │   ├── dashboard/page.jsx   # Overview dashboard
    │   ├── teams/page.jsx       # Team analytics & head-to-head
    │   ├── players/page.jsx     # Leaderboards & career profiles
    │   └── venues/page.jsx      # Venue & pitch behavior analytics
    ├── components/              # Navbar, HeroSection, MedallionSection, PlayerShowcase, filters, etc.
    ├── public/                  # Team logos & player images
    └── package.json             # Next.js 16, React 18, Tailwind CSS 3, Lucide React
```

---

## 💻 Tech Stack

- **Data Pipeline:** Python 3.x, Apache Spark (`pyspark==4.1.2`), Apache Parquet
- **Backend API:** FastAPI, Uvicorn (`uvicorn[standard]`), Pandas, PyArrow
- **Frontend:** Next.js `16.2.10` (App Router), React `18.3.1`, Tailwind CSS `3.4.17`, Lucide React
- **Hosting / Deployment:** Vercel (Frontend), Render (Backend Web Service)

---

## 🚀 Running the Project Locally

### Prerequisites
- Python 3.10+ (recommended via virtual environment)
- Node.js 18+ and npm
- Java & Hadoop `winutils` configured at `C:\hadoop` if running the PySpark pipeline on Windows

### 1. Clone the Repository
```bash
git clone https://github.com/chahel1817/CricWarehouse.git
cd CricWarehouse
```

### 2. Set Up Python Environment
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### 3. Run the Data Pipeline *(Optional — Silver & Gold Parquet files are committed)*
Place raw Cricsheet IPL JSON files inside `data/bronze/`, then run:
```powershell
python main.py
```
This runs both `bronze_to_silver` and `silver_to_gold` stages and prints a verification report checking table existence, row counts, and data integrity.

### 4. Start the Backend API
```powershell
python -m uvicorn api.server:app --host 127.0.0.1 --port 8000 --reload
```
Interactive API documentation is available at `http://127.0.0.1:8000/docs`.

### 5. Start the Frontend
In a separate terminal:
```powershell
cd frontend
npm install
npm run dev
```
Optionally create `frontend/.env.local` to point to a custom API URL:
```env
NEXT_PUBLIC_API_URL=http://127.0.0.1:8000
```
Open `http://localhost:3000` in your browser.

---

## 📡 API Endpoints

### System
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/` | API status and available endpoint summary |
| `GET` | `/health` | Dataset readiness and row-count health check |
| `GET` | `/metadata` | Filter metadata (seasons, teams, sorting options) |

### Teams (`/teams`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/teams` | List all unique IPL teams |
| `GET` | `/teams/seasons` | List all covered IPL seasons |
| `GET` | `/teams/{team_name}/summary` | All-time totals, win percentage, titles, and title years |
| `GET` | `/teams/{team_name}/history` | Season-by-season team performance stats |
| `GET` | `/teams/{team_name}/head-to-head` | All-time win/loss records against every opponent |

### Players (`/players`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/players` | Search/autocomplete player names (`search`, `limit`) |
| `GET` | `/players/batting` | Sortable batting leaderboard (`season`, `sort_by`, `ascending`, `team`, `limit`) |
| `GET` | `/players/bowling` | Sortable bowling leaderboard (`season`, `sort_by`, `ascending`, `team`, `min_overs`, `bowling_type`, `limit`) |
| `GET` | `/players/top-performers` | Player of the Match awards and impact rankings (`season`, `limit`) |
| `GET` | `/players/{player_name}/history` | Career profile, season-by-season stats, role classification, and win contributions |

### Venues (`/venues`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/venues` | List all unique stadium venue names |
| `GET` | `/venues/stats` | Venue averages, high/low scores, and bat-first vs. chase splits (`season`) |
| `GET` | `/venues/details` | Deep-dive stats for a specific venue (`venue` query param) |

### Matches (`/matches`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/matches` | Paginated, filterable match list (`season`, `team`, `limit`, `offset`) |
| `GET` | `/matches/{match_id}` | Detailed outcome for a single match ID |

> **Alias Support:** Common team and player name aliases (e.g., `"RCB"`, `"Royal Challengers Bangalore"`, `"Royal Challengers Bengaluru"`) are resolved automatically in the API layer.

---

## 🌍 Deployment Guide

### Backend (Render)
Create a **Web Service** on [Render](https://render.com/) connected to this repository:
- **Build Command:** `pip install -r requirements.txt`
- **Start Command:** `uvicorn api.server:app --host 0.0.0.0 --port $PORT`
- Ensure `data/silver/` and `data/gold/` remain committed in Git so the deployed service can read the Parquet files.

### Frontend (Vercel)
Import this repository into [Vercel](https://vercel.com/):
- **Framework Preset:** Next.js
- **Root Directory:** `frontend`
- **Environment Variable:** `NEXT_PUBLIC_API_URL` set to your deployed Render API URL (e.g., `https://your-backend.onrender.com`).

---

## 📄 Data Attribution

Match data is sourced from [Cricsheet](https://cricsheet.org/) (IPL JSON dataset). This project is for educational and analytical purposes.
