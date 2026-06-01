# clinical-diabetes-ml-benchmark
# Clinical Data Classification & Multi-Model Machine Learning Benchmark

An end-to-end comparative machine learning study engineered to optimise early diabetes detection by benchmarking an optimised Random Forest ensemble against Neural Networks, Support Vector Machines (SVM), and Logistic Regression pipelines.

## ⚙️ Core Engineering Pipeline
* **Multi-Model Tournament Architecture:** Implemented and evaluated four distinct algorithmic frameworks—including Scikit-learn architectures (SVM, Ridge/Logistic Regression) and deep Keras Sequential configurations—to discover optimal predictive performance under clinical data distributions.
* **Hyperparameter Optimisation Loop:** Deployed a structured tuning grid using `RandomizedSearchCV` and `GridSearchCV` to isolate optimal configurations, fine-tuning the primary Random Forest model to 1,000 estimators and a maximum depth of 15.
* **Robust Validation Framework:** Integrated Out-of-Bag (OOB) validation scoring alongside Stratified $80/20$ data splits to assess generalisation boundaries, confirm model reliability, and actively mitigate overfitting.
* **Explainable AI (XAI) Integration:** Leveraged SHAP (SHapley Additive exPlanations) values alongside built-in feature importance calculations to isolate key global contributors (e.g., BMI, Blood Pressure, Age) driving model classification outputs.

## 📊 Comparative Performance Matrix
The benchmark tournament evaluated models across key predictive dimensions, highlighting an optimal balance between precision and operational stability:

| Machine Learning Model | Accuracy Score | Precision | Recall | F1-Score |
| :--- | :--- | :--- | :--- | :--- |
| **Neural Networks (Keras Sequential)** | 76% | 0.81 | 0.82 | 0.81 |
| **Random Forest Ensemble (Tuned)** | 75% | 0.81 | 0.80 | 0.80 |
| **Logistic Regression** | 75% | 0.81 | 0.80 | 0.81 |
| **Support Vector Machine (SVM)** | 72% | 0.74 | 0.89 | 0.81 |

## 🛠️ Technology Stack
* **Languages & Core:** Python, LaTeX (Statistical reporting layout)
* **Frameworks & Framework Tools:** Keras, Scikit-learn, Pandas, NumPy
* **Explainability & Analytics:** SHAP, Matplotlib, Seaborn Visualisation Suites
