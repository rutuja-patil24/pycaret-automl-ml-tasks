<div align="center">

# ⚡ PyCaret AutoML: 7 Machine Learning Tasks

**Classification, regression, clustering, anomaly detection, association rules and time-series forecasting with low-code AutoML, plus Gradio web apps**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyCaret](https://img.shields.io/badge/PyCaret-00A3E0?style=flat-square)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Gradio](https://img.shields.io/badge/Gradio-F97316?style=flat-square)
![Google Colab](https://img.shields.io/badge/Google_Colab-F9AB00?style=flat-square&logo=googlecolab&logoColor=white)

🎥 [PyCaret demo](https://youtu.be/OKeiETt0dFU) · [Gradio demo](https://youtu.be/O31ph1AGWAc)

</div>

---

## 💡 About

[PyCaret](https://pycaret.org/) is a low-code AutoML library: a few lines of code set up preprocessing, train and compare many models, and produce evaluation plots. This repo uses it to work through **seven different kinds of machine learning problems** end to end, using PyCaret's example datasets, and then puts three trained models behind simple **Gradio** web interfaces.

---

## 📊 At a glance

| Task | Notebook | Dataset | What's done | Best result |
|---|---|---|---|---|
| ✅ Binary classification | [Binary classification](classification-regression/A_Binary_Classification.ipynb) | Bank marketing | Compare models, evaluate | **LightGBM**, 91.0% accuracy |
| 🔢 Multiclass classification | [Multiclass classification](classification-regression/A_Multiclass_Classification.ipynb) | Glass types | Compare models, evaluate | **Extra Trees**, 77.2% accuracy |
| 📈 Regression | [Regression](classification-regression/A_Regression.ipynb) | Bike rentals | Compare models, CatBoost | **CatBoost**, MAE 24.8 rentals |
| 🫧 Clustering | [Clustering](clustering-anomaly/B_Clustering.ipynb) | Elections | K-Means and Mean Shift | Cluster plots |
| 🚨 Anomaly detection | [Anomaly detection](clustering-anomaly/C_Anomaly_Detection.ipynb) | PyCaret anomaly data | Isolation Forest | Flagged outliers |
| 🛒 Association rules | [Association rules](association-rules/D_Association_Rules_Mining.ipynb) | Online retail (Germany) | Apriori with mlxtend | Frequent itemsets and rules |
| ⏱️ Time series | [Without extra variables](time-series/E_Time__Series__Forecasting__Univariate_without_Exogenous_Variables.ipynb) | Airline passengers | Compare forecasting models | Forecast plots |
| ⏱️ Time series | [With extra variables](time-series/E_Time_Series_Forecasting__Univariate_with_Exogenous_Variables.ipynb) | Air quality | Forecasting with exogenous variables | Forecast plots |

Best results are the top rows of PyCaret's model-comparison tables (cross-validated) in each notebook.

---

## 🌐 Gradio web apps

Folder: [`gradio-apps`](gradio-apps) · 🎥 [Demo video](https://youtu.be/O31ph1AGWAc)

Each notebook trains a decision-tree model with PyCaret and turns it into a **Gradio** web form with PyCaret's `create_app`, so predictions can be made by filling in fields in a browser.

| App | Dataset | Predicts |
|---|---|---|
| [Diamond prices](gradio-apps/Gradio_1.ipynb) | Diamonds | Price |
| [Diabetes](gradio-apps/Gradio_Ex_1_Diabetes_Dataset.ipynb) | Diabetes | Whether a patient has diabetes |
| [Car prices](gradio-apps/Gradio_Ex_2_Car_Price.ipynb) | Automobile | Price |

---

## 🗂️ Repository layout

```
pycaret-automl-ml-tasks/
├── classification-regression/   # binary, multiclass, regression
├── clustering-anomaly/          # K-Means, Mean Shift, Isolation Forest
├── association-rules/           # Apriori market-basket analysis
├── time-series/                 # forecasting with and without exogenous variables
└── gradio-apps/                 # 3 models served as Gradio web apps
```

## ▶️ Running the notebooks

Open any notebook in Google Colab and run all cells. PyCaret installs in the first cell, and the datasets load from PyCaret's built-in examples. The Gradio notebooks print a public link to try the app.

---

🔗 **See also:** [autogluon-automl-tutorials](https://github.com/rutuja-patil24/autogluon-automl-tutorials): AutoGluon across tabular, text, image, multimodal and time-series tasks
