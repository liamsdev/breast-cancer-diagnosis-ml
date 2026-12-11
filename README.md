# 🧬 Breast Cancer Diagnosis Classifier

> Breast cancer diagnosis classifier (tuned Random Forest on 21 features) with prediction probabilities in a Streamlit app.

A classification model that predicts whether a tumour is **benign or malignant** from 21 diagnostic features.
The best Random Forest model from tuning is deployed in a **Streamlit** app that shows the predicted class together with
its probabilities.

## Highlights
- Feature selection and model tuning in a Jupyter notebook
- Best model exported and served for live predictions
- Probability chart so the prediction is easy to interpret

> ⚠️ Educational project, not a medical tool.

## Tech
Python · Pandas · scikit-learn · Matplotlib · Streamlit

## Run locally

```bash
pip install -r requirements.txt
streamlit run app.py
```

---

<sub>Built by [William Luvianus](https://liamsdev.github.io) · Informatics @ Universitas Atma Jaya Yogyakarta</sub>
