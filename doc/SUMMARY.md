# Django SNODAS Project Summary

This is a sophisticated geospatial data analysis system for snow hydrology
research using SNODAS (Snow Data Assimilation System) data.

## Architecture Overview

This project has a **unique architecture** - it's a single-app Django project
that:

- Uses **Django Ninja** (modern async REST framework) instead of traditional
  Django views
- **No Django ORM models** - uses raw SQL migrations and PostGIS directly
- Database-driven statistics with automatic triggers
- Hybrid storage: rasters in filesystem (Cloud-Optimized GeoTIFFs) + PostgreSQL
  for analytics

---

## Django Models (Database Schema)

Instead of traditional `models.py` files, this project uses **raw SQL
migrations** in `snodas/migrations/` with three PostgreSQL schemas:

### `snodas` schema - Raster Data

- **`snodas.raster`** - Main data table with 8 PostGIS raster columns per date:
  - `swe` (snow water equivalent)
  - `depth`, `runoff`, `sublimation`, `sublimation_blowing`
  - `precip_solid`, `precip_liquid`, `average_temp`
- **`snodas.tiles`** - Pre-generated map tiles for visualization

### `pourpoint` schema - Measurement Stations & AOIs

- **`pourpoint.pourpoint`** - Station locations and Area of Interest polygons
  - `awdb_id` (station triplet like "12354500:MT:USGS")
  - `point` (geometry), `polygon` (AOI boundary)
  - `area_meters` (auto-calculated by trigger)
- **`pourpoint.statistics`** - Pre-calculated SNODAS statistics per pourpoint
  - Auto-updated by database triggers when rasters load
- **`pourpoint.rasterized`** - Rasterized AOI polygons

### `streamflow` schema - Streamflow Measurements

- Added in migration 0002 for regression analysis

---

## Views (API Endpoints)

Built with **Django Ninja**, organized in `snodas/views/`:

### `pourpoints.py` - Station Data

- `GET /pourpoints/` - All pourpoints as GeoJSON FeatureCollection
- `GET /pourpoints/{id}/` - Single pourpoint by ID
- `GET /pourpoints/by-triplet/{station_triplet}/` - Get by AWDB triplet
- `GET /pourpoints/{zoom}/{x}/{y}.mvt` - Mapbox Vector Tiles

### `stats.py` - Statistical Analysis

- `GET /pourpoints/{id}/stats/date-range` - Statistics for date range
- `GET /pourpoints/{id}/stats/doy` - Day-of-year statistics across years
- `GET /pourpoints/{id}/zonal-stats/...` - Statistics by elevation bands
- Supports `format=json|csv` for all endpoints
- `streamflow_regression()` - Linear regression analysis

### `tiles.py` - Map Tiles (DEBUG only)

- `GET /tiles/` - List available dates
- `GET /tiles/{date}/{zoom}/{x}/{y}.png` - Raster tiles as PNG

**API Documentation:** Auto-generated at `/api/docs` (Swagger UI)

---

## Key Capabilities

### 1. SNODAS Data Management

- Import daily SNODAS raster products (8 variables: SWE, depth, runoff,
  sublimation, precipitation, temperature)
- Cloud-Optimized GeoTIFF storage with PostgreSQL/PostGIS indexing
- Automatic tile generation for web visualization

### 2. Statistical Analysis

- **Basic Statistics:** Area-weighted averages for each variable
- **Zonal Statistics:** Grouped by elevation bands (configurable, e.g., 1000 ft
  increments)
- **Database Triggers:** Auto-calculate statistics when new rasters load
- Query by date range or day-of-year across multiple years

### 3. Streamflow Forecasting

- Linear regression of SNODAS variables vs. streamflow measurements
- Forecast streamflow based on current snow conditions
- Cross-year analysis for climate studies

### 4. Geospatial Services

- GeoJSON outputs for pourpoints
- PNG raster tiles (TMS standard)
- Mapbox Vector Tiles (MVT) for interactive maps
- Supports zoom levels 0-15

### 5. Data Export

- JSON (default with HATEOAS links)
- CSV exports for spreadsheet analysis
- Content negotiation via Accept headers

---

## Management Commands

Located in `snodas/management/commands/`:

### Setup

- `install` - Initialize project configuration
- `createdb` / `dropdb` - Database lifecycle
- `createrasterdb` - Initialize with DEM data

### Data Loading

- `loadraster` - Import SNODAS raster files
- `loadpourpoint` - Import station/AOI definitions
- `loadstreamflow` - Import streamflow measurements

### Analysis

- `streamflowregression` - Run regression models
- `auditdatabases` - Check data integrity

### Deployment

- `setupiis` - Configure IIS on Windows

---

## Technology Stack

- **Django 5.1** with **Django Ninja** REST framework
- **PostgreSQL + PostGIS** (spatial database)
- **GDAL 3.8.5** (geospatial data processing)
- **NumPy 1.26.4** (numerical operations)
- **Pydantic 2.7** (API validation)
- **Waitress** WSGI server

**Special Extensions:**

- `pg_tms` - Tile Map Service functions
- `btree_gist` - Advanced indexing

---

## Unique Design Patterns

1. **Dynamic SQL Query Loader** - `snodas/queries/__init__.py` loads `.sql`
   files as Python modules
2. **Trigger-Driven Analytics** - Statistics auto-calculate on data insert
3. **HATEOAS API** - Full hypermedia links for API discoverability
4. **Hybrid Storage** - Filesystem COGs + database for optimal performance

---

## Purpose

This system is designed for **snow hydrology research and operational
forecasting**, providing both interactive API access and batch processing for
large-scale SNODAS data analysis.

## Data Products

- Snow Water Equivalent (SWE)
- Snow Depth
- Runoff
- Sublimation (regular and blowing)
- Precipitation (solid and liquid)
- Average Temperature
