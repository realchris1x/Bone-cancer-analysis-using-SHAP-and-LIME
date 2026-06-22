Bone Cancer Classification using Explainable AI (XAI)

📌 Project Overview

This project focuses on predicting bone tumour malignancy using Machine Learning and explaining model decisions through Explainable Artificial Intelligence (XAI) techniques.

A Random Forest Classifier is trained on bone cancer clinical and imaging data to classify patients as Malignant or Benign. To improve transparency and trustworthiness, SHAP (SHapley Additive exPlanations) and LIME (Local Interpretable Model-Agnostic Explanations) are used to explain both global and individual predictions.

The project demonstrates how explainable AI can help oncologists and clinicians understand why a machine learning model makes a particular prediction, making it suitable for healthcare, research, and educational applications.


🎯 Objectives


Build a bone cancer classification model using Random Forest.
Evaluate classification performance with standard metrics.
Understand the most influential clinical features affecting malignancy prediction.
Generate global explanations using SHAP.
Generate local explanations using SHAP and LIME.
Compare SHAP and LIME explanations for the same patient prediction.
Demonstrate the importance of explainable AI in oncology applications.



📊 Dataset

Bone Cancer Clinical Dataset

The dataset contains clinical, biochemical, and imaging features used to classify bone tumours as malignant or benign.


Note: A reproducible synthetic dataset modelled on published osteosarcoma and bone tumour literature (TCIA studies) is generated directly in the notebook — no external download required.



Features

FeatureDescriptionagePatient age in yearssex0 = Female, 1 = Maletumour_size_cmTumour diameter in centimetresalpAlkaline phosphatase level (U/L)ldhLactate dehydrogenase level (U/L)cortical_destructionBone cortex destroyed — 1 = Yes, 0 = Noperiosteal_reactionPeriosteal reaction on X-ray — 1 = Yes, 0 = Nosoft_tissue_extensionTumour extends into soft tissue — 1 = Yes, 0 = Nopain_scoreSelf-reported pain score (0–10)location_codeBone site: 0=Femur, 1=Tibia, 2=Humerus, 3=Pelvis, 4=OtherwbcWhite blood cell count (×10³/µL)haemoglobinHaemoglobin level (g/dL)

Target Classes


0 — Benign Bone Tumour
1 — Malignant Bone Tumour


Dataset Statistics


Total Patients: 600
Malignant: ~55%
Benign: ~45%



🛠 Technologies Used

Programming Language


Python 3


Libraries


NumPy
Pandas
Matplotlib
Scikit-learn
SHAP
LIME


Development Environment


Google Colab
Jupyter Notebook



🔄 Project Workflow

1. Data Generation & Preprocessing


Generate reproducible synthetic dataset (seed=42)
Statistical distributions modelled on real osteosarcoma studies
No missing values; binary features already encoded
Split dataset into training and testing sets (80/20 stratified)


2. Model Training

A Random Forest Classifier is trained using the processed dataset.

pythonRandomForestClassifier(
    n_estimators=100,
    random_state=42
)

3. Model Evaluation

Performance metrics include:


Accuracy
Precision
Recall
F1-Score
Classification Report (Benign vs Malignant)


4. Explainable AI Analysis

The trained model is explained using:

SHAP


Global Feature Importance
SHAP Summary Plot (Beeswarm)
SHAP Bar Plot
SHAP Waterfall Plot
SHAP Force Plot
SHAP Dependence Plot


LIME


Local Prediction Explanation
Feature Contribution Analysis
Interactive Explanation Visualisation


5. SHAP vs LIME Comparison

A side-by-side comparison is performed to understand:


Feature importance agreement
Explanation consistency
Interpretability differences



📈 Visualisations Generated

SHAP Visualisations


SHAP Summary Plot (Beeswarm)
SHAP Feature Importance Bar Plot
SHAP Waterfall Plot
SHAP Force Plot
SHAP Dependence Plot


LIME Visualisations


LIME Feature Importance Chart
Interactive Local Explanation


Comparative Analysis


SHAP vs LIME Side-by-Side Comparison Plot



🔍 Explainable AI Techniques

SHAP (SHapley Additive exPlanations)

SHAP is based on game theory and assigns contribution values to each feature.

Advantages


Theoretically grounded
Consistent explanations across runs
Supports both global and local explanations
Ideal for model auditing and clinical validation


LIME (Local Interpretable Model-Agnostic Explanations)

LIME builds a simple surrogate model around a specific prediction.

Advantages


Easy to understand
Works with any machine learning model
Provides intuitive rule-based explanations
Suitable for explaining individual patient predictions to clinicians



📊 Example Analysis

For a given patient:

SHAP Explanation

Shows how each feature pushes the prediction toward or away from malignancy.

Example:


alp → Strong positive contribution (high ALP = higher malignancy risk)
haemoglobin → Negative contribution (low Hb = malignancy risk)
cortical_destruction → Positive contribution
periosteal_reaction → Positive contribution


LIME Explanation

Shows local decision rules such as:


tumour_size_cm > 8.5
alp > 250
cortical_destruction = Yes
pain_score > 6


These conditions help explain why the model predicted a particular class for that specific patient.


📋 Results

The Random Forest model successfully classified bone tumours with strong predictive performance.

Key observations:


Alkaline phosphatase (ALP) is one of the most influential features.
Tumour size and cortical destruction significantly affect predictions.
Periosteal reaction and soft tissue extension are strong malignancy signals.
SHAP and LIME generally agree on major contributing features.
SHAP provides more consistent explanations while LIME provides easier-to-understand local rules.



📚 Educational Outcomes

This project demonstrates:


Machine Learning Classification
Oncology / Healthcare Data Analysis
Explainable Artificial Intelligence (XAI)
Model Transparency in Clinical Settings
SHAP Interpretability
LIME Interpretability
Responsible AI Practices in Healthcare



🚀 Future Improvements


Deploy as a Streamlit Web Application
Add Deep Learning Models (CNN on MRI images)
Compare multiple classifiers (SVM, XGBoost, Logistic Regression)
Integrate with real TCIA patient records
Generate PDF explanation reports for clinical use
Add dashboard visualisations for oncologists



👨‍💻 Author

Chris Jason

CSE (AI & ML) — Sri Krishna College of Technology, Coimbatore

Machine Learning & Explainable AI Project


⭐ If you found this project useful

Please consider giving this repository a star on GitHub.
