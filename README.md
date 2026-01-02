## Project Overview
Obesity is a complex health challenge influenced by lifestyle and genetics. This project provides an **end-to-end Machine Learning solution** designed to predict obesity risk levels based on personal data.

The goal is to move beyond simple BMI calculations by analyzing complex eating habits and physical conditions, offering users immediate insights through an interactive web application.

## Key Features
* **High-Accuracy Prediction:** Identifying 7 distinct weight categories with **~93% accuracy**.
* **Full-Stack Pipeline:** Integrates data analysis, API development, and frontend implementation.
* **Interactive Dashboard:** User-friendly interface built with Streamlit.
* **Real-time Inference:** Fast prediction serving using FastAPI.

## Tech Stack
* **Core:** Python 3.x
* **Data Science:** Pandas, NumPy, Scikit-Learn, XGBoost, Random Forest
* **Backend & API:** FastAPI, Pydantic
* **Frontend:** Streamlit
* **Visualization:** Matplotlib, Seaborn

## Methodology & Results

**1. Data Analysis & Modeling**
The workflow started with Exploratory Data Analysis (EDA) on lifestyle data (eating habits, transportation, etc.). I compared two robust algorithms:
* **Random Forest Classifier:** Achieved the best performance with **92.89% accuracy**.
* **XGBoost Classifier:** Followed closely with **91.94% accuracy**.

*The Random Forest model was selected and serialized for deployment due to its superior stability across all classes.*

**2. System Architecture**
* **Model Training:** Performed in Jupyter Notebook (`No_1_UAS_MODEP.ipynb`) involving cleaning, label encoding, and scaling.
* **Backend API:** Developed a REST API (`no_2_uas_modep.py`) to handle prediction requests.
* **Frontend UI:** Built a Streamlit app (`no_3_uas_modep.py`) to collect user inputs and display results.

## How to Run Locally

To explore the project on your machine, follow these simple steps:

1.  **Train the Model:** Run the cells in `No_1_UAS_MODEP.ipynb` to generate the model file (`obesity_model_bundle.pkl`).
2.  **Start the Backend:** Run `uvicorn no_2_uas_modep:app --reload` in your terminal.
3.  **Launch the App:** Open a new terminal and run `streamlit run no_3_uas_modep.py`.

---
