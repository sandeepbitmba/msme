# Location-Based Cluster Performance Index (LBCPI): An Integrated Composite and Spatial Analysis of MSME Clusters in West Bengal, India

## Overview

This repository contains the research materials, data analysis procedures and computational resources for assessing the relative performance and geographical distribution of Micro, Small and Medium Enterprise (MSME) clusters in West Bengal, India.

The study proposes a Location-Based Cluster Performance Index (LBCPI), integrating enterprise expansion, infrastructure readiness and employment intensity into a composite assessment framework. The index is complemented by geospatial analysis to examine the geographical distribution, concentration and spatial association of MSME clusters.

The empirical analysis covers **335 MSME clusters across 23 districts of West Bengal**.

## Research Objectives

The study addresses the following objectives:

1. To develop a composite Location-Based Cluster Performance Index (LBCPI) for assessing the relative performance of MSME clusters.
2. To examine differences in cluster performance through composite index-based assessment and cluster classification.
3. To analyse the geographical distribution and spatial concentration of MSME clusters across West Bengal.
4. To investigate spatial associations between the performance levels of geographically neighbouring clusters.

## LBCPI Framework

The proposed index consists of three dimensions:

### 1. Enterprise Expansion Index (EEI)

EEI measures the relative share of industrial units represented by each cluster.

**Formula:**

EEI = Industrial Units in a Cluster / Total Industrial Units across All Clusters

### 2. Infrastructure Readiness Index (IRI)

IRI evaluates infrastructure readiness through employment and Common Facility Centre (CFC) availability.

Employment is normalised using Min–Max normalisation, while CFC availability is coded as 1 (available) and 0 (unavailable).

**Formula:**

IRI = (Normalised Employment + CFC Availability Score) / 2

### 3. Cluster Density Index (CDI)

CDI measures employment intensity within each cluster, expressed as the number of employees per industrial unit.

**Formula:**

CDI = Total Employment in a Cluster / Number of Industrial Units in the Cluster

*Note: CDI represents employment intensity rather than geographical density.*

## Composite Index Calculation

The three component indices are independently normalised using Min–Max normalisation.

**Min–Max Normalisation:**

Normalised Value = (Observed Value − Minimum Value) / (Maximum Value − Minimum Value)

The final composite index is calculated using equal weighting.

**LBCPI = (Normalised EEI + Normalised IRI + Normalised CDI) / 3**

For presentation, the composite score is converted into a 0–100 scale.

**LBCPI Score = LBCPI × 100**

Clusters are classified into four relative performance categories using quartile-based classification:

- Low
- Moderate
- High
- Very High

These categories represent relative positions within the study dataset.

## Geospatial Analysis

Geospatial techniques are used to examine the geographical distribution and spatial relationships of MSME clusters.

The spatial analysis includes:

- **Mean Centre:** Identifies the geographical centre of the cluster distribution.
- **Standard Distance:** Measures the overall geographical dispersion of clusters.
- **Nearest-Neighbour Index (NNI):** Examines whether cluster locations exhibit clustered, random or dispersed patterns.
- **Kernel Density Estimation (KDE):** Identifies areas with relatively high concentrations of MSME clusters.
- **Global Moran's I:** Examines overall spatial autocorrelation in LBCPI scores.
- **Local Moran's I:** Identifies local spatial groupings, including High-High, Low-Low and spatial outlier patterns.

The geospatial analysis complements the composite index by incorporating the locational dimension of MSME cluster performance.

## Machine Learning and Spatial Classification

Machine learning techniques can be used to explore similarities and differences among MSME clusters.

The analytical framework considers:

- **K-Means Clustering:** Groups clusters according to similarities in their performance indicators.
- **DBSCAN:** Identifies density-based groupings and potentially isolated observations.

The application and interpretation of these methods should be read alongside the corresponding experimental outputs and validation results.

## Dataset Description

The empirical dataset comprises 335 MSME clusters distributed across 23 districts of West Bengal.

The principal variables include:

