
# 📊 YouTube Video Performance Analysis

📺 *Unlocking secrets behind what makes a YouTube video successful using real data and machine learning.*

## 🔍 Overview

This project analyzes YouTube video performance data to discover what drives revenue, engagement, and audience retention.

Using Python, we perform Exploratory Data Analysis (EDA), feature engineering, and build predictive Machine Learning models to estimate revenue based on key performance metrics.

## 📂 Dataset Information

🔗 [**Download Dataset from Google Drive**](https://drive.google.com/file/d/10IdRG52VvMnRB6C5-a3_YqMtzOyxQnNR/view?usp=sharing)

- **Rows:** 364
- **Columns:** 70+

### Key Features

- Video Duration
- Views, Likes, Shares, Comments
- Subscribers and Revenue
- Ad Impressions
- Audience Retention and Engagement
- YouTube Premium Revenue
- Advertising Performance

## 📈 Project Goals

- Analyze trends in video engagement and performance.
- Engineer new features like Revenue per View and Engagement Rate.
- Visualize correlations and identify top revenue drivers.
- Build Machine Learning models to predict `Estimated Revenue (USD)`.

## 💻 Tech Stack

| Tool / Library | Purpose |
|---|---|
| Python | Core Programming Language |
| Pandas, NumPy | Data Analysis and Data Wrangling |
| Matplotlib, Seaborn | Data Visualization |
| Scikit-learn | Machine Learning Model Building and Evaluation |
| Jupyter Notebook | Project Development |
| Git & GitHub | Version Control and Project Sharing |

## 🧠 Key Insights

- 📈 Videos with higher engagement (likes, comments, and shares) show stronger revenue potential.
- 🕒 Upload time and video duration have some correlation with performance.
- 🔁 Returning viewers and higher CTRs indicate loyal audiences and better monetization opportunities.

## 🤖 Model Summary

We use a **Random Forest Regressor** to predict `Estimated Revenue (USD)` based on key engagement and audience metrics.

### 📏 Model Performance

| Metric | Score |
|---|---|
| Mean Squared Error (MSE) | ~0.45 |
| R² Score | ~0.89 |

### 🧪 Sample Training Code

```python
from sklearn.ensemble import RandomForestRegressor

model = RandomForestRegressor(
    n_estimators=100,
    random_state=42
)

model.fit(X_train, y_train)

y_pred = model.predict(X_test)
```

## 🧾 How to Run This Project

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPO.git
```

### 2. Navigate to the Project Folder

```bash
cd youtube-video-performance-analysis
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 5. Run the Notebook

Open `youtube_video_performance_analysis.ipynb` and execute the cells.

## 🚀 Model Enhancements & Advanced Evaluation

After building a basic Random Forest model, we improved performance through several advanced techniques.

### 🧠 Feature Engineering

Added normalized engagement metrics such as:

- `Likes per View`
- `Shares per View`
- `New Comments per View`

Additional features:

- Extracted **Publish Hour** from timestamps.
- Extracted **Day of Week** from timestamps.
- Created an **Engagement Level** feature using quartile-based bins.

### 🎯 Hyperparameter Tuning (Grid Search)

Optimized model parameters using `GridSearchCV` with 5-fold cross-validation.

Parameters tuned:

- `n_estimators`
- `max_depth`
- `min_samples_split`
- `min_samples_leaf`

### ⚔️ Model Comparison

We trained and compared multiple Machine Learning models:

- **Random Forest Regressor (Tuned)**
- **Gradient Boosting Regressor**
- **XGBoost Regressor**

#### 📊 Model Comparison Results (Sample)

| Model | R² Score | MSE |
|---|---:|---:|
| Random Forest (Tuned) | ~0.91 | ~0.41 |
| Gradient Boosting | ~0.89 | ~0.44 |
| XGBoost | ~0.90 | ~0.42 |

### 🔁 Cross-Validation

Used 5-fold cross-validation to evaluate model generalization and reduce the risk of overfitting.

```python
from sklearn.model_selection import cross_val_score

scores = cross_val_score(
    model,
    X,
    y,
    cv=5,
    scoring='r2'
)

print(scores)
```

### 💾 Final Model Export

Saved the best-performing model using Joblib for future use.

```python
import joblib

joblib.dump(model, "best_youtube_revenue_model.pkl")
```

> 📌 These enhancements helped improve model performance, robustness, and evaluation, making the predictive pipeline more reliable.

---

## 👨‍💻 Author

**Srijan**

Made with 💻 + 📊 + ☕
