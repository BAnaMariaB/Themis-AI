# Themis-AI: Developer Salary Prediction Web App
Salary Predictore deployed as a web app
## Project Overview
Themis-AI is a machine learning project designed to predict yearly developer salaries using real-world survey data from the Stack Overflow Developer Survey. The project combines a complete machine learning workflow with a Django web application, making it suitable both as a data science prototype and as a deployment-ready web app.
The project follows a production-oriented structure with separated data preparation, feature engineering, model training, inference, documentation, and web application components.
## Objective
The main objective of this project is to build a salary prediction system capable of estimating a developer’s yearly compensation based on professional, educational, geographical, and workplace-related information.
The final system aims to:
- analyze salary patterns in developer survey data;
- identify important salary-related factors;
- compare multiple regression models;
- select the best-performing model;
- save the final model for production use;
- integrate the model into a Django web application.
## Dataset
The project uses a Stack Overflow Developer Survey dataset stored locally as:
```text
data/raw/results.csv

The dataset contains:

49,191 rows
172 columns

The prediction target is:

ConvertedCompYearly

This variable represents the respondent’s yearly compensation converted into a common currency.

Main Findings

Exploratory data analysis showed that developer salaries are influenced by several major factors.

Work experience has a generally positive relationship with salary, but the relationship is noisy and not strictly linear. Geography appears to be one of the strongest salary predictors, with developers in the United States, Canada, and the United Kingdom reporting much higher median salaries than developers in countries such as India, Brazil, and Ukraine.

Remote work status also showed a strong relationship with salary. Fully remote developers reported higher median salaries than hybrid or fully in-person workers. Education level was also associated with compensation, although the effect was less extreme than geography or remote work.

Models Tested

Four regression models were trained and evaluated:

Model	MAE	RMSE	R²
CatBoost	26,442	38,862	0.5729
XGBoost	27,170	39,764	0.5529
Linear Regression	27,635	40,363	0.5393
Random Forest	29,714	42,354	0.4927

CatBoost achieved the best overall performance and was selected as the final production model.

Why CatBoost Was Selected

CatBoost was chosen because it performed best across all evaluation metrics and handles categorical variables efficiently. This is important because the dataset contains many categorical survey variables such as country, education level, developer role, remote work status, and industry.

Unlike models that require extensive one-hot encoding, CatBoost can work directly with categorical features after basic preprocessing. This makes it especially suitable for structured tabular datasets such as developer survey data.

Project Structure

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
├── .env.example
├── .env.prod.example
├── .gitignore
└── README.md

Notebooks

1. Exploratory Prototype Notebook

notebooks/01_salary_prediction_prototype.ipynb

This notebook contains the exploratory data science workflow.

It includes:

* data loading;
* target variable analysis;
* missing value analysis;
* salary outlier filtering;
* salary distribution visualization;
* salary by experience analysis;
* salary by education analysis;
* salary by remote work analysis;
* salary by country analysis;
* model training;
* model comparison;
* final model selection.

2. Production Pipeline Notebook

notebooks/02_salary_prediction_production_pipeline.ipynb

This notebook simplifies the exploratory workflow into a cleaner production-oriented pipeline.

It includes:

* loading the dataset;
* selecting final features;
* cleaning the salary target;
* preparing numerical and categorical features;
* training the final CatBoost model;
* evaluating the model;
* saving the trained model;
* saving feature metadata;
* testing a single prediction.

The production notebook generates:

models/salary_catboost_model.joblib
models/feature_metadata.json

Selected Features

The final model uses the following features.

Numerical Features

WorkExp
YearsCode

Categorical Features

Age
EdLevel
Employment
DevType
OrgSize
RemoteWork
Country
Industry

Target Variable

ConvertedCompYearly

The salary target is log-transformed during training using:

np.log1p(ConvertedCompYearly)

Predictions are converted back to the original salary scale using:

np.expm1(prediction)

Setup Instructions

1. Clone the Repository

git clone <your-repository-url>
cd Themis-AI

2. Create and Activate Virtual Environment

uv venv
source .venv/bin/activate

3. Install Dependencies

uv sync

If dependencies need to be added manually:

uv add django pandas numpy scikit-learn matplotlib joblib catboost xgboost mlflow gunicorn whitenoise python-decouple dj-database-url psycopg[binary] sphinx

Development tools:

uv add --dev ruff black jupyter

4. Create Environment File

Create a local .env file:

cp .env.example .env

Example local .env:

SECRET_KEY=change-this-to-a-long-random-secret-key
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1

Running the Notebooks

Start Jupyter:

uv run jupyter notebook

Then open:

notebooks/01_salary_prediction_prototype.ipynb
notebooks/02_salary_prediction_production_pipeline.ipynb

Running the Django App

Apply migrations:

uv run python manage.py migrate

Start the development server:

uv run python manage.py runserver

Open:

http://127.0.0.1:8000/

Production-Style Local Server

For a production-style local test, use Gunicorn instead of Django’s development server:

uv run gunicorn salary_project.wsgi:application --bind 0.0.0.0:8000

Static Files

Collect static files with:

uv run python manage.py collectstatic

Generated static files are stored in:

staticfiles/

This folder should not be committed to Git.

Code Quality

This project uses Ruff and Black for code quality and formatting.

Run Ruff:

uv run ruff check .

Run Black:

uv run black .

Git and Versioning

The project uses Git and GitHub for versioning and collaboration.

The repository should track:

source code
notebooks
configuration examples
model training scripts
documentation

The repository should not track:

.env
db.sqlite3
__pycache__/
staticfiles/
data/raw/
data/processed/
large model artifacts if not required

Reproducibility

Dependency management is handled with uv.

Important files:

pyproject.toml
uv.lock
.python-version

These files help ensure that all team members use the same Python environment and package versions.

Deployment Plan

The project is designed to be deployment-ready with Django, Gunicorn, WhiteNoise, and environment-based settings.

The recommended deployment path is:

Django app
↓
Gunicorn production server
↓
Docker container
↓
Azure App Service or Azure Container Apps

Kubernetes is not currently necessary for this project because the app is small and does not yet require complex orchestration.

Future Work

Next development steps include:

1. Convert the production notebook into reusable Python scripts.
2. Implement src/models/train_model.py.
3. Implement src/models/predict_model.py.
4. Connect the saved CatBoost model to the Django prediction form.
5. Improve frontend styling.
6. Add MLflow experiment tracking.
7. Add feature importance analysis.
8. Add SHAP explainability.
9. Add Docker support.
10. Deploy the app to Azure.

Current Status

The project currently includes:

* Django project setup;
* uv dependency management;
* production-ready project structure;
* exploratory salary prediction notebook;
* production pipeline notebook;
* trained CatBoost model;
* saved feature metadata;
* initial Django app structure;
* deployment-oriented settings with environment variables.

Final Conclusion

This project demonstrates a complete machine learning workflow for developer salary prediction. The exploratory analysis identified geography, remote work status, experience, and education as important salary-related factors. Multiple regression models were tested, and CatBoost achieved the best overall performance.

The project is now ready to move from notebook-based experimentation into production code and Django web application integration.

Then save and run:
```bash
git status

Then commit:

git add .
git commit -m "Add salary prediction project setup and documentation"