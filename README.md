# 🚲 Velo availability: bike availability estimates for Rennes

A web app that estimates how many bikes and free docks you can expect at a bike-share station in Rennes, for a chosen station and date/time.

**[Live demo](https://velo-disponibility.onrender.com/)** (free hosting: the first load can take about a minute)

![App screenshot](docs/screenshot.png)

## What it does

- Pick a station and a local date/time, and get an estimated range of bikes and free docks.
- See how often the station was almost empty (0 to 2 bikes) or nearly full (0 to 4 free docks) in the collected data, and its usual range of free docks.
- See a Monday to Sunday comparison for the selected station (estimated weekday pattern).
- Use the same predictions through a REST API (FastAPI, interactive docs at `/docs`).

> **Note:** this is a learning project. The model estimates the *typical* availability for a station at a given time. It is not a live forecast and does not use the current state of the station.

## How it works

1. **Data:** station readings are collected from the Rennes Métropole open data API (`data.rennesmetropole.fr`, Le Vélo STAR stations) every 20 minutes and stored locally.
2. **Cleaning:** keep stations in operation, drop inconsistent rows (free docks + bikes ≠ total docks), convert timestamps to Paris time.
3. **Target:** the number of bikes is grouped into 3 classes: `0-2` (empty or almost empty), `3-10` and `11+`. One or two bikes may be gone by the time you arrive, so they are grouped with empty.
4. **Features:** station, its latitude and longitude, station capacity, hour of day, day of week and a weekend flag.
5. **Model:** a Random Forest classifier (scikit-learn), compared with simple baselines, logistic regression and a decision tree. Its settings are chosen on the last three training days, not on the test set.
6. **Serving:** FastAPI turns the predicted class and its probabilities into bike and free-dock ranges, using each station's capacity.
7. **Frontend and deployment:** a Vite web interface served by the same FastAPI app, packaged with Docker and deployed on Render.

## Results

Evaluated on a chronological split: the first 10 days with data are used for training (10,323 readings) and the last 3 for testing (2,609 readings). Macro F1 gives each class equal weight, because the classes are unbalanced.

| Model | Accuracy | Macro F1 |
|---|---|---|
| Baseline: always the most common class | 0.535 | 0.232 |
| Baseline: most common class per station | **0.619** | **0.503** |
| Baseline: most common class per station, hour and weekday | 0.504 | 0.417 |
| Logistic regression (balanced class weights) | 0.365 | 0.352 |
| Decision tree (balanced class weights) | 0.464 | 0.394 |
| Random Forest (used in the app) | 0.612 | 0.445 |

The Random Forest beats always predicting the most common class, but **not the simple station baseline**. With this little data, knowing the station is worth more than knowing the hour or weekday.

The model finds only 7% of the `0-2` readings in the test set. This is why the app also shows how often each station had 0 to 2 bikes.

A fourth "nearly full" class (0 to 4 free docks) was also tested. Only 3.6% of readings are nearly full, and the Random Forest without class weights never predicted it on the test set. With balanced class weights, about 88% of its "nearly full" predictions were wrong. The app shows each station's past share of nearly full readings instead.

### Choosing the features

I compared feature sets on the last three training days, without using the test set:

| Features | Accuracy | Macro F1 |
|---|---|---|
| **All 7 features (used in the app)** | 0.571 | 0.423 |
| Without day of week | 0.564 | 0.431 |
| Without latitude and longitude | 0.561 | 0.365 |
| Station, capacity, hour, weekend | 0.571 | 0.420 |
| Station, hour, weekend | 0.561 | 0.359 |

I kept all seven. Demand may differ from one day to another, so the model needs the day of week, and using it without the location lowered macro F1. The differences are small, and ten training days are too few to prove a weekday pattern, so this should be checked again with more data.

The number of bikes is not a feature, because it is what the model predicts.

### What I learned: the split matters

An earlier version of this README reported 0.727 accuracy, with 7 classes and a random split. Readings are taken every 20 minutes, so 90% of the random test rows had a training reading from the same station less than 25 minutes away. The model could mostly copy a nearby answer. With the same 7 classes and a chronological split, accuracy fell to 0.383, below always predicting the most common class (0.527).

I kept the chronological split, because the app has to predict days it has not seen. The 3-class scores above should not be compared directly with the 7-class ones: 3 classes are easier to predict.

## Limitations
- **Short history:** the data covers 13 days (9 to 22 October 2026, with 17 October missing) and 56 stations. Weekly patterns and rare days (holidays, events, bad weather) are not well represented.
- **Missing hours:** there are no readings for 22:00-00:59, 03:00-05:59 or 07:00-09:59. Predictions for these hours are guesses based on other hours.
- **Small test set:** the test days are a Tuesday, a Wednesday and a Thursday, so weekends are not tested.
- **Weak weekday patterns:** the training data has each weekday only once or twice, so a difference between two days may come from one unusual day.
- **Simple features:** no weather, no holidays, no recent values of the station. The model cannot react to what is happening right now.
- **Ranges, not exact counts:** the output is a class converted to a range.

## Project layout

```
api/            FastAPI service (predictions, stations, weekly comparison)
frontend/       Vite web interface
src/            feature and model code (training script)
notebooks/      data cleaning and model evaluation
tests/          automated tests
data/           collected readings and prepared datasets
models/         saved model (created by training)
Dockerfile      image with API, frontend and model
render.yaml     Render deployment blueprint
collector/      Docker service that polls the open data API every 20 minutes
```


## Run it locally

Requirements: Python 3.12 or newer, Node.js 20 or newer.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

**1. Prepare the data and compare models**

Run all cells in `notebooks/data_cleaning.ipynb`. The last cell saves `data/clean.parquet`, `data/train.parquet` and `data/test.parquet`. Then open `notebooks/model_evaluation.ipynb` to compare the models.

**2. Train the model used by the API**

```bash
python -m src.train
```

This loads `data/train.parquet` and saves `models/availability_classifier.joblib`. Use `--train-data` and `--model-output` to choose other paths.

**3. Start the API**

```bash
uvicorn api.main:app --reload
```

Open http://127.0.0.1:8000/docs.

**4. Start the frontend (development)**

```bash
cd frontend
npm install
npm run dev
```

Open the URL printed by Vite (usually http://localhost:5173). If the API runs on another address, copy `frontend/.env.example` to `frontend/.env.local`, set `VITE_API_URL`, and restart Vite.

## API

| Endpoint | Description |
|---|---|
| `GET /stations` | list of stations |
| `POST /predict` | estimate for one station at one time |
| `POST /predict/day` | 24-hour estimates for a specific date |
| `POST /predict/week` | average estimate for each day, Monday to Sunday, at a station |

Example request:

```json
{
  "station_id": 5505,
  "requested_at": "2026-10-28T15:00:00+01:00"
}
```

The response gives the predicted class, bike and free-dock ranges, the station capacity, and `low_bikes_share`: the share of past readings where the station had 0 to 2 bikes. `nearly_full_share` is the same for 0 to 4 free docks, and `usual_free_slots` covers the middle 80% of past free-dock counts. Estimated bikes and free docks add up to the capacity.

## Docker and deployment

```bash
docker build -t velo-disponibility .
docker run --rm -p 8000:8000 velo-disponibility
```

Open http://localhost:8000. The image builds the frontend and serves it from FastAPI, together with the model and station metadata.

To deploy on Render, connect this repository as a Blueprint. Render reads `render.yaml` and builds the Dockerfile. The free plan sleeps after inactivity and is meant for hobby projects, not production.

## Possible next steps

- Add weather and holiday features.
- Add recent station values to estimate short-term availability.
- Track experiments and add model monitoring.

## Tech stack

Python · pandas · scikit-learn · FastAPI · Vite · Docker · Render