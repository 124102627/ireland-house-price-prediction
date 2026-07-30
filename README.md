# Ireland House Price Prediction

This project is a Python-based machine learning notebook that analyzes Irish house-price data and builds a classification model to predict whether a property is likely to be bought.

## Project Overview
The notebook performs:
- Data loading and inspection.
- Missing value analysis.
- Column renaming for easier use.
- Outlier detection and capping using the IQR method.
- Feature engineering, including converting the `size` column into numeric form.
- Random Forest classification to predict buyer intent.
- Model evaluation using accuracy, confusion matrix, and classification report.

## Dataset
The dataset used is `Ireland-House-Price-Final.csv`.

Key columns include:
- `location`
- `size`
- `total_sqft`
- `bath`
- `balcony`
- `buying or not buying`
- `BER`
- `Renovation needed`
- `price-per-sqft-$`

## Methodology
1. Imported the dataset with pandas.
2. Checked missing values and data types.
3. Renamed columns for easier coding.
4. Converted the `size` column into a numeric feature.
5. Capped extreme values using the IQR method.
6. Encoded the target column (`Yes` = 1, `No` = 0).
7. Split the dataset into training and testing sets.
8. Trained a Random Forest Classifier.
9. Evaluated performance using standard classification metrics.

## Model Performance
The current model achieved:
- Accuracy: 0.5833
- The model performs better on class `0` than class `1`.

## Tools Used
- Python
- pandas
- NumPy
- seaborn
- matplotlib
- scikit-learn

## Notes
This project is an exploratory machine learning workflow and can be improved further by:
- Using more informative features.
- Encoding categorical variables such as `location`, `BER`, and `Renovation needed`.
- Trying different models and tuning hyperparameters.

## Files
- `Predictive-2.ipynb` — main notebook
- `Ireland-House-Price-Final.csv` — dataset
