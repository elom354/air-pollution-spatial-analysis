# 🌍 Spatial Analysis of Global Air Pollution Patterns

[![Python](https://img.shields.io/badge/Python-3.10-blue.svg)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![GeoPandas](https://img.shields.io/badge/GeoPandas-0.14-orange.svg)](https://geopandas.org/)

Comprehensive spatial statistical analysis of air quality patterns across **10,014 cities** in **152 countries** using advanced geospatial techniques including Moran's I, LISA, and Getis-Ord Gi* hotspot analysis.

## 📊 Key Findings

- **Moran's I = 0.7101** (Z = 151.72, p < 0.0001) - Highly significant positive spatial autocorrelation
- **1,375 pollution hotspots** identified (13.7%) - Concentrated in South Asia and East Asia
- **2,700 clean air clusters** identified (27.0%) - Predominantly in Northern Europe and Oceania
- **509 statistically significant hotspots** at 95%+ confidence using Getis-Ord Gi*

## 🗺️ Visualizations

### Global Air Pollution Distribution

![Global Pollution Map](data/outputs/figures/world_pollution_map.png)

### LISA Cluster Analysis

![LISA Clusters](data/outputs/figures/lisa_cluster_map.png)

### Hotspot Detection (Getis-Ord Gi*)

![Hotspots](data/outputs/figures/hotspot_map.png)

## 📁 Repository Structure

```
air-pollution-spatial-analysis/
│
├── data/
│   ├── raw/                          # Original datasets
│   │   ├── global air pollution dataset.csv
│   │   └── worldcities.csv
│   │
│   ├── processed/                    # Cleaned data & shapefiles
│   │   ├── cleaned_pollution_with_coords.csv
│   │   ├── pollution_points.shp
│   │   ├── pollution_grid.shp
│   │   ├── pollution_with_lisa.shp
│   │   └── pollution_with_hotspots.shp
│   │
│   └── outputs/
│       ├── figures/                  # All visualizations (PNG)
│       ├── geoda/                    # GeoDa project files
│       └── arcgis/                   # ArcGIS shapefiles
│
├── notebooks/
│   ├── 01_Data_Exploration.ipynb     # Data loading & cleaning
│   ├── 02_Create_Shapefiles.ipynb    # Spatial data conversion
│   └── 03_Spatial_Analysis.ipynb     # Moran's I, LISA, Gi*
│
├── src/                              # Python modules (optional)
│   ├── data_processing.py
│   ├── spatial_analysis.py
│   └── visualization.py
│
├── README.md                         # This file
└── LICENSE                           # MIT License
```

## 🚀 Quick Start

### Prerequisites

- Python 3.10+
- Conda (recommended) or pip
- Jupyter Notebook

### Installation

1. **Clone the repository**

```bash
git clone https://github.com/elom354/air-pollution-spatial-analysis.git
cd air-pollution-spatial-analysis
```

1. **Create conda environment**

```bash
conda create -n air_pollution python=3.10 -y
conda activate air_pollution
```

1. **Install dependencies**

```bash
# Install geospatial packages
conda install -c conda-forge geopandas shapely fiona pyproj -y
conda install -c conda-forge libpysal esda splot -y

# Install other packages
pip install -r requirements.txt
```

1. **Launch Jupyter Notebook**

```bash
jupyter notebook
```

1. **Run notebooks in order**
   - `01_Data_Exploration.ipynb`
   - `02_Create_Shapefiles.ipynb`
   - `03_Spatial_Analysis.ipynb`

## 📦 Dependencies

### Core Packages

```
pandas>=2.0.0
numpy>=1.24.0
geopandas>=0.14.0
shapely>=2.0.0
matplotlib>=3.7.0
seaborn>=0.12.0
```

### Spatial Analysis

```
libpysal>=4.8.0
esda>=2.5.0
splot>=1.1.0
scipy>=1.11.0
```

### Additional Tools

```
jupyter>=1.0.0
contextily>=0.14.0
folium>=0.14.0
```

**Full list:** See `requirements.txt`

## 📊 Data Sources

### 1. Global Air Pollution Dataset

- **Source:** Kaggle
- **URL:** [Global Air Pollution Dataset](https://www.kaggle.com/datasets/hasibalmuzdadid/global-air-pollution-dataset)
- **Size:** 23,463 cities (10,014 after merging with coordinates)
- **Variables:** AQI, PM2.5, PM10, CO, O3, NO2
- **License:** CC0: Public Domain

### 2. World Cities Database

- **Source:** Kaggle
- **URL:** [World Cities Database](https://www.kaggle.com/datasets/juanmah/world-cities)
- **Size:** 48,059 cities with coordinates
- **Variables:** City name, Country, Latitude, Longitude, Population
- **License:** CC BY 4.0

### Download Instructions

1. Create a Kaggle account
2. Download both datasets
3. Place in `data/raw/` directory
4. Run notebooks to reproduce analysis

## 🛠️ Methodology

### Spatial Weights Matrix

- **Method:** K-Nearest Neighbors (KNN)
- **k = 8** neighbors per observation
- **Distance:** Euclidean in geographic coordinates
- **Standardization:** Row-standardized

### Analyses Conducted

#### 1. Global Spatial Autocorrelation (Moran's I)

- Tests whether air pollution exhibits spatial clustering globally
- **Result:** I = 0.7101, indicating very strong positive autocorrelation

#### 2. Local Indicators of Spatial Association (LISA)

- Identifies specific locations of clusters and outliers
- **Categories:**
  - **HH (High-High):** Pollution hotspots
  - **LL (Low-Low):** Clean air clusters
  - **HL (High-Low):** Pollution outliers
  - **LH (Low-High):** Clean outliers

#### 3. Hotspot Analysis (Getis-Ord Gi*)

- Detects statistically significant pollution concentration zones
- **Confidence levels:** 90%, 95%, 99%
- **Output:** Z-scores indicating hotspot intensity

## 📈 Results Summary

### Global Patterns

| Metric | Value | Interpretation |
|--------|-------|----------------|
| **Moran's I** | 0.7101 | Very strong positive clustering |
| **Z-score** | 151.72 | Highly statistically significant |
| **P-value** | < 0.0001 | Reject spatial randomness |

### LISA Clusters

| Cluster Type | Count | Percentage | Primary Locations |
|--------------|-------|------------|-------------------|
| **HH (Hotspots)** | 1,375 | 13.7% | South Asia, East Asia |
| **LL (Coldspots)** | 2,700 | 27.0% | N. Europe, Oceania |
| **HL (Outliers)** | 52 | 0.5% | Isolated industrial centers |
| **LH (Outliers)** | 104 | 1.0% | Clean cities in polluted regions |
| **Not Significant** | 5,783 | 57.7% | No local clustering |

### Hotspots (Gi*)

| Classification | Count | Percentage |
|----------------|-------|------------|
| **99% Confidence** | 216 | 2.2% |
| **95% Confidence** | 293 | 2.9% |
| **Not Significant** | 9,505 | 94.9% |

### Geographic Highlights

- **🔥 Strongest Hotspot:** Indo-Gangetic Plain (Delhi-Kolkata-Dhaka corridor)
- **❄️ Strongest Coldspot:** Scandinavia (Norway, Sweden, Finland, Iceland)
- **🌏 Regional Patterns:**
  - South Asia: Intense pollution clustering
  - Northern Europe: Consistent clean air
  - East Asia: Mixed patterns with moderation in recent years

## 🗺️ Software Used

### Python Libraries

- **GeoPandas:** Spatial data manipulation
- **PySAL/ESDA:** Spatial statistics (Moran's I, LISA, Gi*)
- **Matplotlib/Seaborn:** Visualization
- **NumPy/Pandas:** Data processing

### GIS Software

- **GeoDa 1.20:** LISA visualization and validation
- **ArcMap 10.8:** Additional spatial analysis (optional)
