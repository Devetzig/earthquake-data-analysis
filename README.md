# Earthquake Data Analysis

Exploratory analysis of global earthquake data using Python, Pandas, and Machine Learning.  
This project investigates earthquake statistics, visualizations, and applies machine learning for magnitude prediction and risk classification.

---

## Features

- **Statistical Analysis**
  - Magnitude and significance statistics
  - Coefficient of Variation (CV)
  - Percentiles (top 5% strongest earthquakes)
  - Seismic energy estimation per region
- **Scaling and Normalization**
  - Min-Max scaling
  - Z-score standardization
- **Visualizations**
  - Histogram of magnitudes
  - Scatter plot: magnitude vs significance
  - Bar charts: earthquakes per region
  - Interactive world map of earthquake locations
- **Machine Learning**
  - Regression: predict earthquake magnitude
  - Classification: categorize earthquakes into risk levels (low / medium / high)
  - ML visualizations: regression plot, confusion matrix, precision per class

---

## Dataset

Data is sourced from the [USGS Earthquake Hazards Program](https://earthquake.usgs.gov/earthquakes/feed/) (last 4 weeks).

---

## Tools / Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Folium
- scikit-learn

---

## How to Run

1. Open the notebook `earthquake_analysis.ipynb` in [Google Colab](https://colab.research.google.com/).  
2. Run all cells in order.  
3. **Important:** For the interactive Folium world map, Colab will ask to **“Trust”** the notebook. Click **Trust Notebook** at the top banner to enable the map.

---

## Visualizations

### Histogram of Magnitudes
<img width="563" height="360" alt="histogram png" src="https://github.com/user-attachments/assets/dffca713-6ed9-4805-84a3-19286cfc1c48" />

### Scatter Plot: Magnitude vs Significance
<img width="558" height="359" alt="scatter png" src="https://github.com/user-attachments/assets/d2d37a10-6be9-497d-bfc8-d5df280c139a" />

### Bar Chart: Earthquakes per Region and per Class
<img width="448" height="336" alt="bar_chart_region png" src="https://github.com/user-attachments/assets/fbb6f6bd-3298-42b7-8c92-f81a9c3a7910" />
<img width="476" height="286" alt="bar_chart_class png" src="https://github.com/user-attachments/assets/d38857b3-d51f-461f-86dc-eb5e47602074" />

### Regression: Predicted vs Actual Magnitude
<img width="531" height="420" alt="regression png" src="https://github.com/user-attachments/assets/229db9cb-f8e1-4c2f-84a5-6a6ed416e328" />

### Classification: Confusion Matrix
<img width="494" height="349" alt="confusion_matrix png" src="https://github.com/user-attachments/assets/a8f90c9a-c8e8-458d-8e7e-9ae08c440444" />

### World Map of Earthquakes
<img width="891" height="490" alt="world_map png" src="https://github.com/user-attachments/assets/aec5444f-2862-4c9c-aa23-25d74054f61c" />



---


## Notes

- This project is for portfolio purposes, made during a Machine Learning course I took from the University of Crete.  
- The notebook is **interactive** when opened in Colab.
