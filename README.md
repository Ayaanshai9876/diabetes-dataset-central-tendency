# Diabetes Dataset – Central Tendency and Dispersion

This project explores **descriptive statistics** using a diabetes dataset with Python, NumPy, and Pandas.

## Overview

The notebook loads the diabetes dataset, examines its structure, selects numerical columns, and calculates measures of central tendency and dispersion.

## Concepts Covered

### 1. Dataset Exploration
- Number of rows and columns
- Column names and data types
- Displaying the first 10 records

### 2. Central Tendency
- Mean
- Median
- Mode

### 3. Measures of Dispersion
- Variance
- Standard deviation
- Interquartile Range (IQR)
- Range

### 4. Outlier Detection
- First quartile (Q1)
- Third quartile (Q3)
- IQR calculation
- Upper and lower outlier boundaries

### 5. Feature-wise Statistical Analysis

Individual statistical calculations for:
- Glucose
- Blood Pressure
- BMI
- Skin Thickness
- Insulin

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib

## Dataset

The notebook uses `diabetes.csv`, which must be available in the expected location.

## Installation

Install the required libraries:

```bash
pip install numpy pandas matplotlib
```

## How to Run

1. Clone this repository.
2. Place `diabetes.csv` in the appropriate location.
3. Open `Central_tendency_(1).ipynb` in Jupyter Notebook or Google Colab.
4. Run the cells sequentially.

**Note:** The notebook currently loads the dataset from `/content/diabetes.csv`. Update the file path if running locally.

## Project Structure

```text
diabetes-dataset-central-tendency/
│
├── Central_tendency_(1).ipynb
├── diabetes.csv
└── README.md
```

## Learning Objective

To understand central tendency, measures of dispersion, and basic outlier detection through statistical analysis of a real-world dataset.
