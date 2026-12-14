<div align="center">

# 🫀 CardioTrack

**Twelve clinical values in. A heart-failure risk verdict out — in under a second.**

A full-stack machine-learning app that estimates a patient's risk of a fatal heart-failure event,<br/>
powered by a stacked ensemble of three models and served through a clean, responsive web interface.

<br/>

### [🌐 Try the Live App →](https://heartfailure-risk-prediction.netlify.app/)

<br/>

<img src="docs/screenshots/home.png" alt="CardioTrack home screen" width="900"/>

</div>

<br/>

## ⚡ At a Glance

| | |
|---|---|
| **Problem** | Spotting heart-failure patients at high risk early, from routine clinical measurements |
| **Approach** | Stacking ensemble — Random Forest + Gradient Boosting + SVM, combined by a Logistic Regression meta-learner |
| **Input** | 12 clinical parameters (labs, vitals, comorbidities, follow-up period) |
| **Output** | `High Risk` / `Low Risk` label plus the model's predicted probability |
| **Stack** | React · TypeScript · Tailwind CSS → Flask REST API → scikit-learn |
| **Live Demo** | [heartfailure-risk-prediction.netlify.app](https://heartfailure-risk-prediction.netlify.app/) |

<br/>

## 🎬 See It in Action

<table>
  <tr>
    <td width="74%"><img src="docs/screenshots/form-filled.png" alt="Patient parameters form"/></td>
    <td width="26%"><img src="docs/screenshots/mobile.png" alt="Mobile view"/></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Patient Medical Parameters</b> — numeric fields with typical ranges, Yes/No dropdowns for conditions</sub></td>
    <td align="center"><sub><b>Fully responsive</b> — mobile layout</sub></td>
  </tr>
</table>

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/result-high-risk.png" alt="High risk result"/></td>
    <td width="50%"><img src="docs/screenshots/result-low-risk.png" alt="Low risk result"/></td>
  </tr>
  <tr>
    <td align="center"><sub>🔶 <b>High Risk</b> — predicted probability 98.7%</sub></td>
    <td align="center"><sub>🟢 <b>Low Risk</b> — predicted probability 1.2%</sub></td>
  </tr>
</table>

<br/>

## 🧭 How a Prediction Travels

```mermaid
flowchart LR
    A["🧑‍⚕️ User fills<br/>12 parameters"] --> B["✅ Client-side<br/>validation"]
    B --> C["📡 POST /predict<br/>(JSON)"]
    C --> D["📐 StandardScaler"]
    D --> E["🌲 Random Forest"]
    D --> F["📈 Gradient Boosting"]
    D --> G["🧮 SVM"]
    E & F & G --> H["⚖️ Logistic Regression<br/>meta-learner"]
    H --> I["🎯 Prediction +<br/>probability"]
    I --> J["🖥️ Risk card<br/>≥ 50% → High Risk"]
```

<br/>

## 🧠 The Model

The backend loads two pre-trained artifacts with `joblib`:

| File | What it is |
|---|---|
| `best_model.pkl` | `StackingClassifier` — base learners **RandomForestClassifier**, **GradientBoostingClassifier** and **SVC**, stacked under a **LogisticRegression** final estimator |
| `scaler.pkl` | `StandardScaler` fitted on the 12 training features, applied before every prediction |

Stacking lets each base model capture a different view of the data — tree-based splits, sequential error correction and margin-based boundaries — while the meta-learner learns how much to trust each one.

### Clinical features

| Feature | Type | Range shown in UI |
|---|---|---|
| Age | years | 40 – 95 |
| Anaemia | Yes / No | — |
| Creatinine Phosphokinase | mcg/L | 23 – 7861 |
| Diabetes | Yes / No | — |
| Ejection Fraction | % | 14 – 80 |
| High Blood Pressure | Yes / No | — |
| Platelets | kiloplatelets/mL | 25,100 – 850,000 |
| Serum Creatinine | mg/dL | 0.5 – 9.4 |
| Serum Sodium | mEq/L | 113 – 148 |
| Sex | Male / Female | — |
| Smoking | Yes / No | — |
| Follow-up Period | days | 4 – 285 |

<br/>

## 🔌 API Reference

**Base URL:** `http://127.0.0.1:5000`

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/` | Health check — `{"message": "Heart Disease Prediction API is running!"}` |
| `POST` | `/predict` | Returns the prediction for one patient |

<details>
<summary><b>Example request & response</b></summary>

```bash
curl -X POST http://127.0.0.1:5000/predict \
  -H "Content-Type: application/json" \
  -d '{
        "age": 75, "anaemia": 0, "creatinine_phosphokinase": 582,
        "diabetes": 0, "ejection_fraction": 20, "high_blood_pressure": 1,
        "platelets": 265000, "serum_creatinine": 1.9, "serum_sodium": 130,
        "sex": 1, "smoking": 0, "time": 4
      }'
