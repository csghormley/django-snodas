# Data Sources and Flow

This document describes the data sources, formats, and flow architecture of the
django-snodas project.

## Overview

Django-SNODAS is a comprehensive operational hydrology system that integrates
multiple federal data sources for snow analysis and streamflow forecasting. The
system combines:

- Daily snow raster data from NSIDC
- Monthly streamflow measurements from NRCS
- Station and watershed definitions from eBagis
- Digital elevation models for zonal analysis

## Primary Data Sources

### 1. SNODAS Raster Data (NSIDC)

**Provider:** National Snow and Ice Data Center (NSIDC) **Location:** University
of Colorado Boulder **Dataset:** NOAA G02158 - SNODAS (Snow Data Assimilation
System)

**Download URL:**

```
ftp://sidads.colorado.edu/pub/DATASETS/NOAA/G02158/masked/
```

**Data Organization:**

```
{year}/{month_name}/SNODAS_{YYYYMMDD}.tar

Example:
2004/02_Feb/SNODAS_20040223.tar
2023/12_Dec/SNODAS_20231215.tar
```

**Temporal Coverage:**

- Start: 2004-02-01 (earliest available)
- Frequency: Daily
- Current: Updated daily (operational)

**Spatial Coverage:**

- Region: CONUS (Continental United States) - masked dataset
- Grid dimensions: 6935 × 3351 pixels
- Resolution: ~1km (~0.00833°)
- Origin: -124.733°W, 52.875°N
- Extent: -66.942°W, 24.950°N
- Projection: Geographic (WGS84)

**Variables (8 per day):**

| Variable              | Description                   | Units |
| --------------------- | ----------------------------- | ----- |
| `swe`                 | Snow Water Equivalent         | mm    |
| `depth`               | Snow Depth                    | mm    |
| `runoff`              | Snowmelt Runoff               | mm    |
| `sublimation`         | Sublimation from snowpack     | mm    |
| `sublimation_blowing` | Sublimation from blowing snow | mm    |
| `precip_solid`        | Solid precipitation           | kg/m² |
| `precip_liquid`       | Liquid precipitation          | kg/m² |
| `average_temp`        | Average temperature           | K     |

**Format:**

- Archive: TAR file
- Rasters: Binary grids (16-bit signed integer)
- NoData value: -9999
- Processing: Converted to Cloud-Optimized GeoTIFFs (COGs) for storage

**Download Script:** `bin/snodas-download.bash`

```bash
# Usage:
./bin/snodas-download.bash 2023-12-15 /path/to/output.tar

# Downloads from:
# ftp://sidads.colorado.edu/pub/DATASETS/NOAA/G02158/masked/2023/12_Dec/SNODAS_20231215.tar
```

### 2. Streamflow Data (NRCS)

**Provider:** Natural Resources Conservation Service (NRCS) - USDA **System:**
Water and Climate Information System (WCIS) **Dataset:** Monthly Streamflow
Volume (SRVO)

**Download URL:**

```
https://www.nrcs.usda.gov/Internet/WCIS/sitedata/MONTHLY/SRVO/
```

**Data Format:** JSON files per station

**Example JSON Structure:**

```json
{
  "stationTriplet": "12354500:MT:USGS",
  "duration": "MONTHLY",
  "beginDate": "1980-10-01 00:00:00",
  "values": [1234.5, 2345.6, 3456.7, ...]
}
```

**Station Identifier Format:**

```
{StationID}:{State}:{Agency}

Examples:
12354500:MT:USGS  - USGS streamflow gauge in Montana
335:CO:SNTL       - SNOTEL station in Colorado
```

**Temporal Coverage:**

- Frequency: Monthly aggregates
- Period: Station-specific (some since 1980s)
- Units: Acre-feet per month

**Download Script:** `bin/snodas-streamflow-import.bash`

```bash
# Automatically downloads all available JSON files
# Runs up to 10 concurrent downloads
./bin/snodas-streamflow-import.bash
```

**Processing:**

- Downloads all `.json` files from NRCS server
- Imports using `snodas loadstreamflow` command
- Stores in `streamflow.monthly` table
- Uses AWDB triplet as primary key

### 3. Pourpoint/AOI Data (eBagis)

**Provider:** eBagis (elevation-based Basin Analysis GIS) **Organization:**
Portland State University Geography Department

**Integration Points:**

- Production: `https://ebagis.geog.pdx.edu`
- Test: `https://test.ebagis.geog.pdx.edu`
- API: `https://snodas.geog.pdx.edu`

**Data Format:** BAGIS-format GeoJSON

**Point-Only Pourpoint:**

