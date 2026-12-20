
# AIS Spatio-Temporal Data Analysis

**Exploratory Analysis and Visualisation of Maritime Vessel Movements Using Python and Automatic Identification System (AIS) Data**

## Project Overview

Maritime transportation plays an essential role in international trade and global supply chains. Understanding vessel movement patterns is important for analysing maritime traffic distribution, identifying frequently used shipping routes and examining the spatial and temporal characteristics of vessel activity. The Automatic Identification System (AIS) provides valuable information for this purpose by continuously transmitting vessel-related information, including geographical position, speed, course and identification details.

This project focuses on the application of **Exploratory Spatio-Temporal Data Analysis (ESTDA)** to maritime AIS datasets. It develops a Python-based analytical workflow to investigate vessel movements across geographical space and time. The analysis combines geospatial data processing, trajectory reconstruction, movement-characteristic calculations and interactive visualisation to transform individual AIS position records into meaningful representations of maritime traffic behaviour.

The primary emphasis is on understanding the geographical distribution of vessels, examining variations in vessel speed and direction, reconstructing individual vessel trajectories and identifying broader movement patterns through trajectory aggregation. By analysing successive AIS observations, the project explores how individual vessels move through maritime areas and how their trajectories can be represented and interpreted using spatial and temporal analytical techniques.

The project also demonstrates the use of interactive visualisation technologies to explore maritime movements in two-dimensional and three-dimensional environments. These capabilities provide a foundation for more advanced investigations into maritime traffic density, shipping-route patterns, traffic concentration, congestion and port operational efficiency.

<img width="648" height="502" alt="trajectories" src="https://github.com/user-attachments/assets/4ee1f6b0-641f-4d55-bfc6-9ed60809094a" />

<img width="1222" height="841" alt="Screenshot (292)" src="https://github.com/user-attachments/assets/c517fa0a-2d5a-401d-bb26-ed6128dae2d3" />

## Research Objectives

The overall objective of this project is to establish a structured methodology for processing, analysing and visualising maritime vessel movements using AIS data.

The analysis begins with the examination and preparation of raw AIS observations to understand their structure, geographical coverage, temporal characteristics and data quality. Vessel speed and geographical distribution are subsequently investigated to identify basic movement patterns within the study area.

A further objective is to reconstruct individual vessel trajectories by organising AIS observations according to vessel identifiers and timestamps. This allows successive geographical positions to be connected into chronological movement sequences. The resulting trajectories are used to examine vessel speed, movement direction and spatial behaviour.

The project also investigates how individual trajectories can be aggregated to represent broader maritime traffic flows. Through trajectory aggregation and clustering techniques, it becomes possible to explore common movement patterns and identify areas where vessel routes are spatially concentrated.

Finally, interactive geospatial and three-dimensional visualisation techniques are applied to improve the interpretation of vessel movements and provide a more comprehensive understanding of maritime traffic behaviour.

## Technical Framework and Software

The project is implemented using Python, which provides a flexible environment for data processing, geospatial analysis and visualisation.

Pandas is used to manage and manipulate AIS records, while GeoPandas provides functionality for handling geographical information and spatial datasets. MovingPandas is used for trajectory reconstruction and movement analysis, allowing individual vessel observations to be organised into trajectories and examined over time.

For visualisation, Kepler.gl is used to explore geographical vessel movements through interactive maps. Plotly provides capabilities for interactive graphical and three-dimensional representations. HvPlot, GeoViews and Bokeh support additional interactive spatial visualisations, while Matplotlib is used to generate static plots and graphical summaries.

The combination of these tools provides an integrated analytical environment for investigating the spatial and temporal characteristics of maritime vessel movements.

## Repository Structure

The repository follows a modular structure to separate the analytical notebook, input dataset, project dependencies and generated outputs. This organisation supports reproducibility and makes it easier to maintain and extend the analytical workflow.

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

The `notebooks` directory contains the main Jupyter Notebook, which implements the AIS data analysis workflow. The `data` directory is intended for the input AIS dataset, while the `outputs` directory is used to store maps, plots and other analytical results. The `requirements.txt` file specifies the Python dependencies needed to reproduce the analysis, and `.gitignore` prevents unnecessary or restricted files from being tracked by Git.

## AIS Dataset and Data Requirements

The project uses an AIS dataset stored in GeoPackage format, named `ais.gpkg`. This dataset contains geographical vessel-position observations and associated movement information required for the analysis.

