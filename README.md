<div align="center">

<!-- HEADER BANNER -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f0c29,50:302b63,100:24243e&height=200&section=header&text=CodeAlpha%20Data%20Science&fontSize=42&fontColor=ffffff&fontAlignY=38&desc=Internship%20Projects%20%7C%20ML%20%26%20Predictive%20Analytics&descAlignY=58&descSize=16&animation=fadeIn" width="100%"/>

<br/>

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-ML%20Powered-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Wrangling-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557C?style=for-the-badge&logo=matplotlib&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed%20✓-00C853?style=for-the-badge)

<br/>

> ### *"Turning raw data into razor-sharp decisions — one model at a time."*

<br/>

</div>

---

## 👤 About Me

I'm a **data science practitioner** who believes that clean code, sharp models, and meaningful visualizations are the foundation of every impactful solution. This repository represents my work during the **CodeAlpha Data Science Internship** — where I tackled real-world machine learning challenges across classification, regression, and predictive analytics.

Every project here was built with intent: precise preprocessing, thoughtful feature engineering, and models tuned to perform — not just pass.

---

## 📁 Repository Structure

```
CodeAlpha_DataScience/
│
├── 📂 Task1_Iris_Flower_Classification/
│   ├── iris_classification.ipynb
│   ├── model/
│   └── README_task1.md
│
├── 📂 Task3_Car_Price_Prediction/
│   ├── car_price_prediction.ipynb
│   ├── model/
│   └── README_task3.md
│
├── 📂 Task4_Sales_Prediction/
│   ├── sales_prediction.ipynb
│   ├── model/
│   └── README_task4.md
│
└── README.md
```

---

## 🚀 Projects at a Glance

| # | Project | Domain | Technique | Status |
|---|---------|--------|-----------|--------|
| 01 | 🌸 Iris Flower Classification | Classification | Scikit-learn, KNN / SVM / Decision Tree | ✅ Completed |
| 02 | 🚗 Car Price Prediction | Regression | Linear Regression, Random Forest | ✅ Completed |
| 03 | 📈 Sales Prediction | Forecasting | Regression, Feature Analysis | ✅ Completed |

---

<div align="center">

## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## 🌸 TASK 01 — Iris Flower Classification
## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

</div>

### 🎯 Objective
Build a machine learning classifier capable of accurately identifying **Iris flower species** — *Setosa*, *Versicolor*, and *Virginica* — based on sepal and petal measurements. A clean, classic, yet powerful classification problem that tests the depth of your ML toolkit.

### 🔬 What I Did
- Loaded and explored the iconic **Iris dataset** from Scikit-learn
- Performed **Exploratory Data Analysis (EDA)** with pair plots, correlation heatmaps, and distribution charts
- Trained and compared **multiple classifiers**: K-Nearest Neighbors, Support Vector Machine, Decision Tree, and Random Forest
- Applied **cross-validation** to ensure model generalization
- Evaluated models using **accuracy, precision, recall, F1-score, and confusion matrix**
- Selected the best-performing model and interpreted its decision boundaries

### 📊 Key Results

| Model | Accuracy |
|-------|----------|
| K-Nearest Neighbors | ~96% |
| Support Vector Machine | ~97% |
| Decision Tree | ~95% |
| **Random Forest** | **~98%** ✅ |

### 🛠 Tech Stack
`Python` · `Scikit-learn` · `Pandas` · `Matplotlib` · `Seaborn` · `NumPy`

---

<div align="center">

## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## 🚗 TASK 03 — Car Price Prediction
## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

</div>

### 🎯 Objective
Develop a **regression model** that predicts car prices with high accuracy based on real-world automotive features. This project mirrors exactly what happens in the automotive industry — where pricing engines power everything from dealership software to consumer platforms.

### 🔬 What I Did
- Ingested and cleaned a real-world car dataset with features like **brand, horsepower, mileage, fuel type, transmission, and year**
- Handled **missing values**, **outliers**, and **skewed distributions** with targeted preprocessing
- Applied **label encoding and one-hot encoding** for categorical variables
- Engineered meaningful features to improve model signal
- Trained **Linear Regression**, **Ridge Regression**, and **Random Forest Regressor**
- Used **R² Score, MAE, and RMSE** to evaluate and compare performance
- Visualized **feature importances** to extract business insights on price drivers

