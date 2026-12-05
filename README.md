
# Sales Prediction Using Simple Linear Regression

## Project Overview

This project focuses on analyzing sales data and preparing it for sales prediction using Simple Linear Regression.

The project uses the Sample Superstore dataset to understand the relationship between product quantity and sales. Python libraries are used for data loading, data exploration, preprocessing, and splitting the dataset into training and testing sets.

The main objective is to study how the quantity of products ordered influences the sales amount.

## Objectives

- Load and understand the Superstore sales dataset.
- Perform data exploration and analysis.
- Identify independent and dependent variables.
- Check for missing values.
- Prepare data for machine learning.
- Split the dataset into training and testing sets.
- Explore the relationship between quantity and sales.

## Dataset Description

The project uses the Sample Superstore dataset.

**Dataset Name:** Sample - Superstore.csv

**Dataset Information:**
- Total Records: 9,994
- Total Columns: 21
- File Format: CSV

The dataset contains information about orders, customers, products, sales, quantity, discounts, and profits.

### Important Dataset Columns

| Column | Description |
|---|---|
| Order ID | Unique order identifier |
| Order Date | Date of the order |
| Customer Name | Name of the customer |
| Segment | Customer segment |
| Country | Country of the order |
| City | City of the order |
| Region | Sales region |
| Category | Product category |
| Sub-Category | Product sub-category |
| Sales | Sales amount |
| Quantity | Number of products ordered |
| Discount | Discount applied |
| Profit | Profit earned |

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn

## Machine Learning Approach

This project is based on Simple Linear Regression.

The variables used are:

- **Independent Variable (X):** Quantity
- **Dependent Variable (Y):** Sales

The dataset is divided into two parts:

- Training Data: 80%
- Testing Data: 20%

The `train_test_split()` function from Scikit-learn is used to split the dataset.

## Project Workflow

1. Import the required Python libraries.
2. Load the Sample Superstore dataset.
3. Explore the dataset using Pandas.
4. Check dataset dimensions and data types.
5. Perform descriptive statistical analysis.
6. Check for missing values.
7. Select Quantity as the independent variable.
8. Select Sales as the dependent variable.
9. Split the dataset into training and testing data.

## Installation

Install the required libraries using pip:

```bash
pip install pandas numpy scikit-learn
```

## How to Run the Project

1. Clone this repository:

```bash
git clone https://github.com/nandhinisri1706/Sales-prediction-using-simple-linear-regression-.git
```

2. Navigate to the project directory:

```bash
cd Sales-prediction-using-simple-linear-regression-
```

3. Install the required libraries:

```bash
pip install pandas numpy scikit-learn
```

4. Open Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `SLR.ipynb`.

6. Make sure the dataset file `Sample - Superstore.csv` is available in the same directory.

7. Run the notebook cells sequentially.

## Project Structure

```text
Sales-prediction-using-simple-linear-regression-/
│
├── SLR.ipynb
├── Sample - Superstore.csv
└── README.md
```

## Expected Learning Outcomes

- Understanding sales datasets.
- Learning data exploration using Pandas.
- Understanding independent and dependent variables.
- Learning basic machine learning concepts.
- Understanding training and testing data.
- Learning the fundamentals of Simple Linear Regression.

## Future Improvements

- Train a Simple Linear Regression model.
- Predict sales using the trained model.
- Visualize actual and predicted sales.
- Evaluate model performance using R-squared and Mean Squared Error.
- Improve prediction accuracy through further analysis.

## Author

**Nandhini Sri**

GitHub: https://github.com/nandhinisri1706

## License

This project is created for educational and learning purposes.
