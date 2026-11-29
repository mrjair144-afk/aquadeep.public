# AQUA DEEP – Indian Ocean Argo Float Monitoring Dashboard

A full-stack web dashboard that shows recent **Argo float** data for the Indian Ocean on an interactive map,
with temperature profiles, sea-condition indicators, alerts and a multilingual chatbot (English, Tamil, Hindi).

**Live demo:** https://aquadeep.onrender.com  (free hosting – the first load can take about 50 seconds)

<!-- Add your own screenshots to docs/ and show them here, for example:
![Map](docs/screenshot-map.png)
![Float details](docs/screenshot-details.png)
-->

## Features
- **Interactive map** (Leaflet) with recent Argo floats, filters (Active / Surfaced / Deep Profile / Favourites) and WMO ID search
- **Float details**: latest reading, time of report, **measured temperature profile** (when available), float path (last 90 days)
- **Compare floats**: up to 4 temperature profiles in one graph
- **NASA sea-surface-temperature layer** (GHRSST MUR via NASA GIBS) – satellite image, 1–3 days old
- **Sea condition cards**: wave height and wind from Open-Meteo, shown as Safe / Caution / Unsafe (illustrative thresholds)
- **Link to the official INCOIS PFZ advisory** for real fishing-zone information
- **Chatbot** with voice input; English, Tamil and Hindi; optional AI answers through the Claude API
- **Login**, per-user favourites, **admin alerts**, and **alert requests** that users send and the admin approves
- **CSV download** of the floats on the map, light / dark mode, print / PDF report, mobile friendly

## Architecture
![Architecture](docs/architecture.png)

| Layer | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript, Leaflet.js, Chart.js |
| Backend | Python, Flask, Gunicorn (REST API) |
| Database | SQLite (local) / PostgreSQL on Neon (production) |
| Data | Argo float data from Ifremer ERDDAP, Open-Meteo, NASA GIBS |
| Hosting | GitHub → Render (Docker); static demo on Hugging Face Spaces |

## Run locally
```
pip install flask requests itsdangerous werkzeug
python app.py
```
Open http://localhost:7860. To get the Admin tab (PowerShell):
```
$env:ADMIN_EMAILS="you@example.com"
python app.py
```

## Environment variables
| Name | Purpose |
|---|---|
| `SECRET_KEY` | Signs login tokens (required in production) |
| `ADMIN_EMAILS` | Comma-separated e-mails that get the Admin tab |
| `DATABASE_URL` | PostgreSQL URL (Neon) so users and alerts stay permanent. Without it SQLite is used |
| `ANTHROPIC_API_KEY` | Enables AI chatbot answers (optional). Without it the chatbot uses keyword replies |
| `GOOGLE_CLIENT_ID` | Google sign-in (optional) |

## API
`/api/floats`, `/api/profile/<wmo>`, `/api/trajectory/<wmo>`, `/api/alerts`, `/api/alert-requests`,
`/api/favorites`, `/api/chat`, `/api/login`, `/api/signup`, `/api/admin/users`

## Limitations (please read)
- This is a **learning / prototype project**. It does **not** show where fish are.
- The green "sample fishing zones" are demo circles, **not** real Potential Fishing Zones. Use the official INCOIS advisory: https://incois.gov.in/MarineFisheries/PfzAdvisory
- Sea-condition thresholds are illustrative. Always check official warnings before going to sea.
- Argo floats report about once every 10 days, so a float's data can be several days old.
- The free Render instance sleeps after inactivity; the free Neon database also sleeps.

## Data sources
Argo float data (Ifremer ERDDAP), Open-Meteo marine and forecast APIs, NASA GIBS (GHRSST MUR SST), map tiles © OpenStreetMap contributors.
