# 🏗️ Building Damage Grade Prediction

This project aims to **predict the damage grade of buildings** caused by earthquakes based on various **structural and geographical features**. Using advanced machine learning models such as **XGBoost**, **LightGBM**, and **Neural Networks**, this project demonstrates an end-to-end workflow — from data exploration and preprocessing to model evaluation and insights for seismic risk mitigation.

---

## 📊 Project Overview

- **Goal:** Predict the **damage grade** (`1`, `2`, or `3`) of buildings after an earthquake.  
- **Dataset:** Nepal Earthquake dataset (`train_values.csv` and `train_labels.csv`) containing structural, material, and geographic attributes.  
- **Type:** Multi-class classification problem  
- **Best Model:** XGBoost  
- **Performance:** Accuracy ≈ **0.74**, Macro F1-score ≈ **0.68**

---

## 🧩 Project Workflow

### 1. Data Loading & Exploration (EDA)
We began by loading and merging the datasets (`train_values.csv` and `train_labels.csv`), ensuring data integrity (no nulls or duplicates).  
Exploratory Data Analysis (EDA) included:

- Distribution of **target variable** (`damage_grade`)
- Relationship of **geographical features** (`geo_level_1_id`, `geo_level_2_id`, `geo_level_3_id`) with damage levels  
- Analysis of **numerical variables** (`age`, `area_percentage`, `height_percentage`, `count_floors_pre_eq`, `count_families`)  
- Examination of **categorical features** (foundation type, roof type, plan configuration, etc.)
- Study of **superstructure** and **secondary use** patterns

**Key EDA Insights:**
- Target variable is **imbalanced** (most samples are damage grade 2).  
- **Geographical location** strongly influences damage levels.  
- **Older** and **mud-based buildings** show higher damage risk.  
- **RC engineered** structures are more resilient.  
- **Area and height percentages** correlate with vulnerability.  

---

### 2. Data Preprocessing
- Separated features (`X`) and target (`y`)  
- Applied **Label Encoding** to target variable  
- Created preprocessing pipelines using `ColumnTransformer`:
  - **Numerical:** Imputation + Standard Scaling  
  - **Categorical:** Imputation + One-Hot Encoding  
- Split data into **training, validation, and test sets**

---

### 3. Model Training and Evaluation
We trained and evaluated multiple classification algorithms:

| Model | Accuracy | Macro F1 | Remarks |
|:---------------------------|:---------:|:---------:|:------------------------------------------------|
| Logistic Regression | 0.59 | 0.46 | Weak baseline; underfits |
| Random Forest | 0.68 | 0.58 | Good, but poor recall on minority classes |
| Gradient Boosting | 0.68 | 0.60 | Balanced, slightly better than RF |
| **XGBoost** | **0.74** | **0.68** | ⭐ Best overall performer |
| LightGBM | 0.72 | 0.66 | Close second; faster training |
| SVM | 0.63 | 0.53 | Computationally expensive |
| KNN | 0.65 | 0.59 | Decent, but not scalable |
| Neural Network | 0.68 | 0.59 | Comparable to RF/GB, lower than boosting models |

---

### 4. Model Optimization
A **RandomizedSearchCV** was performed for XGBoost to optimize hyperparameters.  
The tuned model achieved:
- **Validation Accuracy:** 0.7414  
- **Stable macro F1 score** with balanced performance across all classes

---

## 🏁 Conclusion

Predicting building damage grade is a **complex multi-class problem** influenced by structural and geographical factors.  
**XGBoost** outperformed all other models, proving to be the most effective choice for this dataset.  

**Top Predictive Factors Identified:**
- Geographic levels (`geo_level_1_id`, `geo_level_2_id`)
- Structural age, area, and height proportions  
- Superstructure types (e.g., mud, adobe, RC engineered)  
- Foundation and roof types  

Further improvement opportunities include:
- More detailed **feature engineering**
- **Advanced ensemble architectures**
- **Richer geological and construction metadata**

---

## 🌋 Suggestions for Seismologists

Based on insights from data analysis and modeling:

1. **Prioritize High-Risk Areas:**  
   Certain `geo_level_1_id` regions (e.g., 17, 18) show higher vulnerability.  
   Strengthen building codes and retrofit older structures in these areas.

2. **Focus on Vulnerable Structures:**  
   Older buildings and those using **mud mortar stone or adobe** are most at risk.  
   Encourage the use of **RC engineered** materials for resilience.

3. **Incorporate Height and Area in Risk Assessments:**  
   Building proportions influence damage severity — consider these in future building codes.

4. **Study Structural Elements Further:**  
   Features like `foundation_type`, `ground_floor_type`, and `roof_type` show clear links with damage grade.

5. **Analyze Secondary Uses:**  
   Mixed-use or commercial buildings may experience different damage patterns — further study recommended.

6. **Enhance Data Collection:**  
   Incorporate variables like soil type, seismic intensity, and construction quality for better predictive accuracy.

7. **Develop Early Warning Systems:**  
   Integrate seismic monitoring and alert systems to minimize casualties.

8. **Encourage Seismic Resilience Research:**  
   Collaborate across engineering and seismology disciplines for innovation in earthquake-safe designs.

---

## 🧠 Tech Stack

- **Languages:** Python  
- **Libraries:**  
  - Data Handling: `pandas`, `numpy`  
  - Visualization: `matplotlib`, `seaborn`, `plotly`  
  - Machine Learning: `scikit-learn`, `xgboost`, `lightgbm`, `tensorflow`  
- **Environment:** Jupyter Notebook / VS Code  