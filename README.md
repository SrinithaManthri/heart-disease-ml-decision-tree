# Cardiotree Classifier: Heart Disease Risk Prediction 🫀

An interactive machine learning project built with **Python** and **Scikit-Learn** that trains a **Decision Tree Classifier** to analyze health indicators and predict heart disease risk.

---

## 📌 Project Overview
This project processes demographic and health data to classify whether an individual is at risk for heart disease. In addition to training and evaluating the model, the project explores model interpretability and discusses real-world algorithmic fairness and deployment considerations.

---

## 📊 Model Pipeline & Key Metrics
- **Data Preprocessing:** 
  - **Label Encoding:** Applied to ordinal features like `AgeCategory`.
  - **One-Hot Encoding:** Applied to categorical features such as `Sex` and `Race`.
- **Model Training:** Decision Tree Classifier trained on health indicators (BMI, Smoking, Alcohol Consumption, Physical Activity, General Health, etc.).
- **Performance Evaluation:**
  - **Training Accuracy:** `~75.2%`
  - **Testing Accuracy:** `~72.8%`
  - **Confusion Matrix:** Evaluated true positives, false positives, true negatives, and false negatives to understand prediction distribution.
- **Interpretation:** Displays a textual representation of the decision tree splits to visualize feature decision boundaries.

---

## ⚖️ Algorithmic Fairness & Deployment
The project includes reflections on applying decision trees to real-world domain engineering tasks (such as microchip failure prediction) and highlights critical fairness factors:
1. **Environmental Diversity:** Testing models across non-standard environments (e.g., extreme temperatures) to avoid hardware/model failures.
2. **Data Sourcing:** Training datasets must source representation across multiple factories/manufacturers to prevent brand bias.
3. **Operational Bias:** Ensuring models do not introduce unfair penalties or biases against specific manufacturing shifts or demographic groups.

---

## 🛠️ Built With
- **Python**
- **Pandas:** Data manipulation, cleaning, and encoding.
- **Scikit-Learn (`sklearn`):** Model construction, train-test splitting, metrics calculation, and tree visual rendering.
- **GWCutilities:** Formatting and display utilities for console execution.

---

## 📁 File Structure
- `main.py`: Core script handling data encoding, model training, evaluation, and console output.
- `heartDisease_2020_sampling.csv`: Dataset containing patient health metrics.
- `GWCutilities.py`: Custom helper module for terminal outputs.
- `README.md`: Project documentation and analysis summary.

---

## 👤 Author
Created as part of the **Girls Who Code** program by Srinitha Manthri.
