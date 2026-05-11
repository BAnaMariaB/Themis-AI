# Themis-AI: Developer Salary Prediction Web App
Salary Predictore deployed as a web app

## Project Overview

Themis-AI is a machine learning project designed to predict yearly developer salaries using real-world survey data from the Stack Overflow Developer Survey.

The project combines:
- exploratory data analysis,
- machine learning model comparison,
- production-oriented ML pipelines,
- and a Django web application for deployment.

The project follows a production-ready structure with separated:
- data preparation,
- feature engineering,
- model training,
- inference,
- and deployment components.

---

# Project Objective

The goal of this project is to build a machine learning system capable of predicting developer yearly salaries based on:
- professional experience,
- education level,
- employment status,
- developer role,
- organization size,
- remote work status,
- geographic location,
- and industry.

The final objective is to deploy the trained model inside a Django web application where users can input professional information and receive salary predictions.

---

# Dataset

The project uses the Stack Overflow Developer Survey dataset.

Dataset location:

```text
data/raw/results.csv
```

Dataset characteristics:

```text
49,191 rows
172 columns
```

Target variable:

```text
ConvertedCompYearly
```

This variable represents yearly developer compensation converted into a common currency.

---

# Main Findings

## 1. Geography Strongly Influences Salary

Country was identified as one of the strongest predictive features.

Developers located in:
- United States
- Canada
- United Kingdom
- Germany

reported significantly higher salaries than developers located in:
- India
- Brazil
- Ukraine

---

## 2. Remote Work Correlates With Higher Compensation

Fully remote developers reported the highest median salaries.

Fully in-person workers reported the lowest salaries.

This suggests that remote work increases access to higher-paying international opportunities.

---

## 3. Experience Positively Impacts Salary

Professional experience demonstrated a clear positive relationship with yearly compensation.

However, the relationship is noisy and not strictly linear, indicating that:
- specialization,
- geography,
- and company characteristics

also strongly influence compensation.

---

## 4. Higher Education Generally Improves Compensation

Higher educational attainment generally corresponded to higher salaries.

Respondents holding:
- professional degrees,
- master’s degrees,
- bachelor’s degrees

reported higher median salaries than respondents with lower educational attainment.

---

# Models Evaluated

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| CatBoost | 26,442 | 38,862 | 0.5729 |
| XGBoost | 27,170 | 39,764 | 0.5529 |
| Linear Regression | 27,635 | 40,363 | 0.5393 |
| Random Forest | 29,714 | 42,354 | 0.4927 |

---

# Final Model Selection

## Selected Model: CatBoost Regressor

CatBoost achieved the best overall performance.

Reasons for selecting CatBoost:
- strongest R² score,
- lowest prediction errors,
- native handling of categorical variables,
- excellent performance on tabular survey datasets,
- reduced preprocessing requirements.

CatBoost was therefore selected as the final production model for deployment.

---

# Project Structure

```text
Themis-AI/
├── data/
│   ├── raw/
│   └── processed/
│
├── docs/
│
├── models/
│   ├── feature_metadata.json
│   └── salary_catboost_model.joblib
│
├── notebooks/
│   ├── 01_salary_prediction_prototype.ipynb
│   └── 02_salary_prediction_production_pipeline.ipynb
│
├── predictor/
│   ├── forms.py
│   ├── views.py
│   ├── urls.py
│   ├── models.py
│   ├── admin.py
│   └── templates/
│       └── predictor/
│           └── predict.html
│
├── salary_project/
│   ├── settings.py
│   ├── urls.py
│   ├── wsgi.py
│   └── asgi.py
│
├── src/
│   ├── data/
│   │   └── prepare_data.py
│   ├── features/
│   │   └── build_features.py
│   └── models/
│       ├── train_model.py
│       └── predict_model.py
│
├── manage.py
├── pyproject.toml
├── uv.lock
├── README.md
└── .gitignore
```

---

# Notebooks

## 1. Exploratory Prototype Notebook

```text
notebooks/01_salary_prediction_prototype.ipynb
```

