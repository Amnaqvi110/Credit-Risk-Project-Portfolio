# 💳 End-to-End Credit Risk Prediction

This project is a complete end-to-end data science workflow to predict the probability of a loan applicant defaulting. The entire process, from raw data to a tuned predictive model, is documented in the accompanying Jupyter Notebook.

This project was developed as a portfolio piece to demonstrate skills in complex feature engineering, advanced model tuning, and the interpretation of business-critical metrics.

---

## 📈 Final Model Results

The final model is a **LightGBM Classifier** that was optimized using **Optuna** for the best possible AUC score.

* **Final Validation AUC:** 


While AUC measures the overall ranking quality, a bank must choose a practical threshold.


### Precision-Recall Curve

For an imbalanced problem like credit risk, the Precision-Recall curve is the most important business visual. It shows the direct trade-off between "catching defaults" (Recall) and "not rejecting good customers" (Precision).


---

## 🛠️ Tech Stack
* **Data Analysis:** Python, Pandas, NumPy
* **Data Visualization:** Matplotlib, Seaborn
* **Feature Selection:** Scikit-learn (VarianceThreshold, Correlation Analysis)
* **Modeling:** LightGBM
* **Hyperparameter Tuning:** Optuna
* **Development Environment:** Google Colab

---

## 📊 Project Workflow

1.  **Data Ingestion:** Loaded 7 different raw data files from Kaggle (e.g., `application`, `bureau`, `installments`).
2.  **Feature Engineering:** Created over 250 new features by aggregating an applicant's entire history, including:
    * Past loan statistics (counts, debt amounts).
    * Payment history (e.g., `PAYMENT_DELAY`, `RECENT_PAYMENT`).
    * Financial ratios (e.g., `CREDIT_TO_INCOME_RATIO`).
3.  **Feature Selection:** Systematically reduced the feature set by removing columns with high missing values, zero variance, and high correlation (> 0.98).
4.  **Baseline Modeling:** Trained a baseline LightGBM model to identify and remove all features with **zero importance**, resulting in the final, curated feature set.
5.  **Model Tuning:** Used **Optuna** to automatically search for the best hyperparameters, optimizing for the highest AUC score over 50 trials.
6.  **Final Evaluation:** Analyzed the tuned model's performance using AUC, a classification report, and the Precision-Recall curve to understand its business implications.
7.  **Test Predictions:** Used the final model to generate predictions on the unseen test set and create a `my_submission.csv` file.

---

## 🏁 How to Reproduce Results

You can reproduce this entire project by running the included Jupyter Notebook in Google Colab.

1.  **Download this Repository:** Click the green "Code" button and select "Download ZIP".
2.  **Get the Data:**
    * This repository **does not** include the data due to its size.
    * Download the data from the [Kaggle: Home Credit Default Risk](https://www.kaggle.com/c/home-credit-default-risk/data) competition.
3.  **Set up Colab:**
    * Open [Google Colab](https://colab.research.google.com/) and upload the `Credit_Risk_Notebook.ipynb` file.
    * Follow the first cell in the notebook to upload your `kaggle.json` API key and automatically download all the data.
4.  **Run the Notebook:** Click **`Runtime`** -> **`Run all`**. The notebook will execute all steps from data processing to final model training.