# Shopping Trends Data Analytics

An exploratory data analysis project on a retail shopping trends dataset, built in Jupyter/Colab using `pandas`, `seaborn`, and `matplotlib`. The notebook studies customer behavior, purchase patterns, seasonal preferences, and also includes a **Random Forest regression model** to predict purchase amount.

## Dataset

- **File used:** `shopping_trends_updated.csv`
- **Shape:** `3900 rows x 18 columns`
- **Domain:** retail / customer shopping behavior

### Main fields

- `Age`, `Gender`
- `Item Purchased`, `Category`
- `Purchase Amount (USD)`
- `Location`, `Size`, `Color`, `Season`
- `Review Rating`
- `Subscription Status`
- `Shipping Type`
- `Discount Applied`, `Promo Code Used`
- `Previous Purchases`
- `Payment Method`
- `Frequency of Purchases`

## Preprocessing

The notebook performs light preprocessing before analysis:

- renames long column names into cleaner snake_case names like `purchase_amt`, `itm_purchased`, `review_rating`, and `purchase_frequency`
- checks for missing values and confirms the dataset is complete
- creates `age_group` buckets from customer age
- converts purchase frequency into a numeric feature (`purchase_frequency_num`) for analysis
- encodes categorical columns for correlation analysis and regression modeling
- scales features before training the regression model

## Analysis Covered

The notebook includes multiple business-focused analyses, such as:

- **Average customer value by category**
- **Discount vs customer retention**
- **Top purchased items by category**
- **Items preferred by gender**
- **Average purchase amount by age group**
- **Effect of discount and promo code on purchase frequency**
- **Effect of subscription status on purchase frequency**
- **Payment method preference by location**
- **Purchase frequency by gender and age group**
- **Average rating by color and season**
- **Top locations, sizes, colors, payment methods, seasons, shipping types, and purchase frequencies**
- **Review rating by category**
- **Feature correlation heatmap**
- **Color vs season purchase heatmap**

## Predictive Modeling

The final section moves beyond EDA and builds a **Random Forest Regressor** to predict `Purchase Amount (USD)`.

### Modeling steps

- drops `Customer ID` and target column from features
- label-encodes categorical variables
- splits data into train/test sets
- standardizes features with `StandardScaler`
- trains a `RandomForestRegressor` with `n_estimators=200`
- evaluates predictions using **RMSE**

### Model visualizations

- **Actual vs Predicted Purchase Amount** scatter plot
- **Feature Importance** bar chart

## Screenshots

### Average Value per Customer by Category

![Average Value per Customer by Category](screenshots/chart_1.png)

### Discount and Customer Retention

![Discount and Customer Retention](screenshots/chart_2.png)

### Actual vs Predicted Purchase Amount

![Actual vs Predicted Purchase Amount](screenshots/chart_17.png)

### Feature Importance for Purchase Amount Prediction

![Feature Importance for Purchase Amount Prediction](screenshots/chart_18.png)

## File Structure

```text
.
├── EDA_IEC (2).ipynb
├── README.md
└── screenshots/
```

## Tools Used

`Python` · `pandas` · `numpy` · `seaborn` · `matplotlib` · `scikit-learn` · `Jupyter Notebook`
