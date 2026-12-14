
# MMYZ2026

Supporting code, data, and figures for Millangoda and Zheng (2026):

**Sea Breeze Storms on the Texas Gulf Coast: Propagation, Synoptic Controls, and Urban Influences**

This repository provides the data, scripts, and Jupyter notebooks used to investigate the inland propagation of sea-breeze-related convection along the Texas Gulf Coast, its dependence on background synoptic wind conditions, and the influence of urban land cover.

If you identify any errors in the code or have questions regarding the analysis, please contact Malinda Millangoda.

# Organization of the Repository

- **Data:** Contains processed datasets used to generate the figures presented in the manuscript.
- **Notebooks:** Contains Jupyter notebooks used for data analysis and visualization.
- **Raw_Data:** Contains selected raw and intermediate datasets used in the analysis.
- **Figures:** Contains the final figures presented in the manuscript.
- **Scripts:** Contains scripts used for data acquisition, preprocessing, feature identification, and analysis.
- **Utils:** Contains additional files and software environment specifications required to reproduce the analysis.

# Data Availability

The observational and reanalysis datasets used in this study are publicly available from the following sources:

- **Multi-Radar Multi-Sensor (MRMS) precipitation data:** Available from the [NOAA MRMS archive](https://registry.opendata.aws/noaa-mrms-pds/) hosted on the AWS Open Data Registry.
- **Climate Prediction Center Morphing Technique (CMORPH) precipitation data:** Available from the [NOAA National Centers for Environmental Information Climate Data Record](https://www.ncei.noaa.gov/products/climate-data-records/precipitation-cmorph) archive.
- **ERA5 reanalysis data:** Available from the [Copernicus Climate Data Store](https://cds.climate.copernicus.eu/datasets).
- **National Land Cover Database (NLCD):** Urban land cover information obtained from the U.S. Geological Survey (USGS).
- **Galveston wind observations:** Available from Texas Commission on Environmental Quality monitoring stations through the [TCEQ Data Portal](https://www.tceq.texas.gov/agency/data).

Due to the large volume of the original datasets, only selected raw datasets and processed analysis outputs are included in this repository.

The processed datasets required to reproduce the manuscript figures are organized within the **Data** directory. The corresponding Jupyter notebooks are provided in the **Notebooks** directory.

# Software Environment

The analysis was conducted using Python and the Tracking and Object-Based Analysis of Clouds (TOBAC) package, version 1.5.

A Conda environment was created to ensure consistency across the data preprocessing, feature identification, tracking, analysis, and visualization workflows.

The environment specifications are provided in:

- **Utils/spec-file.txt**

The environment can be recreated using the following command:

`conda create --name mmyz2026 --file Utils/spec-file.txt`

Activate the environment before running the analysis scripts and Jupyter notebooks.

`conda activate mmyz2026`

# Study Region

The study focuses on the Texas Gulf Coast region between 27°N–32°N and 98°W–93°W, including the Houston metropolitan area.

A rotated coastal-to-inland analysis domain is used to characterize the spatial and temporal evolution of convective activity relative to the coastline.

Urban and non-urban strips are defined using NLCD urban land cover information to examine differences in convective activity along comparable coastal-to-inland propagation pathways.

# Analysis of MRMS Data (2021–2024)

MRMS precipitation data at 1-km spatial resolution and 15-minute temporal resolution are analyzed for May–September during 2021–2024.

The following Bash and Python scripts in the **Scripts** directory are used to download and preprocess the MRMS data:

- Download MRMS data: **download_mrms.sh**
- Unzip and concatenate files: **unzip_and_concatenate.sh**
- Spatial subsetting and conversion to NetCDF: **Data_Prepoc_selvr_loop_5.py**
- Conversion to local time: **MRMS_Slice_LT_NEW.py**
- Conversion of precipitation units to mm/day: **MRMS_15M_mm_mmday.py**
- Convective feature identification and tracking using TOBAC: **TOBAC_MRMS.py**
- Combine feature detection data for 2021–2024: **Combine_All_Features.py**

Convective features are identified and tracked using TOBAC. Following the detection and tracking procedures, merging and splitting information is used to retain isolated convective cells for the life-cycle analysis.

The following Jupyter notebook in the **Notebooks** directory is used for filtering and preprocessing the MRMS feature detection and tracking outputs:

- **MRMS_Data_Filter.ipynb**

The MRMS analysis includes:

- Spatial and temporal distributions of convective features.
- Convective cell lifetime distributions.
- Evolution of convective cell diameter and precipitation intensity.
- Convective feature density.
- Convective initiation density.
- Distance–time characteristics of inland convective propagation.

The following scripts are used to generate processed NetCDF datasets for the convective density analysis:

- Convective feature density: **Plot_Anomaly_Features_1HR_NEW_CI_ZS_smooth_rainfallcon_NEW_netcdf.py**
- Convective initiation density: **Plot_Anomaly_Initiations_1HR_NEW_CI_ZS_smooth_rainfallcon_NEW_netcdf.py**

The MRMS diurnal rainfall composite required for these analyses is provided in the **Raw_Data** directory:

- **MRMS_diurnal_composite_hourly_2021_2024.nc**

Processed datasets for the corresponding manuscript figures are available in the **Data** directory.

# Analysis of CMORPH Data (1998–2024)

CMORPH precipitation data at 8-km spatial resolution and 30-minute temporal resolution are analyzed for June–August during 1998–2024.

The following scripts in the **Scripts** directory are used to download and preprocess the CMORPH data:

- Download CMORPH data: **Download_CMORPH.sh**
- Unzip and concatenate files: **unzip_and_concatenate.sh**
- Data preprocessing: **Preprocess_CMORPH.py**
- Conversion to local time: **Local_Time.py**
- Convective feature identification using TOBAC: **TOBAC_CMORPH.py**

Due to the relatively coarse spatial and temporal resolution of CMORPH, snapshot-based convective feature identification is used rather than complete convective cell life-cycle tracking.

Convective features are identified using a precipitation threshold of 1 mm/day. Sensitivity analyses using higher precipitation thresholds are conducted to assess the robustness of the inland propagation signal.

The CMORPH analysis provides a long-term climatological characterization of:

- Convective feature density.
- Cell-averaged precipitation intensity.
- Equivalent convective feature diameter.
- Diurnal rainfall variability.
- Inland propagation of convective activity.
- Dependence of convective propagation on synoptic wind regimes.
- Differences between urban and non-urban propagation corridors.

Processed NetCDF datasets used to generate the corresponding figures are available in the **Data** directory.

# Analysis of ERA5 Reanalysis Data (1998–2024)

ERA5 reanalysis data at 0.25° × 0.25° spatial resolution are used to characterize the large-scale synoptic conditions associated with sea-breeze-related convection along the Texas Gulf Coast.

The analysis uses 850-hPa zonal wind (U), meridional wind (V), and geopotential height data.

## Data Acquisition

The following scripts in the **Scripts** directory are used to download the ERA5 data:

- Download 850-hPa zonal and meridional wind data: **ERA5_Download_Multi_UV850.py**
- Download 850-hPa geopotential height data: **ERA5_Download_Multi_GH_850.py**

## Wind Data Preprocessing

The following Python scripts are used to preprocess the zonal and meridional wind data:

- **UV_Preprocess_1.py**
- **UV_Preprocess_2.py**
- **UV_Preprocess_3.py**
- **UV_Preprocess_4.py**

## Geopotential Height Data Preprocessing

The following Python scripts are used to preprocess the geopotential height data:

- **GH_Preprocess_1.py**
- **GH_Preprocess_2.py**
- **GH_Preprocess_3.py**
- **GH_Preprocess_4.py**

The processed datasets are used to calculate the background synoptic wind regimes and generate composites of 850-hPa winds and geopotential height.

# Synoptic Wind Regime Classification

Background synoptic wind regimes are classified using the ERA5 850-hPa cross-shore wind component during June–August of 1998–2024.

Hourly zonal and meridional winds are spatially averaged over the Texas Gulf Coast study region and projected onto an inland-pointing coast-normal direction oriented 120° counterclockwise from east.

The cross-shore wind component is calculated as:

**V_cross = −0.5u + 0.866v**

Positive values represent onshore flow, while negative values represent an offshore wind component.

For each day, the cross-shore wind component is averaged over 0300–0700 local standard time (LST; UTC−5) to characterize the background synoptic flow before the primary daytime development of the sea-breeze circulation.

Based on the daily mean cross-shore wind component, three synoptic wind regimes are defined:

| Wind Regime | Cross-shore Wind Component |
|-------------|---------------------------|
| Weak cross-shore flow | V_cross < 3 m/s |
| Moderate onshore flow | 3 ≤ V_cross < 6 m/s |
| Strong onshore flow | V_cross ≥ 6 m/s |

The weak cross-shore regime includes both offshore and weak onshore flow conditions.

The thresholds of 3 and 6 m/s were selected as rounded values close to the lower and upper terciles of the cross-shore wind distribution, providing physically interpretable categories and reasonably balanced sample sizes.

The daily wind-regime classification is used to separate the CMORPH precipitation and convective feature datasets into the three background wind regimes.

The resulting datasets are used to examine:

- Synoptic-scale circulation associated with each wind regime.
- Inland propagation speed.
- Inland extent of convective propagation.
- Convective feature density.
- Cell-averaged precipitation intensity.
- Convective feature diameter.
- Diurnal rainfall variability near Houston.

# Inland Propagation Analysis

The inland propagation of convective activity is examined using distance–time Hovmöller diagrams of convective feature density and mean rainfall relative to the coastline.

Convective feature density is normalized by area and the number of analysis days and expressed in cells per 100 km² per day.

The MRMS and CMORPH datasets are used to compare the spatial and temporal characteristics of the inland propagation signal across independent observational datasets.

For the synoptic wind-regime analysis, inland propagation pathways are identified from the CMORPH convective feature density fields.

The propagation speed is estimated from the slope of the selected distance–time propagation pathway.

Convective feature density, cell-averaged precipitation intensity, and convective feature diameter are sampled along the selected pathways from the coastline to the location of maximum convective feature density.

The diurnal evolution of rainfall near the Houston metropolitan area is also examined separately for each synoptic wind regime.

# Urban and Non-Urban Analysis

Urban and non-urban propagation corridors are defined using NLCD urban land cover information within the coastal-to-inland analysis domain.

The urban corridor encompasses the Houston metropolitan area, while the non-urban corridor represents adjacent areas outside the urban classification.

The following scripts are used to process the CMORPH convective feature data for the respective corridors:

- Urban corridor: **bin_and_plot_features_v1_NEW_Urban_precip_diam_rawrf.py**
- Non-urban corridor: **bin_and_plot_features_v1_NEW_NonUrban_precip_diam_rawrf.py**

The resulting processed datasets are used to compare:

- Distance–time distributions of convective feature density.
- Mean rainfall distributions.
- Inland propagation characteristics.
- Convective feature density along the propagation pathways.
- Mean rainfall rate along the propagation pathways.

The processed NetCDF datasets are available in the corresponding figure directories within **Data**.

# Reproducing the Manuscript Figures

The **Notebooks** directory contains the Jupyter notebooks required to reproduce the main manuscript and appendix figures.

The corresponding processed datasets are organized within the individual figure directories in **Data**.

The following analyses are included:

## Main Manuscript Figures

- **Figure 1:** Study region, analysis domain, urban land cover, and example convective cell trajectories.
- **Figure 2:** Evolution of convective cell diameter and precipitation intensity by cell lifetime.
- **Figure 3:** ERA5 850-hPa geopotential height and wind climatology and composites for the three synoptic wind regimes.
- **Figure 4:** Three-hourly spatial distributions of MRMS convective feature density and corresponding coastal-distance distributions.
- **Figure 5:** Distance–time Hovmöller diagrams of convective feature density and rainfall from MRMS and CMORPH.
- **Figure 6:** Synoptic wind-regime dependence of inland propagation and along-path convective cell properties.
- **Figure 7:** Diurnal evolution of rainfall near Houston under the three synoptic wind regimes.
- **Figure 8:** Comparison of inland convective propagation between urban and non-urban corridors.

## Appendix Figures

- **Figure A1:** Probability density function of MRMS convective cell lifetimes.
- **Figure A2:** Comparison of MRMS convective feature density and convective initiation density.
- **Figure A3:** Distribution of ERA5 850-hPa cross-shore wind speeds and the thresholds used to define the three synoptic wind regimes.

The final manuscript figures are provided in the **Figures** directory.

# Reproducibility

To reproduce the analysis:

1. Recreate the Conda environment using the specifications provided in **Utils**.
2. Download the required raw observational and reanalysis datasets from the sources listed above.
3. Run the relevant data preprocessing scripts in the **Scripts** directory.
4. Perform convective feature identification and tracking using TOBAC.
5. Generate the ERA5-based synoptic wind-regime classification.
6. Generate the processed analysis datasets.
7. Run the corresponding Jupyter notebooks to reproduce the manuscript figures.

Alternatively, the processed datasets provided in the **Data** directory can be used directly with the corresponding Jupyter notebooks to reproduce the figures without repeating the full data preprocessing workflow.

# Contact

For questions, comments, or issues related to the data and code provided in this repository, please contact Malinda Millangoda.
