# Satellite Agronomy Intelligence Platform 🛰️🌿

A full-stack platform that onboards farmers, maps their farm boundaries and monitors crop health from space. At its core is the **Vegetation Index (VI) Engine**, a Google Earth Engine (GEE) powered module. It goes beyond basic NDVI calculations by fusing multiple vegetation indices to provide a robust, highly accurate **Composite Vegetation Index (CVI)**. 

This tool is designed to convert raw Sentinel-2 satellite imagery into reliable, actionable farm-level insights, even in challenging atmospheric conditions or dense canopies.

---

## 🌟 Key Features

- **Composite Vegetation Index (CVI):** Fuses 6 distinct indices (NDVI, EVI, SAVI, NDMI, NDWI, GNDVI) linearly to overcome NDVI saturation and correctly assess vegetation health.
- **Advanced Preprocessing:** 
  - Uses Sentinel-2 Surface Reflectance (SR) data (not Top-Of-Atmosphere).
  - Performs per-pixel cloud and shadow masking using the Scene Classification Layer (SCL) band limit.
  - Generates robust median composites over sliding temporal windows.
- **Spatial Precision & Edge Correction:** Applies a 250m buffer and a 10m inward negative buffer to avoid edge mixed-pixels during statistical extraction.
- **Confidence Scoring:** Calculates an intelligent confidence metric (0-100%) based on scene availability, residual cloud cover, and spatial variance.
- **Time-Series Analysis:** Generates sliding-window CVI time series smoothed with a 3-point moving average to monitor plant health over seasons.
- **Modular & Configurable:** Clean architecture with detached configurations (`config.py`) to easily tweak thresholds, weights, datasets, and regions.

---

## 🧬 Why CVI over NDVI?

Basic NDVI is notorious for saturating in dense canopies (LAI > 3) and is highly sensitive to atmospheric noise and soil brightness. Our Composite Vegetation Index (CVI) mitigates this by fusing multiple indices:

| Weight | Index | Purpose |
| ------ | ----- | ------- |
| **0.35** | **NDVI** | The primary greenness signal. |
| **0.25** | **EVI** | Corrects atmospheric noise and canopy saturation. |
| **0.15** | **SAVI** | Minimises soil background influence in sparse areas. |
| **0.15** | **NDMI** | Injects critical moisture metrics to detect drought stress. |
| **0.10** | **GNDVI** | Enhances sensitivity to chlorophyll and crop nutrient status. |

---

## 🏗️ Platform Overview

| Layer | Technology | Responsibility |
| ----- | ---------- | -------------- |
| **Frontend** | React 19, Vite, Tailwind CSS, React Leaflet, Recharts, Turf.js | Farmer onboarding, farm boundary drawing, satellite index maps and dashboard |
| **Backend API** | Flask, Flask-JWT-Extended | Auth (mobile OTP), onboarding steps, dashboard and VI endpoints |
| **Satellite engine** | Google Earth Engine (Sentinel-2 SR) | Composites, vegetation indices, grid sampling and farm statistics |
| **Database** | PostgreSQL + PostGIS | Farmers, farms (boundary geometry), crops, irrigation, soil, consents, VI reports |
| **Real-time store** | Cloud Firestore | Onboarding sessions and farm alerts |
| **Chatbot** | LangChain + Ollama (local LLM) | Agronomy assistant with conversation memory |
| **Hosting** | Firebase Hosting | Serves the built frontend (`frontend/dist`) |

See [SYSTEM_DESIGN.md](SYSTEM_DESIGN.md) for the data flow and scaling notes.

---

## 🛠️ Installation & Setup

### Prerequisites

- Python 3.10+
- Node.js 20+
- PostgreSQL with the PostGIS extension
- A Google Cloud project with the **Earth Engine API** enabled
- A Firebase project (Firestore + service account)
- [Ollama](https://ollama.com/) for the chatbot (optional)

### 1. Clone the repository

```bash
git clone https://github.com/Shambhavi500/NDVI_satellite.git
cd NDVI_satellite
```

### 2. Set up the database

Follow [DATABASE_SETUP.md](DATABASE_SETUP.md) (or [DATABASE_SETUP_WINDOWS.md](DATABASE_SETUP_WINDOWS.md)), then load the schema:

```bash
psql -U postgres -d mindstrix -f schema.sql   # use the database name from DATABASE_URL in backend/.env
```

### 3. Run the backend

```bash
cd backend
cp .env.example .env        # fill in database, Firebase, GEE, JWT and SMS values
pip install -r requirements.txt
python app.py               # http://localhost:5000
```

On first run, the Earth Engine API opens an OAuth flow to authenticate your Google Cloud project. Registration steps are in [GEE_registration_steps.pdf](GEE_registration_steps.pdf).

### 4. Run the frontend

```bash
cd frontend
npm install
npm run dev
```

### 5. Deploy (optional)

```bash
cd frontend && npm run build && cd ..
firebase deploy
```

---

## 📂 Project Structure

```
NDVI_satellite/
├── backend/
│   ├── app.py              # Flask app: VI, tile and grid endpoints + blueprint registration
│   ├── blueprints/         # auth, farmer, farm, crop, irrigation, soil, consent, dashboard
│   ├── services/           # GEE, index, grid, stats, auth, SMS and onboarding services
│   ├── repositories/       # PostgreSQL data access
│   ├── chatbot/            # LangChain + Ollama agronomy chatbot
│   ├── firestore/          # Firestore client and session helpers
│   ├── db/                 # Connection pool
│   ├── utils/              # Geo and pincode helpers
│   └── legacy/             # Original CLI VI Engine (gee_engine.py, main.py)
├── frontend/               # React + Vite web app
├── schema.sql              # PostgreSQL + PostGIS schema
├── SYSTEM_DESIGN.md        # Architecture decisions and data flow
└── firebase.json           # Firebase Hosting config
```

---

## 🖥️ Standalone VI Engine (CLI)

The original command-line engine is kept in `backend/legacy/`. It prompts for a latitude, longitude and date range and prints a CVI report:

```bash
cd backend/legacy
python main.py
```

Example output:

```text
  COMPOSITE VEGETATION INDEX (CVI)
  ────────────────────────────────────────
  Status  : 🌱 Moderate vegetation
  Mean    : 0.6259
  Median  : 0.6241

  INDEX     MEAN      INTERPRETATION
  ────────  ────────  ──────────────────────────────
  NDVI      0.8651    Dense, healthy vegetation
  EVI       0.5013    Dense vegetation
  SAVI      0.4733    Moderate vegetation
  NDMI      0.3288    Moderate moisture
  NDWI     -0.7750    No significant water
  GNDVI     0.7750    Excellent chlorophyll / nutrient status
```

---

## 🎯 Target Audience

Agronomic data scientists, precision agriculture engineers, GIS developers and agritech startups building intelligent farm insight layers.