This notebook contains:
- exploratory data analysis,
- salary distribution analysis,
- missing value analysis,
- feature exploration,
- model experimentation,
- and model comparison.

---

## 2. Production Pipeline Notebook

```text
notebooks/02_salary_prediction_production_pipeline.ipynb
```

This notebook simplifies the exploratory workflow into a production-oriented machine learning pipeline.

Main tasks:
- load data,
- clean target variable,
- preprocess features,
- train final CatBoost model,
- evaluate performance,
- save model artifacts,
- save feature metadata.

Generated artifacts:

```text
models/salary_catboost_model.joblib
models/feature_metadata.json
```

---

# Final Features Used

## Numerical Features

```text
WorkExp
YearsCode
```

## Categorical Features

```text
Age
EdLevel
Employment
DevType
OrgSize
RemoteWork
Country
Industry
```

## Target Variable

```text
ConvertedCompYearly
```

The target was log-transformed during training using:

```python
np.log1p(ConvertedCompYearly)
```

Predictions are converted back using:

```python
np.expm1(predictions)
```

---

# Setup Instructions

## 1. Clone Repository

```bash
git clone <repository-url>
cd Themis-AI
```

---

## 2. Create Virtual Environment

```bash
uv venv
source .venv/bin/activate
```

---

## 3. Install Dependencies

```bash
uv sync
```

If needed manually:

```bash
uv add django pandas numpy scikit-learn matplotlib joblib catboost xgboost mlflow gunicorn whitenoise python-decouple dj-database-url psycopg[binary]
```

Development tools:

```bash
uv add --dev black ruff jupyter
```

---

## 4. Configure Environment Variables

Create local environment file:

```bash
cp .env.example .env
```

Example:

```env
SECRET_KEY=change-this-secret-key
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1
```

---

# Running Jupyter Notebooks

```bash
uv run jupyter notebook
```

Open:
- `01_salary_prediction_prototype.ipynb`
- `02_salary_prediction_production_pipeline.ipynb`

---

# Running Django Development Server

Apply migrations:

```bash
uv run python manage.py migrate
```

Start server:

```bash
uv run python manage.py runserver
```

Open:

```text
http://127.0.0.1:8000/
```

---

# Running Production-Style Server

```bash
uv run gunicorn salary_project.wsgi:application --bind 0.0.0.0:8000
```

---

# Static Files

Collect static files:

```bash
uv run python manage.py collectstatic
```

Generated static files:

```text
staticfiles/
```

This folder should not be committed.

---

# Code Quality

Run Ruff:

```bash
uv run ruff check .
```

Run Black:

```bash
uv run black .
```

---

# Reproducibility

The project uses:
- `uv`
- `pyproject.toml`
- `uv.lock`

to ensure reproducible environments and dependency management.

---

# Deployment Plan

Planned deployment architecture:

```text
Django App
↓
Gunicorn
↓
Docker
↓
Azure App Service / Azure Container Apps
```

Kubernetes is currently unnecessary because the application is relatively small and does not require orchestration scaling.

---

# Future Improvements

Planned next steps:
1. Convert notebook logic into reusable Python scripts.
2. Integrate CatBoost model into Django views.
3. Improve frontend UI.
4. Add MLflow experiment tracking.
5. Implement SHAP explainability.
6. Add Docker support.
7. Deploy to Azure.
8. Optimize CatBoost hyperparameters.
9. Add API endpoints.
10. Implement feature importance dashboards.

---

# Current Status

Current project state:
- Django project initialized
- uv dependency management configured
- exploratory ML notebook completed
- production pipeline notebook completed
- CatBoost model trained and serialized
- feature metadata exported
- Django project structure prepared for deployment

---

# Final Conclusion

This project demonstrates a complete end-to-end machine learning workflow for developer salary prediction.

The exploratory analysis identified:
- geography,
- remote work status,
- experience,
- and education

as major salary-related factors.

Multiple regression models were evaluated, with CatBoost achieving the strongest performance.

The project is now transitioning from notebook experimentation into production-oriented Django integration and deployment.
