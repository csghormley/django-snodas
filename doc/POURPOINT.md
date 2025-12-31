# The Pourpoint Concept

A **pourpoint** is a fundamental data structure in this SNODAS project that
represents a **measurement station with an associated Area of Interest (AOI)**.
The term comes from French hydrological terminology, where "pour point" refers
to the outlet or drainage point of a watershed.

## Components of a Pourpoint

Each pourpoint consists of two main geometric elements:

1. **A Point** - The precise geographic location (latitude/longitude) of the
   measurement station
2. **A Polygon (optional)** - The Area of Interest (AOI) boundary, representing
   a watershed, basin, or study area

## Database Structure

Defined in `snodas/migrations/sql/0001_initial.sql:322-341`:

```sql
CREATE TABLE pourpoint.pourpoint (
  "pourpoint_id" serial PRIMARY KEY,
  "name" text NOT NULL,
  "awdb_id" text,  -- Station triplet identifier
  "source" pourpoint.source NOT NULL,  -- 'ref', 'awdb', or 'user'
  "point" geometry(Point, 4326) NOT NULL,
  "polygon" geometry,
  "polygon_simple" geometry,  -- Simplified version for faster queries
  "area_meters" float  -- Auto-calculated by trigger
)
```

### Table Fields

- **`pourpoint_id`** - Auto-incrementing primary key
- **`name`** - Human-readable name (e.g., "Berthoud Pass")
- **`awdb_id`** - Station triplet identifier (e.g., "12354500:MT:USGS")
  - Format: `StationID:State:SourceAgency`
- **`source`** - Origin of data: `ref` (reference), `awdb` (Air Water Database),
  or `user`
- **`point`** - Geographic point location (WGS84, EPSG:4326)
- **`polygon`** - Full-resolution AOI boundary geometry
- **`polygon_simple`** - Simplified geometry for faster rendering/queries
- **`area_meters`** - Area in square meters (auto-calculated by trigger)

## Key Features

### 1. Station Identification

Each pourpoint has multiple ways to be identified:

- **Database ID**: Numeric `pourpoint_id` (e.g., `42`)
- **Station Triplet**: `awdb_id` in format `"StationID:State:Agency"` (e.g.,
  `"335:CO:SNTL"`)
- **Name**: Human-readable identifier (e.g., "Berthoud Pass")

### 2. Automatic Area Calculation

A database trigger automatically calculates the polygon area whenever a
pourpoint is inserted or updated:

```sql
CREATE OR REPLACE FUNCTION pourpoint.calc_polygon_area()
RETURNS TRIGGER AS $$
BEGIN
  NEW.area_meters = ST_Area(NEW.polygon::geography);
  RETURN NEW;
END;
$$;
```

This ensures `area_meters` is always accurate and synchronized with the polygon
geometry.

### 3. Two Types of Pourpoints

**Point-only Pourpoints:**

- Just a station location (no polygon)
- Used for spot measurements at a specific location
- `polygon`, `polygon_simple`, and `area_meters` are NULL

**Point + Polygon Pourpoints:**

- Station location with watershed/basin boundary
- Used for area-weighted statistics across the AOI
- Enables zonal statistics by elevation bands
- Polygon is rasterized to match SNODAS grid for accurate analysis

### 4. Data Integrity Constraints

The database enforces consistency through a CHECK constraint:

```sql
CONSTRAINT polygon_simple_required CHECK (
  CASE
    WHEN polygon is NULL THEN
      polygon_simple is NULL AND area_meters is NULL
    WHEN polygon is not NULL THEN
      polygon_simple is not NULL AND area_meters is not NULL
  END
)
```

This ensures that if a polygon exists, the simplified version and area are also
present.

## How Pourpoints Are Used

### Loading Data

Use the `loadpourpoint` management command:

```bash
python manage.py loadpourpoint /path/to/pourpoint.geojson
```

**Options:**

- `-u, --update` - Update existing pourpoint if it already exists
- `--skip-legacy-db` - Don't write to PostgreSQL database
- `--skip-raster-db` - Don't write rasterized version to filesystem
- `-d, --dry-run` - Show SQL without executing

**Input Format:**

The command accepts **BAGIS-format GeoJSON** files (from the Basin Analysis GIS
toolkit) containing:

1. **Single Point Feature:**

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
    "source": "awdb"
  }
}
```

2. **GeometryCollection (Point + Polygon):**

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
      "coordinates": [[...]]
    }
  ],
  "properties": {
    "name": "Berthoud Pass",
    "source": "awdb"
  }
}
```

### Statistical Analysis

Pourpoints enable two types of analysis:

#### 1. Basic Statistics

Area-weighted averages of SNODAS variables across the entire AOI polygon:

```
GET /pourpoints/{id}/stats/date-range?start_date=20231201&end_date=20231231
```

