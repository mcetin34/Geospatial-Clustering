# Geospatial Clustering | Logistics Analytics

## Project Overview

This project aims to group delivery locations into geographically similar regions using KMeans clustering.

The objective is to demonstrate how unsupervised machine learning and geospatial analytics can support regional distribution planning and logistics operations.

## Dataset

The Food Delivery Dataset contains 45,593 original delivery records.

| Data Quality Assessment | Records |
|---|---:|
| Original records | 45,593 |
| Excluded coordinates | 3,640 |
| Records used for clustering | 41,953 |

Coordinates outside the approximate geographical bounds of India were excluded before model training.

## Input Features

| Feature | Description |
|---|---|
| Latitude | Delivery location latitude |
| Longitude | Delivery location longitude |

## Methodology

- Exploratory Data Analysis (EDA)
- Geographical Data Cleaning
- Coordinate Filtering
- Elbow Method
- Silhouette Score Analysis
- KMeans Clustering
- Cluster Center Identification
- Interactive Map Visualization
- Model Serialization

## Model Results

| Metric | Result |
|---|---:|
| Algorithm | KMeans |
| Delivery Records | 41,953 |
| Input Features | 2 |
| Number of Clusters | 20 |
| Silhouette Score | Approximately 0.92 |
| Random State | 42 |
| Number of Initializations | 10 |

Cluster configurations ranging from 2 to 20 were evaluated.

Twenty clusters were selected because they achieved the highest observed Silhouette Score within the tested range.

Silhouette Score was calculated using a random sample of 5,000 observations to reduce computational cost.

## Key Findings

- Delivery locations are concentrated in distinct geographical regions.
- KMeans successfully identified geographical clusters with strong separation in the sampled evaluation.
- Cluster centers provide representative coordinates for regional delivery concentrations.
- Interactive maps enable visual exploration of delivery regions.

## Potential Business Applications

- Logistics analytics
- Regional distribution planning
- Delivery zone segmentation
- Geographical demand analysis
- Distribution network analysis
- Supply chain decision support

## Streamlit Integration

This project is the seventh module of the ongoing Applied AI & Data Science Studio portfolio.

An interactive geographical clustering dashboard is planned as part of the centralized Streamlit application.

## Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Plotly
- Joblib

## Environment

- Python 3.13
- Scikit-learn 1.6.1

## Limitations

KMeans uses Euclidean distance on latitude and longitude coordinates, which provides only an approximation of geographical distance.

The model does not account for road networks, traffic conditions, vehicle capacity or transportation costs.

Cluster centers should not be interpreted as optimal warehouse locations.

Twenty clusters represent the best observed configuration within the tested range, rather than a proven global optimum.

## Dataset Source

[Food Delivery Dataset – Kaggle](https://www.kaggle.com/datasets/gauravmalik26/food-delivery-dataset)

## Author

Murat Çetin
