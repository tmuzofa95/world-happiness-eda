# World Happiness Report — Exploratory Data Analysis

**Author:** Matthew Muzofa

---

## 📌 Project Overview

This project is an Exploratory Data Analysis on the World Happiness Report dataset covering 2018 and 2019. Using Python, the data was cleaned, combined, and visualised to uncover insights about what factors contribute most to happiness across 156 countries worldwide.

---

## 🗃️ Dataset

- **Source:** [Kaggle - World Happiness Report](https://www.kaggle.com/datasets/unsdsn/world-happiness)
- **Years Covered:** 2018 and 2019
- **Rows:** 312 rows (156 countries per year)
- **Data includes:** Overall rank, Country, Happiness Score, GDP per Capita, Social Support, Healthy Life Expectancy, Freedom, Generosity, Perceptions of Corruption

---

## 🛠️ Tools & Technologies Used

| Tool | Purpose |
|------|---------|
| Python (Pandas) | Data cleaning and transformation |
| Matplotlib | Data visualisation |
| Seaborn | Statistical data visualisation |
| Jupyter Notebook | Python development environment |
| Kaggle | Dataset source |

---

## 🔄 Project Steps

```
Raw CSV Files (2018 & 2019)
      ↓
Python & Pandas (Clean & Combine)
      ↓
Matplotlib & Seaborn (Visualisation)

```

---

## 🧹 Data Cleaning Steps

- Checked for and handled missing values
- 1 missing value in 2018 `Perceptions of corruption` which was filled with column mean
- Added a `Year` column to both datasets to identify records by year
- Combined 2018 and 2019 datasets into one
- Verified all data types were correct before visualisation

---

## 📊 Visuals

| # | Chart | Description |
|---|-------|-------------|
| 1 | Top 10 Happiest Countries (2019) | Horizontal bar chart of highest scoring countries |
| 2 | Bottom 10 Least Happy Countries (2019) | Horizontal bar chart of lowest scoring countries |
| 3 | GDP per Capita vs Happiness Score | Scatter plot comparing wealth and happiness |
| 4 | Distribution of Happiness Scores | Histogram showing score spread across all countries |
| 5 | Correlation Heatmap | Shows how factors relate to happiness score |

---

## 📁 File Structure

```
world-happiness-eda/
│
├── 2018.csv                          # Raw 2018 dataset
├── 2019.csv                          # Raw 2019 dataset
├── world_happiness_cleaned.csv       # Combined and cleaned dataset
├── world_happiness_eda.ipynb         # Jupyter Notebook with full analysis
├── top10_happiest.png                # Top 10 happiest countries chart
├── bottom10_happiest.png             # Bottom 10 least happy countries chart
├── gdp_vs_happiness.png              # GDP vs Happiness scatter plot
├── happiness_distribution.png        # Happiness score distribution chart
└── correlation_heatmap.png           # Correlation heatmap of all factors
```

---

## 💡 Key Insights

- **Finland** ranked as the happiest country in both 2018 and 2019
- **GDP per Capita** and **Social Support** have the strongest correlation with happiness scores
- **Generosity** and **Perceptions of Corruption** have the weakest correlation with happiness
- The distribution of happiness scores shows most countries score between **4.5 and 6.5**
- Nordic countries consistently dominate the top 10 happiest countries

---

## 🚀 How to Reproduce

1. Download the dataset from Kaggle (link above)
2. Open `world_happiness_eda.ipynb` in Jupyter Notebook
3. Run all cells in order
4. All visualisations and the cleaned CSV will be saved automatically

---
