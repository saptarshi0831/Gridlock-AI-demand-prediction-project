# Gridlock AI — Travel Demand Prediction using Ensemble Learning

## Overview

This project predicts transportation demand using historical mobility, infrastructure, weather, and spatial data.

The objective was to design an AI-driven system capable of generating insights into passenger travel behavior and forecasting transportation demand.

The solution combines feature engineering with ensemble learning using gradient boosting methods.

---

## Problem Statement

Traffic congestion affects mobility efficiency and economic growth.

This project builds a predictive demand estimation pipeline that models:

* Passenger travel behavior
* Road utilization
* Spatial demand variation
* Temporal travel patterns

---

## Dataset

Files used:

* train.csv
* test.csv
* sample_submission.csv

Input information included:

* Geohash location
* Timestamp
* Road type
* Number of lanes
* Vehicle conditions
* Landmarks
* Temperature
* Weather

Target:

* demand

Evaluation:

Score = max(0, 100 × R²)

---

## Workflow

### 1. Data Audit & EDA

Performed:

* Missing value analysis
* Distribution analysis
* Correlation analysis
* Temporal trend analysis
* Spatial demand exploration

Key findings:

* Demand distribution was highly right-skewed
* RoadType strongly influenced target values
* Geohash contained strong location signal
* Demand changed significantly across time periods

---

### 2. Data Cleaning

Applied:

* Median imputation for Temperature
* Mode imputation for RoadType and Weather
* Timestamp conversion
* Index removal

---

### 3. Feature Engineering

Time Features:

* hour
* minute
* time_block
* peak_hour
* rush_period
* cyclic encoding

Interaction Features:

* road_hour
* lane_hour
* temperature interactions

Spatial Features:

* geohash frequency encoding
* geospatial aggregation
* clustering

Aggregation Features:

* hour_avg
* road_avg
* geo_avg
* hour_road

---

## Models

### CatBoost Regressor

Used for strong categorical learning.

### LightGBM Regressor

Used as the primary high-performance model.

### Stacked Ensemble

Final prediction generated using:

CatBoost + LightGBM → Ridge Regression

---

## Results

Best Public Leaderboard Score:

**91.44552**

Final Model:

Stacked Ensemble

---

## Tech Stack

* Python
* Pandas
* NumPy
* Scikit-learn
* CatBoost
* LightGBM
* Matplotlib
* Seaborn
* PyGeoHash

---

## Reproducibility

Install dependencies:

```bash
pip install -r requirements.txt
```

Run notebook:

```bash
jupyter notebook
```

---

## Author

Built as part of a machine learning hackathon focused on demand forecasting and transportation analytics.