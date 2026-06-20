# 🎬 Netflix Content Analysis — Exploratory Data Analysis

![Python](https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.x-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-1.x-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-3.x-orange?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

> A complete Exploratory Data Analysis on 8,807 Netflix titles — uncovering content trends, growth patterns, ratings breakdown, top countries, movie durations and more using Python, Pandas and Matplotlib.

---

## 📁 Repository Structure

```
Netflix-EDA-Visualization/
│
├── Netflix_Content_Analysis.ipynb
├── netflix_titles.csv
└── README.md
```

---

## 📂 Dataset

| Detail | Info |
|--------|------|
| **File** | netflix_titles.csv |
| **Source** | [Kaggle — Netflix Movies and TV Shows](https://www.kaggle.com/datasets/shivamb/netflix-shows) |
| **Rows** | 8,807 titles |
| **Columns** | 12 (show_id, type, title, director, cast, country, date_added, release_year, rating, duration, listed_in, description) |
| **Content** | Movies and TV Shows available on Netflix up to 2021 |
| **Year Range** | 1925 – 2021 |

---

## 🧹 Data Cleaning Steps

| Step | Action |
|------|--------|
| Dropped columns | `director` and `cast` — too many missing values |
| Dropped rows | All rows with any remaining missing values |
| Country column | Extracted only the first country from multi-country entries |
| Date column | Converted `date_added` from string to datetime format |
| New column | Extracted `year_added` from `date_added` for time-based analysis |
| Duration column | Removed `min` suffix using regex and converted to integer |

---

## 📊 Analyses Performed

| # | Analysis | Chart Type | Key Insight |
|---|----------|------------|-------------|
| 01 | Movies vs TV Shows Distribution | Pie Chart | What percentage is Movies vs TV Shows? |
| 02 | Movies vs TV Shows Count | Bar Chart | How many titles of each type exist? |
| 03 | Movies vs TV Shows Released Over Years | Line Plot | How has content release changed over time? |
| 04 | Content Release Year Distribution | Histogram + axvline | When was most Netflix content released? |
| 05 | Content Ratings Distribution | Bar Chart | Which rating category dominates Netflix? |
| 06 | Content Ratings Percentage | Pie Chart | What percentage of content is each rating? |
| 07 | Top 10 Countries on Netflix | Horizontal Bar Chart | Which countries produce the most content? |
| 08 | Netflix Content Growth Over Years | Line Plot | How fast has Netflix grown since 2010? |
| 09 | Movies vs TV Shows Growth | Stack Plot | Combined growth of both content types |
| 10 | Movie Duration Distribution | Histogram | How long are most Netflix movies? |
| 11 | Release Year vs Number of Shows | Scatter Plot | Which years had the most content released? |

---

## 🛠️ Tech Stack

| Library | Purpose |
|---------|---------|
| **Pandas** | Data loading, cleaning, filtering and transformation |
| **NumPy** | Numerical operations |
| **Matplotlib** | All data visualizations — 7 different chart types used |

---

## ▶️ How to Run

1. Clone the repository
```bash
git clone https://github.com/daniyalarain12/Netflix-EDA-Visualization.git
```

2. Install required libraries
```bash
pip install pandas numpy matplotlib jupyter
```

3. Launch Jupyter Notebook
```bash
jupyter notebook
```

4. Open `Netflix_Content_Analysis.ipynb` and run all cells

---

## 🗺️ My Data Science Learning Journey

This project is part of my ongoing Data Science & AI Engineering roadmap:

| Repository | Status |
|-----------|--------|
| [Python — Basics to Advanced](https://github.com/daniyalarain12/Python-Basics-to-Advanced) | ✅ Completed |
| [NumPy — Basics to Advanced](https://github.com/daniyalarain12/NumPy-Basics-To-Advanced) | ✅ Completed |
| [Pandas — Basics to Advanced](https://github.com/daniyalarain12/Pandas-Basics-to-Advanced) | ✅ Completed |
| [Matplotlib — Basics to Advanced](https://github.com/daniyalarain12/Matplotlib-Basics-to-Advanced) | ✅ Completed |
| **Netflix EDA — Project** | ✅ Completed |
| Seaborn — Basics to Advanced | 🔜 Coming Soon |
| Machine Learning | 🔜 Coming Soon |

---

## 📬 Connect With Me

[![GitHub](https://img.shields.io/badge/GitHub-daniyalarain12-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/daniyalarain12)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/daniyal-arain)

---

⭐ **If you find this repository helpful, please give it a star!** ⭐