```json
{
  "type": "Feature",
  "id": "335:CO:SNTL",
  "geometry": {
    "type": "Point",
    "coordinates": [-105.7779, 39.7982]
  },
  "properties": {
    "name": "Berthoud Pass",
    "source": "awdb",
    "nwccname": "Berthoud Pass SNOTEL"
  }
}
```

**Point + Polygon Pourpoint:**

```json
{
  "type": "GeometryCollection",
  "id": "335:CO:SNTL",
  "geometries": [
    {
      "type": "Point",
      "coordinates": [-105.7779, 39.7982]
    },
    {
      "type": "Polygon",
      "coordinates": [[[...watershed boundary...]]]
    }
  ],
  "properties": {
    "name": "Berthoud Pass",
    "source": "awdb"
  }
}
```

**Source Types (enum):**

- `'awdb'` - Air-Water Database (NRCS SNOTEL/other networks)
- `'ref'` - Reference stations
- `'user'` - User-defined custom pourpoints

**Station Networks:**

**SNOTEL (SNOw TELemetry):**

- Operator: NRCS
- Locations: High-elevation sites (typically 7000-11000 ft)
- Purpose: Snow water equivalent monitoring
- Example ID: `"335:CO:SNTL"`

**USGS Gauges:**

- Operator: United States Geological Survey
- Purpose: Streamflow measurement
- Example ID: `"12354500:MT:USGS"`

**Loading Command:**

```bash
# Load a single pourpoint
python manage.py loadpourpoint /path/to/pourpoint.geojson

# Update existing pourpoint
python manage.py loadpourpoint -u /path/to/pourpoint.geojson

# Dry run (show SQL without executing)
python manage.py loadpourpoint -d /path/to/pourpoint.geojson
```

### 4. Digital Elevation Model (DEM)

**Source:** User-provided (not automatically downloaded)

**Likely Sources:**

- SRTM (Shuttle Radar Topography Mission) - 30m resolution
- NED (National Elevation Dataset) - 10m or 30m resolution
- 3DEP (3D Elevation Program) - current USGS standard

**Requirements:**

- Must cover SNODAS grid extent
- Used for elevation-based zonal statistics
- Required during initial database setup

**Elevation Range:**

- Minimum: -84.8 m (Death Valley area)
- Maximum: 4291.7 m (~14,000 ft, Rocky Mountains)
- These constants used for elevation band calculations

**Setup Command:**

```bash
python manage.py createrasterdb --dem /path/to/dem.tif
```

**Processing:**

- DEM rasterized to match SNODAS grid
- Used to create elevation masks for zonal statistics
- Default elevation bands: 1000 ft increments
- Customizable via `elevation_band_step_ft` API parameter

## Data Flow Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                         External Data Sources                        │
├─────────────────┬──────────────────┬──────────────────┬─────────────┤
│  NSIDC/NOAA     │   NRCS WCIS      │   eBagis/PSU     │  User DEM   │
│  (FTP)          │   (HTTPS)        │   (GeoJSON)      │  (GeoTIFF)  │
│  Daily SNODAS   │   Monthly Flow   │   Pourpoints     │  Elevation  │
└────────┬────────┴────────┬─────────┴────────┬─────────┴──────┬──────┘
         │                 │                  │                 │
         │ FTP Download    │ JSON Import      │ GeoJSON Import  │ Setup
         │ (.tar)          │ (curl + script)  │ (loadpourpoint) │ (createrasterdb)
         │                 │                  │                 │
         ▼                 ▼                  ▼                 ▼
┌─────────────────────────────────────────────────────────────────────┐
│                     Django Management Commands                       │
├─────────────────────────────────────────────────────────────────────┤
│  • loadraster        - Import SNODAS raster data                    │
│  • loadstreamflow    - Import streamflow measurements               │
│  • loadpourpoint     - Import station/AOI definitions               │
│  • createrasterdb    - Initialize raster database with DEM          │
└────────┬────────────────────────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    PostgreSQL + PostGIS Database                     │
├─────────────────┬──────────────────┬──────────────────┬─────────────┤
│  snodas schema  │ pourpoint schema │ streamflow schema│  Triggers   │
├─────────────────┼──────────────────┼──────────────────┼─────────────┤
│  • raster       │  • pourpoint     │  • monthly       │  Auto-calc  │
│  • tiles        │  • statistics    │                  │  statistics │
│  • geotransform │  • rasterized    │                  │  on insert  │
└────────┬────────┴──────────────────┴──────────────────┴─────────────┘
         │
         │ Database Triggers on INSERT/UPDATE
         │
         ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    Automatic Processing Layer                        │
