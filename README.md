# Credit Risk Modelling

A Streamlit app that estimates loan default probability from applicant and loan details. It also converts the estimated probability into a credit score (300–900) and a rating: Poor, Average, Good, or Excellent.

## Features

- Enter applicant age, income, loan amount, and loan tenure.
- Provide delinquency, credit utilization, and open account details.
- Choose residence type, loan purpose, and loan type.
- View the estimated default probability, credit score, and rating.

## Requirements

- Python 3.10 or later
- The packages listed in [`requirements.txt`](requirements.txt)
- The saved model bundle at `artifacts/model_data.joblib`

## Run locally

Clone the repository and open a terminal in the project directory:

```bash
git clone https://github.com/<your-username>/<your-repository>.git
cd <your-repository>
python -m venv .venv
```

Activate the virtual environment:

```bash
# Windows PowerShell
.venv\Scripts\Activate.ps1

# macOS or Linux
source .venv/bin/activate
```

Install dependencies and start the app:

```bash
python -m pip install -r requirements.txt
streamlit run main.py
```

Streamlit will print a local URL to open in your browser, usually `http://localhost:8501`.

## Project files

```text
.
├── artifacts/
│   └── model_data.joblib  # Serialized model, scaler, and feature metadata
├── main.py                # Streamlit user interface
├── prediction_helper.py   # Input preparation and prediction logic
├── requirements.txt       # Python dependencies
└── README.md
```

## Model artifact

The app loads `artifacts/model_data.joblib` when `prediction_helper.py` is imported. Keep this file at that path when running or deploying the app. The artifact contains the trained estimator, scaler, feature list, and columns to scale. The training data and training process are not included in this repository, so this README does not describe model training or claim validation results.

## Notes

- Income and loan amount are entered as numeric values in the same units expected by the model.
- The loan-to-income ratio is calculated as loan amount divided by income; it is set to zero when income is zero.
- This is a demonstration tool, not financial advice or a substitute for a lender's underwriting process. Predictions depend on the supplied model artifact and inputs.

## License

See [`LICENSE`](LICENSE).
