---
title: DermReason
emoji: dermoscopy
colorFrom: green
colorTo: blue
sdk: streamlit
sdk_version: 1.40.0
app_file: app.py
pinned: false
---

# DermReason v5

Educational prototype for skin lesion classification. It is not a medical device or diagnosis. Do not upload real patient data to a public demo.

Notebook dependencies: run `python -m pip install -r requirements-notebook.txt` in VS Code. The app uses `requirements.txt`.

## Training and model files

The dataset is needed only to train the models. The app needs the four trained artifacts in `models/`:

- `results_v5.json`
- `fx_effv2s_best.pth`
- `fx_convnext_t_best.pth`
- `fx_convnext_s_best.pth`

Recommended workflow: run `depi-grad.ipynb` in Kaggle with HAM10000 attached, then download `dermreason_models.zip` from the notebook output and extract it into this project folder. It contains the four files under `models/`. Kaggle cannot write directly to a Windows `C:\` folder. The notebook also writes directly to the project's `models/` folder if run on Windows, but the dataset must then be available locally and `INPUT_ROOT` in the notebook must point to it.

## Run the app locally

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
streamlit run app.py
```

The app uses the GPU if available. On CPU, select Fast or Balanced in the sidebar. If model files are stored in a Hugging Face model repository instead, set `HF_MODEL_REPO` to `owner/repository` before launching.

## Notes

- Trained on HAM10000 dermoscopy images; not validated on phone photos, other skin tones or other devices.
- Patient metadata is optional.
- Consult a dermatologist for skin concerns.