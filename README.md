# Predicting Used Car Prices Using Machine Learning

**Author:** Ammar Majeed  
**Course:** CS 439 – Introduction to Data Science  
**Institution:** Rutgers University  
**Semester:** Fall 2026

## Project Overview

This project investigates how accurately machine learning models can predict used vehicle listing prices based on vehicle characteristics and which factors contribute the most to these predictions.

Using a large dataset of used vehicle listings from Craigslist, this project compares Linear Regression and Random Forest Regression against a median-price baseline. The project includes data cleaning, exploratory data analysis, feature engineering, predictive modeling, model evaluation, feature importance analysis, and prediction error analysis.

## Research Question

How accurately can machine learning models predict used car prices using vehicle characteristics, and which factors contribute the most to these predictions?

## Dataset

The dataset consists of used vehicle listings collected from Craigslist.

- Initial observations: 295,451
- Observations after cleaning: 267,388
- Selected input variables during data preparation: 12
- Final model predictors: 6
- Target variable: Vehicle listing price

The dataset was cleaned by removing observations with invalid or missing required numerical values, filtering unrealistic prices and mileage readings, and replacing missing categorical values with an "unknown" category.

### Data Access

The dataset is not included directly in this repository due to its size.

Download the dataset from the following source:

(https://drive.google.com/file/d/13xmpG-iQeQqq-fDDaraYEDOmQy55SXlN/view?usp=drive_link) 

Extract the dataset if necessary and place `vehicles.csv` in the root directory of the repository, alongside `Final_Project.ipynb`.

## Features

The following six features were used to predict vehicle listing prices:

| Feature | Description |
|---|---|
| vehicle_age | Age of the vehicle relative to 2026 |
| odometer | Vehicle mileage |
| manufacturer | Vehicle manufacturer |
| condition | Reported vehicle condition |
| fuel | Vehicle fuel type |
| transmission | Vehicle transmission type |

Categorical variables were transformed using one-hot encoding.

## Methodology

The project was completed through the following stages:

1. Data inspection and cleaning
2. Exploratory data analysis and visualization
3. Feature engineering and categorical encoding
4. VIN-based grouping to reduce data leakage
5. Grouped training and testing split
6. Baseline and machine learning model implementation
7. Model performance evaluation
8. Permutation feature importance analysis
9. Prediction error analysis across vehicle price ranges

The dataset was divided into approximately 80% training data and 20% testing data using GroupShuffleSplit. Listings with the same valid-format VIN were assigned to the same group to prevent identified vehicles from appearing in both datasets.

- Training observations: 213,787
- Testing observations: 53,601
- Overlapping groups: 0

## Machine Learning Models

Three predictive models were evaluated:

- Median Baseline
- Linear Regression
- Random Forest Regression

The Random Forest model used the following configuration:

- Number of trees: 100
- Maximum tree depth: 15
- Minimum samples per leaf: 5
- Random state: 42

## Results

Model performance was evaluated using Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), and R-squared (R²).

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Median Baseline | $10,014.27 | $15,080.90 | -0.0752 |
| Linear Regression | $6,953.31 | $10,029.01 | 0.5245 |
| Random Forest | $5,289.51 | $8,108.24 | 0.6892 |

Random Forest achieved the strongest overall performance, reducing mean absolute prediction error by approximately 23.93% compared to Linear Regression and explaining approximately 68.92% of the variation in vehicle listing prices on the testing dataset.

### Feature Importance

Permutation importance identified the following predictors in descending order of importance:

1. Vehicle age
2. Odometer
3. Fuel type
4. Manufacturer
5. Condition
6. Transmission

Vehicle age and mileage were the strongest predictors of vehicle listing prices.

### Key Findings

- Random Forest outperformed Linear Regression across all three overall evaluation metrics.
- Vehicle age and mileage were the most important predictors.
- Fuel type demonstrated greater predictive importance than manufacturer.
- Linear Regression performed slightly better in certain middle price ranges.
- Both models experienced their largest absolute prediction errors for vehicles priced above $50,000.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Installation and Reproduction

Python 3.13 was used for this project.

1. Clone or download this repository.
2. Open a terminal in the repository directory.
3. Install the required dependencies:

```bash
python -m pip install -r requirements.txt
```

4. Download the dataset and place `vehicles.csv` in the repository's root directory.
5. Launch Jupyter Notebook:

```bash
jupyter notebook
```

6. Open `Final_Project.ipynb`.
7. Restart the notebook kernel and run all cells in order.

The notebook can also be executed using the Jupyter extension in Visual Studio Code.

The notebook reproduces the data cleaning process, exploratory visualizations, model training, evaluation metrics, feature importance analysis, and prediction error analysis. Random Forest training and permutation importance may take several minutes depending on available hardware.

## Limitations

The dataset contains advertised listing prices rather than verified transaction prices. Additionally, missing vehicle information, potentially inaccurate listings, and the exclusion of detailed vehicle characteristics may limit prediction accuracy.

Although VIN-based grouping reduces the risk of data leakage, repeated vehicles without valid-format VINs may remain unidentified.

Future improvements could include incorporating additional vehicle characteristics, performing hyperparameter optimization, and using grouped cross-validation.

## Conclusion

This project demonstrates that machine learning can be used to estimate used vehicle listing prices using a relatively small set of vehicle characteristics. Random Forest provided the strongest overall predictive performance, while vehicle age and mileage were identified as the most important predictors.

However, the remaining prediction errors suggest that the model should be used as a supplementary pricing tool rather than a definitive vehicle valuation system.
