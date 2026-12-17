# Cyanobacteria Risk Classification Using Machine Learning and Sentinel-2

## Overview

This project explores the use of satellite remote sensing and machine learning techniques to support cyanobacteria risk assessment in reservoirs located in the Brazilian semi-arid region.

The workflow integrates in-situ cyanobacteria concentration measurements with Sentinel-2 satellite imagery and spectral features derived from Google Earth Engine (GEE). Regression and classification algorithms are explored to investigate relationships between satellite spectral information and cyanobacteria concentrations, as well as to classify potential risk levels.

## Objectives

- Integrate in-situ water quality measurements with satellite-derived spectral information.
- Extract spectral bands and calculate spectral indices from Sentinel-2 imagery.
- Explore statistical and machine learning approaches for estimating cyanobacteria concentrations.
- Classify observations into three cyanobacteria risk categories.
- Apply the classification workflow to satellite imagery to explore its potential for spatial environmental monitoring.

## Data and Study Period

- **Satellite data:** Sentinel-2 Surface Reflectance Harmonized (`COPERNICUS/S2_SR_HARMONIZED`).
- **Platform:** Google Earth Engine.
- **Study period:** January 2018 – June 2024.
- **Cloud filtering:** Images with cloud cover below 20%.
- **Field data:** In-situ cyanobacteria concentration measurements associated with reservoir monitoring locations.
- **Target variable:** Cyanobacteria concentration (cells/mL).

## Methodology

### 1. Satellite data processing

Sentinel-2 imagery is accessed through Google Earth Engine. The workflow filters images by date, geographic location, and cloud cover, and extracts spectral information corresponding to water monitoring locations.

### 2. Spectral feature engineering

The workflow uses Sentinel-2 spectral bands and derived spectral indices to characterize water surface conditions.

The calculated indices include:

- NDCI (Normalized Difference Chlorophyll Index)
- FAI (Floating Algae Index)
- FLH (Fluorescence Line Height)
- SABI (Surface Algal Bloom Index)
- Additional band ratios and spectral combinations.

### 3. Cyanobacteria concentration estimation

Regression approaches are explored, including:

- Linear Regression
- Random Forest Regressor
- Gradient Boosting Regressor
- Elastic Net
- Lasso and Ridge Regression
- Support Vector Regression (SVR)
- K-Nearest Neighbors (KNN)
- Multi-Layer Perceptron (MLP)

Principal Component Analysis (PCA) and cross-validation are also explored as part of the regression workflow.

### 4. Risk classification

Cyanobacteria observations are grouped into three categories using concentration thresholds implemented in the notebook:

| Risk category | Cyanobacteria concentration |
|---|---:|
| Low Risk | Below 20,000 cells/mL |
| Moderate Risk | 20,000–100,000 cells/mL |
| High Risk | Above 100,000 cells/mL |

The following classification algorithms are evaluated:

- Random Forest
- Support Vector Machine (SVM)
- Decision Tree
- K-Nearest Neighbors (KNN)
- Logistic Regression
- Gradient Boosting

Model performance is assessed using accuracy, precision, recall, F1-score, and confusion matrices.

### 5. Satellite image application

The classification workflow is also explored in Sentinel-2 imagery, allowing the investigation of its potential application to spatial cyanobacteria risk assessment.

## Preliminary Classification Results

The classification experiments produced the following accuracy values on the test dataset:

| Model | Accuracy |
|---|---:|
| Random Forest | 49% |
| Support Vector Machine | 48% |
| Decision Tree | 49% |
| K-Nearest Neighbors | 51% |
| Logistic Regression | 49% |
| Gradient Boosting | **53%** |

Gradient Boosting achieved the highest overall accuracy among the evaluated classifiers.

These results are preliminary and indicate challenges in distinguishing the three risk categories, particularly the moderate-risk class. Further improvements in feature selection, class balance, and validation strategies are necessary before operational use.

## Technologies

- Python
- Google Earth Engine (GEE)
- Google Colab
- Pandas and NumPy
- Scikit-learn
- GeoPandas
- Rasterio
- GDAL
- Matplotlib and Seaborn

## Repository Structure

```text
cyanobacteria-risk-classification-with-ML/
│
├── ML_PC_semi_arid.ipynb
└── README.md
```

## How to Run

The notebook was developed in Google Colab.

1. Open the notebook using the **Open in Colab** badge.
2. Install the required Python libraries.
3. Authenticate your Google Earth Engine account.
4. Configure your own Google Earth Engine project.
5. Connect Google Drive if required by the workflow.
6. Execute the notebook cells sequentially.

Access to the required satellite data and compatible Google Earth Engine permissions is necessary.

## Limitations and Future Work

The current workflow is exploratory and should not be interpreted as a validated operational early-warning system.

Future improvements include:

- More robust spatial and temporal validation.
- Improved class balance and model generalization.
- Feature selection and hyperparameter optimization.
- Assessment of classification performance across different reservoirs and monitoring periods.
- Development of more reproducible and scalable geospatial processing workflows.

## Author

**Francisco Josivan de Oliveira Lima**

PhD in Agricultural Engineering | Geospatial Data Science | Remote Sensing | Python

[GitHub](https://github.com/josivan-lima) · [LinkedIn](https://www.linkedin.com/in/josivan-lima-a18054187/)
