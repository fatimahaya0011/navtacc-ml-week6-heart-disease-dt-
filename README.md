# Heart Disease Prediction 

This project tries to predict if a person has heart disease or not, using their medical information (like age, blood pressure, cholesterol, etc).

I used 5 different machine learning models and compared them to see which one works best.

## What this project does

1. Takes patient data (numbers like age, chest pain type, blood pressure, etc.)
2. Cleans the data and makes it ready for the models
3. Trains 5 different models on the data
4. Checks how accurate each model is
5. Compares all the models at the end

## Models used

- **Decision Tree** – makes decisions like a flowchart (if age > 50, then...)
- **Logistic Regression** – draws a line to separate "disease" from "no disease"
- **Random Forest** – uses many decision trees together and takes a vote
- **KNN (K-Nearest Neighbors)** – looks at the closest similar patients to make a guess
- **SVM (Support Vector Machine)** – finds the best boundary line to separate the two classes

## Dataset

I used the **Heart Disease UCI dataset**. It has patient details like:
- Age, sex
- Chest pain type
- Blood pressure
- Cholesterol
- Heart rate
- And a few more medical readings

The dataset file is called `heart_disease_uci.csv`. You can download it from [Kaggle here](https://www.kaggle.com/datasets/redwankarimsony/heart-disease-data) and place it in the same folder as the notebook.

> Note: I didn't upload the dataset file itself because it's too specific/large — please download it from the link above.

## How to run this project

1. Download the dataset (link above) and put it in the same folder as the notebook
2. Install the needed libraries:
```
pip install pandas numpy matplotlib seaborn scikit-learn
```
3. Open `assignment.ipynb` in Jupyter Notebook
4. Run all the cells from top to bottom

## What I learned

- Different models can give different accuracy on the same data
- Some models (like KNN and SVM) need the data to be scaled first, otherwise they don't work well
- Random Forest usually does better than a single Decision Tree because it combines many trees
- Finding the best settings (like best "k" for KNN or best "C" for SVM) can improve accuracy

## Tools used

- Python
- Pandas & NumPy (for handling data)
- Scikit-learn (for the ML models)
- Matplotlib & Seaborn (for graphs and charts)

---
Made by Fatima Haya
