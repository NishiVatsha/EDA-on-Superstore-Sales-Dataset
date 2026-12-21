# EDA on Superstore Sales Dataset

## Project Overview
This project focuses on Exploratory Data Analysis (EDA) of a Superstore sales dataset using Python. The aim is to explore sales and profit patterns, understand category-wise and regional performance, and identify trends through data analysis and visualization.

## Objectives
- Explore and understand the Superstore dataset.
- Perform initial data inspection and preprocessing.
- Analyze sales and profit distributions.
- Compare sales and profit across different product categories.
- Examine order distribution across regions.
- Study the relationship between discounts and profit.
- Analyze correlations between numerical variables.
- Identify monthly sales trends.

## Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Dataset
The project uses the Superstore dataset containing 9,994 records and 21 columns.

The dataset includes information about:
- Orders and shipping dates
- Customer details
- Product categories and sub-categories
- Sales and quantity
- Discounts and profits
- Geographical regions

## Data Preprocessing
The following steps were performed:
- Loaded the dataset using Pandas.
- Inspected the dataset structure, dimensions, and data types.
- Checked for missing values and duplicate records.
- Generated descriptive statistics for numerical and categorical columns.
- Examined unique values in each column.
- Converted Order Date and Ship Date columns into datetime format.
- Exported the processed dataset as `Superstore_Cleaned.csv`.

## Exploratory Data Analysis

The following analyses and visualizations were performed:

1. Sales Distribution – Histogram showing the distribution of sales.
2. Profit Distribution – Histogram showing the distribution of profit.
3. Category-wise Sales – Comparison of total sales across product categories.
4. Profit by Category – Comparison of total profit across categories.
5. Orders by Region – Count plot showing regional order distribution.
6. Sales Outliers – Boxplot to examine sales distribution and outliers.
7. Profit Outliers – Boxplot to examine profit distribution and outliers.
8. Discount vs Profit – Scatter plot exploring the relationship between discount and profit.
9. Correlation Heatmap – Visualization of correlations between numerical variables.
10. Monthly Sales Trend – Line chart showing monthly sales performance.

## Project Structure

```text
Superstore-Sales-Analysis/
│
├── Superstore_Analysis.ipynb
├── Superstore.csv
├── Superstore_Cleaned.csv
└── README.md
```

## Future Improvements
- Create an interactive sales dashboard.
- Perform customer segmentation.
- Explore product-level profitability.
- Apply predictive analytics for sales forecasting.

## Author
**Nishi Vatsha**

B.Tech – Computer Science and Engineering (Specialization in Data Science).

