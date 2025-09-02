# Exploratory-Data-Analysis-Pandas
This repository contains an Exploratory Data Analysis (EDA) performed on a global population dataset using Python, Pandas, and Seaborn.


## Overview

The analysis delves into a comprehensive dataset (`world_population.csv`) containing various population metrics for countries worldwide from 1970 to 2022. The goal was to clean, explore, and visualize the data to uncover interesting patterns and relationships.

## Steps Performed

The Jupyter Notebook (`Python EDA.ipynb`) follows a structured EDA process:

1.  **First Look at Data:** Loaded and displayed the initial rows of the dataset to understand its structure.
2.  **Data Information:** Used `df.info()` to get a concise summary of the dataframe, including data types and non-null counts.
3.  **Descriptive Statistics:** Generated descriptive statistics (mean, std, min, max, etc.) using `df.describe()`.
4.  **Handling Missing Values:** Identified and counted all null values in each column with `df.isnull().sum()`.
5.  **Unique Value Analysis:** Counted unique values for each column to understand categorical data distribution.
6.  **Data Sorting:** Sorted the data based on specific columns (e.g., 2022 Population) to identify top/bottom entries.
7.  **Correlation Analysis:** Calculated the correlation matrix between numerical columns to find relationships.
8.  **Data Visualization:**
    *   Created a heatmap using Seaborn to visually represent the correlation matrix.
    *   Grouped data by specific categories (e.g., Continent) to analyze aggregates.
    *   Visualized the grouped data using plots like bar charts.
    *   Used boxplots to identify potential outliers in the numerical data.

## Dataset

The dataset used is `world_population.csv`. It includes columns such as:
*   `Rank`, `CCA3`, `Country`, `Capital`, `Continent`
*   Population data for years `1970`, `1980`, `1990`, `2000`, `2010`, `2015`, `2020`, `2022`
*   `Area (km²)`, `Density (per km²)`, `Growth Rate`, `World Population Percentage`

