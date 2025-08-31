# 🏇 Horse Racing Data Cleaning & Transformation

## 📌 Project Overview
This project focuses on **cleaning, transforming, and standardizing horse racing datasets** using Python and Pandas.  
The raw dataset contained messy values such as Spanish text, fractions, and inconsistent formats.  
Through systematic data wrangling, the dataset is transformed into a clean, analysis-ready CSV.

---

## ⚡ Key Features
- 📏 Standardized **race distances** (`1200` → `1200m`)  
- 🕒 Extracted **date & time** from `race_datetime`  
- 🌦 Translated **track & wind conditions** (Spanish → English)  
- ⚖️ Added `"kg"` units to assigned and actual weights  
- 🐎 Split `horse_name_full` into: **name, color, gender, birth year**  
- ➗ Converted **fractions/margins** like `"3 1/2"` into numeric floats (`3.5`)  
- 💾 Exported final dataset to `race_results_final.csv`

---

## 🛠️ Technologies Used
- Python 3.x  
- Pandas  
- NumPy  
- Regex (Regular Expressions)  
- Jupyter Notebook  

---

## 📂 Project Structure
