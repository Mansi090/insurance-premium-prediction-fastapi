# Insurance Premium Prediction API

A FastAPI service that predicts a person's insurance premium category from a trained scikit-learn model.

## What it does

- **Checks every input** with Pydantic, so an impossible age or an unknown occupation is rejected.
- **Works out the model's features for you:** BMI, age group, lifestyle risk and city tier.
- **Returns the category, a confidence score** and the probability of every category.
- **Has a `/health` endpoint** that reports the model version and whether it loaded.

## Endpoints

| Method | Path | Purpose |
|---|---|---|
| GET | `/` | Welcome message |
| GET | `/health` | Service and model status |
| POST | `/predict` | Predict a premium category |

## Run it

```bash
docker build -t insurance-api .
docker run -p 8000:8000 insurance-api
```

Then open `http://localhost:8000/docs` to try it in the browser.

## Example request

```bash
curl -X POST http://localhost:8000/predict \
  -H "Content-Type: application/json" \
  -d '{"age": 30, "weight": 70, "height": 1.72, "income_lpa": 12, "smoker": false, "city": "Mumbai", "occupation": "private_job"}'
```
