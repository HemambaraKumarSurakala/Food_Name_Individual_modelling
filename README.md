Below is a **clean, beginner-friendly README** you can directly use for your **Food Name Prediction ML program** (Jupyter Notebook / Python project).

You may copy-paste this into a `README.md` file.

---

 Food Name Prediction using Machine Learning

 Project Title

**NutriClass – Food Name Prediction Using Nutritional Data**

---

 Project Description

This project builds a **machine learning model** that predicts the **food category/name** based on its **nutritional values** such as calories, protein, fat, carbohydrates, sugar, etc.

The system is designed to help in:

* Food classification
* Diet and nutrition analysis
* Smart food recommendation systems
* Educational ML demonstrations

The project uses **tabular data** and applies **supervised classification algorithms** to predict the food type accurately.

---

 Objectives

* Perform **Exploratory Data Analysis (EDA)**
* Handle missing values and preprocess data
* Encode categorical variables
* Train multiple machine learning models
* Select the best performing model
* Predict food name for a **new food input**

---

 Technologies Used

* **Python**
* **Pandas & NumPy** – Data handling
* **Matplotlib & Seaborn** – Visualization
* **Scikit-learn** – Machine Learning models

---

 Project Structure

```
Food_Name_Individual_modelling.ipynb
│
├── Data Loading
├── Exploratory Data Analysis (EDA)
├── Data Cleaning & Preprocessing
├── Feature Encoding & Scaling
├── Model Training
├── Model Evaluation
└── Food Name Prediction (New Input)
```

---

 Dataset Description

The dataset contains nutritional attributes of food items such as:

* Calories
* Protein
* Fat
* Carbohydrates
* Sugar
* Fiber
* Sodium
* Cholesterol
* Glycemic Index
* Water Content
* Serving Size
  along with the **food category/name (target variable)**.

---

 Exploratory Data Analysis (EDA)

EDA includes:

* Viewing dataset shape and structure
* Checking missing values
* Filling missing numeric values using **median**
* Encoding categorical columns
* Correlation analysis using heatmaps

---

 Data Preprocessing Steps

* Dropped unnecessary columns
* Filled missing numeric values using **median**
* Filled missing categorical values using **mode**
* Applied **Label Encoding** for target variable
* Scaled numerical features using **StandardScaler**

---

 Machine Learning Models Used

* Logistic Regression
* Decision Tree Classifier
* Random Forest Classifier
* Support Vector Machine (SVM)
* K-Nearest Neighbors (KNN)

Each model was evaluated using:

* Accuracy
* Precision
* Recall
* F1-Score
* Confusion Matrix

---

 Model Selection

The best performing model (based on evaluation metrics) is selected as the **final prediction model**.

 Only **one trained model** is used for prediction at a time.

---

 Food Name Prediction

The system accepts a **new food’s nutritional values** and predicts its food category/name.

Example input:

```python
single_food = {
    "Calories": 345,
    "Protein": 30,
    "Fat": 30,
    "Carbs": 0,
    "Sugar": 0,
    "Fiber": 0,
    "Sodium": 90,
    "Cholesterol": 80,
    "Glycemic_Index": 1,
    "Water_Content": 55,
    "Serving_size": 195
}
```

Output:

```
Predicted Food Category: <Food Name>
```

---

 Evaluation Metrics

* Accuracy
* Precision
* Recall
* F1-Score
* Confusion Matrix

These metrics help understand **model performance and reliability**.

---

 How to Run the Project

1. Open `Food_Name_Individual_modelling.ipynb`
2. Run all cells in sequence
3. Ensure required libraries are installed:

ence Enthusiast
Just tell me 😊
