# Titanic Dataset Analysis – Machine Learning Practical 2

## 📌 Student Details
- **Name:** Sanskruti Mahato  
- **Subject:** Machine Learning  

---

## 📊 Project Description
This project performs **exploratory data analysis (EDA)** and **data preprocessing** on the famous **Titanic dataset** using Python.  
The goal is to analyze passenger data, clean the dataset, visualize patterns, and prepare features for machine learning models to predict survival.

---

## 🗂️ Dataset
- **Source:** Titanic dataset (Kaggle / GitHub public dataset)
- **Rows:** 891
- **Columns:** 12
- **Target Variable:** `Survived`

---

## 🛠️ Tools & Libraries Used
- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

---

## 🔍 Steps Performed

### 1. Data Loading
- Imported the Titanic dataset using Pandas
- Viewed basic information using `head()`, `tail()`, `info()`, and `shape()`

### 2. Data Cleaning
- Handled missing values:
  - `Age` filled using **median**
  - `Embarked` and `Cabin` filled using **mode**
- Checked for duplicate values

### 3. Exploratory Data Analysis (EDA)
- Statistical summary using `describe()`
- Visualizations:
  - Count plots
  - Histograms
  - Bar plots
  - Scatter plots
  - Heatmap for correlation
  - Pair plot for survival analysis

### 4. Outlier Detection
- Used **Interquartile Range (IQR)** method
- Identified outliers in `Age` and `Fare`
- Visualized using boxplots

### 5. Feature Encoding
- Converted categorical variables into numeric form:
  - `Sex` → male = 0, female = 1
  - `Embarked` → S = 0, C = 1, Q = 2

### 6. Train-Test Split
- Selected features: `Age`, `Sex`, `Fare`, `Embarked`
- Target variable: `Survived`
- Split data into training and testing sets (80% / 20%)

---

## 📈 Key Insights
- Majority of passengers were male
- Females had a higher survival rate
- Fare and passenger class showed correlation with survival
- Age distribution was right-skewed with some outliers

---

## ✅ Conclusion
This practical demonstrates the complete workflow of:
- Data preprocessing
- Exploratory data analysis
- Feature engineering
- Preparing data for machine learning models

The cleaned dataset is now ready for applying classification algorithms.

---

## 📁 Files Included
- `Practical2_ML.ipynb` – Jupyter Notebook containing full analysis
- `README.md` – Project documentation

---

## ✨ Author
**Sanskruti Mahato**
