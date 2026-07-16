# 🏭 Steel Plates Faults Classification

A Machine Learning project that classifies different types of faults in steel plates using supervised learning algorithms. The project compares multiple classification models and selects the best-performing model through hyperparameter tuning.

---

## 📌 Project Overview

Steel plate fault detection is an important quality control task in the manufacturing industry. This project uses machine learning to automatically identify the type of fault present in a steel plate based on its physical and geometric characteristics.

The project includes data preprocessing, exploratory data analysis (EDA), model comparison, hyperparameter tuning, feature importance analysis, and model serialization.

---

## 🎯 Objectives

- Analyze the steel plate faults dataset.
- Perform data preprocessing and feature engineering.
- Train multiple machine learning models.
- Compare model performance.
- Optimize the best model using GridSearchCV.
- Identify the most important features.
- Save the trained model for future predictions.

---

## 📂 Dataset

- **Dataset:** Steel Plates Faults Classification
- **Source:** Kaggle
- **Samples:** 1,941
- **Features:** 27 Input Features
- **Target Classes:** 7

### Fault Categories

- Pastry
- Z_Scratch
- K_Scatch
- Stains
- Dirtiness
- Bumps
- Other_Faults

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Joblib
- Google Colab

---

## 📊 Machine Learning Workflow

- Data Loading
- Exploratory Data Analysis (EDA)
- Data Preprocessing
- Label Encoding
- Feature Scaling
- Train-Test Split
- Model Training
- Model Evaluation
- Hyperparameter Tuning
- Feature Importance Analysis
- Model Saving

---

## 🤖 Models Implemented

- Logistic Regression
- Decision Tree
- Random Forest ⭐
- K-Nearest Neighbors (KNN)
- Support Vector Machine (SVM)

---

## 📈 Model Performance

| Model | Accuracy |
|--------|---------:|
| Random Forest | ~80% |
| SVM | ~75% |
| Decision Tree | ~75% |
| KNN | ~73% |
| Logistic Regression | 72.75% |

> **Best Model:** Random Forest

---

## 📁 Project Structure

```
Steel-Plates-Fault-Classification/
│
├── data/
│   └── Faults.csv
│
├── notebook/
│   └── Steel_Plates_Fault_Classification.ipynb
│
├── models/
│   ├── steel_fault_classifier.pkl
│   ├── scaler.pkl
│   └── label_encoder.pkl
│
├── requirements.txt
├── README.md
├── LICENSE
└── .gitignore
```

---

## 🚀 Installation

Clone the repository:

```bash
git clone https://github.com/adeelmukhtar01/Steel-Plates-Fault-Classification.git
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

---

## ▶️ Usage

1. Download the dataset from Kaggle.
2. Place `Faults.csv` inside the `data/` folder.
3. Open the notebook in Google Colab or Jupyter Notebook.
4. Run all cells in order.
5. Train and evaluate the models.
6. Save the best-performing model.

---

## 📌 Key Features

- Complete data preprocessing pipeline
- Multi-class fault classification
- Comparison of multiple ML algorithms
- Hyperparameter tuning using GridSearchCV
- Feature importance visualization
- Saved model for future predictions
- Clean and modular implementation

---

## 📷 Results

The Random Forest classifier achieved the best overall performance among all tested models and was selected as the final model for this project.

---

## 📚 Future Improvements

- Add XGBoost and LightGBM
- Build a Streamlit web application
- Deploy the model on Hugging Face Spaces
- Perform advanced feature engineering
- Improve performance using ensemble learning

---

## 👨‍💻 Author

**Adeel Mukhtar**

Artificial Intelligence & Machine Learning Student

The Islamia University Of Bahawalpur

---

## ⭐ If you found this project useful, consider giving it a star!
