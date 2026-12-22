# Mental Health Predictor

A machine learning project that predicts a likely mental health condition from the symptoms a user selects, and reports how confident the model is.

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-189FDD)
![License: MIT](https://img.shields.io/badge/License-MIT-green)

> **Disclaimer:** this project is for education only. It is not a medical diagnosis tool, and its output is not medical advice.

<p align="center">
  <img src="docs/images/prediction-gui.png" alt="Prediction interface: name, age, gender and a list of symptom checkboxes with a Predict button" width="820">
</p>

## Results

The dataset has **8,219 patient records** (after removing duplicates), **185 binary symptom features** and **22 classes**: 21 conditions plus *No illness*. Six models were trained on the same split and compared on test accuracy:

| Model | Test accuracy |
| --- | --- |
| **Support Vector Machine** | **97.7%** |
| K-Nearest Neighbors | 97.6% |
| Random Forest | 97.4% |
| XGBoost | 97.0% |
| Logistic Regression | 96.0% |
| Decision Tree | 83.3% |

The SVM is the model saved in `models/` and used by the prediction interface.

## What the notebook covers

1. **Data cleaning:** missing values and duplicate records.
2. **Exploratory analysis:** class distribution, symptom frequencies and a correlation heatmap.
3. **Preprocessing:** label encoding of the target and `StandardScaler` for the distance- and margin-based models.
4. **Model comparison:** the six models above, with classification reports.
5. **Persistence:** the model, scaler and label encoder saved with `joblib`.
6. **Interactive prediction:** an `ipywidgets` form that returns the predicted condition and its confidence.

<table>
<tr>
<td><img src="docs/images/disease-distribution.png" alt="Bar chart of records per condition: about 380 to 390 each, and about 120 for No illness"></td>
<td><img src="docs/images/class-balance.png" alt="Pie chart showing each condition at about 4.7 percent of the data"></td>
</tr>
<tr>
<td align="center"><sub>Records per condition</sub></td>
<td align="center"><sub>Classes are almost evenly balanced</sub></td>
</tr>
</table>

## Run it

You need Python 3.10 or newer.

```bash
git clone https://github.com/nouranelfeky33-a11y/Mental-Health-Predictor.git
cd Mental-Health-Predictor
pip install -r requirements.txt
jupyter notebook notebook/mental_health_predictor.ipynb
```

Run the cells from top to bottom. The last cell opens the prediction form.

## Project structure

```
Mental-Health-Predictor/
├── data/illness_dataset.csv        # symptoms (0/1) and the Disease label
├── models/                         # trained SVM, scaler and label encoder
├── notebook/mental_health_predictor.ipynb
├── docs/images/                    # screenshots used in this README
└── requirements.txt
```

## Next steps

- Cross-validation and hyperparameter tuning instead of a single split
- Explain predictions with SHAP
- A Streamlit web app so it runs without Jupyter

## Contact

**Nouran Ayman**, Computer Science student: [GitHub](https://github.com/nouranelfeky33-a11y) · [LinkedIn](https://www.linkedin.com/in/nouran-ayman-83444038b/)

Released under the [MIT License](LICENSE).
