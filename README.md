# Hotel Booking Demand Prediction

This project analyzes and predicts hotel booking demand using machine learning techniques.  
The goal is to clean, preprocess, and model the dataset to understand booking behavior and improve business insights.

## Dataset
The dataset contains hotel booking information such as:
- Hotel type
- Booking dates
- Number of adults, children, and babies
- Meal plan
- Market segment
- Country of origin
- Reservation status (dropped to avoid data leakage)

## Data Preprocessing
Steps performed in preprocessing include:
1. Handling missing values.
2. Creating new features (e.g., `is_family` to indicate family bookings).
3. Encoding categorical variables:
   - **One-Hot Encoding** for low-cardinality features (e.g., meal, market segment).
   - **Frequency Encoding / Grouping infrequent categories** for high-cardinality features (e.g., country).
4. Removing data leakage columns (`reservation_status`, `reservation_status_date`).

## Modeling
- The dataset is split into **train (80%)** and **test (20%)** using `train_test_split`.
- Various models can be tested, such as Logistic Regression, Decision Trees, Random Forests, or Gradient Boosting.

## Installation & Requirements
To run this project, install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

## How to Run
1. Open the Jupyter Notebook `GTC_PROJECT1.ipynb`.
2. Run the cells step by step to preprocess the data, train the model, and evaluate performance.
3. Adjust hyperparameters or models as needed.

## Author
**Ziad Omran**
