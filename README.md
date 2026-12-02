# METEORFOCUS
### Weather Intelligence for Energy Markets

An independent weather intelligence dashboard combining NOAA observations, regional forecasts, historical station records, and county-level climate data. Explore Heating Degree Days (HDD), Cooling Degree Days (CDD), and weather patterns relevant to energy and commodity markets.
## Project Links

- 🌐 [Open MeteorFocus Dashboard](https://gtvegas11-png.github.io/meteorfocus/)
- 📚 [MeteorFocus Wiki Documentation](https://github.com/gtvegas11-png/meteorfocus/wiki)
- 💻 [GitHub Repository](https://github.com/gtvegas11-png/meteorfocus)
---

## Overview

MeteorFocus is a developing weather analytics platform focused on the intersection of meteorology, energy demand, and commodity markets.

The project transforms publicly available weather information into accessible visual intelligence for exploring regional weather conditions, historical observations, and heating and cooling demand indicators.

## Platform Features

### 🇺🇸 National Weather Intelligence
- National weather monitoring map
- Regional weather observations
- NOAA/NWS forecast integration
- Weather conditions across multiple U.S. regions

### 📍 County Weather Intelligence
- 3,107 U.S. county records in the current preliminary dataset
- Observed temperature mapping
- Heating Degree Days (HDD)
- Cooling Degree Days (CDD)
- Precipitation observations
- Interactive county-level geographic visualization

### 🌡️ NOAA Station Network
- 105 weather station records
- Historical daily observations
- Temperature, HDD, CDD, and precipitation
- Historical date selection
- Temperature and degree-day trend visualizations
- Sunrise and sunset information

### ⚡ Regional Energy Analytics
- ERCOT
- PJM
- MISO
- CAISO
- NYISO
- ISO-NE

Regional weather information is organized around major U.S. energy-market areas to explore potential weather-driven demand implications.

## Data Sources

MeteorFocus uses publicly available meteorological information, including:

- NOAA / National Weather Service
- NOAA GHCN-Daily station observations
- NOAA nClimGrid county-level climate observations
- NOAA climate normals
- Public geographic boundary datasets

Individual datasets may have different observation periods and update schedules.

## Heating and Cooling Degree Days

MeteorFocus uses a 65°F reference temperature for its standard degree-day indicators.

- **HDD:** Measures accumulated temperature below the 65°F reference.
- **CDD:** Measures accumulated temperature above the 65°F reference.

These indicators help describe weather-related heating and cooling demand patterns.

## Technology

- HTML
- CSS
- JavaScript
- Leaflet
- NOAA/NWS APIs
- JSON weather datasets
- Python-based weather data processing

## Development Roadmap

Planned areas of development include:

- Expanded national county-level observations
- Historical weather analytics
- Temperature anomaly intelligence
- GFS and ECMWF forecast model comparisons
- Regional energy demand analytics
- Expanded weather data visualization
## ⚡ Energy & Commodity Market Intelligence

MeteorFocus combines NOAA weather intelligence with U.S. Energy Information Administration (EIA) data to provide additional context for energy operations and commodity research.

### National Energy Data
- **Natural Gas:** U.S. marketed natural gas production.
- **Electricity:** U.S. electricity generation.

### Alaska Energy Data
- Natural gas production
- Crude oil production
- Electricity sales
- Renewable electricity generation

### Weather-Driven Energy Indicators
- National and regional Heating Degree Days (HDD).
- National and regional Cooling Degree Days (CDD).
- Alaska GFS forecast-based HDD and CDD outlook.
- 65°F reference temperature for degree-day calculations.

### Data Sources
- NOAA Global Forecast System (GFS)
- NOAA/National Weather Service observations
- U.S. Energy Information Administration (EIA)

**Methodology note:** EIA figures are reported energy statistics. GFS-derived HDD/CDD values are weather-based indicators, not measured energy consumption or validated commodity-price forecasts.

### Detailed Documentation

See the [Energy & Commodity Market Intelligence Wiki](https://github.com/gtvegas11-png/meteorfocus/wiki/Energy-and-Commodity-Market-Intelligence) for endpoint details, data sources, and methodology.
These capabilities are under development and are not necessarily available in the current live dashboard.

## Project Status

MeteorFocus is an independently developed, evolving weather intelligence project.

Its objective is to make publicly available weather information more accessible for meteorological research, regional analysis, and energy-market exploration.

**Live Dashboard:**  
https://gtvegas11-png.github.io/meteorfocus/

**Source Code:**  
https://github.com/gtvegas11-png/meteorfocus


---

*Weather Intelligence. Regional Insight. Better Data.*