The original dataset is not distributed with the repository because AIS datasets may be subject to licensing conditions, privacy considerations and restrictions on redistribution. Users must obtain an appropriate dataset from an authorised data provider and ensure that its licence permits the intended research use.

For compatibility with the existing notebook, the dataset should be placed in the following location:

```text
data/ais.gpkg
```

The analytical workflow expects several essential attributes. The `MMSI` field represents the Maritime Mobile Service Identity and is used to distinguish individual vessels. The `Timestamp` field records the date and time of each AIS observation, allowing vessel movements to be reconstructed chronologically. The `SOG` field represents Speed Over Ground and provides information about vessel movement speed. The `Name` field contains the vessel name and is used in selected visualisation procedures. The `geometry` field stores the geographical point associated with each AIS observation.

The expected timestamp format in the original notebook is `%d/%m/%Y %H:%M:%S`. Users should verify the dataset schema, field names, timestamp format and coordinate reference system before executing the analysis. Any differences in the original dataset structure may require modifications to the relevant notebook cells.

## Installation and Reproducibility

To reproduce the analysis, Python and JupyterLab should be installed in a suitable computing environment. A dedicated virtual environment is recommended to manage project dependencies and minimise compatibility issues between Python packages.

First, clone the repository and navigate to the project directory:

```bash
git clone https://github.com/YOUR-USERNAME/AIS-Spatio-Temporal-Data-Analysis.git

cd AIS-Spatio-Temporal-Data-Analysis
```

Create a virtual environment:

```bash
python -m venv .venv
```

On Windows, activate the environment using:

```powershell
.venv\Scripts\activate
```

On Linux or macOS, use:

```bash
source .venv/bin/activate
```

Upgrade the Python package installer and install the required dependencies:

```bash
python -m pip install --upgrade pip

pip install -r requirements.txt
```

After installing the dependencies, start JupyterLab:

```bash
jupyter lab
```

Open `notebooks/AIS_Data_Analysis.ipynb` and execute the notebook cells sequentially. Before running the notebook, ensure that the AIS GeoPackage is available in the `data` directory and that its attributes are compatible with the analytical workflow.

## Methodology and Analytical Workflow

The analytical methodology is organised into interconnected stages, beginning with raw AIS data inspection and progressing towards trajectory reconstruction, spatial aggregation and visual exploration.

### AIS Data Import and Initial Exploration

The first stage involves importing the AIS GeoPackage into the Python environment and examining its structure. The number of observations, available attributes, data types and geographical extent are investigated to understand the characteristics of the dataset.

Initial spatial visualisations are generated to examine the geographical distribution of vessel-position observations. This provides an overview of the study area and helps identify regions with concentrated vessel activity.

### Vessel Speed and Movement Analysis

The Speed Over Ground attribute is examined to understand the distribution of vessel speeds and identify variations in movement behaviour. Statistical summaries and graphical representations are used to explore the observed speed values.

Observations with positive speed values can be selected when the objective is to investigate moving vessels. However, zero-speed observations should also be considered in studies involving anchorage behaviour, vessel waiting and port congestion, as stationary periods may contain important operational information.

### Spatial and Temporal Data Preparation

The AIS observations are prepared for trajectory reconstruction by extracting geographical coordinates and converting timestamps into an appropriate datetime format.

The data are organised according to vessel identifiers and observation times. This chronological arrangement is essential for connecting successive AIS positions and representing the movement history of individual vessels.

### Vessel Trajectory Reconstruction

MovingPandas is applied to reconstruct vessel trajectories from successive AIS observations. The dataset is grouped according to MMSI, allowing observations belonging to the same vessel to be organised into individual movement sequences.

Each reconstructed trajectory represents the geographical movement of a vessel over a defined period. This provides the basis for examining vessel routes, movement patterns and changes in geographical position over time.

### Calculation of Trajectory Characteristics

Following trajectory reconstruction, movement characteristics such as speed and direction are calculated to describe vessel behaviour.

These characteristics support the examination of movement patterns and provide opportunities to compare the behaviour of different vessels and trajectories. The resulting information can also contribute to more advanced analyses of maritime traffic conditions.

### Spatio-Temporal Visualisation

The reconstructed trajectories are visualised using static and interactive geospatial techniques. Two-dimensional maps provide an overview of vessel routes and spatial distribution, while interactive visualisations allow individual trajectories and selected geographical areas to be explored in greater detail.

Plotly is used to develop interactive three-dimensional representations, providing an additional perspective on vessel movements across geographical space and time.

