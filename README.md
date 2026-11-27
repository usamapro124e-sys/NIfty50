# NIFTY 50 Stock Price Movement Prediction

A machine learning project exploring classification algorithms (**Logistic Regression** and **Decision Tree Classifier**) to predict daily stock price movement direction (`Close > Prev Close`) using historical NIFTY 50 market data.

---

## 📊 Dataset Overview

* **Source File:** `NIFTY50_all (1).csv`
* **Total Records:** 235,192 rows across 15 columns
* **Features Included:**
  * **Identifiers:** `Date`, `Symbol`, `Series`
  * **Price Metrics:** `Prev Close`, `Open`, `High`, `Low`, `Last`, `Close`, `VWAP`
  * **Volume & Activity:** `Volume`, `Turnover`, `Trades`, `Deliverable Volume`, `%Deliverble`

---

## ⚙️ Methodology & Workflow

1. **Data Preprocessing**
   * Inspected missing values across columns (`Trades`: 114,848 missing; `Deliverable Volume` & `%Deliverble`: 16,077 missing).
   * Imputed missing values in all numeric columns using column-wise **mean imputation**.
2. **Target Engineering**
   * Created a binary classification target (`Target`):
     * `1` if `Close > Prev Close` (Price increased)
     * `0` otherwise (Price decreased or remained unchanged)
3. **Train-Test Split**
   * Split the dataset into **80% Training** and **20% Testing** sets (`random_state=42`).
4. **Model Training & Evaluation**
   * **Logistic Regression:** Trained using 11 numeric features (`Prev Close`, `Open`, `High`, `Low`, `Last`, `VWAP`, `Volume`, `Turnover`, `Trades`, `Deliverable Volume`, `%Deliverble`).
   * **Decision Tree Classifier:** Trained using 3 core price features (`Prev Close`, `Open`, `High`).
5. **Visualization**
   * Plotted `Prev Close`, `Open`, `High`, and `Target` trends across data points using `matplotlib`.

---

## 📈 Model Performance

| Model | Features Used | Test Accuracy |
| :--- | :--- | :---: |
| **Logistic Regression** | 11 Numeric Features | `50.39%` (`0.5039`) |
| **Decision Tree Classifier** | 3 Price Features (`Prev Close`, `Open`, `High`) | `70.05%` (`0.7005`) |

---

## 🛠️ Tech Stack

* **Language:** Python 3
* **Libraries:** `numpy`, `pandas`, `matplotlib`, `scikit-learn`

---

## 🚀 Getting Started

### Prerequisites
Install the required dependencies:
```bash
pip install numpy pandas matplotlib scikit-learn jupyter