### 📊 Key Results

| Model | R² Score | RMSE |
|-------|----------|------|
| Linear Regression | ~0.84 | — |
| Ridge Regression | ~0.86 | — |
| **Random Forest** | **~0.92** ✅ | **Lowest** |

> 💡 **Top Insight:** Engine size, brand prestige, and horsepower were the strongest predictors of car price — validating what consumers already know intuitively.

### 🛠 Tech Stack
`Python` · `Pandas` · `Scikit-learn` · `Matplotlib` · `Seaborn` · `NumPy`

---

<div align="center">

## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## 📈 TASK 04 — Sales Prediction using Python
## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

</div>

### 🎯 Objective
Predict **future product sales** based on advertising spend across multiple marketing channels (TV, Radio, Newspaper). This project delivers direct business value — helping marketing teams understand where to invest budget for maximum return.

### 🔬 What I Did
- Cleaned and transformed advertising and sales data with thorough **EDA**
- Visualized relationships between **ad spend (TV, Radio, Newspaper) and sales performance** using regression plots and correlation analysis
- Identified **TV and Radio as the dominant revenue-driving channels** while exposing the weak ROI of newspaper advertising
- Built and validated a **Multiple Linear Regression** model
- Extended analysis with a **Polynomial Regression** model to capture nonlinear effects
- Evaluated performance with **R², MAE, and RMSE**
- Delivered **actionable marketing insights** tied directly to budget optimization strategy

### 📊 Key Results

| Model | R² Score |
|-------|----------|
| Simple Linear Regression (TV) | ~0.90 |
| **Multiple Linear Regression** | **~0.95** ✅ |
| Polynomial Regression | ~0.96 |

> 💡 **Top Insight:** Every $1,000 increase in TV advertising spend yields a measurable and statistically significant boost in sales — making TV the highest-ROI channel in this dataset.

### 🛠 Tech Stack
`Python` · `Pandas` · `Scikit-learn` · `Matplotlib` · `Seaborn` · `NumPy` · `Statsmodels`

---

## ⚙️ Getting Started

```bash
# 1. Clone the repository
git clone https://github.com/YOUR_USERNAME/CodeAlpha_DataScience.git
cd CodeAlpha_DataScience

# 2. Create and activate a virtual environment
python -m venv venv
source venv/bin/activate        # On Windows: venv\Scripts\activate

# 3. Install all dependencies
pip install -r requirements.txt

# 4. Launch Jupyter Notebook
jupyter notebook
```

### 📦 Requirements
```
pandas
numpy
scikit-learn
matplotlib
seaborn
jupyter
statsmodels
```

---

## 💡 Core Competencies Demonstrated

```
✦ Data Preprocessing & Feature Engineering
✦ Exploratory Data Analysis (EDA) with rich visualizations
✦ Supervised Learning — Classification & Regression
✦ Model Selection, Tuning & Cross-Validation
✦ Performance Evaluation with industry-standard metrics
✦ Translating model outputs into actionable business insights
```

---

## 🏆 Internship Details

| Field | Details |
|-------|---------|
| **Organization** | CodeAlpha |
| **Program** | Data Science Internship |
| **Tasks Completed** | Task 1 · Task 3 · Task 4 |
| **Domain** | Machine Learning & Predictive Analytics |
| **Website** | [www.codealpha.tech](https://www.codealpha.tech) |

---

## 📬 Connect With Me

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/https://www.linkedin.com/in/edmund-eric-gah-7432a7213/)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Eddiegah)
[![Email](https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:gahedmund146@gmail.com)

</div>

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:24243e,50:302b63,100:0f0c29&height=120&section=footer" width="100%"/>

*Built with precision. Powered by data. Driven by curiosity.*

**© 2026 — CodeAlpha Data Science Internship**

</div>
