# Flight Fare Prediction

**Flight Fare Prediction** is a Flask-based web app and ML pipeline that predicts flight ticket prices from historical data. The repository contains code for data ingestion, transformation, model training, evaluation, experiment tracking (MLflow), and data versioning (DVC), plus a small web UI for demos.

**Built with**: Pandas, NumPy, scikit-learn, Flask, DVC, MLflow

**Status**: Prototype — model artifacts and experiment runs are stored under `mlruns/` and `Artifacts/`.

**Table of contents**

- **Project Overview**
- **Features**
- **Project Structure**
- **Quick Start**
- **Development**
- **Data & Training**
- **DVC & MLflow**
- **Docker**
- **Contributing**
- **License & Contact**

**Project Overview**

This repo demonstrates a reproducible ML workflow for predicting flight fares. It includes data pipelines (ingest → transform → train → evaluate), experiment tracking, and a Flask app to serve predictions.

**Features**

- Cleaned data pipeline and transformation code
- Model training and evaluation with recorded metrics (MAE, RMSE, R2)
- Experiment tracking with MLflow (`mlruns/`)
- Data versioning with DVC for large artifacts (`data/` and `Artifacts/`)
- Simple Flask UI to request predictions via web form

**Project Structure**

Top-level layout (key files and folders):

- [app.py](app.py) — Flask app entrypoint serving the web UI and prediction endpoint
- [Dockerfile](Dockerfile) — container image definition
- [dvc.yaml](dvc.yaml) — DVC pipeline definition
- [requirements.txt](requirements.txt) — Python dependencies
- [setup.py](setup.py) — package metadata
- [template.py](template.py) — inference helper (if present)
- [Artifacts/](Artifacts/) — stored model artifacts (tracked outside DVC in this repo)
- [mlruns/](mlruns/) — MLflow experiment runs and artifacts
- [Notebook_Experiments/](Notebook_Experiments/) — exploratory notebooks
- [Data/](Data/) — DVC-tracked data (contains `data.csv.dvc`)
- [src/FlightPricePrediction/](src/FlightPricePrediction/) — core package with pipeline components:
  - `components/Data_ingestion.py` — data download / read
  - `components/Data_transformation.py` — feature engineering
  - `components/Model_trainer.py` — training logic
  - `components/Model_evaluation.py` — evaluation and metrics
  - `pipeline/Training_pipeline.py` — orchestrates training
  - `pipeline/Prediction_pipeline.py` — inference pipeline
  - `utils/utils.py` — helpers (loaders, serializers)
- [templates/](templates/) and [static/](static/) — Flask templates and CSS for the UI

Full tree (abbreviated):

```
app.py
Dockerfile
dvc.yaml
requirements.txt
setup.py
template.py
Artifacts/
mlruns/
Notebook_Experiments/
Data/
src/FlightPricePrediction/
static/
templates/
```

Quick Start (local, development)

1. Create and activate a Python virtual environment (recommended):

   - `python -m venv .venv`
   - On Windows: `.\.venv\Scripts\activate`

2. Install dependencies:

   - `pip install -r requirements.txt`

3. (Optional) If you use DVC and remote storage, install and configure DVC:

   - `pip install dvc`
   - `dvc pull` (to fetch data and large artifacts if a remote is configured)

4. Run the Flask app for a quick demo:

   - `python app.py`
   - Open `http://127.0.0.1:5000` in your browser and use the form in `templates/form.html`.

Development commands

- Run training pipeline (example): `python -m src.FlightPricePrediction.pipeline.Training_pipeline`
- Run prediction pipeline: `python -m src.FlightPricePrediction.pipeline.Prediction_pipeline`
- List installed dependencies: `pip freeze`

Data & model training

- Raw and processed data is managed with DVC. The pointer file is at [Data/data.csv.dvc](Data/data.csv.dvc).
- Training code records experiments in MLflow under `mlruns/`. Check MLflow UI with:

  - `mlflow ui --backend-store-uri mlruns`
  - Open `http://127.0.0.1:5000` (default MLflow port is 5000; change with `--port` if needed)

DVC & MLflow notes

- If you plan to reproduce runs, ensure DVC remotes and MLflow tracking URIs are configured in your environment.
- Artifacts may be large; use `dvc pull` to fetch them before running evaluation or prediction that depends on them.

Docker

Build and run the provided image (if you prefer containers):

- Build: `docker build -t flight-app .`
- Run: `docker run -p 5000:5000 flight-app`

