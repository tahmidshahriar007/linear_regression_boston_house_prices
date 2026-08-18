## 🏡 Boston House Price Prediction using Linear Regression

> **Executive Summary:** A predictive regression analysis project built on the [Boston House Prices Dataset from Kaggle](https://www.kaggle.com/datasets/vikrishnan/boston-house-prices) ($506$ census tracts). The objective is to analyze housing characteristics across 13 numerical features and construct an end-to-end Multiple Linear Regression pipeline to forecast median home values (`MEDV`).

---

## 📌 Project Highlights

* **Data Ingestion & Dataset Parsing:** Loaded the 14-attribute housing dataset, mapped full feature names (including `CRIM`, `RM`, `LSTAT`, `PTRATIO`, `NOX`), and verified zero missing values across all $506$ rows.

* **Exploratory Data Analysis (EDA):** Generated descriptive statistics and computed a feature correlation heatmap to identify strong linear relationships—highlighting average rooms per dwelling (`RM`) as a key positive driver and lower-status population percentage (`LSTAT`) as a key negative driver of price.

* **Regression Modeling & Diagnostics:** Split data into training and testing sets, trained Scikit-Learn's `LinearRegression` model, and evaluated performance using Mean Absolute Error (MAE $\approx 3.19$), Residuals analysis, and Actual vs. Predicted diagnostic scatter plots.

---

## 🛠️ Tools & Libraries Used
* **Python** | **Pandas** | **NumPy** | **Scikit-Learn** (`LinearRegression`, `train_test_split`, `metrics`) | **Matplotlib** | **Seaborn**

---

## 📂 View the Notebook
👉 **[Click here to open the Notebook](./Boston%20House%20Prices%20-%20Linear%20Regression.ipynb)
