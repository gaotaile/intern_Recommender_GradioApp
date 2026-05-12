# Intern Prediction & Recommendation System (Gradio App)

## Overview

This project is a machine learning-powered application that predicts student placement outcomes and generates actionable recommendations to improve candidate success. The model is deployed through an interactive Gradio interface, allowing users to compare candidate profiles and identify the most impactful improvements.

---

## Problem

Recruiters and organizations often struggle to evaluate candidate readiness and identify which factors most strongly influence hiring outcomes. This project addresses that by:

* Predicting placement probability
* Ranking candidates
* Providing targeted improvement recommendations

---

## Dataset

* ~100,000 student records
* 25+ features including:

  * CGPA, internships, projects, certifications
  * Coding, aptitude, communication scores
  * Behavioral and extracurricular indicators

Feature engineering significantly expanded the dataset with interaction and derived variables such as:

* `tech_strength`, `interview_ready`, `exp_skill`
* `cgpa_skill`, `tier_skill`, `efficiency` 

---

## Modeling Approach

### Models Tested

* Logistic Regression
* K-Nearest Neighbors
* Random Forest
* Gradient Boosting
* XGBoost
* Naive Bayes

### Performance (Test Set)

| Model               | Accuracy | F1 Score |
| ------------------- | -------- | -------- |
| Gradient Boosting   | ~56.9%   | ~0.668   |
| Random Forest       | ~56.6%   | ~0.667   |
| Logistic Regression | ~56.8%   | ~0.660   |
| KNN                 | ~52.4%   | ~0.583   |

Despite similar accuracy, tree-based models showed stronger recall (~80%), making them better for identifying successful candidates 

---

## Final Model Selection

* **Random Forest** was selected for the recommender system
* Reason:

  * Strong balance of precision/recall
  * High interpretability via feature importance
  * Stable performance across datasets

---

## Key Insights

### Most Important Features

* Experience × Skill (`exp_skill`)
* Technical strength (`tech_strength`)
* Interview readiness
* Communication and reasoning scores

These engineered features were more predictive than raw inputs, highlighting the importance of feature design 

---

## Recommendation Engine

### Core Idea

Instead of just predicting outcomes, the model:

1. Calculates baseline probability of success
2. Simulates improvements in key features
3. Measures impact on predicted probability
4. Ranks improvements by effectiveness

### Example Output

* Baseline probability: **45%**
* Best improvement strategy:

  * Internships + Communication + Mock Interview
* New probability: **62% (+16.8%)** 

### Top Individual Improvements

* Communication Skill → +10.4%
* Mock Interview Score → +9.2%
* Internships → +6.5%

---

## Gradio Application

### Features

* Compare two candidate profiles side-by-side
* Predict placement probability in real time
* Generate ranked improvement recommendations
* Visualize potential gains with charts

### Interface Includes

* Sliders and inputs for candidate attributes
* Summary output with probabilities
* Recommendation breakdown
* Feature impact comparison chart

---

## Project Structure

```bash
project/
│── data/
│── src/
│   ├── preprocess.py
│   ├── features.py
│   ├── model.py
│   ├── recommender.py
│── app.py                # Gradio interface
│── rf_model.pkl          # Trained model
│── model_columns.pkl     # Feature alignment
│── README.md
```

---

## How to Run

```bash
pip install -r requirements.txt
python app.py
```

---

## Key Takeaways

* Feature engineering had the largest impact on performance
* Model accuracy alone is not sufficient → recommendation logic adds real value
* Interactive deployment transforms models into usable tools

---

## Future Improvements

* Add SHAP for explainability
* Improve model performance with hyperparameter tuning
* Support batch candidate uploads
* Deploy publicly (Gradio Cloud / Streamlit Cloud)

---

## Author

Built as a full-stack machine learning application to demonstrate skills in predictive modeling, feature engineering, and decision-support systems.
