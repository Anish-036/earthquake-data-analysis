# Earthquake Data Analysis

## Project Overview

This project performs Exploratory Data Analysis (EDA) on global earthquake data obtained from the USGS earthquake database. The objective is to understand patterns in earthquake magnitude, depth, location, and seismic activity using Python data science tools.

## Dataset

Data Source: USGS Earthquake Dataset

The dataset contains information such as:

* Magnitude
* Depth
* Latitude
* Longitude
* Location
* Time of occurrence

## Tools and Libraries

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn

## Analysis Performed

The following analysis steps were performed:

1. Data loading and inspection
2. Handling missing values
3. Data cleaning
4. Feature engineering
5. Magnitude distribution analysis
6. Depth analysis
7. Correlation heatmap
8. Geographic earthquake visualization
9. Time-series earthquake frequency analysis

## Machine Learning

This project includes the following machine learning tasks:

- Regression: Predicting earthquake magnitude
- Classification: Categorizing earthquake severity
- Clustering: Identifying seismic zones using K-Means
- Time-based Modeling: Analyzing earthquake frequency trends

## Visualizations

Some key visualizations included in this project:

* Magnitude distribution histogram
* Earthquake geographic map
* Depth vs magnitude scatter plot
* Correlation heatmap

## Project Structure

```
earthquake-data-analysis
│
├── notebooks
│   └── eda.ipynb
│   ├── 01_regression.ipynb
│   ├── 02_classification.ipynb
│   ├── 03_clustering.ipynb
│   └── 04_frequency.ipynb
│
├── src
│   └── analysis scripts
│
├── requirements.txt
└── README.md
```

## How to Run the Project

1. Clone the repository

```
git clone https://github.com/Anish-036/earthquake-data-analysis.git
```

2. Install dependencies

```
pip install -r requirements.txt
```

3. Run the notebook

Open the notebook in Jupyter and execute the cells.

## Future Improvements

* Interactive earthquake maps
* Advanced clustering algorithms
* Real-time earthquake data analysis
