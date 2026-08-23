# Day 7 — Exploratory Data Analysis

## Superstore Sales Dataset

This project is part of my **60 Days Data Science Challenge**.

Day 7 focuses on Exploratory Data Analysis (EDA), where the goal is to understand the dataset, identify patterns and outliers, and extract meaningful insights before moving toward modeling.

## Objectives

* Understand the structure of the dataset
* Analyze data distributions
* Identify patterns
* Detect potential outliers
* Extract meaningful insights
* Review the learning and challenges from Sprint 1

## Dataset

The analysis uses the **Superstore Sales Dataset** containing:

* 9,994 records
* 21 columns
* Sales information
* Customer information
* Product information
* Category and sub-category information
* Regional information
* Profit and discount information

## EDA Performed

### 1. Data Understanding

* Dataset shape
* Dataset structure
* Numerical statistics
* Missing-value analysis

### 2. Distribution Analysis

Analyzed the distributions of:

* Sales
* Profit
* Quantity
* Discount

### 3. Outlier Detection

Used boxplots to identify potential outliers in:

* Sales
* Profit

### 4. Pattern Analysis

Compared total Sales and Profit across the major product categories:

* Furniture
* Office Supplies
* Technology

## Key Insights

1. The dataset contains **9,994 records and 21 columns**.
2. Sales values are highly right-skewed, with most transactions concentrated at lower values.
3. Profit values are concentrated around lower values, with extreme positive and negative observations.
4. Technology generates the highest total sales and profit among the three major categories.
5. Furniture has relatively high sales but considerably lower profit compared with Technology and Office Supplies.

## Sprint 1 Review

### What I Learned

I learned how to perform basic Exploratory Data Analysis using Python and how visualization can help reveal patterns that are difficult to identify from raw data.

I also learned how to identify potential outliers and compare business metrics such as sales and profit.

### Challenges Faced

The main challenges were setting up the Python environment, understanding distributions and interpreting outliers correctly.

After resolving the environment issue, I successfully created the required visualizations and extracted meaningful insights from the dataset.

## Tools Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook
* VS Code

## Project Structure

```text
day7/
│
├── EDA.ipynb
├── Sample - Superstore.csv
└── README.md
```

## Conclusion

This EDA helped build a better understanding of the Superstore dataset before moving toward more advanced data analysis and machine learning tasks.

**Day 7 completed as part of the 60 Days Data Science Challenge.**
