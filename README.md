# CoffeeSuitability_and_Irrigation

[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/)
[![Google Earth Engine](https://img.shields.io/badge/Google%20Earth%20Engine-API-green.svg)](https://earthengine.google.com/)
[![GeoPandas](https://img.shields.io/badge/GeoPandas-Spatial%20Analysis-darkgreen.svg)](https://geopandas.org/)
[![Rasterio](https://img.shields.io/badge/Rasterio-Raster%20IO-yellowgreen.svg)](https://rasterio.readthedocs.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

**CoffeeSuitability_and_Irrigation** is a spatial techno-economic modeling framework that evaluates the biophysical vulnerability, water deficit dynamics, and financial adaptation costs of global *Coffea arabica* production under climate change.

This repository hosts the computational codebase for the Master's Thesis:
> **"The Adaptation Premium: A Techno-Economic GIS Spatial Analysis of Global Coffea arabica Competitiveness under Climate Change"**  
> *Author:* Vitor Medeiros Kupidlowsky Fernandes  
> *Institution:* Rotterdam School of Management, Erasmus University (June 2026)  
> *Supervisors:* Prof. Dion Bongaerts & Dr. Philippe Versijp

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Analytical Framework (Three Phases)](#analytical-framework-three-phases)
3. [Data Sources & Resolution](#data-sources--resolution)
4. [Mathematical & Algorithmic Formulation](#mathematical--algorithmic-formulation)
5. [Key Empirical Findings](#key-empirical-findings)
6. [Repository Structure](#repository-structure)
7. [Installation & Setup](#installation--setup)
8. [Pipeline Execution](#pipeline-execution)
9. [Academic Citation](#academic-citation)
10. [License & Contact](#license--contact)

---

## Project Overview

While conventional agro-ecological zoning models project where crops can survive biologically under future climate trajectories, they treat agricultural adaptation as passive. In practice, artificial irrigation is the primary technical defense against rising temperatures and precipitation deficits. However, the economic feasibility of irrigation varies drastically across landscapes based on elevation, distance to perennial water sources, and regional water stress.

This framework introduces the **Adaptation Premium**—a spatially explicit metric calculating the localized Levelized Cost of Water (LCOW per cubic meter) required to sustain current yields under the 2050 SSP5-8.5 warming scenario. The model identifies where capital investments in irrigation are viable versus where terminal heat stress renders capital investment obsolete, exposing regions to maladaptation and stranded assets.

---

## Analytical Framework (Three Phases)

The modeling pipeline consists of three sequential phases:

```text
Phase 1: Biophysical Baseline & Masking
  ├── TerraClimate climatology (2000-2023, ~4.6 km)
  ├── NASADEM slope (< 30%) and elevation
  ├── SoilGrids v2.0 (pH, soil depth, texture)
  ├── Mechanistic EcoCrop continuous trapezoidal scoring (0 to 100)
  ├── Liebig's Law of the Minimum aggregation: S_index = min(S_1, ..., S_n)
  └── Regulatory & land-use masking: ESA WorldCover (10m) + WDPA (IUCN Cat I/II)
        │
        ▼
Phase 2: Climate Projections & Water Deficit
  ├── Delta Method statistical downscaling (NEX-GDDP-CMIP6 25 km -> 4.6 km)
  ├── High-warming projection: 2050 (SSP5-8.5 / 2041-2070 horizon)
  ├── Clausius-Clapeyron PET scaling (+6.5% evaporative demand per +1°C)
  ├── Mitigation filter targeting climate-driven moisture-deficit zones
  └── Volumetric water deficit: WD_monthly = max(0, PET_scaled - Pr_scaled)
        │
        ▼
Phase 3: Spatial Routing & Financial Optimization
  ├── Coordinate reprojection to Cylindrical Equal Area (EPSG:6933)
  ├── KD-Tree nearest-neighbor spatial routing to HydroRIVERS perennial reaches
  ├── Groundwater aquifer extraction cost modeling via Superwell v1.0
  ├── Total Dynamic Head (TDH) calculation (static lift + friction losses)
  ├── Infrastructure amortization (CRF over 20-year lifecycle @ 8% discount rate)
  ├── Localized electricity grid tariffs ($0.02 - $0.11 / kWh)
  ├── WRI Aqueduct 4.0 water stress risk multipliers (1.0x to 5.0x)
  └── LCOW adaptation premium determination and stranded asset mapping
```

---

## Data Sources & Resolution

| Domain | Dataset | Resolution | Temporal / Spatial Scope | Reference |
| :--- | :--- | :--- | :--- | :--- |
| **Baseline Climate** | TerraClimate | ~4.6 km ($1/24^\circ$) | 2000–2023 monthly means | Abatzoglou et al. (2018) |
| **Future Climate** | NEX-GDDP-CMIP6 | ~25 km ($0.25^\circ$) | 2041–2070 (SSP5-8.5) | Thrasher et al. (2022) |
| **Topography** | NASADEM | 30 m | Global coverage ($\le 30\%$ slope limit) | Crippen et al. (2016) |
| **Edaphic Variables** | SoilGrids v2.0 | 250 m | Depth to bedrock, texture, pH | Poggio et al. (2021) |
| **Land Cover Masking**| ESA WorldCover | 10 m | Urban and permanent water bodies | Zanaga et al. (2021) |
| **Protected Areas** | WDPA | Polygons | IUCN Categories I & II (EUDR alignment) | UNEP-WCMC & IUCN (2025) |
| **Surface Hydrology** | HydroRIVERS | Vector lines | Global perennial river reaches | Lehner & Grill (2013) |
| **Groundwater** | Superwell v1.0 | ~50 km | Aquifer depth and extraction costs | Niazi et al. (2025) |
| **Water Stress** | WRI Aqueduct 4.0 | Hydro-basins | Baseline water depletion risk | Hofste et al. (2019) |

---

## Mathematical & Algorithmic Formulation

### 1. Continuous Suitability Functions (EcoCrop Framework)
Rather than using coarse categorical bins, each environmental parameter $x$ is mapped to a continuous index $S(x) \in [0, 100]$ using a trapezoidal membership function parameterized by absolute minimum (`min`), optimal minimum (`opMin`), optimal maximum (`opMax`), and absolute maximum (`max`):

$$
S(x) = \begin{cases} 
0, & \text{if } x \le \min \text{ or } x \ge \max \\ 
100, & \text{if } opMin \le x \le opMax \\ 
100 \times \left(\frac{x - \min}{opMin - \min}\right), & \text{if } \min \lt x \lt opMin \\ 
100 \times \left(\frac{\max - x}{\max - opMax}\right), & \text{if } opMax \lt x \lt \max 
\end{cases}
$$

Pixel viability is governed by Liebig's Law of the Minimum:

$$
S_{Index} = \min(S_1, S_2, \dots, S_n)
$$

### 2. Statistical Downscaling (Delta Method)
Anomalies from coarse CMIP6 projections are superimposed on the 4.6 km baseline:

- **Temperature (Additive):**
  $$T_{downscaled} = T_{baseline} + \Delta T_{mean}$$
- **Precipitation (Multiplicative, clamped at 3.0x):**
  $$Pr_{downscaled} = Pr_{baseline} \times \min\left(3.0, \frac{Pr_{future, coarse}}{Pr_{historical, coarse}}\right)$$

### 3. Evapotranspiration & Volumetric Water Deficit
Using the Clausius-Clapeyron atmospheric relationship (+6.5% moisture capacity per $+1^\circ\text{C}$):

$$
PET_{downscaled} = PET_{baseline} \times \left(1 + 0.065 \times \Delta T_{mean}\right)
$$

$$
WD_{monthly} = \max\left(0, PET_{downscaled} - Pr_{downscaled}\right)
$$

### 4. Conveyance Hydraulics (KD-Tree & Total Dynamic Head)
Spatial distances ($d$, in meters) to perennial rivers are calculated via SciPy KD-Tree queries in Cylindrical Equal Area projection (`EPSG:6933`). Total Dynamic Head ($TDH$) incorporates static gravitational lift and a 2% friction gradient:

$$
Static\ Head = \max(Elevation_{farm} - Elevation_{river}, 0)
$$

$$
TDH = Static\ Head + (0.02 \times d)
$$

Pumping energy consumption ($E_{kWh}$ per $m^3$) at pump efficiency $\eta = 0.75$:

$$
E_{kWh} = \frac{TDH}{367 \cdot \eta}
$$

### 5. Levelized Cost of Water (LCOW)
Capital expenditures (on-farm equipment: $1,815/ha; pipeline: $35/m; intake pump: $1,500/unit) are amortized over $n = 20\text{ years}$ at discount rate $i = 8\%$ using the Capital Recovery Factor ($CRF$):

$$
CRF = \frac{i(1+i)^n}{(1+i)^n - 1}
$$

$$
LCOW = CAPEX_{on-farm}^{amortized} + CAPEX_{conveyance}^{amortized} + OPEX_{energy}
$$

Baseline capital costs are weighted by WRI Aqueduct basin scarcity multipliers:
- **Low Stress (< 10%):** $1.0\times$
- **Low-to-Medium (10–20%):** $1.1\times$
- **Medium-to-High (20–40%):** $1.3\times$
- **High (40–80%):** $2.0\times$
- **Extremely High (> 80%):** $5.0\times$ (Prohibitive / Stranded Asset Risk)

---

## Key Empirical Findings

- **Baseline Erosion:** Under unmitigated SSP5-8.5 warming, **28.4% (5.58 million $\text{km}^2$)** of currently viable *Coffea arabica* land will become unsuitable by 2050.
- **The Irrigation Ceiling:** Ideal water delivery only recovers **15.5%** of threatened acreage. The remaining **84.5% (4.72 million $\text{km}^2$)** experiences lethal heat stress that irrigation cannot alleviate.
- **Stranded Asset Risk:** Capital allocated to heavy irrigation infrastructure in thermally compromised regions faces high risks of maladaptation and stranded capital.
- **Macro-Regional Shifts:** Favorable competitive positions concentrate in plateau areas with accessible topography and stable water supplies (e.g., portions of Brazil and Ethiopia), while steep, water-stressed mountainous regions face prohibitive adaptation premiums.

---

## Repository Structure

```text
CoffeeSuitability_and_Irrigation/
├── data/
│   ├── raw/                      # Raw vector boundaries, WDPA, HydroRIVERS
│   ├── processed/                # Downscaled rasters, GeoTIFF masks
│   └── tables/                   # Regional shift matrices and CSV outputs
├── notebooks/
│   ├── 01_baseline_ecocrop.ipynb # Phase 1 continuous suitability modeling
│   ├── 02_downscaling_pet.ipynb  # Phase 2 Delta downscaling and PET scaling
│   └── 03_spatial_lcow.ipynb     # Phase 3 KD-Tree routing and LCOW simulation
├── src/
│   ├── __init__.py
│   ├── config.py                 # Agronomic thresholds, financial rates, tariffs
│   ├── gee_extract.py            # Earth Engine raster compositing scripts
│   ├── downscaling.py            # Delta method downscaling implementation
│   ├── ecocrop.py                # Vectorized NumPy EcoCrop trapezoid algorithms
│   ├── routing.py                # KD-Tree spatial nearest-neighbor search
│   ├── hydraulics.py             # TDH, friction head, and pumping energy physics
│   ├── finance.py                # CRF, LCOW calculations, and scarcity penalties
│   └── utils.py                  # Coordinate conversion (EPSG:6933) and GeoTIFF I/O
├── scripts/
│   ├── run_pipeline.py           # CLI entry point to run end-to-end model
│   └── export_metrics.py         # Generates regional summary statistics
├── environment.yml               # Conda environment file
├── requirements.txt              # Pip dependencies
├── LICENSE
└── README.md
```

---

## Installation & Setup

### 1. Prerequisites
- Python 3.10+
- System GIS libraries: `gdal` (>= 3.4), `geos`, `proj`
- A Google Earth Engine account

### 2. Environment Installation (Conda Recommended)
```bash
git clone https://github.com/VitorKupidlowsky/CoffeeSuitability_and_Irrigation.git
cd CoffeeSuitability_and_Irrigation

conda env create -f environment.yml
conda activate coffee-suitability
```

### 3. Alternative Setup (Pip & venv)
```bash
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 4. Earth Engine Authentication
```bash
earthengine authenticate
```

---

## Pipeline Execution

Run the complete pipeline via the command line:

```bash
# Step 1: Extract baseline environmental rasters from GEE
python src/gee_extract.py --baseline --export

# Step 2: Compute Phase 1 EcoCrop baseline suitability
python -m src.ecocrop --scenario baseline

# Step 3: Run Phase 2 Delta downscaling and volumetric deficit
python -m src.downscaling --scenario ssp585 --horizon 2050
python -m src.hydraulics --compute-deficit

# Step 4: Run Phase 3 KD-Tree routing and financial LCOW optimization
python -m src.routing --source HydroRIVERS --crs EPSG:6933
python -m src.finance --discount-rate 0.08 --lifespan 20

# Step 5: Export regional summaries and transition matrices
python scripts/export_metrics.py --output data/tables/
```

---

## Academic Citation

If you use this model, data transformations, or methodology in your work, please cite:

```bibtex
@mastersthesis{kupidlowsky2026adaptation,
  author       = {Vitor Medeiros Kupidlowsky Fernandes},
  title        = {The Adaptation Premium: A Techno-Economic GIS Spatial Analysis of Global Coffea arabica Competitiveness under Climate Change},
  school       = {Rotterdam School of Management, Erasmus University},
  year         = {2026},
  month        = {June},
  address      = {Rotterdam, Netherlands},
  type         = {Master's Thesis in Business Analytics and Management},
  url          = {https://github.com/VitorKupidlowsky/CoffeeSuitability_and_Irrigation}
}
```

---

## License & Contact

- **Author:** Vitor Medeiros Kupidlowsky Fernandes
- **GitHub:** [@VitorKupidlowsky](https://github.com/VitorKupidlowsky)
- **Institution:** Rotterdam School of Management, Erasmus University
- **License:** Released under the [MIT License](LICENSE).
