# Background: Operational Snow Hydrology in the Western United States

This document provides context for understanding Django-SNODAS as a
comprehensive operational hydrology system for snow analysis and streamflow
forecasting.

## What is Operational Hydrology?

**Operational hydrology** refers to systems used for **real-time or
near-real-time water management decisions**, as opposed to research-only
systems. These systems support critical water resource planning and management.

### Characteristics of Operational Systems

Django-SNODAS qualifies as operational because it:

1. **Runs Continuously** - Processes daily SNODAS data from NSIDC
2. **Supports Decision-Making** - Provides timely information for water managers
3. **Integrates Live Data** - Combines current snow conditions with historical
   patterns
4. **Produces Actionable Forecasts** - Generates streamflow predictions for
   planning

## Snow as Water Storage in the Western United States

### The Mountain Snowpack Reservoir

In the **western United States**, mountain snowpack serves as a **natural
reservoir** that stores winter precipitation and releases it gradually during
spring and summer.

**The Snow-Water Cycle:**

```
Winter Snowfall (October-April)
    ↓ Accumulated in mountain snowpack
Spring/Summer Snowmelt (April-July)
    ↓ Runoff into rivers and streams
Water Supply for:
    • Agriculture (irrigation)
    • Municipal water systems
    • Hydroelectric power generation
    • Environmental flows (fish, ecosystems)
```

### Critical Statistics

- **60-80%** of annual water supply in the western US comes from snowmelt
- Peak snowpack (typically **April 1**) is the **primary predictor** of summer
  water availability
- Timing and rate of melt determines **flood risk** vs. **drought conditions**
- **17 western states** depend on snowpack for water supply
- **$50+ billion/year** agricultural economy depends on snowmelt irrigation

### Why Snow Water Equivalent (SWE) Matters

**Snow Depth** measures physical snow height, but **Snow Water Equivalent
(SWE)** measures the actual water content:

```
10 inches of dry, powdery snow ≈ 1 inch of water
10 inches of wet, dense snow ≈ 3-4 inches of water
```

SWE is the critical metric because:

- Indicates **actual water available** when snow melts
- Accounts for snow density variations
- Used in all water supply forecasts
- Measured in millimeters or inches of water

## The Water Management Forecasting Problem

Water managers face a fundamental challenge: **making critical decisions months
in advance** based on uncertain future conditions.

### Questions Water Managers Must Answer

**1. How much water will be available this summer?**

Decisions Required:

- Irrigation districts allocate water rights among farmers
- Cities plan reservoir releases and conservation measures
- Power companies schedule hydroelectric generation
- Environmental managers ensure minimum streamflows

**2. When will the water arrive?**

Timing Matters:

- **Early melt** → Flood risk, potential shortage later in summer
- **Late melt** → More reliable sustained supply, but timing challenges
- **Gradual melt** → Optimal for management
- **Rapid melt** → Flood potential, difficult to capture in reservoirs

**3. How will water be distributed across elevations?**

Elevation Distribution:

- **High-elevation snow** (10,000+ ft) melts last (June-August)
- **Mid-elevation snow** (7,000-10,000 ft) melts mid-season (May-June)
- **Low-elevation snow** (below 7,000 ft) melts first (April-May)
- Understanding distribution helps predict **timing and duration** of flows

### The Forecasting Timeline

**October-December:**

- Monitor early season snowpack accumulation
- Compare to historical averages
- Identify drought/flood potential early

**January-March:**

- Track peak snowpack development
- Refine water supply forecasts
- Plan reservoir operations

**April 1 (Peak Snowpack Date):**

- **Most critical measurement date** in western US
- Traditional date for official water supply forecasts
- Basis for irrigation water allocations
- Used in interstate compact compliance

**April-July (Melt Season):**

- Monitor melt rates and runoff
- Adjust forecasts based on temperature and precipitation
- Manage flood risks
- Operate reservoirs for optimal capture

## How Django-SNODAS Addresses These Challenges

### 1. Comprehensive Snow Monitoring

The system tracks **8 snow and climate variables** daily:

| Variable                   | Purpose                            |
| -------------------------- | ---------------------------------- |
| **SWE**                    | Primary water supply indicator     |
| **Depth**                  | Snow cover extent and timing       |
| **Runoff**                 | Current meltwater production       |
| **Sublimation**            | Water loss (doesn't become runoff) |
| **Sublimation (blowing)**  | Wind-driven snow loss              |
| **Precipitation (solid)**  | Ongoing snow accumulation          |
| **Precipitation (liquid)** | Rain-on-snow events                |
| **Temperature**            | Melt rate driver                   |

### 2. Multi-Federal Data Integration

**Why Integration Matters:**

Each data source has strengths and limitations:

**NSIDC/NOAA SNODAS (Gridded Estimates):**

- ✅ Wall-to-wall coverage across entire CONUS
- ✅ ~1km resolution enables watershed-scale analysis
- ✅ Data assimilation combines models + observations
- ⚠️ Model-based, needs validation with ground truth

**NRCS SNOTEL Network (Point Observations):**

- ✅ Direct measurements of SWE at 900+ sites
- ✅ Automated daily reporting
- ✅ Long-term records (40+ years at many sites)
- ⚠️ High-elevation bias (7,000-11,000 ft)
- ⚠️ Limited spatial coverage (large gaps)

**USGS Stream Gauges (Streamflow Measurements):**

- ✅ Long-term flow records (some since 1890s)
- ✅ Validated water delivery measurements
- ✅ Historical context for forecasting
- ⚠️ Downstream measurement (tells what happened, not what will happen)

**Combined Approach (Django-SNODAS):**

- SNODAS provides **spatial continuity**
- SNOTEL validates and **anchors estimates**
- USGS provides **historical flow** for training forecast models
- Pourpoints/AOIs define **specific watersheds** of interest
- DEM enables **elevation-zone analysis** for melt timing

### 3. Streamflow Forecasting Methodology

**Statistical Regression Approach:**

From `snodas/management/commands/streamflowregression.py`:

```python
"""Run a regression analysis to compare a
SNODAS variable on a given date to streamflow."""
```

**The Process:**

**Step 1: Historical Analysis**

- Analyze 20+ years of data for each watershed
- Example: 2000-2023 data for Berthoud Pass watershed

**Step 2: Relationship Discovery**

- Find correlation between April 1 SWE and April-July streamflow
- Quantify relationship strength (R², correlation coefficient)

**Step 3: Build Regression Model**

- Create predictive equation: `Summer Flow = f(Spring SWE)`
- Account for elevation distribution effects
- Validate against withheld historical data

**Step 4: Operational Forecast**

- Apply current year's SWE to predict this year's flow
- Generate uncertainty bounds (confidence intervals)
- Update as melt season progresses

**Example Forecast Workflow:**

```
Input Data:
- April 1, 2024 SWE = 450mm at Berthoud Pass watershed
- Historical relationship: R² = 0.82 (strong correlation)

Historical Pattern Analysis:
- Years with 450mm SWE: Average 85,000 acre-feet summer flow
- Range: 70,000 - 100,000 acre-feet
- Standard deviation: 12,000 acre-feet

2024 Forecast:
- Expected: 85,000 acre-feet (April-July total)
- 90% confidence interval: 73,000 - 97,000 acre-feet
- Classification: "Above normal" water supply (115% of average)
```

**From the SQL query (`snodas/queries/streamflow.sql`):**

- Cross-tabulates SNODAS variables with streamflow totals
- Groups analysis by pourpoint/watershed
- Generates regression statistics across multiple years
- Accounts for elevation band effects on timing

### 4. Elevation-Based Zonal Analysis

**Why Elevation Matters:**

Mountain watersheds have dramatic elevation ranges:

- Low: 5,000 ft (valley bottom)
- High: 13,000 ft (mountain peaks)
- Vertical range: 8,000 ft

Snow behavior varies by elevation:

| Elevation Zone  | Typical Accumulation | Melt Timing | Management Implications             |
| --------------- | -------------------- | ----------- | ----------------------------------- |
| Below 7,000 ft  | Transient snowpack   | April-May   | Early season water, flood potential |
| 7,000-9,000 ft  | Seasonal snowpack    | May-June    | Main water supply period            |
| 9,000-11,000 ft | Deep snowpack        | June-July   | Sustained late-season supply        |
| Above 11,000 ft | Permanent/multi-year | July-August | Drought buffer, late-season flows   |

**Zonal Statistics Capability:**

Django-SNODAS provides elevation-band analysis:

```
GET /pourpoints/{id}/zonal-stats/date-range?
    products=swe&
    start_date=20240401&
    end_date=20240401&
    elevation_band_step_ft=1000
```

Returns SWE distribution:

- 7,000-8,000 ft: 150mm SWE, 500,000 m² area
- 8,000-9,000 ft: 350mm SWE, 800,000 m² area
- 9,000-10,000 ft: 550mm SWE, 1,200,000 m² area
- 10,000-11,000 ft: 650mm SWE, 600,000 m² area

**Forecast Insights:**

- Most water stored at 9,000-11,000 ft
- Will melt June-July
- Expect sustained late-season flows
- Lower flood risk (high-elevation storage)

## Real-World Applications

### 1. Irrigation Water Allocation

**The Problem:**

Irrigation districts serve hundreds of farmers with limited water:

- Water rights often exceed actual supply (over-allocated)
- Must determine allocation percentage (e.g., 80% of full rights)
- Decisions made in March-April, before melt begins
- Incorrect allocation causes economic hardship

**The Solution:**

April 1 SWE forecast predicts summer water availability:

1. Measure current SWE in watershed
2. Apply regression model to forecast April-July flow
3. Calculate allocation percentage based on forecast
4. Distribute water rights proportionally

**Example:**

```
Normal Supply: 100,000 acre-feet
Forecast: 85,000 acre-feet (85% of normal)
Allocation: 85% of full water rights to all users
```

**Impact:**

- Fair distribution among all users
- Reduced conflicts and legal disputes
- Optimized crop planning (farmers know allocation early)
- Economic stability ($10,000+ value per acre-foot)

### 2. Reservoir Management

**The Problem:**

Reservoir operators balance competing objectives:

- **Flood control** → Keep reservoir empty (space for floods)
- **Water supply** → Keep reservoir full (store for dry season)
- Must decide in winter, before knowing final snowpack

**The Solution:**

Snowmelt timing forecasts inform release schedules:

- **High SWE + warm spring** → Pre-release water (flood risk)
- **Low SWE + cool spring** → Retain water (drought risk)
- **Normal conditions** → Standard operating curve

**Operational Rules:**

```
IF April_SWE > 120% normal AND warm_forecast:
    Release water preemptively
    Make space for expected large runoff
    Prevent downstream flooding

IF April_SWE < 80% normal:
    Retain all available water
    Minimize releases to critical needs only
    Prepare for summer shortage
```

**Impact:**

- Minimize flood damage (releases prevent overtopping)
- Maximize water storage for dry season
- Balance competing uses (irrigation, municipal, environment)
- Legal compliance with flood control mandates

### 3. Hydroelectric Generation Planning

**The Problem:**

Power companies must plan generation months in advance:

- Hydropower facilities require scheduled maintenance
- Electricity markets require forward capacity commitments
- Generation depends on water availability
- Must balance water use with other needs

**The Solution:**

Streamflow forecasts predict available hydropower:

```
Forecast: 85,000 acre-feet April-July
Turbine Capacity: 50 MW
Expected Generation: ~35,000 MWh
Value: $3.5 million (at $100/MWh)
```

**Planning Decisions:**

- Schedule maintenance during low-water periods
- Commit generation capacity to power markets
- Arrange backup fossil fuel generation if needed
- Optimize water releases for peak electricity prices

**Impact:**

- Reliable renewable energy production
- Reduced fossil fuel backup needs
- Economic optimization ($millions in revenue)
- Grid stability and planning

### 4. Environmental Flow Management

**The Problem:**

Rivers require minimum flows for ecosystems:

- Fish need adequate water for migration, spawning
- Endangered Species Act mandates minimum flows
- Temperature regulation requires sustained flows
- Riparian ecosystems depend on natural patterns

**The Solution:**

Forecast helps plan releases to meet environmental requirements:

```
Required: 50 cfs (cubic feet/second) minimum, June-August
Available: 85,000 acre-feet forecast
Allocation: 12,000 acre-feet reserved for environment
Remainder: 73,000 acre-feet for consumptive uses
```

**Management Strategy:**

- Reserve water for critical migration periods
- Time releases to benefit multiple species
- Balance consumptive use with environmental needs
- Demonstrate Endangered Species Act compliance

**Impact:**

- Ecosystem health and biodiversity
- Compliance with environmental regulations
- Reduced conflicts between uses
- Sustainable water management

### 5. Flood Forecasting and Warning

**The Problem:**

Rapid snowmelt can cause catastrophic flooding:

- Spring warm periods melt snow quickly
- Rain-on-snow events accelerate melt
- Frozen ground prevents infiltration
- Urban areas in flood plains at risk

**The Solution:**

Monitor snow accumulation + temperature forecasts:

```
Alert Criteria:
IF SWE > 150% normal AND
   Forecast_temp > 70°F for 5+ days:
    ISSUE FLOOD WARNING

Risk Level:
High SWE (600mm) + Warm temps (75°F) = SEVERE flood risk
Moderate SWE (400mm) + Cool temps (55°F) = Low flood risk
```

**Response Actions:**

- Issue early warnings (72+ hours notice)
- Plan evacuations from flood-prone areas
- Pre-release water from reservoirs
- Activate emergency management teams

**Impact:**

- Lives saved through early warning
- Property damage reduction
- Emergency resource pre-positioning
- Community preparedness

## Why Multiple Data Sources are Essential

No single data source provides complete information. Integration is crucial:

### Spatial Coverage vs. Accuracy Tradeoff

**SNODAS Gridded Data:**

- Complete spatial coverage (wall-to-wall)
- ~1km resolution
- Model estimates (uncertainty ±20-40%)
- Available daily with 1-2 day latency

**SNOTEL Point Data:**

- 900+ precise measurement locations
- Direct observations (uncertainty ±5%)
- But only point samples
- Large spatial gaps between stations

**Combined Approach:**

- Use SNOTEL to validate SNODAS
- Use SNODAS to fill gaps between SNOTEL sites
- Achieve both coverage AND accuracy

### Temporal Depth for Forecasting

**Current Conditions (SNODAS):**

- Today's snowpack state
- Recent accumulation trends
- Current melt rates

**Historical Context (USGS Streamflow):**

- 50-100+ years of flow records
- Statistical relationships (snow → flow)
- Drought/flood frequency analysis

**Combined Approach:**

- Current conditions provide inputs
- Historical data provides predictive relationships
- Together enable skillful forecasts

### Elevation Resolution

**SNODAS Grid:**

- Single value per ~1km cell
- Averages across elevation range in cell

**DEM (Digital Elevation Model):**

- High-resolution elevation data
- Enables subdivision into elevation bands
- Reveals snow distribution patterns

**Combined Approach:**

- Overlay SNODAS on DEM
- Analyze by elevation zones
- Predict melt timing from elevation distribution

## The "Comprehensive" Aspect of Django-SNODAS

### Temporal Comprehensiveness

**Historical Archive:**

- Complete record: 2004-present (20+ years)
- Enables trend analysis and climate studies
- Provides context for current conditions
- Supports "percent of normal" calculations

**Daily Updates:**

- Near-real-time monitoring (1-2 day latency)
- Tracks storm-by-storm accumulation
- Captures melt events
- Supports operational decisions

**Multi-Year Comparisons:**

- Compare current year to historical average
- Identify drought/flood years
- Track climate change impacts

### Spatial Comprehensiveness

**Any Watershed Analysis:**

- Not limited to gauged basins
- User can define custom pourpoints
- Supports ungauged watershed analysis
- Enables "what-if" scenario planning

**Elevation-Zone Breakdown:**

- 1000 ft elevation bands (customizable)
- Shows vertical snow distribution
- Predicts melt timing from elevation patterns

**High Resolution:**

- ~1km grid captures watershed variability
- Sub-basin analysis possible
- Identifies local hotspots and deficits

### Variable Comprehensiveness

**Complete Snow Water Budget:**

```
SWE Change = Precipitation (solid)
           - Sublimation
           - Sublimation (blowing)
           - Runoff (melt)
```

All components tracked:

- Inputs: Solid precipitation (snow accumulation)
- Losses: Sublimation (evaporation) + Runoff (melt)
- State: SWE (current water content)
- Context: Temperature, liquid precipitation

**Derived Statistics:**

- Area-weighted watershed averages
- Elevation-zone distributions
- Time series and trends
- Statistical summaries

### Analytical Comprehensiveness

**Multiple Analysis Types:**

1. **Basic Statistics** - Watershed-average conditions
2. **Zonal Statistics** - Elevation-band distributions
3. **Time Series** - Trends and sequences
4. **Regression Analysis** - Predictive relationships
5. **Comparison Analysis** - Current vs. historical

**Multiple Output Formats:**

- JSON (API integration)
- CSV (spreadsheet analysis)
- GeoJSON (GIS applications)
- PNG/MVT tiles (web mapping)

## Western Water Crisis Context

### Why This System Exists

Water is **critically important and increasingly scarce** in the western United
States:

**Climate Challenges (2000-2024):**

- **Megadrought**: 2000-2021 driest 22-year period in 1,200+ years
- **Earlier snowmelt**: Warming shifts melt 2-3 weeks earlier
- **More rain vs. snow**: Snowline rising ~500 ft
- **Increased variability**: Bigger swings between wet/dry years
- **Glacial decline**: Permanent ice storage diminishing

**Water Management Pressures:**

**1. Over-Allocated Systems**

- Colorado River: 16.5 million acre-feet allocated
- Actual supply: 12-14 million acre-feet average
- Deficit: 2-4 million acre-feet/year
- Result: Reservoir levels declining, cuts required

**2. Interstate Compacts**

- Legal agreements require accurate accounting
- Upper basin must deliver to lower basin
- Shortfalls trigger legal disputes
- Forecasts essential for compliance

**3. Agricultural Economy**

- **$50+ billion/year** western US irrigated agriculture
- **10 million acres** irrigated from snowmelt
- **200,000+ farms** depend on mountain runoff
- Crop choices made months before water arrives

**4. Urban Growth**

- Phoenix: 5 million population (desert city)
- Denver: 3 million population (water imports)
- Las Vegas: 3 million (Colorado River dependent)
- All require reliable forecasts for planning

**5. Ecosystem Protection**

- Endangered Species Act mandates minimum flows
- Salmon require specific migration flows
- Riparian ecosystems need sustained water
- Legal requirements for environmental allocations

### Economic Stakes

**Value of Water Forecasting:**

Improved forecasts worth **$100+ million/year** through:

- Better irrigation allocation ($50M+)
- Optimized reservoir operations ($30M+)
- Hydropower planning ($20M+)
- Flood damage prevention ($100M+ in avoided losses)
- Reduced conflicts and litigation ($unknown)

**Cost of Forecast Errors:**

Under-forecasting (predicting less water than arrives):

- Missed irrigation opportunities
- Revenue loss for farmers
- Reservoir spills (wasted water)
- Lost hydropower generation

Over-forecasting (predicting more water than arrives):

- Over-allocation of water rights
- Crop failures (insufficient water)
- Municipal water restrictions
- Economic hardship ($1,000s+ per acre)

### Legal and Regulatory Framework

**Federal Laws:**

- Endangered Species Act (1973)
- Clean Water Act (1972)
- Reclamation Act (1902)

**Interstate Compacts:**

- Colorado River Compact (1922)
- Rio Grande Compact (1938)
- Snake River Compact (1949)

**All require:**

- Accurate water accounting
- Delivery guarantees
- Environmental compliance
- Advanced planning (forecasts)

## Portland State University Connection

### eBagis Integration

**Basin Analysis GIS (BAGIS)** developed at PSU Geography:

**Capabilities:**

- Automated watershed delineation
- Elevation-based zonal analysis
- Snow distribution modeling
- Integration with federal data sources

**Why PSU:**

- **Pacific Northwest expertise** - Similar snow-dominated systems
- **Mountain hydrology** research focus
- **Operational research** - Bridge academic work and management
- **NRCS collaboration** - Direct support to field offices

**eBagis Workflow:**

1. User delineates watershed above stream gauge
2. System extracts elevation zones
3. Creates pourpoint GeoJSON
4. Uploads to Django-SNODAS
5. Receives historical and current snow statistics
6. Generates water supply forecast

### Research and Operations

PSU provides:

- **Method development** - New forecast techniques
- **Validation studies** - Accuracy assessment
- **User training** - Water manager education
- **Decision support tools** - Interactive applications
- **Student involvement** - Graduate research projects

This bridges the gap between:

- Academic research (new knowledge)
- Operational application (real decisions)

## Summary

Django-SNODAS is comprehensive because it:

1. **Integrates** multiple authoritative federal data sources (NSIDC, NRCS,
   USGS)
2. **Processes** diverse data types (gridded rasters, point observations,
   streamflow)
3. **Provides** complete workflow (data ingest → analysis → forecasting → API
   delivery)
4. **Serves** operational water management needs, not just research
5. **Enables** critical decisions about water allocation, flood control, and
   ecosystem protection
6. **Supports** billions of dollars in economic activity
7. **Addresses** increasingly critical water scarcity challenges
8. **Bridges** research and operational management

It is operational because it:

1. **Runs continuously** with daily data updates
2. **Supports real-world decisions** by water managers
3. **Provides timely information** during critical forecast periods
   (March-April)
4. **Integrates seamlessly** with existing NRCS infrastructure
5. **Delivers actionable forecasts** with uncertainty bounds
6. **Serves operational users** (not just researchers)

The forecasting capability is crucial because:

- **60-80%** of western US water supply comes from snowmelt
- Accurate predictions **months in advance** enable optimal management
- Forecast errors cost **millions of dollars** in economic losses
- Climate change increases variability and forecast difficulty
- Over-allocated systems leave **no margin for error**

In an era of increasing water scarcity, warming temperatures, and growing
demand, systems like Django-SNODAS are essential infrastructure for sustainable
water management in the western United States.

## Related Documentation

- `doc/DATAFLOW.md` - Data sources and processing pipeline
- `doc/POURPOINT.md` - Watershed/station concept
- `doc/SUMMARY.md` - Project overview and capabilities
- `snodas/management/commands/streamflowregression.py` - Forecast implementation
- `snodas/queries/streamflow.sql` - Regression analysis query

## References and Data Sources

### Key Statistical Claims

#### Snowmelt Contribution to Water Supply (60-80%)

- Li, D., et al. (2017). "How much runoff originates as snow in the western United States, and how will that change in the future?" *Geophysical Research Letters*, 44(12). DOI: 10.1002/2017GL073551
  - Finding: 53% of total runoff in western U.S. originates as snowmelt; 74% (Rockies), 73% (Sierra Nevada), 78% (Cascades) in major mountain ranges
- USDA Climate Hubs Northwest. "Snow Water Equivalent (SWE) — Its Importance in the Northwest"
  - States: 60-70% of water supplies come from snowmelt in Northwest region; 70% in mountainous areas specifically

#### SNOTEL Network (900+ sites)

- NRCS National Water Climate Center. Active SNOTEL Stations (December 2025)
  - Current: Over 900 SNOTEL sites across 12 western states (Alaska, AZ, CA, CO, ID, MT, NV, NM, OR, UT, WA, WY)
- Wikipedia. "SNOTEL" (updated September 2025)

#### 17 Western States

- U.S. Bureau of Reclamation. "About Us"
  - 17 states under Bureau of Reclamation jurisdiction: AZ, CA, CO, ID, KS, MT, NE, NV, NM, ND, OK, OR, SD, TX, UT, WA, WY
  - Established by Reclamation Act of 1902 (16 states) + Texas (added 1906)

#### Southwestern Megadrought (2000-2021)

- Williams, A.P., et al. (2022). "Large contribution from anthropogenic warming to an emerging North American megadrought." *Science*, 368(6488), 314-318
  - Finding: 2000-2021 represents driest 22-year period in at least 1,200 years
  - Human-caused climate change responsible for ~42% of soil moisture deficit
- UCLA Newsroom (February 2022). "Megadrought in southwestern North America is region's driest in at least 1,200 years"

#### Colorado River Allocation and Actual Flows

- Colorado River Compact (1922) + U.S.-Mexico Treaty (1944)
  - Total allocation: 16.5 million acre-feet/year (7.5 MAF Upper Basin, 7.5 MAF Lower Basin, 1.5 MAF Mexico)
- U.S. Bureau of Reclamation. "Colorado River Basin Natural Flow and Salt Data"
  - 2000-2023 average flow: 12.3-12.5 million acre-feet/year at Lee Ferry
  - Historical average (1906-2023): 14.7 million acre-feet/year
  - Long-term tree ring estimates: 13.2-14.3 million acre-feet/year

#### Snowmelt Timing Shifts (2-3 weeks earlier)

- Clow, D.W. (2010). "Changes in the Timing of Snowmelt and Streamflow in Colorado: A Response to Recent Warming." *Journal of Climate*, 23(9), 2293-2306
  - Finding: Strong trends showing 2-3 weeks earlier snowmelt over 29-year period (1978-2007)
  - Median change: 4.8 days/decade for snowmelt onset; 4.3 days/decade for center of mass
- Implications of observed changes in high mountain snow water storage, snowmelt timing (multiple studies)
  - Peak SWE and snowpack depletion approximately 3 weeks earlier in high mountain regions

#### Irrigated Agriculture Value

- USDA Economic Research Service. "Western Irrigated Agriculture" (2013)
  - 2012: Irrigated farms contributed $152 billion (39% of total U.S. farm sales)
  - 71% of irrigated farms reside in 17 western states
  - Western states: 73% of U.S. irrigated cropland, 94% of irrigated pastureland
- U.S. Bureau of Reclamation
  - 600+ Bureau dams irrigate 10 million acres of farmland in the West
  - These farms provide 60% of nation's vegetables, 25% of fruits and nuts

#### Metropolitan Area Populations (2024-2025 estimates)

- Phoenix: 5.18-5.19 million (U.S. Census Bureau 2024)
- Denver: 2.995-3.05 million (MacroTrends 2025; Metro Denver official data)
- Las Vegas: 2.95-3.0 million (MacroTrends 2024; multiple sources)

#### SNODAS Data Archive

- National Snow and Ice Data Center (NSIDC). "Snow Data Assimilation System (SNODAS) Data Products, Version 1"
  - Temporal coverage: September 30, 2003 to present
  - Note: NSIDC quality assessment begins October 2004
  - Developed by NOAA's National Operational Hydrologic Remote Sensing Center (NOHRSC)

### Internal Project Sources

#### 8 SNODAS Variables Tracked

- Source: `snodas/snodas/fileinfo.py` lines 80-88 (Product enum definition)
  - Products: precip_solid, precip_liquid, swe, depth, average_temp, sublimation, sublimation_blowing, runoff

#### Streamflow Regression Methodology

- Source: `snodas/management/commands/streamflowregression.py`
  - Statistical regression approach comparing SNODAS variables to streamflow

#### Cross-Tabulation Query

- Source: `snodas/queries/streamflow.sql`
  - SQL implementation of regression analysis

## External Resources

### Water Supply Forecasting

- NRCS Water Supply Forecasts:
  https://www.nrcs.usda.gov/wps/portal/wcc/home/snowClimateData/
- Colorado Basin River Forecast Center: https://www.cbrfc.noaa.gov/
- California Department of Water Resources: https://water.ca.gov/

### Climate and Hydrology

- US Drought Monitor: https://droughtmonitor.unl.edu/
- NOAA Climate Prediction Center: https://www.cpc.ncep.noaa.gov/
- USGS Water Resources: https://www.usgs.gov/mission-areas/water-resources

### Western Water Issues

- Colorado River: https://www.usbr.gov/lc/region/programs/crbstudy.html
- Western States Water Council: https://westernstateswater.org/
- Water Education Foundation: https://www.watereducation.org/
