# Flood Risk Prediction — Somerset & Bristol Region

**MSc Data Science Dissertation | University of the West of England, 2025**

A machine learning system that predicts flood risk levels for water bodies across the Somerset and Bristol region, using Environment Agency classification data. The project includes a trained Random Forest model and a live interactive Streamlit web application.

---

## The Problem

Flood risk assessment in the UK relies on historical water body classification data collected by the Environment Agency. The challenge: turning 30,000+ records spanning 13 years into a predictive tool that can classify risk levels in real time and support early warning decisions.

---

## What I Built

- **Exploratory data analysis** on 30,408 records across 106 water bodies (2009–2022)
- **Feature engineering** including geospatial coordinate handling (British National Grid to WGS84), risk level encoding, and one-hot encoding of categorical variables
- **Multiple ML models trained and compared:**

| Model | Accuracy |
|---|---|
| Random Forest (all features) | **97.24%** |
| XGBoost | 96.46% |
| Random Forest (top 15 features) | 92.23% |
| Random Forest (top 10 features) | 85.00% |

- **Interactive Streamlit web app** — enter coordinates and environmental parameters, get an instant Low / Medium / High risk prediction with a live Folium map
- **Early warning system** — automatically flags high-risk predictions with an alert and email notification draft
- **Geospatial heatmaps** using Plotly to visualise risk distribution across the Somerset region

---

## Tech Stack

| Tool | Use |
|---|---|
| Python | Core language |
| Pandas, NumPy | Data manipulation |
| Scikit-Learn | Random Forest, model evaluation |
| XGBoost, CatBoost | Model comparison |
| Matplotlib, Seaborn | Visualisation |
| Plotly | Interactive geospatial maps |
| Folium | Live map in Streamlit app |
| Streamlit | Web application |
| joblib | Model serialisation |
| pyproj | Coordinate transformation (BNG to WGS84) |

---

## Repository Structure

```
flood-risk-prediction/
├── notebooks/
│   ├── flood-risk-analysis.ipynb   # Full EDA, feature engineering, model training
│   └── model-comparison.ipynb      # Model evaluation and ROC curve comparison
├── app/
│   └── app.py                      # Streamlit web application
├── scripts/
│   └── map-overlay.py              # Folium map overlay with flood zones
└── README.md
```

---

## Key Results

- Random Forest model achieved **97.24% accuracy** on held-out test data
- Top predictive features: Confidence score, Easting/Northing coordinates, Certainty rating, and Year
- Interactive app deployed locally — enter any Somerset/Bristol grid reference and receive an instant risk classification with map visualisation

---

## About

**Archippus (Mk) Ajiboye** | MSc Data Science, UWE Bristol (2025)

[LinkedIn](https://linkedin.com/in/archippus-ajiboye-452687152) | [GitHub](https://github.com/Archippus-PF)
