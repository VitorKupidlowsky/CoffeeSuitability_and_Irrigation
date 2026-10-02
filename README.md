CoffeeSuitability_and_Irrigation: Techno-Economic Spatial Modeling of Global Coffea arabica Climate Adaptation
    

CoffeeSuitability_and_Irrigation is a planetary-scale GIS and techno-economic modeling framework developed to quantify the physical and financial viability of climate adaptation across global Coffea arabica production regions.

This repository contains the complete computational pipeline for the Master's Thesis:

"The Adaptation Premium: A Techno-Economic GIS Spatial Analysis of Global Coffea arabica Competitiveness under Climate Change"
Vitor Medeiros Kupidlowsky Fernandes (Rotterdam School of Management, Erasmus University, 2026)
Academic Supervisors: Prof. Dion Bongaerts & Dr. Philippe Versijp


Table of Contents
Executive Summary & Core Problem
Methodological Architecture (3-Phase Pipeline)
Phase 1: Biophysical Baseline & Viability Filtering
Phase 2: Climate Projections & Volumetric Water Deficit
Phase 3: Spatial Routing & Financial Optimization (The Adaptation Premium)
Datasets & Ingestion Specifications
Mathematical & Algorithmic Formulation
Key Empirical Findings
Repository Structure
Installation & Environment Setup
Pipeline Execution Guide
Academic Citation
License & Acknowledgments


Executive Summary & Core Problem
Traditional agricultural climate impact studies map where crops can biologically survive under future warming scenarios, but treat suitability as a passive biological outcome. In reality, human intervention—specifically artificial irrigation—serves as the primary line of defense against climate-driven drought and rainfall variability.

However, irrigation is neither universally possible nor financially uniform:

The Biophysical Bottleneck: Extreme heat stress induces flower abortion and physiological failure that water cannot resolve.
The Spatial Conveyance Gap: Moving water across rugged, high-altitude coffee terrain demands significant capital expenditure (CAPEX) for pipelines and pumps, alongside substantial operational expenditure (OPEX) for dynamic head pumping energy.
The Maladaptation Threat: Investing heavy capital in irrigation infrastructure in regions facing terminal thermal degradation risks catastrophic capital destruction and stranded assets.

This framework couples mechanistic crop modeling (EcoCrop) with spatial hydro-economics (KD-Tree routing, Total Dynamic Head engineering, and Levelized Cost of Water amortization) to calculate the "Adaptation Premium": the precise localized cost per cubic meter required to maintain viable water supply under the 2050 SSP5-8.5 climate scenario.