| Variable         | Description                              |
| ---------------- | ---------------------------------------- |
| Cluster Name     | Name of the MSME cluster                 |
| District         | District in which the cluster is located |
| Industrial Units | Number of industrial units               |
| Employment       | Number of employees                      |
| CFC Availability | Availability of a Common Facility Centre |
| Latitude         | Geographical latitude                    |
| Longitude        | Geographical longitude                   |
| EEI              | Enterprise Expansion Index               |
| IRI              | Infrastructure Readiness Index           |
| CDI              | Cluster Density Index                    |
| LBCPI            | Composite cluster performance score      |

## Tools and Technologies

The analytical workflow is designed for Python-based implementation.

| Tool / Library | Application                            |
| -------------- | -------------------------------------- |
| Python         | Data processing and analysis           |
| Pandas         | Data manipulation                      |
| NumPy          | Numerical calculations                 |
| Scikit-learn   | Normalisation and machine learning     |
| GeoPandas      | Geospatial data processing             |
| Matplotlib     | Data visualisation                     |
| SciPy          | Distance calculations                  |
| PySAL          | Spatial weights and spatial statistics |
| ESDA           | Spatial autocorrelation analysis       |

Google Colab can be used to execute the notebooks without requiring a local Python environment.

## Suggested Repository Structure

```text
msme/
│
├── README.md
│
├── data/
│   ├── original_dataset.csv
│   ├── processed_dataset.csv
│   └── geospatial_dataset.csv
│
├── notebooks/
│   ├── 01_Data_Preprocessing.ipynb
│   ├── 02_LBCPI_Calculation.ipynb
│   ├── 03_Machine_Learning_Analysis.ipynb
│   └── 04_Geospatial_Analysis.ipynb
│
├── results/
│   ├── LBCPI_Ranking.csv
│   ├── District_Summary.csv
│   ├── Geospatial_Results.csv
│   └── figures/
│
└── documentation/
    ├── Methodology.md
    └── Reproduction_Instructions.md
```

*The structure above is a suggested organisation; filenames should be aligned with the actual files uploaded to the repository.*

## Reproducibility

The analysis can be reproduced using Google Colab or a local Python environment.

1. Clone or download this repository.
2. Upload the dataset to the working environment.
3. Install the required Python libraries.
4. Execute the data preprocessing notebook.
5. Calculate the EEI, IRI and CDI components.
6. Generate the composite LBCPI scores and performance classifications.
7. Execute the machine learning and geospatial analysis notebooks, where available.
8. Export the resulting tables, spatial statistics and visualisations.

For Google Colab, the repository files can be accessed using:

```python
!git clone https://github.com/sandeepbitmba/msme.git
```

## Research Contribution

The study contributes an integrated, location-sensitive framework for assessing MSME cluster performance. By combining a composite performance index with machine learning and geospatial techniques, it provides a multidimensional perspective on enterprise activity, infrastructure readiness, employment intensity and geographical distribution.

The framework can support policymakers, industrial development agencies and regional planners in identifying relatively stronger and weaker clusters, prioritising infrastructure interventions and examining regional disparities in MSME development.

The proposed methodology can also be adapted for comparative MSME cluster assessments in other Indian states and geographical regions, subject to data availability and contextual requirements.

## Limitations

The findings depend on the completeness, accuracy and geographical validity of the underlying dataset. The equal-weight aggregation method represents a methodological choice, while CDI captures employment intensity rather than geographical density. Spatial associations should not be interpreted as evidence of causal relationships.

## Citation

If you use this repository in academic research, please cite the associated research paper:



## Author

**Sandeep Bhattacharjee**
GitHub: [https://github.com/sandeepbitmba](https://github.com/sandeepbitmba)

- ORCID: [https://orcid.org/0000-0002-6686-3947](https://orcid.org/0000-0002-6686-3947)
- Google Scholar: [https://scholar.google.com/citations?user=V5t98P4AAAAJ](https://scholar.google.com/citations?user=V5t98P4AAAAJ)

## Keywords

MSMEs; MSME Clusters; Location-Based Cluster Performance Index; LBCPI; Enterprise Expansion Index; Infrastructure Readiness Index; Cluster Density Index; Spatial Analysis; GIS; K-Means; DBSCAN; Kernel Density Estimation; Moran's I; West Bengal; Regional Development.
