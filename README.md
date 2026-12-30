# Lung cancer survey classifier

An educational React and FastAPI app that compares Random Forest and XGBoost predictions from the same questionnaire. It was built to study model behavior on a small survey dataset. It cannot diagnose lung cancer.

| Sign in | Create an account |
| --- | --- |
| ![Login screen](docs/login.png) | ![Registration screen](docs/register.png) |

## Evaluation

The [saved notebook](Lung%20Cancer.ipynb) reports the following rounded accuracies on **78 test examples**.

| Model | Test accuracy |
| --- | ---: |
| Random Forest | 92% |
| XGBoost | 94% |

The two-point difference comes from a single small test split. The results do not establish clinical performance or how well either model would work on a different population.

## Authentication

- Users register with a username, full name, email, and password, and log in to receive a JWT access token.
- Passwords are hashed with PBKDF2-HMAC (SHA-256, 300,000 iterations) and a per-user random salt — no plaintext or reversible storage.
- JWT tokens (2-hour expiry) are issued on login/register and required as a Bearer token to call `/predict`, so predictions are only available to logged-in users.
- User records are stored in a local SQLite database (`backend/users.db`).

## Pipeline Steps

1. Data loading and inspection
2. Handling missing values and data types
3. Exploratory Data Analysis (EDA) with visualisations
4. Feature engineering and selection (incl. an Anxiety × Yellow Fingers interaction term)
5. Model training (Random Forest vs XGBoost)
6. Performance evaluation and comparison
7. Model loading from the bundled joblib files in `backend/models`
8. Serving via a FastAPI backend (with JWT-protected endpoints) and a React frontend for interactive, authenticated predictions

## Tech Stack

**Modeling**
- Python, Jupyter Notebook
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-Learn, XGBoost

**Application**
- Backend: FastAPI, SQLite, python-jose (JWT), Joblib
- Frontend: React (Vite)

## Dataset

Kaggle — Clinical lung cancer survey dataset  
🔗 https://www.kaggle.com/datasets/aagambshah/lung-cancer-dataset

## Setup

Clone the repo and install all dependencies (covers notebook, backend, and modeling):

```bash
git clone https://github.com/Prasidda14/Lung-Cancer-Prediction
cd Lung-Cancer-Prediction
pip install -r requirements.txt
```

### Model Training / Notebook
```bash
jupyter notebook "Lung Cancer.ipynb"
```

### Backend
```bash
cd backend
uvicorn main:app --reload
```
Set a `JWT_SECRET` environment variable in production — the app falls back to a development default otherwise.

### Frontend
```bash
cd frontend
npm install
npm run dev
```

## Disclaimer

This tool is for educational purposes only and is not a substitute for 
professional medical diagnosis.

## Author

**Prasidda Khadka** · [LinkedIn](https://www.linkedin.com/in/prasidda-khadka/) · [GitHub](https://github.com/Prasidda14)