```

```json
{
  "prediction": 1,
  "probability": 0.9867
}
```

- `prediction` — `1` = death event predicted, `0` = not predicted
- `probability` — model probability of the death event (4 decimals)
- Binary fields use `1` = Yes / Male, `0` = No / Female
- Invalid or missing input returns **HTTP 400** with `{"error": "..."}`

</details>

<br/>

## 🛠️ Tech Stack

| Layer | Technologies |
|---|---|
| **Frontend** | React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui (Radix UI), lucide-react, React Router, TanStack Query |
| **Backend** | Python, Flask, Flask-CORS, Gunicorn |
| **Machine Learning** | scikit-learn, pandas, NumPy, joblib |

<br/>

## 🚀 Run It Locally

**Prerequisites:** Python 3.9+ and Node.js 18+

**1 · Start the API**

```bash
cd cardio_backend
pip install -r requirements.txt
python app.py                 # runs on http://127.0.0.1:5000
```

**2 · Start the web app** (in a second terminal)

```bash
cd cardio_frontend
npm install
npm run dev                   # opens on http://localhost:8080
```

**Production**

```bash
# Backend
cd cardio_backend && gunicorn app:app

# Frontend — point it at your deployed API, then build
cd cardio_frontend
echo "VITE_API_BASE_URL=https://your-api-url" > .env
npm run build                 # static output in dist/
```

<br/>

## 📂 Project Structure

```
CARDIOTRACK_MAIN/
├── cardio_backend/
│   ├── app.py                  # Flask API — /  and  /predict
│   ├── best_model.pkl          # Trained stacking ensemble
│   ├── scaler.pkl              # Fitted StandardScaler
│   └── requirements.txt
│
└── cardio_frontend/
    ├── src/
    │   ├── components/
    │   │   ├── HeartFailurePredictionForm.tsx   # Form, validation, API call, results
    │   │   └── ui/                              # shadcn/ui components
    │   ├── pages/                               # Index & NotFound routes
    │   ├── App.tsx
    │   └── main.tsx
    ├── vite.config.ts
    └── package.json
```

<br/>

## ✨ Highlights

- **Ensemble learning** — three different model families stacked for one prediction
- **Consistent preprocessing** — the same fitted scaler and feature order used in training is applied at inference
- **Input validation** — every field is required and numeric values must be valid, non-negative numbers
- **Clear feedback** — loading state, toast notifications, and colour-coded High / Low risk cards
- **Configurable API URL** — switch environments with a single `VITE_API_BASE_URL` variable
- **Responsive UI** — one, two or three-column form layout depending on screen size

<br/>

> [!IMPORTANT]
> CardioTrack is an educational project. Its predictions are for informational purposes only and are **not** a substitute for professional medical advice, diagnosis or treatment.

<div align="center">
<br/>
<sub>Built with ❤️ by <b>Kaviyasudhan</b></sub>
</div>
