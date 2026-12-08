# 🌾 Smart Crop Recommendation System

A machine learning app that recommends the best crop to grow based on soil and climate conditions (N, P, K, temperature, humidity, pH, rainfall).

## Features
- Crop prediction with confidence scores (Random Forest, ~99% accuracy)
- SHAP explainability: why a crop was recommended
- What-if simulation for temperature, rainfall and humidity
- Professor Mode: dataset analysis, correlation heatmap, PCA, K-Means clustering, elbow method, feature importance, error analysis
- Ideal growing conditions for each crop

## Tech Stack
Python, Streamlit, scikit-learn, SHAP, pandas, NumPy, matplotlib, seaborn

## Run Locally
    pip install -r requirements.txt
    streamlit run app.py

To retrain the model:

    python train.py