Methodological Architecture (3-Phase Pipeline)
 ┌────────────────────────────────────────────────────────────────────────┐

 │ Phase 1: Biophysical Baseline & Viability Filtering                    │

 │ ├─ TerraClimate (4.6 km) Climatology (2000-2023)                       │

 │ ├─ SoilGrids v2.0 (pH, Depth, Texture) + NASADEM (Slope, Elevation)    │

 │ ├─ Mechanistic EcoCrop Continuous Trapezoidal Functions [0, 100]       │

 │ ├─ Liebig's Law of the Minimum Aggregation: S_index = min(S_1...S_n)   │

 │ └─ Compliance Masking: ESA WorldCover (10m) + WDPA (IUCN Cat I & II)   │

 └───────────────────────────────────┬────────────────────────────────────┘

                                     │

                                     ▼

 ┌────────────────────────────────────────────────────────────────────────┐

 │ Phase 2: Climate Projections & Volumetric Water Deficit                │

 │ ├─ Delta Method Statistical Downscaling: NEX-GDDP-CMIP6 (25 km -> 4.6km│

 │ ├─ High-Warming Horizon: 2050 (SSP5-8.5 / 2041-2070 Anomaly Matrix)    │

 │ ├─ Clausius-Clapeyron PET Scaling (+6.5% evaporative demand per 1°C)   │

 │ ├─ Targeted Mitigation Filter (Isolating Moisture-Deficit Pixels)      │

 │ └─ Volumetric Deficit: WD_monthly = max(0, PET_scaled - Pr_scaled)     │

 └───────────────────────────────────┬────────────────────────────────────┘

                                     │

                                     ▼

 ┌────────────────────────────────────────────────────────────────────────┐

 │ Phase 3: Spatial Routing & Financial Optimization                      │

 │ ├─ Coordinate Reprojection: Cylindrical Equal Area (EPSG:6933)         │

 │ ├─ Spatial Optimization: KD-Tree Surface Routing (HydroRIVERS)         │

 │ │  vs. Groundwater Extraction Modeling (Superwell v1.0)                │

 │ ├─ Engineering Physics: Total Dynamic Head (Static Elevation + Friction│

 │ ├─ Capital Recovery Factor (CRF): 20-Year Lifespan @ 8% Discount Rate  │

 │ ├─ WRI Aqueduct 4.0 Water Stress Scarcity Multipliers (1.0x to 5.0x)   │

 │ └─ Levelized Cost of Water (LCOW) & Stranded Asset Classification      │

 └────────────────────────────────────────────────────────────────────────┘


Datasets & Ingestion Specifications
Category
Dataset
Native Resolution
Spatial / Temporal Scope
Provider / Reference
Baseline Climate
TerraClimate
~4.6 km ($1/24^\circ$)
Monthly means (2000–2023)
Abatzoglou et al. (2018)
Future Climate
NEX-GDDP-CMIP6
~25 km ($0.25^\circ$)
2041–2070 anomaly (SSP5-8.5)
Thrasher et al. (2022)
Elevation & Terrain
NASADEM
30 m
Global coverage ($\le 30%$ slope)
Crippen et al. (2016)
Edaphic Variables
SoilGrids v2.0
250 m
Soil depth, USDA texture, pH
Poggio et al. (2021)
Land Masking
ESA WorldCover
10 m
Urban and permanent water bodies
Zanaga et al. (2021)
Regulatory Filtering
WDPA
Vector polygons
IUCN Categories I & II (EUDR compliance)
UNEP-WCMC & IUCN (2025)
Surface Water
HydroRIVERS
Vector polylines
Global perennial river reaches
Lehner & Grill (2013)
Groundwater
Superwell v1.0
~50 km grid
Depth-to-water & extraction costs
Niazi et al. (2025)
Water Stress
WRI Aqueduct 4.0
Hydro-basins
Baseline water depletion risk
Hofste et al. (2019)



Mathematical & Algorithmic Formulation
1. Continuous Suitability (EcoCrop Trapezoid)
To avoid the arbitrary classification thresholds of categorical frameworks (e.g., FAO discrete bins), each environmental predictor $x$ is mapped to a continuous index $S(x) \in [0, 100]$:

$$ S(x) = \begin{cases} 0, & x \le \min \text{ or } x \ge \max \ 100, & opMin \le x \le opMax \ 100 \times \left(\frac{x - \min}{opMin - \min}\right), & \min < x < opMin \ 100 \times \left(\frac{\max - x}{\max - opMax}\right), & opMax < x < \max \end{cases} $$

The overall pixel viability follows Liebig's Law of the Minimum:

$$ S_{Index} = \min(S_1, S_2, \dots, S_n) $$
2. Statistical Downscaling (Delta Method)
Temperature shifts are additive; precipitation shifts are multiplicative:

$$ T_{downscaled} = T_{baseline, high-res} + \Delta T_{mean} $$

$$ Pr_{downscaled} = Pr_{baseline, high-res} \times \min\left(3.0, \frac{Pr_{future, coarse}}{Pr_{historical, coarse}}\right) $$
3. Thermodynamic Scaling of Potential Evapotranspiration (PET)
Scaled according to the Clausius-Clapeyron atmospheric relation (+6.5% per $1^\circ\text{C}$):

$$ PET_{downscaled} = PET_{baseline} \times \left(1 + 0.065 \times \Delta T_{mean}\right) $$

$$ WD_{monthly} = \max\left(0, PET_{downscaled} - Pr_{downscaled}\right) $$
4. Hydraulic Engineering & Spatial Routing
Pixels are projected to EPSG:6933. A KD-Tree queries the nearest perennial river node for Euclidean distance $d$ (meters). Total Dynamic Head ($TDH$) combines static gravitational lift and friction losses (0.02 gradient):

$$ Static\ Head = \max\left(Elevation_{farm} - Elevation_{river}, 0\right) $$

$$ TDH = Static\ Head + \left(0.02 \times d\right) $$

Pumping mechanical energy requirement ($kWh/m^3$):

$$ E_{kWh} = \frac{TDH}{367 \cdot \eta} \quad (\eta = 0.75) $$
5. Financial Conversion & Levelized Cost of Water (LCOW)
Capital expenditures are amortized using the Capital Recovery Factor ($CRF$) at $i = 8%$ over $n = 20\text{ years}$:

$$ CRF = \frac{i(1+i)^n}{(1+i)^n - 1} $$

$$ LCOW = CAPEX_{on-farm}^{amortized} + CAPEX_{conveyance}^{amortized} + OPEX_{energy} $$

Where:

On-farm equipment: $1,815.00 USD/ha
Conveyance pipeline: $35.00 USD/meter
Intake pump unit: $1,500.00 USD/unit
Energy OPEX: Localized electricity tariffs ($0.02 to $0.11 USD/kWh)
Scarcity Multiplier: $1.0\times$ (Low stress) to $5.0\times$ (Extremely high stress / stranded asset threshold)


Key Empirical Findings
Baseline Erosion: Without adaptation, 28.4% (5.58 million $\text{km}^2$) of currently viable Coffea arabica land will be lost by 2050 under SSP5-8.5.
The Irrigation Ceiling: Universal simulated water delivery only recovers 15.5% of threatened land. The remaining 84.5% (4.72 million $\text{km}^2$) experiences terminal heat stress where irrigation fails to prevent yield collapse.
Stranded Asset Risk: Capital investments directed toward regions with excessive thermal degradation represent pure capital destruction.
Competitive Reallocation: Future production concentrates heavily in water-abundant, topographically accessible production hubs (e.g., select plateau regions of Brazil and Ethiopia), while steep, water-scarce mountainous producers face insurmountable Adaptation Premiums.


Repository Structure
CoffeeSuitability_and_Irrigation/

├── data/

│   ├── raw/                    # Raw inputs (WDPA, HydroRIVERS vectors, SoilGrids)

│   ├── processed/              # Processed GeoTIFFs, masks, and downscaled rasters

│   └── tables/                 # Aggregated CSV regional shift tables and cost outputs

├── notebooks/

│   ├── 01_baseline_ecocrop.ipynb       # Phase 1 EcoCrop model calibration

│   ├── 02_climate_downscaling.ipynb    # Phase 2 Delta downscaling & PET scaling

│   └── 03_techno_economic_lcow.ipynb   # Phase 3 KD-Tree routing & LCOW simulation

├── src/

│   ├── __init__.py

│   ├── config.py               # Biological thresholds, financial rates, energy tariffs

│   ├── gee_pipeline.py         # Google Earth Engine compositing & export scripts

│   ├── downscaling.py          # Delta method raster transformation routines

│   ├── ecocrop_engine.py       # Vectorized NumPy implementation of Liebig trapezoids

│   ├── routing.py              # SciPy KD-Tree spatial nearest neighbor algorithms

│   ├── hydraulics.py           # Static head, friction, and pumping energy physics

│   ├── finance.py              # CRF amortization, LCOW calculations, scarcity multipliers

│   └── utils.py                # Coordinate reference system (EPSG:6933) converters

├── scripts/

│   ├── run_full_pipeline.py    # CLI entry point to execute end-to-end model

│   └── export_summary_stats.py # Computes macro-regional transition matrices

├── environment.yml             # Conda environment definition

├── requirements.txt            # Pip dependencies

├── LICENSE

└── README.md


Installation & Environment Setup
1. System Requirements
OS: Linux (Ubuntu 20.04+), macOS, or Windows WSL2
Python: 3.10 or higher
System Libraries: GDAL ($\ge 3.4$), GEOS, PROJ
2. Conda Installation (Recommended)
git clone https://github.com/VitorKupidlowsky/CoffeeSuitability_and_Irrigation.git

cd CoffeeSuitability_and_Irrigation

conda env create -f environment.yml

conda activate coffee-suitability
3. Alternative Pip Installation
python3 -m venv venv

source venv/bin/activate

pip install -r requirements.txt
4. Google Earth Engine Authentication
The data acquisition module utilizes the Earth Engine Python API:

earthengine authenticate


Pipeline Execution Guide
Step 1: Preprocessing & Baseline Calculation
python src/gee_pipeline.py --extract-baseline --export-drive

python -m src.ecocrop_engine --scenario baseline --resolution 4638m
Step 2: Downscaling & Volumetric Deficit Modeling
python -m src.downscaling --gcm NEX-GDDP-CMIP6 --scenario ssp585 --target-year 2050

python -m src.hydraulics --compute-deficit
Step 3: Spatial Routing & Financial Optimization
python -m src.routing --water-source HydroRIVERS --crs EPSG:6933

python -m src.finance --discount-rate 0.08 --lifespan 20 --apply-scarcity
Step 4: Summary Tables & Figure Generation
python scripts/export_summary_stats.py --output-dir data/tables/


Academic Citation
If you build upon this codebase, methodology, or dataset in academic research or commercial analysis, please cite:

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


License & Acknowledgments
Author: Vitor Medeiros Kupidlowsky Fernandes
GitHub: @VitorKupidlowsky
Academic Affiliation: Rotterdam School of Management, Erasmus University
License: Released under the MIT License.
