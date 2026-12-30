# Forest Fire Weather Index Regression

A Flask demo that estimates the Fire Weather Index (FWI) using a Ridge regression model trained on the Algerian forest fires dataset. The notebook compares regression methods and exports the fitted model and feature scaler used by the web app.

![Flask App](Test%20Forest.png)

## Run locally

From the repository root, create a virtual environment and install the dependencies:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m flask --app application run
```

Open http://127.0.0.1:5000/predictdata to view the prediction form. Run from the repository root so the relative paths to `models/ridge.pkl` and `models/scaler.pkl` resolve correctly.

## How it works

- `notebook/Model_training.ipynb`: prepares the training data, removes correlated features, scales the inputs and compares regression models using MAE and R². It saves the Ridge model and scaler.
- `application.py`: loads the saved artifacts, scales nine numeric form inputs, predicts FWI and renders the result.
- `templates/home.html`: contains the prediction form.

The model expects the input features in this order: Temperature, RH, Ws, Rain, FFMC, DMC, ISI, Classes and Region. The training notebook encodes the class as 0 for not fire and 1 for fire. Use the numeric region encoding from the training data.

## Notes

- This is an educational regression demo, not an operational wildfire warning or safety system.
- Dependencies are not version-pinned; loading the saved scikit-learn pickle artifacts may require a compatible package version. Only load trusted pickle files.
- Use the Flask development server locally. The script's direct entry point enables debug mode; do not expose it to the public internet.
- The training notebook also uses matplotlib and seaborn for exploratory plots; install these separately if rerunning the notebook.
