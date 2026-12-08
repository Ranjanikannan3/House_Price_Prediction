# House Price Prediction

A beginner-friendly Machine Learning project that estimates house prices from location and property characteristics.

## Project Overview

When a buyer sees a house, they may not know what price to expect for a particular location and square footage. This project uses historical-style property features to estimate a price in Indian Rupees (₹).

**Dataset disclaimer:** The included CSV is a synthetic demonstration dataset generated for learning and reproducible execution. It is not actual property transaction or listing data. The model's output is not a current market valuation.

## Features Used

| Feature | Meaning |
|---|---|
| `location` | City/location category |
| `square_feet` | Property built-up area |
| `bedrooms` | Number of bedrooms |
| `bathrooms` | Number of bathrooms |
| `property_age_years` | Approximate age of property |
| `parking_spaces` | Number of parking spaces |
| `price_inr` | Target house price in Indian Rupees |

## Algorithm Used: Linear Regression

Linear Regression is a supervised regression algorithm that learns how input features relate to a continuous value. Here, the continuous target is `price_inr`.

The model learns a relationship between house price and the available property features. Location is categorical, so it is converted using **One-Hot Encoding**. Numerical features are imputed when missing and scaled in a preprocessing pipeline.

### How location is handled

A location such as Chennai, Coimbatore, or Madurai is not treated as a numerical ranking. One-Hot Encoding creates separate indicator columns for the location categories. The model can learn different average price patterns associated with each location from the training data.

For the same square footage and property details, changing the location can change the predicted price. The size, bedrooms, bathrooms, property age, and parking also influence the estimate.

The model only learns from locations and patterns represented in the training data. An unseen location may be encoded without error, but its prediction can be unreliable because the model has not learned that market.

## Trade-offs: Linear Regression

### Pros
- Easy to understand and explain.
- Fast to train and predict.
- Provides a useful baseline.
- Can show a simple relationship between features and price.

### Cons
- Assumes a relatively simple relationship between inputs and price.
- May not capture complex location and feature interactions.
- Can be affected by outliers.
- May underfit real housing markets, where price patterns can be nonlinear.

## Alternative Algorithm: Random Forest Regressor

Random Forest trains multiple decision trees and combines their predictions.

### Pros
- Can learn nonlinear patterns.
- Can capture interactions between location and property features.
- Often useful for structured/tabular data.

### Cons
- Less interpretable than Linear Regression.
- Can require more computation.
- May need tuning and careful validation.

### How output may change

Linear Regression generally changes its prediction smoothly as a numerical feature changes. Random Forest can learn different price patterns for different ranges and combinations of features. For example, the effect of adding 100 square feet may vary by location or property type.

The alternative model may produce a different price estimate and different errors. It should be selected only after evaluating both models on the same held-out test data.

## Model Evaluation

This is a **regression** problem, so classification accuracy is not the correct metric.

| Metric | Meaning | Result on included synthetic data |
|---|---|---:|
| MAE | Average absolute prediction error | ₹855,630 |
| RMSE | Penalizes larger errors more heavily | ₹1,101,331 |
| R² | Variation explained by model (higher is generally better) | 0.916 |

These are reproducible demonstration results on the included synthetic dataset and must not be presented as real-market performance.

## Business KPIs

Potential KPIs for a real deployment:

- Mean Absolute Error (MAE) in rupees.
- Percentage of predictions within an acceptable price band (for example, ±10%).
- Average prediction error by location.
- Average price per square foot by location.
- Number of properties evaluated.
- Prediction error by property-size segment.

A real estate team could use error-by-location analysis to find areas where the model needs more recent or more representative data. If a location consistently has large errors, collect better neighborhood-level data and retrain.

## Example Use Case

A buyer enters:
- Location: Madurai
- Area: 1,200 sq. ft.
- Bedrooms: 2
- Bathrooms: 2
- Property age: 5 years
- Parking: 1 space

The notebook returns an estimated price in ₹. The same property details can be compared across supported locations to demonstrate how location affects the prediction.

**The estimate is not a guaranteed selling price or professional valuation.** Actual prices depend on neighborhood, amenities, building condition, legal status, market timing, and other factors not included in this sample dataset.

## Key Next Steps

1. Replace synthetic data with verified and recent housing data.
2. Add neighborhood, property type, amenities, and condition features where available.
3. Compare Linear Regression with Random Forest Regressor.
4. Evaluate MAE, RMSE, and R² on a separate test set.
5. Analyze error by location and square-footage range.
6. Add a prediction interface and clearly communicate uncertainty.
7. Refresh the dataset periodically to reflect market changes.

## Project Structure

```text
House_Price_Prediction/
├── data/
│   └── house_prices_sample.csv
├── House_Price_Prediction.ipynb
├── README.md
└── requirements.txt
```

## Run the Project

```bash
pip install -r requirements.txt
```

Open `House_Price_Prediction.ipynb` in Jupyter Notebook or Google Colab and run the cells from top to bottom.

## Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook
