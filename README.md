# ⭐ Stellar Data Analysis & Visualization

## 📌 Project Overview

This project focuses on the exploration, cleaning, analysis, and visualization of real-world stellar data containing information about approximately **5,000 stars**.

The objective is to understand the relationships between different stellar properties, examine the distribution of various star types and colors, and visualize stellar characteristics through statistical plots and the Hertzsprung–Russell (HR) diagram.

The project uses Python's data analysis and visualization libraries to extract meaningful insights from astronomical data.

## 📂 Dataset

The dataset contains observational data for approximately 5,000 stars, including properties such as:

- Star Type
- Star Color
- Spectral Class
- Temperature
- Luminosity
- Radius
- Absolute Magnitude

### Data Cleaning

Before performing the analysis, the dataset was cleaned by:

- Identifying records containing errors.
- Removing stars with missing or incomplete information.
- Filtering out invalid entries to improve data quality.
- Preparing the cleaned dataset for visualization and analysis.

## 📊 Exploratory Data Analysis & Visualizations

The following visualizations were created to explore the stellar dataset.

### 1. Bar Graphs

Two bar graphs were generated to understand the distribution of categorical variables:

- **Star Type vs Number of Stars:** Shows the number of stars belonging to each star type.
- **Star Color vs Number of Stars:** Shows the distribution of stars across different colors.

### 2. Box Plots

Four box plots were created to examine the distribution of numerical stellar properties across different star types.

1. Star Type vs Temperature
2. Star Type vs Luminosity
3. Star Type vs Radius
4. Star Type vs Absolute Magnitude

These plots help identify the median, spread, variability, and potential outliers within each star category.

### 3. Line Plots

Four line plots were generated to study how the average stellar properties vary across different star types.

1. Star Type vs Average Temperature
2. Star Type vs Average Luminosity
3. Star Type vs Average Radius
4. Star Type vs Average Absolute Magnitude

The star types were arranged in a meaningful order to make comparisons easier.

### 4. Pair Plots

A comprehensive pair plot was generated using Seaborn's `sns.pairplot()` function.

- Examines every possible pairwise combination of numerical stellar properties.
- Uses **Spectral Class** as the hue parameter.
- Helps visualize correlations, clusters, and relationships between stellar properties.

### 5. Hertzsprung–Russell (HR) Diagram

The HR diagram was generated to investigate the relationship between stellar temperature and absolute magnitude.

Plot configuration:

- **X-axis:** Temperature (K), reversed.
- **Y-axis:** Absolute Magnitude, inverted.
- **Color coding:** Star Type.

The diagram helps visualize the distribution of different star types and their positions in the stellar classification landscape.

## 🛠️ Technologies & Libraries Used

- Python
- Pandas – Data manipulation and cleaning
- NumPy – Numerical operations
- Matplotlib – Data visualization
- Seaborn – Statistical visualization

## 🎯 Project Objectives

- Work with real-world astronomical observational data.
- Perform data cleaning and preprocessing.
- Explore categorical and numerical stellar properties.
- Understand relationships between stellar characteristics.
- Apply statistical visualization techniques.
- Generate and interpret an HR diagram.

## 📈 Conclusion

This project demonstrates how data analysis and visualization can be applied to astronomical datasets to explore the properties of stars.

Through categorical analysis, statistical plots, pairwise comparisons, and the HR diagram, the project provides a visual understanding of stellar distributions and the relationships between their physical properties.

## 🖊️ Author

Mohammed Eshan Arafat

**Project Status:** Completed ✅
