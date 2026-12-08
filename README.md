
# AIS Spatio-Temporal Data Analysis

Exploratory spatio-temporal analysis and visualisation of maritime vessel movements using Automatic Identification System (AIS) data and Python.

## 1. Project Overview

This project investigates maritime vessel movements through **Exploratory Spatio-Temporal Data Analysis (ESTDA)** using AIS data and Python-based analytical tools.

The analysis combines geospatial data processing, vessel trajectory reconstruction, movement analysis and interactive visualisation to understand how vessels move through maritime spaces and how their movement patterns change over time.

By analysing timestamped vessel-position observations, the project explores geographical traffic distribution, vessel speed, movement direction, individual trajectories and aggregated maritime traffic flows.

The workflow uses Python libraries such as Pandas, GeoPandas and MovingPandas for data processing and trajectory analysis. Visualisation tools, including Kepler.gl, Plotly, HvPlot, GeoViews, Bokeh and Matplotlib, are used to represent vessel movements in two-dimensional and three-dimensional environments.

The project provides a technical foundation for further research into maritime traffic density, shipping-route analysis, congestion assessment and port operational efficiency.

## 2. Project Objectives

The main objectives are to:

- Inspect, clean and prepare AIS vessel-position data.
- Examine vessel speed and geographical distribution.
- Reconstruct individual vessel trajectories from timestamped observations.
- Calculate trajectory-related movement characteristics, including speed and direction.
- Visualise individual and multiple vessel trajectories in space and time.
- Aggregate vessel trajectories to identify generalised maritime traffic flows.
- Explore trajectory patterns and clusters.
- Develop interactive geospatial and three-dimensional visualisations.
- Establish a foundation for further AIS-based maritime traffic research.

## 3. Technologies and Libraries

| Technology | Application |
|---|---|
| Python | Data analysis and workflow implementation |
| Pandas | Tabular data processing |
| GeoPandas | Geospatial data management |
| MovingPandas | Vessel trajectory reconstruction and analysis |
| Kepler.gl | Interactive geospatial visualisation |
| Plotly | Interactive and 3D visualisation |
| HvPlot | Interactive plotting |
| GeoViews | Geospatial visualisation |
| Bokeh | Interactive visual analytics |
| Matplotlib | Static plots and graphical summaries |

## 4. Repository Structure

```text
AIS-Spatio-Temporal-Data-Analysis/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── notebooks/
│   └── AIS_Data_Analysis.ipynb
│
├── data/
│   └── README.md
│
└── outputs/
    └── README.md
```

### Directory Description

- `notebooks/`: Contains the Jupyter Notebook implementing the AIS analysis.
- `data/`: Intended for storing the input AIS dataset.
- `outputs/`: Intended for saving generated maps, plots and analytical results.
- `requirements.txt`: Lists the Python dependencies required for the project.
- `.gitignore`: Specifies files and directories that should not be tracked by Git.

## 5. Dataset Requirements

The original analysis uses an AIS dataset stored in GeoPackage format:

```text
data/ais.gpkg
```

**Note:** The original AIS dataset is not included in this repository. Users must obtain a dataset that they are authorised to access and use. AIS data may be subject to licensing, privacy and redistribution restrictions.

### Expected AIS Attributes

The notebook expects the following fields:

| Attribute | Description |
|---|---|
| `MMSI` | Maritime Mobile Service Identity; unique vessel identifier |
| `Timestamp` | Date and time of the AIS observation |
| `SOG` | Speed Over Ground |
| `Name` | Vessel name |
| `geometry` | Geographic point geometry of the AIS observation |

The expected timestamp format is:

```text
%d/%m/%Y %H:%M:%S
```

Before running the notebook, verify that your dataset contains compatible attributes, valid timestamps and an appropriate coordinate reference system. If your dataset uses different field names or formats, modify the relevant notebook cells accordingly.

