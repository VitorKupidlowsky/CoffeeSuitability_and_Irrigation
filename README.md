# ☕ Coffea arabica Climate Competitiveness & Irrigation Adaptation Model

This repository contains the spatial modeling and economic analysis pipeline for evaluating the impact of climate change on global *Coffea arabica* production. It calculates baseline suitability (2000-2023), future climate impacts (2050 SSP5-8.5), and quantifies the economic feasibility of irrigation as a climate adaptation strategy.

## 📌 Project Overview
As climate change alters global temperature and precipitation patterns, the viability of traditional coffee-growing regions is threatened. This project uses a continuous EcoCrop logic to assess:
1. **Climate Impact:** How much highly suitable land will be lost or degraded by 2050.
2. **Adaptation Feasibility:** The exact volumetric water deficit required to restore historical moisture levels.
3. **Economic Exposure:** The Levelized Cost of Water (LCOW) and the total financial burden of implementing irrigation across the global coffee belt.

## 📂 Repository Structure
* **`Coffee_delta.js` (Google Earth Engine):** The master JavaScript pipeline. It processes CMIP6 climate models, TerraClimate baselines, and SoilGrids data to generate global suitability maps and regional shift statistics.
* **`Code_Python.ipynb` (Jupyter Notebook):** The local Python engine. It ingests the spatial exports from GEE, calculates localized water pumping/infrastructure costs, and generates publication-ready visualizations (e.g., market footprint bubble charts).

## 🛠️ Tech Stack & Requirements

### Part 1: Google Earth Engine (JavaScript)
* Requires a [Google Earth Engine](https://earthengine.google.com/) account.
* **Key Datasets Used:** MPI-ESM1-2-HR (CMIP6), TerraClimate, ERA5-Land, SoilGrids, ESA WorldCover.

### Part 2: Local Python Environment
To run the Jupyter Notebook, you need Python 3.8+ and the following geospatial/data science libraries:
```bash
pip install numpy pandas xarray rioxarray geopandas rasterio shapely pyproj matplotlib scipy
