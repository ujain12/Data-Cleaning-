# 🎬 Data Cleaning Demo – Movies Dataset

## 📌 Project Overview
This project demonstrates a complete **data cleaning workflow** on a messy dataset from Kaggle.  
Dataset source: [Movies Dataset for Feature Extraction & Prediction](https://www.kaggle.com/datasets/bharatnatrayn/movies-dataset-for-feature-extracion-prediction?select=movies.csv)  

The dataset had **9,999 rows and 9 columns**, but it was **far from analysis-ready**.  
Through systematic cleaning, I converted it into a structured, reliable dataset.

---

## 🛠️ Key Steps Performed
1. **Loaded dataset** → 9,999 rows, 9 columns.  
2. **Detected issues**:
   - 431 duplicate rows
   - Messy YEAR values like `(2020– )`
   - Extra `\n` in GENRE, STARS, ONE-LINE
   - Placeholder values in ONE-LINE ("Add a Plot", "Plot unknown")
   - VOTES stored as strings
   - Gross stored as `$0.01M` instead of numbers
   - Outliers in RATING (165) and RunTime (105)  
3. **Cleaned dataset**:
   - Removed duplicates
   - Extracted numeric YEAR values
   - Standardized GENRE, ONE-LINE, STARS
   - Converted VOTES to numeric
   - Converted Gross into dollar values
   - Removed outliers with IQR  
4. **Exported**:
   - `movies_cleaned.csv` → clean and analysis-ready  
   - Compared with original `movies.csv`  

---

## 📊 Before vs After Summary

| Step                | Before   | After   |
|---------------------|----------|---------|
| Rows               | 9,999    | ~9,298* |
| Duplicates         | 431      | 0       |
| YEAR format        | `(2020– )` | `2020` |
| ONE-LINE placeholders | 1,200+ | Cleaned/NaN |
| VOTES              | Strings  | Numeric |
| Gross              | "$0.01M" | 10,000  |
| Outliers           | 270+     | Removed |

\*Exact row count depends on filtering invalids/outliers.

---

## 📂 Repository Contents
- `movies.csv` → Original raw dataset (messy)  
- `movies_cleaned.csv` → Cleaned dataset (ready for analysis)  
- `Data Cleaning Code.ipynb` → Full Colab notebook  

---

## 🚀 Why This Matters
Clean data is the **foundation of good analytics**.  
This project shows how messy, scraped data can be transformed into structured information ready for insights.  

---