### Trajectory Aggregation and Clustering

Individual vessel trajectories can be aggregated to identify broader maritime movement patterns. Instead of examining each vessel independently, trajectory aggregation provides a generalised representation of vessel flows and commonly observed movement corridors.

Trajectory clustering techniques can also be applied to identify groups of vessels following similar geographical routes. These methods provide a basis for exploring maritime traffic concentration and identifying frequently used movement patterns.

### Three-Dimensional Movement Visualisation

The final stage focuses on the visual exploration of selected vessel trajectory segments in three-dimensional environments. Selected movement segments are prepared for interactive visualisation using tools such as Kepler.gl and Plotly.

These representations allow vessel movements to be explored from different perspectives and demonstrate the potential of three-dimensional visual analytics for maritime traffic research.

## Analytical Outputs and Interpretation

The project produces several analytical outputs that help interpret the spatial and temporal characteristics of maritime vessel movements.

Spatial distribution maps illustrate the geographical coverage of AIS observations and reveal areas of concentrated vessel activity. Speed distribution plots provide an overview of vessel movement characteristics, while reconstructed trajectories illustrate individual vessel routes through the study area.

Trajectory aggregation and clustering provide more generalised representations of maritime traffic flows and can help identify commonly used shipping corridors. Interactive two-dimensional and three-dimensional visualisations further support the exploration of individual and collective vessel movements.

Collectively, these outputs demonstrate how AIS position records can be transformed into meaningful spatial information and provide a basis for more detailed maritime traffic investigations.

## Research Applications and Further Development

The analytical framework developed in this project can be extended towards several important areas of maritime research.

One potential application is **maritime traffic density analysis**, where AIS observations and reconstructed trajectories can be used to examine the geographical concentration of vessel movements and identify high-activity shipping corridors.

Another application is **maritime traffic congestion assessment**. By combining vessel trajectories with speed information, anchorage locations and port-call records, it may be possible to investigate vessel waiting behaviour, traffic concentration and operational delays around port approaches.

The framework can also be extended towards **port operational efficiency analysis** by integrating AIS observations with vessel arrival records, berth information, port turnaround times and cargo throughput statistics.

A further research direction involves **ship fuel consumption and emissions assessment**. Vessel movement characteristics can be combined with vessel technical specifications, operational assumptions and suitable fuel-consumption models to estimate fuel consumption and associated emissions. AIS data alone do not directly measure these quantities, so additional technical information and modelling assumptions are necessary.

For future research, AIS data could also be integrated with weather information, port statistics and other maritime datasets to develop a more comprehensive understanding of the relationships between vessel traffic, port performance and environmental sustainability.

## Limitations and Data Considerations

The reliability of the analysis depends on the quality, coverage and temporal resolution of the AIS dataset. Missing observations, incorrect vessel identifiers, inconsistent timestamps and positioning errors may affect trajectory reconstruction and subsequent spatial analysis.

AIS reporting intervals can vary, meaning that reconstructed trajectories may contain gaps between successive observations. The coordinate reference system should also be checked to ensure that spatial calculations are appropriate for the geographical study area.

Trajectory aggregation and clustering parameters are dependent on the characteristics of the dataset and the objectives of the investigation. Therefore, the parameters used in the notebook should be considered examples rather than universally applicable settings.

Large AIS datasets may require substantial computer memory and processing time. Interactive visualisation libraries may also require a browser-enabled Jupyter environment.

Furthermore, AIS data provide information about vessel positions and reported movement characteristics, rather than direct measurements of fuel consumption, emissions or port operational performance. Additional datasets and modelling approaches are required to investigate these aspects reliably.

Users are responsible for ensuring that the AIS data they use are authorised for their intended purpose. Confidential, licensed or restricted datasets should not be uploaded to public repositories unless redistribution is explicitly permitted.

## Author

**Mohammad Anas Ahmed Rizwan**

## Citation and Acknowledgement

If this project is used, adapted or extended in further research, please acknowledge the original project and the provider of the underlying AIS dataset.

The applicable data licence and terms of use should be consulted before reproducing, publishing or redistributing the dataset. Any modifications to the analytical methodology should be appropriately documented to support transparency and reproducibility.

---

**Project Domain:** Maritime Data Analytics, AIS Data Processing, Spatio-Temporal Analysis, Geospatial Visualisation and Vessel Trajectory Modelling.

**Programming Language:** Python

**Primary Environment:** JupyterLab
