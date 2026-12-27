# Predicting Heavy Metals in Berlin's Urban Soils with Spectroscopy and Machine Learning

This repository contains the Python notebooks from my PhD project. It tests whether heavy-metal concentrations in urban soils can be predicted from VIS-NIR-SWIR spectra, and whether land-use information improves the predictions.

**Thesis:** *Analysis of Relationships Between Heavy Metals and Spectral Features in Urban Soils Using Spectrometry and Machine Learning* (PhD in Remote Sensing and GIS, University of Tehran, 2026)

I carried out the research in Germany, at Humboldt University of Berlin and the GFZ Helmholtz Centre for Geosciences in Potsdam.

## At a glance

| | |
|---|---|
| **Goal** | Predict and map heavy metals in urban soils |
| **Study area** | Berlin, Germany |
| **Samples** | 667 soil samples |
| **Metals** | As, Cd, Co, Cr, Cu, Mn, Ni, Pb and Zn |
| **Spectral data** | VIS-NIR-SWIR reflectance spectra (350–2500 nm) |
| **Land-use classes** | Park, forest, farmland, traffic area and constructed land |
| **Main models** | PLSR, SVR, Random Forest and Gaussian Process Regression |

## Why it matters

Industry, traffic and a long urban history have left heavy metals in Berlin's soils. Laboratory analysis is accurate, but slow and expensive for a whole city. Soil spectra are quick to measure and can help to show where more detailed analysis is needed.

## Workflow

```mermaid
flowchart TD
    A[Soil spectra] --> C[Combined dataset]
    B[Laboratory measurements and land use] --> C
    C --> D[Data exploration]
    D --> E[Spectral preprocessing and outlier detection]
    E --> F[Models for all of Berlin]
    E --> G[Models for each land-use class]
    F --> H[Validation]
    G --> H
    H --> I[Important wavelengths]
    C --> J[Heavy-metal maps with kriging]
```

1. **Data preparation:** combine the spectra with laboratory measurements and land-use classes.
2. **Exploration:** study distributions and correlations, and apply principal component analysis (PCA).
3. **Preprocessing:** test absorbance, Savitzky-Golay smoothing and derivatives, SNV, MSC and continuum removal. Outliers are detected with PCA and the Mahalanobis distance.
4. **Modelling:** tune the models with grid search and cross-validation, for the whole city and for each land-use class.
5. **Interpretation:** use permutation importance to find the most important wavelengths.
6. **Mapping:** interpolate measured concentrations across Berlin with ordinary kriging.

## Results

Best results published in the journal article:

| Dataset | Metal | Best model | R² |
|---|---|---|---|
| All samples | Zn | SVR | 0.65 |
| Farmland | Ni | PLSR | 0.77 |
| Traffic area | Ni | Random Forest | 0.82 |

Separate models improved the predictions for farmland and traffic areas. The notebooks contain many more experiments, including weaker results, so individual values can differ from the article.

### Selected figures

**Soil reflectance spectra**

![Soil reflectance spectra](figures/spectra.png)

**Number of samples in the original land-use categories**

![Samples per land-use category](figures/land_use_samples.png)

**Zinc concentration in Berlin, interpolated with kriging (mg/kg)**

![Zinc map of Berlin](figures/zinc_map.png)

**Most important wavelengths (nm) for predicting zinc with SVR**

![Important wavelengths for zinc](figures/important_bands_zinc.png)

## Main notebooks

| Step | Notebook |
|---|---|
| Data exploration | [Data exploratory and visualization](Data%20exploratory%20and%20visualization.ipynb) |
| Comparison of land-use classes | [data exploratory analyses in different classes](data%20exploratory%20analyses%20in%20different%20classes.ipynb) |
| Principal component analysis | [PCA](PCA.ipynb) |
| Spectral preprocessing | [plsr_prep_SNV_MSC_CR](plsr_prep_SNV_MSC_CR_multioutput_gridsearchcv.ipynb) and [plsr_prep_SG_fDR_sDR](plsr_prep_SG_fDR_sDR_multioutput_gridsearchcv.ipynb) |
| PLSR | [plsr_multioutput](plsr_multioutput_gridsearchcv.ipynb) |
| Support vector regression | [svr_multioutput](svr_multioutput_gridsearchcv.ipynb) |
| Random Forest | [rf_multioutput](rf_multioutput_gridsearchcv.ipynb) |
| Gaussian Process Regression | [gpr_prep_multioutput](gpr_prep_multioutput_gridsearchcv.ipynb) |
| Models for each land-use class and important wavelengths | [plsr_rf_gpr_svr_lulc](plsr_rf_gpr_svr_lulc_prep_multioutput_gridsearchcv_feature_imp%201-Copy1.ipynb) |
| Kriging maps | [interpolation_maps](interpolation_maps.ipynb) |

The other notebooks contain earlier versions and additional tests, such as Gradient Boosting.

## Tools

- **Data analysis:** pandas, NumPy, SciPy
- **Machine learning:** scikit-learn, XGBoost, kennard-stone
- **Mapping:** PyKrige, GeoPandas, pyproj
- **Plots:** Matplotlib, seaborn

```bash
pip install notebook pandas numpy scipy scikit-learn xgboost kennard-stone pykrige geopandas pyproj matplotlib seaborn
```

The original data files are not included, so the notebooks cannot be fully re-run.

## Publications

- Nakhostin Rouhi, M., Saberioon, M., Makki, M., Homayouni, S., Kiavarz, M., & Alavipanah, S. K. (2025). Unlocking urban soil secrets: machine learning and spectrometry in Berlin's heavy metal pollution study considering spatial data. *Environmental Monitoring and Assessment*, 197, 930. https://www.researchgate.net/publication/393806059_Unlocking_urban_soil_secrets_machine_learning_and_spectrometry_in_Berlin's_heavy_metal_pollution_study_considering_spatial_data
- Nakhostinrouhi, M., Saberioon, M., Makki, M., Thestorf, K., Homayouni, S., Kiavarz, M., & Alavipanah, S. K. (2023). Prediction of Pb and Zn in urban soil using VIS-NIR-SWIR spectroscopy. EGU General Assembly 2023, [EGU23-15539](https://meetingorganizer.copernicus.org/EGU23/EGU23-15539.html).

## Author

**Mahsa Nakhostinrouhi**
Earth observation data scientist, PhD in Remote Sensing and GIS
GitHub: [MahsaNR](https://github.com/MahsaNR)
