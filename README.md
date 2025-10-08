# 📱 Google Play Store Data Analysis

## 📘 Overview
The **Google Play Store Data Analysis** project explores mobile app data to uncover insights about app ratings, categories, installs, and user engagement.  
This analysis helps developers and business stakeholders understand trends that influence app success on the Google Play Store.

## 🎯 Objective
To analyze Google Play Store data and gain insights into app popularity, user ratings, and pricing strategies.  
The project focuses on identifying what factors influence app success.


## 🚀 Key Features
- 📊 Analyze app distribution across categories.  
- ⭐ Identify patterns in ratings, installs, and reviews.  
- 💰 Compare free vs. paid app performance.  
- ⏱️ Discover trends in app updates and version history.  
- 🧠 Derive insights to help developers improve app performance.


## 📂 Dataset Description
The dataset includes key information about apps listed on the Google Play Store, such as:

| Column Name | Description |
|--------------|--------------|
| `App` | Name of the application |
| `Category` | App category (e.g., Game, Education, Business) |
| `Rating` | Average user rating |
| `Reviews` | Number of user reviews |
| `Installs` | Total number of installs |
| `Type` | Free or Paid |
| `Price` | App price (if paid) |
| `Content Rating` | Age group suitability |
| `Genres` | App genre |
| `Last Updated` | Date of last update |
| `Current Ver` | Current app version |
| `Android Ver` | Minimum Android version required |


## 🛠 Tools & Libraries
| Tool / Library | Purpose |
|-----------------|----------|
| **Python** | Programming language |
| **Pandas** | Data cleaning and analysis |
| **NumPy** | Numerical computations |
| **Matplotlib / Seaborn** | Data visualization |
| **Jupyter Notebook** | Interactive coding and documentation |


## 🧹 Data Cleaning
- Removed duplicates and missing values.  
- Cleaned numerical columns (e.g., installs, price).  
- Converted data types for analysis.  
- Handled inconsistent text entries and formatting.


## 📊 Analysis & Insights
- **Top Categories:** Certain app categories dominate downloads and ratings.  
- **Free vs Paid:** Free apps have more installs, but paid apps often receive better ratings.  
- **Rating Trends:** Apps with frequent updates generally maintain higher ratings.  
- **App Size Impact:** Larger apps may influence user installs depending on the category.  


## 👩‍💻 My Role
- Cleaned and transformed the raw dataset.  
- Performed exploratory data analysis (EDA).  
- Created visualizations for category-wise and rating-wise insights.  
- Summarized findings for presentation and business understanding.


## 📁 Project Files
| File Name | Description |
|------------|-------------|
| `Google Play Store (Part 1).ipynb` | Data cleaning and preparation |
| `Google Play Store (Part 2).ipynb` | Exploratory data analysis and visualization |


## ▶️ How to Run
1. Download both `.ipynb` files.  
2. Open them in **Jupyter Notebook** or **VS Code (Jupyter extension)**.  
3. Install dependencies (if not installed):  
   ```bash
   pip install pandas numpy matplotlib seaborn
