# final-year-dissertation
Final-year undergraduate research project – Research documentation, source code, experiments, data processing and software implementation.

# Evaluating a Fine-Tuned Geospatial Foundation Model for Land Surface Temperature Prediction in Colombo

## Project Overview

This research evaluates the performance of a fine-tuned geospatial foundation model for predicting daytime Land Surface Temperature (LST) in the Colombo Municipal Council area, Sri Lanka.

The study compares a fine-tuned Prithvi model against conventional machine learning approaches.

## Research Objectives

1. Identify relevant Sentinel-2 and Landsat satellite data.
2. Prepare a matched dataset containing satellite inputs and surface temperature targets.
3. Develop Multiple Linear Regression and Random Forest baseline models.
4. Fine-tune a pretrained Prithvi model.
5. Compare model performance using RMSE, MAE and R².

## Technologies Used

- Python
- Google Earth Engine
- PyTorch
- TerraTorch
- Prithvi-EO-2.0
- Scikit-learn
- Google Colab

## Dataset

- Sentinel-2 multispectral imagery
- Landsat 8/9 Collection 2 Surface Temperature
- NDVI
- NDBI
- NDWI (optional)
- OpenStreetMap building footprints (optional)

## Models

- Multiple Linear Regression
- Random Forest
- Fine-tuned Prithvi

## Evaluation Metrics

- Root Mean Squared Error (RMSE)
- Mean Absolute Error (MAE)
- R-squared (R²)

## Project Status

Research implementation in progress.
