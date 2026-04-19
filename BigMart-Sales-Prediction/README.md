# 🛒 Big Mart Sales Prediction

A machine learning project that predicts the sales of products across Big Mart outlets using **XGBoost Regressor**. The model analyzes item and outlet attributes to forecast `Item_Outlet_Sales`.

---

## 📌 Problem Statement

Big Mart has collected sales data for products across stores in different cities. The goal is to build a predictive model to estimate the sales of each product at a particular store — helping the retail chain understand which product and outlet properties drive higher sales.

---

## 📂 Project Structure

```
Big-Mart-Sales-Prediction/
│
├── Train.csv                                    # Training dataset (8,523 records)
├── Test.csv                                     # Test dataset (5,681 records)
├── Project_12_Big_Mart_Sales_Prediction.ipynb   # Main Jupyter Notebook
├── requirements.txt                             # Python dependencies
├── .gitignore                                   # Files to ignore in Git
└── README.md                                    # Project documentation
```

---

## 📊 Dataset Overview

| | Train | Test |
|---|---|---|
| Rows | 8,523 | 5,681 |
| Columns | 12 | 11 |
| Target Column | `Item_Outlet_Sales` | — |

### Features

| Feature | Type | Description |
|---|---|---|
| `Item_Identifier` | Categorical | Unique product ID |
| `Item_Weight` | Numerical | Weight of the product *(1,463 missing in train)* |
| `Item_Fat_Content` | Categorical | Low Fat / Regular |
| `Item_Visibility` | Numerical | % of display area allocated to the product |
| `Item_Type` | Categorical | Product category (16 types, e.g. Fruits, Dairy, Snacks) |
| `Item_MRP` | Numerical | Maximum Retail Price (₹31.29 – ₹266.89) |
| `Outlet_Identifier` | Categorical | Unique store ID |
| `Outlet_Establishment_Year` | Numerical | Year store was established (1985–2009) |
| `Outlet_Size` | Categorical | Small / Medium / High *(2,410 missing in train)* |
| `Outlet_Location_Type` | Categorical | Tier 1 / Tier 2 / Tier 3 city |
| `Outlet_Type` | Categorical | Grocery Store / Supermarket Type 1/2/3 |
| `Item_Outlet_Sales` | Numerical | ⭐ **Target** — Sales of the product (₹33.29 – ₹13,086.96) |

---

## 🔧 Workflow

### 1. Data Collection & Exploration
- Loaded training (8,523 rows) and test (5,681 rows) datasets
- Explored shape, data types, and summary statistics

### 2. Handling Missing Values
- `Item_Weight` (1,463 missing) → filled with column **mean** (~12.86)
- `Outlet_Size` (2,410 missing) → filled with **mode per Outlet_Type** using pivot table

### 3. Exploratory Data Analysis (EDA)
- Distribution plots for: `Item_Weight`, `Item_Visibility`, `Item_MRP`, `Item_Outlet_Sales`
- Count plots for: `Item_Fat_Content`, `Item_Type`, `Outlet_Size`, `Outlet_Establishment_Year`

### 4. Data Pre-Processing
- Standardized `Item_Fat_Content` labels (`LF`, `low fat` → `Low Fat`; `reg` → `Regular`)
- Applied **Label Encoding** to all 7 categorical columns

### 5. Model Training
- Split: **80% train / 20% test** (`random_state=2`)
- Model: **XGBoost Regressor** (default hyperparameters)

### 6. Evaluation
- Metric: **R² Score** on both training and test sets

---

## 📈 Results

| Dataset | R² Score |
|---|---|
| Training | ~0.87 |
| Test | ~0.50 |

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| Python 3 | Core language |
| Pandas & NumPy | Data manipulation |
| Matplotlib & Seaborn | Data visualization |
| Scikit-learn | Preprocessing & model evaluation |
| XGBoost | Regression model |
| Jupyter Notebook | Development environment |

---

## 🚀 Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/your-username/big-mart-sales-prediction.git
cd big-mart-sales-prediction
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Add the datasets
Place `Train.csv` and `Test.csv` in the root directory.  
Download from [Kaggle — Big Mart Sales Dataset](https://www.kaggle.com/datasets/brijbhushan/big-mart-sales).

### 4. Run the notebook
```bash
jupyter notebook Project_12_Big_Mart_Sales_Prediction.ipynb
```

---

## 🙋 Author

**Your Name**  
[GitHub](https://github.com/your-username) • [LinkedIn](https://linkedin.com/in/your-profile)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
