# Soil and Water Dashboard

An interactive web map of soil erosion risk and land cover change for a watershed in Oyo State, Nigeria. A FastAPI and PostGIS backend serves the results of my earlier analysis projects to a Next.js frontend.

## Purpose

Analysis results usually stay in notebooks and PDFs. This dashboard makes them usable by people who don't code, such as extension officers, researchers and planners, who can:

- View erosion risk classes on a map
- Compare land cover between years
- Click any location to see its soil loss estimate and land cover history
- Filter by risk class or land cover type

## Data

The dashboard serves outputs from:

- [Oyo State Soil Erosion Risk Map](https://github.com/<your-username>/oyo-erosion-risk-map)
- [Oyo State Land Cover Change](https://github.com/<your-username>/oyo-land-cover-change)

## Architecture

```
Next.js frontend (MapLibre GL JS)
        │  REST / JSON
        ▼
FastAPI backend
        │  SQL + spatial queries
        ▼
PostgreSQL + PostGIS
        │
        ▼
Raster tiles / Cloud Optimized GeoTIFFs
```

| Layer | Technology |
| :--- | :--- |
| Frontend | Next.js, TypeScript, MapLibre GL JS |
| API | FastAPI, Pydantic |
| Database | PostgreSQL with PostGIS |
| Rasters | Cloud Optimized GeoTIFFs or map tiles |
| Local development | Docker Compose |
| Hosting | Vercel (frontend), managed Postgres with PostGIS (database) |

## Planned API endpoints

| Method | Endpoint | Returns |
| :--- | :--- | :--- |
| GET | `/watersheds` | Watershed boundaries as GeoJSON |
| GET | `/erosion/summary` | Area in each erosion risk class |
| GET | `/erosion/point?lat=&lon=` | Soil loss estimate at a location |
| GET | `/landcover/{year}` | Land cover areas for a year |
| GET | `/landcover/change` | Change matrix between years |

## Project status

📋 Planned. MSc year 2. Depends on the erosion and land cover projects.

- [x] Repository set up
- [ ] Database schema and data loading
- [ ] FastAPI endpoints
- [ ] Map frontend
- [ ] Point query and filters
- [ ] Tests
- [ ] Deployment
- [ ] Documentation

## Repository structure

```
soil-water-dashboard/
├── backend/            # FastAPI app
│   ├── app/
│   └── tests/
├── frontend/           # Next.js app
├── database/           # Schema and loading scripts
├── docker-compose.yml
└── README.md
```

## How to run locally

```bash
git clone https://github.com/<your-username>/soil-water-dashboard.git
cd soil-water-dashboard
docker compose up
```

Then open http://localhost:3000.

## Live demo

To be added after deployment.

## Author

Oladapo Ayodeji, Agricultural and Environmental Engineering graduate and frontend developer, University of Ibadan
