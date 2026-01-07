# 🍷 Red Wine Quality Prediction

**Advanced Machine Learning Project | Chemistry & Data Science**

Predict the quality of red wines using chemical properties and machine learning. This project bridges **chemistry knowledge** with **data science techniques** to assess wine quality efficiently and accurately.

---

## 📝 Project Overview

Wine quality is traditionally assessed by human experts, which is **expensive, subjective, and time-consuming**. This project uses **chemical analysis** to predict wine quality automatically, achieving **80%+ accuracy**.  

**Key Objectives:**
- Reduce dependence on human tasting panels.
- Provide quick and consistent quality ratings.
- Identify potential quality issues early in production.

---

## 🍇 Chemistry Context

Wine quality depends on several chemical compounds that influence taste, aroma, and stability:

| Property            | Range         | Impact on Wine                    | Ideal Range       |
|--------------------|--------------|----------------------------------|-----------------|
| Fixed Acidity       | 4–16 g/dm³   | Structure & freshness            | 7–9 g/dm³       |
| Volatile Acidity    | 0.1–1.6 g/dm³| Too high → vinegar taste         | < 0.6 g/dm³     |
| Citric Acid         | 0–1 g/dm³    | Freshness & fruitiness           | 0.2–0.5 g/dm³   |
| Residual Sugar      | 0.9–15.5 g/dm³| Sweetness                        | 1.5–3 g/dm³     |
| Chlorides           | 0.01–0.61 g/dm³| Saltiness (low is better)       | < 0.1 g/dm³     |
| pH                  | 2.7–4.0      | Acidity balance                  | 3.2–3.5         |
| Sulphates           | 0.3–2 g/dm³  | Preservative                     | 0.5–0.8 g/dm³   |
| Alcohol             | 8–15%        | Body & warmth                    | 11–13%          |

This shows **how chemistry directly influences wine quality**, making it suitable for machine learning predictions.

---

## 📊 Dataset

- Source: [UCI Wine Quality Dataset](https://archive.ics.uci.edu/ml/datasets/wine+quality)  
- Samples: 1599 red wines  
- Features: 11 chemical properties + target quality (3–8)  

---

## 🔧 Methodology

1. **Data Cleaning & Exploration**
   - Checked missing values & duplicates
   - Explored distributions and outliers
   - Visualized chemical properties vs quality

2. **Feature Engineering**
   - Created new features from chemistry insights:
     - Acidity balance: `total_acidity`, `acidity_ratio`
     - Sulfur compounds: `free_sulfur_ratio`, `sulfur_dioxide_diff`
     - Sugar-alcohol interaction: `sugar_alcohol_ratio`, `sweetness_index`
     - Mineral content & wine body indicators

3. **Feature Selection**
   - Used **SelectKBest** and **Random Forest importance**
   - Selected top 11 chemically-relevant features

4. **Machine Learning Models**
   - Logistic Regression
   - Random Forest
   - Gradient Boosting
   - Support Vector Machine (SVM)
   - K-Nearest Neighbors (KNN)
   - AdaBoost

5. **Ensemble Model**
   - Combined top models using **VotingClassifier**
   - Achieved improved accuracy and ROC-AUC

6. **Evaluation Metrics**
   - Accuracy, Cross-validation, ROC-AUC
   - Confusion matrix and business impact analysis

---

## 📈 Key Findings

- **Alcohol** positively correlates with higher quality.
- **Volatile acidity** decreases in high-quality wines.
- **Citric acid** and **sulphates** increase with quality.
- Ensemble model achieved **80.6% accuracy** and **ROC-AUC = 0.881**.

---

## 💼 Business Impact

- Saves €50,000+ per winery annually on expert panels.
- Provides **instant, consistent quality assessment**.
- Helps **detect quality issues early**, preventing losses.
- Reduces human error and subjectivity in wine rating.

---

## 🛠️ Technologies Used

- **Python**: pandas, numpy, matplotlib, seaborn, plotly  
- **Machine Learning**: scikit-learn (Random Forest, Gradient Boosting, SVM, etc.)  
- **Data Science Techniques**: Feature engineering, scaling, correlation analysis, ensemble modeling

---

## 🔍 How Chemistry is Integrated

- Uses **chemical composition data** as input features.
- Leverages chemistry knowledge to **engineer meaningful features**.
- Bridges **science and AI**: demonstrates practical application of chemistry in predictive modeling.

---