## 6. Installation and Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/AIS-Spatio-Temporal-Data-Analysis.git
```

Navigate to the project directory:

```bash
cd AIS-Spatio-Temporal-Data-Analysis
```

### Step 2: Create a Python Virtual Environment

```bash
python -m venv .venv
```

### Step 3: Activate the Environment

For Windows PowerShell:

```powershell
.venv\Scripts\activate
```

For Linux or macOS:

```bash
source .venv/bin/activate
```

### Step 4: Install Dependencies

Upgrade pip:

```bash
python -m pip install --upgrade pip
```

Install the required packages:

```bash
pip install -r requirements.txt
```

### Step 5: Add the AIS Dataset

Place your authorised AIS GeoPackage inside the `data` directory:

```text
data/ais.gpkg
```

### Step 6: Launch JupyterLab

```bash
jupyter lab
```

Open the following notebook:

```text
notebooks/AIS_Data_Analysis.ipynb
```

Execute the notebook cells sequentially.

## 7. Analytical Workflow

The project follows a structured workflow consisting of the following stages.

### 7.1 AIS Data Loading and Inspection

The AIS GeoPackage is imported and examined to understand its dimensions, attributes, geographical coverage and data quality. Initial visualisations are generated to explore the spatial distribution of vessel-position observations.

### 7.2 Vessel Speed Analysis

The Speed Over Ground (SOG) attribute is examined to understand vessel movement characteristics. Speed distributions are explored, and observations with positive SOG values can be selected for analysing moving vessels.

Zero-speed observations should be retained when investigating anchorage, waiting behaviour or port congestion.

### 7.3 Spatial and Temporal Data Preparation

Geographical coordinates are extracted from the geometry field, and timestamps are converted into datetime format. The AIS observations are organised by vessel identifier and chronological order.

### 7.4 Vessel Trajectory Reconstruction

MovingPandas is used to reconstruct individual vessel trajectories by grouping AIS observations according to MMSI. Each trajectory represents the chronological movement of a vessel through geographical space.

### 7.5 Movement Characteristics

Trajectory-related characteristics, including speed and direction, are calculated to examine vessel movement behaviour and changes in movement patterns.

### 7.6 Spatio-Temporal Visualisation

Individual and multiple vessel trajectories are represented through static and interactive maps. Plotly is used to explore three-dimensional movement representations, while other geospatial libraries support interactive exploration.

### 7.7 Trajectory Aggregation and Clustering

Individual trajectories are aggregated to identify generalised maritime traffic flows and common movement patterns. Trajectory clustering can be used to investigate groups of vessels following similar routes.

### 7.8 Three-Dimensional Trajectory Exploration

Selected vessel trajectories are prepared for interactive three-dimensional visualisation. Kepler.gl and Plotly provide additional ways to explore vessel movements across geographical space and time.

## 8. Expected Outputs

The analysis can generate the following outputs:

- Geographical distribution maps of AIS observations.
- Vessel speed distribution plots.
- Individual vessel trajectory maps.
- Trajectory speed and direction analysis.
- Aggregated maritime traffic flows.
- Vessel trajectory clusters.
- Interactive two-dimensional visualisations.
- Three-dimensional vessel movement visualisations.

These outputs can support further investigations into maritime traffic density, shipping corridors, vessel movement patterns and port-area traffic.

## 9. Research Applications

The analytical framework can be extended to several maritime research areas:

1. **Maritime Traffic Density Analysis:** Identifying high-density shipping corridors and areas of concentrated vessel activity.
2. **Traffic Congestion Assessment:** Investigating vessel waiting, speed reductions and traffic concentration around port approaches.
3. **Port Operational Efficiency:** Combining AIS trajectories with port-call and berth information to examine vessel turnaround and waiting times.
4. **Maritime Emissions Assessment:** Integrating vessel movement characteristics with fuel-consumption and emission models.
5. **Sustainable Maritime Operations:** Evaluating how operational changes and improved traffic management could reduce vessel delays and emissions.

Combining AIS data with port statistics, vessel technical information and weather data could provide a basis for an integrated assessment of maritime traffic congestion, port efficiency and ship emissions.

## 10. Limitations and Considerations

- Analytical results depend on AIS data quality, temporal coverage and geographical resolution.
- AIS reporting intervals may create gaps in reconstructed vessel trajectories.
- Missing or incorrect vessel identifiers can affect trajectory reconstruction.
- Coordinate reference systems must be checked before spatial analysis.
- Trajectory aggregation and clustering parameters may require adjustment for different study areas.
- Large AIS datasets can require considerable memory and processing time.
- Interactive visualisations may require a browser-enabled Jupyter environment.
- AIS positions alone do not provide direct measurements of fuel consumption or ship emissions.
- Data licensing and redistribution conditions must be respected.

## 11. Future Development

Potential extensions include:

- AIS-based maritime traffic density modelling.
- Identification of traffic hotspots and congestion zones.
- Vessel waiting-time and port-call analysis.
- Integration of Finnish maritime AIS and port-call datasets.
- Statistical and machine-learning models for traffic prediction.
- Estimation of vessel fuel consumption and CO2 emissions.
- Multi-objective optimisation of maritime traffic and port operations.

## 12. Author

**Mohammad Anas Ahmed Rizwan**

## 13. Citation and Acknowledgement

If you use or extend this project, please acknowledge the original project and the provider of the AIS dataset.

Please check the applicable dataset licence and terms of use before redistributing or publishing AIS data.

---

**Project:** AIS Spatio-Temporal Data Analysis  
**Domain:** Maritime Data Analytics | AIS | Geospatial Analysis | Trajectory Modelling  
**Programming Language:** Python