Returns daily values for:

- Snow Water Equivalent (SWE)
- Snow Depth
- Runoff
- Sublimation
- Precipitation (solid/liquid)
- Average Temperature

#### 2. Zonal Statistics

Statistics grouped by elevation bands within the AOI:

```
GET /pourpoints/{id}/zonal-stats/date-range?products=swe,depth&start_date=20231201&end_date=20231231&elevation_band_step_ft=1000
```

This breaks down the AOI into elevation bands (e.g., 8000-9000 ft, 9000-10000
ft) and calculates statistics for each band separately.

### Rasterization Process

When a pourpoint with a polygon is loaded:

1. The polygon geometry is converted to the SNODAS grid coordinate system
2. A rasterized version is created matching the exact pixel alignment of SNODAS
   data
3. This rasterized AOI is stored in `pourpoint.rasterized` table
4. During statistical queries, the rasterized polygon serves as a mask
5. Only SNODAS pixels within the mask are included in calculations
6. Results are area-weighted to account for partial pixels at boundaries

### API Access

#### List All Pourpoints

```
GET /pourpoints/
```

Returns GeoJSON FeatureCollection with all pourpoints.

#### Get Single Pourpoint

```
GET /pourpoints/{pourpoint_id}/
GET /pourpoints/by-triplet/{station_triplet}/
```

Examples:

- `/pourpoints/42/` - Get pourpoint with database ID 42
- `/pourpoints/by-triplet/335:CO:SNTL/` - Get by station triplet

#### Map Tiles

```
GET /pourpoints/{zoom}/{x}/{y}.mvt
```

Returns Mapbox Vector Tile (MVT) for interactive web mapping.

## Real-World Example

A typical pourpoint might represent:

- **Point**: Location of a SNOTEL station at `(39.7982°N, 105.7779°W)`
- **Name**: "Berthoud Pass"
- **AWDB ID**: `"335:CO:SNTL"`
- **Source**: `awdb`
- **Polygon**: The upstream watershed boundary (drainage basin)
- **Area**: `12,450,000 m²` (auto-calculated)

### Statistical Query Workflow

When you query statistics for this pourpoint:

1. System retrieves the rasterized polygon from `pourpoint.rasterized`
2. For each requested date, extracts SNODAS pixel values within the boundary
3. Calculates area-weighted averages (accounting for partial pixels at edges)
4. Returns daily SWE, depth, runoff, etc. for the entire watershed
5. Optionally breaks down results by elevation bands using a DEM

### Example Output (JSON)

```json
{
  "pourpoint_id": 42,
  "station_triplet": "335:CO:SNTL",
  "name": "Berthoud Pass",
  "area_meters": 12450000,
  "stats": [
    {
      "date": "2023-12-01",
      "swe": 245.3,
      "depth": 876.2,
      "runoff": 0.0
    },
    {
      "date": "2023-12-02",
      "swe": 251.7,
      "depth": 891.5,
      "runoff": 0.0
    }
  ]
}
```

## Related Database Objects

### `pourpoint.statistics` Table

Pre-calculated statistics for each pourpoint and date, automatically updated by
triggers when new SNODAS rasters are loaded:

```sql
SELECT * FROM pourpoint.statistics
WHERE pourpoint_id = 42 AND date BETWEEN '2023-12-01' AND '2023-12-31'
ORDER BY date;
```

### `pourpoint.rasterized` Table

Rasterized versions of pourpoint polygons aligned to the SNODAS grid:

- Used as masks during statistical calculations
- Ensures pixel-perfect alignment with SNODAS data
- Optimizes query performance

### Database Functions

- `pourpoint.calc_stats_1()` - Calculate statistics for a pourpoint/raster pair
- `pourpoint.get_tile()` - Generate Mapbox Vector Tile for map display
- `pourpoint.calc_polygon_area()` - Trigger function to update area_meters

## Why "Pourpoint"?

In hydrology, the **pour point** is where water "pours out" of a watershed - the
outlet point. By extension, this project uses "pourpoint" to mean **a
measurement location plus its contributing area** - the fundamental unit for
watershed-scale snow analysis.

This design allows the system to:

- Track individual measurement stations with precise geographic locations
- Calculate watershed-scale snow statistics for entire drainage basins
- Support both point-based and area-based analysis
- Analyze snow distribution by elevation within a watershed
- Maintain data integrity through database constraints and triggers
- Provide standardized identifiers (station triplets) for integration with other
  systems

## See Also

- `snodas/views/pourpoints.py` - API endpoint implementations
- `snodas/management/commands/loadpourpoint.py` - Data loading command
- `snodas/snodas/aoi.py` - AOI/pourpoint data class
- `snodas/migrations/sql/0001_initial.sql` - Database schema definition
- `doc/useful-queries.md` - SQL queries for working with pourpoints