├─────────────────────────────────────────────────────────────────────┤
│  When new SNODAS raster inserted:                                   │
│  1. Generate map tiles (zoom 0-7) → snodas.tiles                    │
│  2. Calculate statistics for all pourpoints → pourpoint.statistics  │
│  3. Update timestamp metadata                                       │
└────────┬────────────────────────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────────────────────┐
│                   Filesystem Raster Database                         │
├─────────────────────────────────────────────────────────────────────┤
│  Cloud-Optimized GeoTIFFs (COGs):                                   │
│  • Daily SNODAS rasters (8 variables × N dates)                     │
│  • Rasterized AOI masks (per pourpoint)                             │
│  • DEM reference layer                                              │
└────────┬────────────────────────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      Django Ninja REST API                           │
├─────────────────────────────────────────────────────────────────────┤
│  GET /pourpoints/                                                    │
│  GET /pourpoints/{id}/stats/date-range                              │
│  GET /pourpoints/{id}/zonal-stats/date-range                        │
│  GET /tiles/{date}/{zoom}/{x}/{y}.png                               │
└────────┬────────────────────────────────────────────────────────────┘
         │
         │ JSON/CSV/GeoJSON/MVT
         │
         ▼
┌─────────────────────────────────────────────────────────────────────┐
│                          API Consumers                               │
├─────────────────────────────────────────────────────────────────────┤
│  • eBagis web application                                           │
│  • Custom analysis tools                                            │
│  • Interactive maps                                                 │
│  • Streamflow forecasting models                                    │
└─────────────────────────────────────────────────────────────────────┘
```

## Data Processing Pipeline

### 1. SNODAS Raster Import

**Input:** Daily .tar archive from NSIDC

**Process:**

1. Download tar file: `bin/snodas-download.bash YYYY-MM-DD output.tar`
2. Extract and process rasters
3. Convert to Cloud-Optimized GeoTIFFs (COGs)
4. Load to database: `python manage.py loadraster output.tar`
5. Triggers fire automatically:
   - Generate map tiles (zoom 0-7)
   - Calculate statistics for all pourpoints with polygons
   - Store in `pourpoint.statistics` table

**Output:**

- PostgreSQL: `snodas.raster` table (PostGIS raster columns)
- PostgreSQL: `snodas.tiles` table (pre-generated tiles)
- Filesystem: COG files in raster database directory

### 2. Pourpoint/AOI Import

**Input:** BAGIS GeoJSON file

**Process:**

1. Load GeoJSON: `python manage.py loadpourpoint pourpoint.geojson`
2. Validate geometry (Point required, Polygon optional)
3. Extract metadata (name, source, station triplet)
4. If polygon exists:
   - Rasterize polygon to match SNODAS grid
   - Store in `pourpoint.rasterized` table
   - Calculate area using PostGIS geography
5. Insert into `pourpoint.pourpoint` table
6. If polygon exists, retroactively calculate statistics for all existing SNODAS
   dates

**Output:**

- PostgreSQL: `pourpoint.pourpoint` table
- PostgreSQL: `pourpoint.rasterized` table (if polygon)
- PostgreSQL: `pourpoint.statistics` table (if polygon)
- Filesystem: Rasterized AOI mask in raster database

### 3. Streamflow Import

**Input:** NRCS monthly streamflow JSON files

**Process:**

1. Bulk download: `bin/snodas-streamflow-import.bash`
2. For each JSON file:
   - Parse station triplet
   - Parse begin date
   - Parse monthly values array
   - Generate (awdb_id, month, acrefeet) records
3. Upsert to database (ON CONFLICT UPDATE)

**Output:**

- PostgreSQL: `streamflow.monthly` table
- Linked to pourpoints via `awdb_id`

### 4. Statistical Queries

**Two Query Types:**

**Basic Statistics:**

```
GET /pourpoints/{id}/stats/date-range?start_date=20231201&end_date=20231231
```

**Process:**

1. Query `pourpoint.statistics` table (pre-calculated)
2. Filter by pourpoint_id and date range
3. Return area-weighted averages for each variable
4. Format as JSON or CSV

**Zonal Statistics:**

```
GET /pourpoints/{id}/zonal-stats/date-range?products=swe&start_date=20231201&end_date=20231231&elevation_band_step_ft=1000
```

**Process:**

1. Divide AOI into elevation bands (e.g., 8000-9000 ft, 9000-10000 ft)
2. For each band:
   - Create elevation mask from DEM
   - Intersect with AOI polygon mask
   - Calculate area-weighted statistics
3. Return statistics per elevation band per date
4. Format as JSON or CSV

## Database Schema

### Core Tables

**snodas.raster**

- Primary key: `date`
- 8 raster columns (one per variable)
- Each raster: 6935 × 3351 pixels, 16-bit signed integer
- Constraints enforce consistent dimensions and pixel types

**pourpoint.pourpoint**

- Primary key: `pourpoint_id` (serial)
- Unique: `awdb_id` (station triplet)
- Geometry: `point` (required), `polygon` (optional)
- Auto-calculated: `area_meters` (via trigger)

**pourpoint.statistics**

- Composite key: `(pourpoint_id, date)`
- Pre-calculated statistics for each variable
- Updated automatically by triggers when rasters loaded

**streamflow.monthly**

- Composite key: `(awdb_id, month)`
- Monthly streamflow volume in acre-feet
- Joined to pourpoints via `awdb_id`

## API Output Formats

### JSON (default)

**GeoJSON for geographic features:**

```json
{
  "type": "Feature",
  "id": 42,
  "geometry": {
    "type": "Point",
    "coordinates": [-105.7779, 39.7982]
  },
  "properties": {
    "name": "Berthoud Pass",
    "station_triplet": "335:CO:SNTL",
    "area_meters": 12450000
  },
  "links": [...]
}
```

**JSON for statistics:**

```json
{
  "pourpoint": {...},
  "query": {
    "type": "DateRange",
    "start_date": "2023-12-01",
    "end_date": "2023-12-31"
  },
  "results": [
    {
      "date": "2023-12-01",
      "swe": 245.3,
      "depth": 876.2,
      "runoff": 0.0
    }
  ],
  "links": [...]
}
```

### CSV

**Statistics export:**

```csv
date,swe,depth,runoff,sublimation,precip_solid,precip_liquid,average_temp
2023-12-01,245.3,876.2,0.0,-0.127,6.18,0.036,266.3
2023-12-02,251.7,891.5,0.0,-0.134,7.25,0.042,265.8
```

**Zonal statistics export:**

```csv
date,min_elevation_ft,max_elevation_ft,area_m2,mean_swe_mm
2023-12-01,8000,9000,595767.375,125.3
2023-12-01,9000,10000,596972.312,118.4
```

### Other Formats

**Mapbox Vector Tiles (MVT):**

- Endpoint: `GET /pourpoints/{zoom}/{x}/{y}.mvt`
- Binary format for interactive web maps

**PNG Raster Tiles:**

- Endpoint: `GET /tiles/{date}/{zoom}/{x}/{y}.png`
- Pre-generated for zoom 0-7
- On-demand generated for zoom 8-15

## Performance Optimizations

### Pre-Calculation Strategy

**Database Triggers:**

- Statistics calculated once when raster inserted
- Subsequent queries read from `pourpoint.statistics`
- Eliminates expensive real-time raster processing

**Tile Generation:**

- Map tiles generated on insert (zoom 0-7)
- Higher zoom tiles generated on-demand and cached
- Reduces API response time

### Spatial Indexing

**PostGIS Indexes:**

- Spatial indexes on all geometry columns
- R-tree indexes for fast intersection queries
- Raster tile indexes for quick lookups

### Hybrid Storage

**PostgreSQL + Filesystem:**

- PostgreSQL: Metadata, statistics, small rasters
- Filesystem COGs: Full-resolution SNODAS rasters
- Best of both: Fast queries + Efficient storage

## Data Update Frequency

| Data Type       | Update Frequency | Latency   |
| --------------- | ---------------- | --------- |
| SNODAS Rasters  | Daily            | ~1-2 days |
| Streamflow Data | Monthly          | ~1 month  |
| Pourpoints      | As needed        | Real-time |
| Map Tiles       | On raster insert | Immediate |
| Statistics      | On raster insert | Immediate |

## Data Retention

**Typical Setup:**

- SNODAS: Complete archive from 2004 to present
- Streamflow: Station-specific (often 10-40 years)
- Pourpoints: Persistent (unless deleted)
- Statistics: Persistent (matches raster availability)

## Related Documentation

- `bin/snodas-download.bash` - SNODAS download script
- `bin/snodas-streamflow-import.bash` - Streamflow import script
- `snodas/management/commands/loadraster.py` - Raster loading command
- `snodas/management/commands/loadpourpoint.py` - Pourpoint loading command
- `snodas/management/commands/loadstreamflow.py` - Streamflow loading command
- `doc/POURPOINT.md` - Pourpoint concept documentation

## External Resources

### SNODAS

- NSIDC Dataset: https://nsidc.org/data/g02158
- NOAA SNODAS Info: https://www.nohrsc.noaa.gov/nsa/

### NRCS Data

- Water and Climate Information System:
  https://www.nrcs.usda.gov/wps/portal/wcc/home/
- AWDB (Air-Water Database):
  https://www.nrcs.usda.gov/wps/portal/wcc/home/aboutUs/monitoringPrograms/automatedWaterDatabase/

### eBagis

- Portland State Geography: https://www.pdx.edu/geography/

### Elevation Data

- USGS 3DEP: https://www.usgs.gov/3d-elevation-program
- SRTM: https://www2.jpl.nasa.gov/srtm/
