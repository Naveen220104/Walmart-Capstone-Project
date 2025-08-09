# Walmart Sales Forecasting – Capstone Project

## 📌 Project Overview
This capstone project focuses on predicting Walmart's sales for various stores and departments using historical sales data. The goal is to build a model that helps Walmart improve inventory planning, staffing, and overall business decision-making.

## 🎯 Objective
- Analyze historical sales data from Walmart.
- Identify patterns and factors influencing sales.
- Build and evaluate machine learning models to forecast future sales.
- Provide actionable insights for decision-makers.

## 📂 Dataset
- **Source:** Walmart dataset (Kaggle or provided by course)
- **Key Columns:**
  - `Store` – Store ID
  - `Dept` – Department ID
  - `Date` – Week of sales
  - `Weekly_Sales` – Sales amount
  - `IsHoliday` – Whether the week includes a holiday
  - Other features: temperature, fuel price, CPI, unemployment rate.

## 🛠️ Technologies Used
- **Language:** Python 3.x
- **Libraries:**
  - `pandas`, `numpy` – Data manipulation
  - `matplotlib`, `seaborn` – Data visualization
  - `scikit-learn` – Machine learning models
  - `xgboost` / `lightgbm` (if used) – Boosting algorithms
  - `statsmodels` – Statistical analysis
- **Environment:** Jupyter Notebook

## 🔍 Approach
1. **Data Preprocessing**
   - Handling missing values
   - Feature engineering (holiday encoding, date features, etc.)
   - Scaling numerical features
2. **Exploratory Data Analysis (EDA)**
   - Sales trends by store, department, and holiday weeks
   - Correlation analysis between features
3. **Model Building**
   - Algorithm used: **Linear Regression**
   - Train/test split: 80/20
4. **Evaluation Metrics**
   - **Training Accuracy (R²):** ` 0.89 ` 
   - **Mean Absolute Error (MAE):** `4567.32` 
5. **Insights & Recommendations**
   - Impact of holidays on sales
   - Seasonal trends
   - Department-level forecasting

## 📊 Results
- Best performing model: **Linear Regression**
- MAE: **4567.32**
- Key finding: Sales significantly spike during holidays and vary heavily by department.

## 🚀 How to Run
1. Clone this repository:
   ```bash
   git clone https://github.com/yourusername/walmart-capstone.git
2. Navigate to the project folder:
   ```
   cd walmart-capstone

3.Install dependencies:

    pip install -r requirements.txt

4.Open Jupyter Notebook and run:
    
    jupyter notebook capstone-project-walmart.ipynb

📌 Future Work
Integrate real-time data pipelines.

Build an interactive dashboard for visualizing sales forecasts.

Experiment with deep learning models (LSTM, GRU).

👨‍💻 Author
Naveenkumar
B.Tech Final Year – Data Science Enthusiast
LinkedIn | GitHub

