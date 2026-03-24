# 🌡️ SST Data Visualization

A Jupyter Notebook pipeline for visualizing and comparing **Sea Surface Temperature (SST)** from two satellite sources — **TMI (25 km)** and **Aqua MODIS (4 km)** — using grid-based map plots and side-by-side comparison layouts.

---

## 📌 Overview

This notebook (`GridPlotM.ipynb`) loads, processes, and visualizes SST fields from two complementary satellite datasets:

- **TMI** (TRMM Microwave Imager) — coarser resolution (25 km), all-weather capability (penetrates clouds)
- **Aqua MODIS** — finer resolution (4 km), higher spatial detail but limited by cloud cover

The notebook produces:
- 📍 **Grid map plots** — georeferenced SST fields on a latitude/longitude grid
- 📊 **Comparison plots** — side-by-side or overlaid views of TMI vs MODIS SST to highlight resolution and coverage differences

---

## 📁 Repository Structure

```
SST-data-visualization/
│
├── GridPlotM.ipynb        # Main visualization notebook
├── README.md              # This file
│
├── data/                  # Input SST data files (not tracked by git)
│   ├── tmi/               # TMI SST .npy or .nc files
│   └── modis/             # Aqua MODIS SST .npy or .nc files
│
└── output/                # Generated plots (PNG)
```

> **Note:** Raw data files are not included in the repository due to size. See the [Data Sources](#-data-sources) section to download them.

---

## 🛠️ Requirements

- Python 3.8+
- Jupyter Notebook / JupyterLab
- numpy
- matplotlib
- xarray *(if using NetCDF inputs)*
- cartopy *(optional, for georeferenced map projections)*

Install all dependencies:

```bash
pip install numpy matplotlib xarray cartopy jupyter
```

---

## 🚀 Usage

1. Clone the repository:

```bash
git clone https://github.com/goruu007/SST-data-visualization.git
cd SST-data-visualization
```

2. Place your TMI and MODIS SST data files inside the `data/` directory.

3. Open the notebook:

```bash
jupyter notebook GridPlotM.ipynb
```

4. Update the file paths at the top of the notebook to point to your data, then run all cells.

---

## 🗂️ Data Sources

| Dataset | Resolution | Provider | Format |
|---|---|---|---|
| TMI SST | ~25 km | [RSS - Remote Sensing Systems](https://www.remss.com/missions/tmi/) | Binary / NetCDF |
| Aqua MODIS SST | ~4 km | [NASA Ocean Color / PO.DAAC](https://podaac.jpl.nasa.gov/) | NetCDF / HDF |

---

## 📊 Sample Output

The notebook generates two types of visualizations:

### Grid Map Plot
A georeferenced SST map showing spatial temperature distribution over the region of interest, with colorbar and latitude/longitude axes.

### Comparison Plot
A side-by-side panel comparing TMI (low-resolution, wider coverage) vs Aqua MODIS (high-resolution, finer detail) SST fields over the same region and time period — useful for visually assessing resolution differences and cloud masking effects.

---

## 🌍 Scientific Context

Comparing TMI and MODIS SST is a common step in **satellite oceanography** workflows:

- **TMI** uses passive microwave sensing — it sees through clouds but has coarser spatial resolution
- **MODIS** uses infrared sensing — sharp detail but blocked by cloud cover

Together, they complement each other and are widely used as paired input/target datasets in **super-resolution** and **data fusion** research for oceanographic applications.

---

## 🙏 Acknowledgements

- SST data: [Remote Sensing Systems (RSS)](https://www.remss.com/) and [NASA PO.DAAC](https://podaac.jpl.nasa.gov/)
- Developed at **SAC ISRO**, Ahmedabad

---

