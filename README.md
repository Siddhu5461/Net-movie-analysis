# 🎬 Netflix Movie Data Analysis

This project explores and visualizes movie data from Netflix to uncover insights about movie popularity, genres, and trends over time.

---

## 📊 Project Overview
The goal of this analysis is to perform **data cleaning, transformation, and visualization** on a Netflix movie dataset.  
We aim to understand how different factors — such as **genre**, **release year**, and **ratings** — influence movie popularity.

---

## 📁 Dataset
- **File:** `mymoviedb.csv`
- **Rows:** 9,827  
- **Columns:** 9  
- Key Columns:
  - `Title`
  - `Release_Date`
  - `Popularity`
  - `Vote_Average`
  - `Genre`
  - `Original_Language`

---

## ⚙️ Steps Performed

### 1. Data Cleaning
- Removed duplicate and null entries  
- Converted `Release_Date` to datetime format  
- Dropped irrelevant columns (`Overview`, `Poster_URL`, `Original_Language`)  
- Handled outliers in `Popularity`  

### 2. Feature Engineering
- Created `Year` column from `Release_Date`  
- Categorized `Vote_Average` into four rating levels:
  - **Popular**
  - **Average**
  - **Below_Avg**
  - **Not_Popular**
- Split and exploded the `Genre` column for better visualization.

### 3. Data Visualization
Used **Seaborn** and **Matplotlib** to create:
- Distribution plots of `Popularity` and `Vote_Average`
- Count plots for movie genres
- Trend of movie releases by year
- Correlation analysis between numerical variables

---

## 🧰 Tools & Libraries
- Python 3.x  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Jupyter Notebook

---


