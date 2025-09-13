# F1 Race Predictor

Predicts the probability of winning for drivers in Formula 1 races using historical data.

## Features
- Predicts win probability for each driver using a Random Forest Classifier
- Considers grid position, driver points, and constructor points
- Displays top 3 predicted winners
- Visualizes probabilities with a bar chart

## Datasets
- drivers.csv, constructors.csv, results.csv
- driver_standings.csv, constructor_standings.csv, constructor_results.csv
- You can download them from Kaggle: [Formula 1 Dataset](https://www.kaggle.com/rohanrao/formula-1-world-championship-1950-2020)

## How to Run
1. Open the notebook `F1_Race_Predictor.ipynb` in Google Colab.
2. Upload the datasets.
3. Run all cells to train the model and predict race outcomes.

## Output
- Table of predicted win probabilities for all drivers
- Top 3 predicted winners
- Bar chart visualization of probabilities

## Notes
- The model uses historical data; probabilities are predictive, not guaranteed.
- Only drivers present in the datasets will be considered.
