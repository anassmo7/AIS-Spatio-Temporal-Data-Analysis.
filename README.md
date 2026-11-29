# AIS Spatio-Temporal Data Analysis

Exploratory spatio-temporal analysis and visualisation of maritime vessel movements using Automatic Identification System (AIS) data and Python.

## Project overview

This project applies **Exploratory Spatio-Temporal Data Analysis (ESTDA)** to AIS movement data. It uses spatial analysis, trajectory analysis and visual analytics to examine vessel movement patterns over space and time.

## Objectives

- Inspect and prepare AIS vessel-position data.
- Explore vessel speed and geographic distribution.
- Construct vessel trajectories from timestamped AIS observations.
- Calculate trajectory speed and direction.
- Visualise individual and multiple vessel trajectories in space-time.
- Aggregate trajectories and examine movement flows and clusters.
- Create interactive trajectory visualisations, including 3D movement views.

## Tools and libraries

- **Python** — analysis and workflow implementation
- **Pandas** — tabular data processing
- **GeoPandas** — geospatial data handling
- **MovingPandas** — movement and trajectory analysis
- **Kepler.gl** — interactive geospatial visualisation
- **Plotly** — interactive 3D visualisation
- **HvPlot, GeoViews and Bokeh** — interactive trajectory and spatial plotting
- **Matplotlib** — static plotting

## Repository structure

```text
AIS-Spatio-Temporal-Data-Analysis/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   └── AIS_Data_Analysis.ipynb
├── data/
│   └── README.md
└── outputs/
    └── README.md
```

## Dataset setup

The original analysis uses an AIS GeoPackage named `ais.gpkg`. The dataset is intentionally **not included** because AIS datasets may have licensing, privacy or redistribution restrictions.

1. Obtain an AIS dataset that you are authorised to use.
2. Place the file at `data/ais.gpkg`.
3. Open `notebooks/AIS_Data_Analysis.ipynb`.
4. Run the notebook cells in order.

The notebook uses a relative path (`../data/ais.gpkg`) rather than a computer-specific Windows path.

### Expected AIS fields

The supplied notebook refers to the following fields:

- `MMSI` — vessel identifier
- `Timestamp` — observation date and time, parsed using `%d/%m/%Y %H:%M:%S`
- `SOG` — speed over ground
- `Name` — vessel name (used in the 3D segment selection)
- `geometry` — point geometry for each AIS observation

Your dataset must contain compatible fields and a suitable coordinate reference system. Check the source dataset schema before running the notebook.

## Installation

It is recommended to use a dedicated Python environment.

```bash
python -m venv .venv
```

Activate it on Windows:

```powershell
.venv\Scripts\activate
```

Install the project dependencies:

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Start Jupyter:

```bash
jupyter lab
```

## Analysis workflow

1. **Load and inspect AIS data** — read the GeoPackage, inspect its dimensions and sample records, and plot the spatial distribution.
2. **Explore and filter speed** — inspect the `SOG` distribution and filter observations with `SOG > 0`.
3. **Prepare spatial and temporal attributes** — extract coordinates and parse the AIS timestamp.
4. **Build trajectories** — group observations by `MMSI` and construct a MovingPandas trajectory collection.
5. **Calculate movement characteristics** — derive speed and direction for trajectories.
6. **Visualise movement in space-time** — create static, interactive and 3D trajectory visualisations.
7. **Aggregate trajectories** — derive generalised flows and trajectory clusters using MovingPandas.
8. **Explore 3D movement segments** — prepare line segments and inspect selected trajectories in Kepler.gl.

## Important notes

- Results depend on the AIS dataset, its time coverage, coordinate reference system, sampling interval and data quality.
- The notebook's trajectory aggregation parameters are examples used in this analysis; they may need adjustment for another dataset or study area.
- The notebook may require a browser-enabled Jupyter environment for interactive HvPlot and Kepler.gl outputs.
- Large AIS datasets can require substantial memory and processing time.
- Do not commit confidential, licensed or restricted AIS data to a public repository.

## Author

**Mohammad Anas Ahmed Rizwan**

## Citation and reuse

If you use or adapt this repository, please acknowledge the project and the original AIS data provider. Check the dataset's licence and terms of use before redistribution.
