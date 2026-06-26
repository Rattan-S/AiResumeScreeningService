# AI Resume Screening Service

This project demonstrates an AI-based resume screening system built in Python. It trains a logistic regression model on candidate resume data and exposes a simple Flask API to return sample data, explain features, and predict whether a candidate should be shortlisted.

## Files

- `ai_resume_screening.csv` - dataset used for model training
- `Assignment2_Rattan_Singh_Service.ipynb` - training code, model creation, and Flask API implementation
- `Assignment2_Rattan_Singh_ConsumerService.ipynb` - consumer notebook that calls the API endpoints and displays results

## Features

- Data preprocessing and encoding for education level and categorical values
- Logistic Regression model training and evaluation
- REST API with endpoints:
  - `GET /ai_resume_screening/sample` - returns a sample input record
  - `GET /ai_resume_screening/explain` - returns feature explanations
  - `POST /ai_resume_screening/evaluate` - predicts if a candidate should be shortlisted

## Requirements

- Python 3.8+
- pandas
- numpy
- scikit-learn
- Flask
- requests

## Setup

1. Create a virtual environment (recommended):
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```
2. Install required packages:
   ```bash
   pip install pandas numpy scikit-learn flask requests
   ```
3. Start Jupyter Notebook in this folder:
   ```bash
   jupyter notebook
   ```

## Run the service

1. Open `Assignment2_Rattan_Singh_Service.ipynb`.
2. Run the cells in order to train the model and start the Flask web service.
3. The service will run locally at `http://127.0.0.1:5000`.

## Test the API

Use `Assignment2_Rattan_Singh_ConsumerService.ipynb` to test the API:
- `GET /ai_resume_screening/sample`
- `GET /ai_resume_screening/explain`
- `POST /ai_resume_screening/evaluate` with candidate JSON payloads

### Example payload for `/evaluate`

```json
{
  "years_experience": 7,
  "skills_match_score": 92.5,
  "education_level": 1,
  "project_count": 15,
  "resume_length": 620,
  "github_activity": 430
}
```

The API returns `1` if the candidate is shortlisted and `0` if not.

## Notes

- `education_level` is encoded as: `0=High School`, `1=Bachelors`, `2=Masters`, `3=PhD`.
- The project is intended for academic demonstration of a machine learning pipeline combined with a REST service.
