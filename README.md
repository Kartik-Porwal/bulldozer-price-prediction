# Bulldozer Price Prediction

This project is a beginner machine learning regression project where I used the Kaggle Bluebook for Bulldozers dataset to predict the sale price of bulldozers.

The project is built in a Jupyter Notebook and covers the full basic ML workflow:

- data loading
- exploratory data analysis
- data preprocessing
- time-based validation split
- model training
- hyperparameter tuning
- model evaluation
- test prediction generation
- feature importance interpretation

## Project Files

- `end-to-end-bulldozer-price-regression.ipynb` - main notebook containing the complete workflow
- `Train.csv`, `Valid.csv`, `ValidSolution.csv`, `Test.csv`, `TrainAndValid.csv` - dataset files used in the project
- `predictions_on_test.csv` - generated prediction file for Kaggle submission

## Dataset Summary

- Main training + validation rows: `412,698`
- Validation rows: `11,573`
- Test rows: `12,457`
- Target column: `SalePrice`
- Problem type: `Regression`
- Data type: time-dependent tabular data

## Libraries Used

- Python
- NumPy
- pandas
- matplotlib
- scikit-learn
- Jupyter Notebook

## Workflow

The notebook follows these steps:

1. Load and inspect the dataset
2. Perform exploratory data analysis using plots and summary checks
3. Parse `saledate` and sort the data in chronological order
4. Create date-based features from `saledate`
5. Handle missing values
6. Encode categorical features into numeric format
7. Split the data into train and validation sets using time order
8. Train Random Forest regression models
9. Tune hyperparameters using `RandomizedSearchCV`
10. Evaluate the final model using regression metrics
11. Generate predictions for the Kaggle test set
12. Interpret feature importance

## Time Series Split

This project uses a time-based split because the data contains sale dates and future data should not be used to predict the past.

- `Train.csv` contains historical training data up to the end of 2011
- `Valid.csv` contains validation data from January 1, 2012 to April 30, 2012
- `Test.csv` contains future unseen data from May 1, 2012 onward

## Data Preprocessing

The preprocessing steps used in this project include:

- parsing `saledate` as datetime
- sorting the data by date
- creating new features:
  - `saleYear`
  - `saleMonth`
  - `saleDay`
  - `saleDayofweek`
  - `saleDayofyear`
- filling missing numerical values
- preparing categorical columns for model training

## Encoding and Pipelining

This dataset contains many categorical columns, so relatively heavy encoding is needed before model training.

In the notebook:

- categorical values are converted into numeric form
- `OrdinalEncoder` is used to transform categorical features consistently across train, validation, and test data

At the moment, preprocessing is done manually in notebook cells. A proper scikit-learn pipeline can be created later to make the project more reusable and cleaner.

## Models Used

The following main modeling steps were used:

- Random Forest Regressor
- Random Forest Regressor with sampled training for faster experiments
- Random Forest Regressor with tuned parameters

## Baseline Model Scores

Initial validation scores from the notebook:

| Model | Validation RMSLE | Validation MAE | Validation R^2 |
|---|---:|---:|---:|
| Random Forest Regressor | 0.25752 | 6155.73 | 0.87125 |
| Random Forest Regressor (`max_samples=10000`) | 0.29572 | 7189.62 | 0.82978 |

## Hyperparameter Tuning

### Random Forest with RandomizedSearchCV

Parameters explored include:

- `n_estimators`
- `max_depth`
- `min_samples_split`
- `min_samples_leaf`
- `max_features`
- `max_samples`

Best parameters found in the notebook:

- `n_estimators = 10`
- `min_samples_split = 4`
- `min_samples_leaf = 17`
- `max_samples = 10000`
- `max_features = 0.5`
- `max_depth = None`

Validation score after randomized search:

- `Validation RMSLE: 0.32780`
- `Validation MAE: 8182.17`
- `Validation R^2: 0.77413`

### Final Tuned Random Forest Model

Final model parameters used:

- `n_estimators = 40`
- `min_samples_split = 14`
- `min_samples_leaf = 1`
- `max_features = 0.5`
- `max_samples = None`
- `random_state = 42`
- `n_jobs = -1`

Final tuned validation score:

- `Validation RMSLE: 0.24748`
- `Validation MAE: 6001.72`
- `Validation R^2: 0.87921`

## Final Evaluation of Best Model

The best-performing model in this notebook is the tuned `RandomForestRegressor`.

Final validation metrics:

- `Training MAE: 2945.44`
- `Validation MAE: 6001.72`
- `Training RMSLE: 0.14447`
- `Validation RMSLE: 0.24748`
- `Training R^2: 0.95910`
- `Validation R^2: 0.87921`

## Why Test Metrics Are Not Calculated

This project is based on a Kaggle competition, and the `Test.csv` file does not contain the actual `SalePrice` values.

Because of that:

- test labels are not available
- test metrics cannot be calculated locally
- the model is evaluated on the validation set instead
- final test performance is only known after submitting predictions to Kaggle

## Output File

The notebook generates a prediction file in Kaggle submission format:

- `SalesID`
- `SalePrice`

Generated file:

- `predictions_on_test.csv`

## What I Learned From This Project

This project shows that I learned how to:

- work with a real Kaggle regression dataset using pandas
- perform exploratory data analysis before training models
- handle time-dependent data correctly using chronological splitting
- create date-based features from a datetime column
- preprocess tabular data with missing values and many categorical features
- encode categorical variables for machine learning models
- train tree-based regression models using scikit-learn
- compare baseline model performance
- tune hyperparameters using `RandomizedSearchCV`
- evaluate regression models using RMSLE, MAE, and R^2
- generate predictions for hidden competition test data
- build a complete end-to-end beginner ML notebook workflow

## How to Run

1. Open Jupyter Notebook in this project folder
2. Open `end-to-end-bulldozer-price-regression.ipynb`
3. Run the cells from top to bottom
