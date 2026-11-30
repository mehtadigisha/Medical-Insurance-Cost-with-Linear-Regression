# 🏥 Medical Insurance Cost Prediction (Polynomial Regression)

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

A machine learning project that predicts **individual medical insurance charges** from personal and health factors using **Polynomial Regression** (degree 2) built with `scikit-learn`.

## 📑 Table of Contents

- [Project Overview](#-project-overview)
- [Dataset](#-dataset)
- [Installation](#-installation)
- [Methodology](#-methodology)
- [Feature Importance](#-feature-importance)
- [Results](#-results)
- [Future Improvements](#-future-improvements)

## 🔍 Project Overview

Insurance costs depend on many factors, and the relationship is often not a straight line. A plain linear model can miss patterns such as the combined effect of age and BMI. This project uses **polynomial features** so a linear model can capture those non-linear relationships, then evaluates how well it predicts charges on unseen data.

**Goal:** predict `charges` from `age`, `bmi`, `children` and `smoker`.

## 📊 Dataset

| Feature | Description |
|---|---|
| `age` | Age of the individual |
| `bmi` | Body Mass Index |
| `children` | Number of children covered by insurance |
| `smoker` | Smoking status (yes/no) |
| `region` | Residential region (dropped in this model) |
| `sex` | Gender (dropped in this model) |
| `charges` | Medical charges incurred (**target**) |

> The dataset should be a CSV file loaded into a pandas DataFrame named `df`.

## 📦 Installation

```bash
git clone https://github.com/mehtadigisha/Medical-Insurance-Cost-with-Linear-Regression.git
cd Medical-Insurance-Cost-with-Linear-Regression
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook
```

Then open the notebook and run all cells.

## 🧪 Methodology

1. Load the data and explore it
2. Drop features that were not used (`sex`, `region`)
3. Encode the `smoker` column as numeric
4. Create **degree-2 polynomial features**
5. Split into **80% training / 20% testing**
6. Train a `LinearRegression` model on the transformed features
7. Evaluate with the **R² score** and compare actual vs predicted values

## 📈 Feature Importance

The importance of each feature is calculated and the top features are shown in a bar chart.

### Output 1
![Output 1](https://raw.githubusercontent.com/mehtadigisha/Medical-Insurance-Cost-with-Linear-Regression/main/images/output1.png)

### Output 2
![Output 2](https://raw.githubusercontent.com/mehtadigisha/Medical-Insurance-Cost-with-Linear-Regression/main/images/output6.png)

### Output 3
![Output 3](https://raw.githubusercontent.com/mehtadigisha/Medical-Insurance-Cost-with-Linear-Regression/main/images/output9.png)

[Any many more...](https://github.com/mehtadigisha/Medical-Insurance-Cost-with-Linear-Regression/tree/main/images)

## ✅ Results

| Metric | Value |
|---|---|
| R² score (test set) | **0.8812595703345231** |
| Intercept | -5325.881705253554 |

The notebook also prints the model coefficients and builds a DataFrame comparing **actual vs predicted charges** so you can inspect the errors.

**Key takeaway:** [e.g. "Smoking status had the strongest effect on charges, followed by age and BMI."]

## 🛣️ Future Improvements

- [ ] Compare against Ridge, Lasso, Random Forest and XGBoost
- [ ] Add MAE and RMSE alongside R²
- [ ] Use cross-validation instead of a single train/test split
- [ ] Try different polynomial degrees and check for overfitting
- [ ] Deploy as a small **Streamlit** app where users enter details and see a predicted cost

## 👩‍💻 Author

**Digisha Mehta** · [GitHub](https://github.com/mehtadigisha) · [LinkedIn](https://www.linkedin.com/in/digishamehta10102003/)
