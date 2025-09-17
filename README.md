❤️ Heart Disease Prediction Using Logistic Regression

A comprehensive Python project that builds a machine learning pipeline to predict the presence of heart disease based on clinical data. This project demonstrates data preprocessing, exploratory data analysis, model training, evaluation, and visualization using industry-standard Python libraries.

📂 Dataset

This project uses the Heart Disease Prediction Dataset compiled by M. Farhaan Nazirkhan.

🔗 Access the dataset here

Instructions:

Download the dataset.

Save it as cleaned_merged_heart_dataset.csv in the working directory or adjust the file path in the notebook accordingly.

Dataset Features:
Feature	Description
age	Age of the patient (Numeric)
sex	Gender of the patient (1 = male, 0 = female)
cp	Chest pain type (0 = Typical angina, 1 = Atypical angina, 2 = Non-anginal pain, 3 = Asymptomatic)
trestbps	Resting Blood Pressure (in mm Hg)
chol	Serum Cholesterol level (in mg/dl)
fbs	Fasting blood sugar > 120 mg/dl (1 = true, 0 = false)
restecg	Resting electrocardiographic results (0 = Normal, 1 = ST-T wave abnormality, 2 = Left ventricular hypertrophy)
thalach	Maximum heart rate achieved
exang	Exercise-induced angina (1 = yes, 0 = no)
oldpeak	ST depression induced by exercise relative to rest
slope	Slope of the peak exercise ST segment (0 = Upsloping, 1 = Flat, 2 = Downsloping)
ca	Number of major vessels (0-3) colored by fluoroscopy
thal	Thalassemia types
⚙️ Key Features

✔ Data Loading & Inspection – Explore and understand the dataset structure and summary statistics.
✔ Data Cleaning – Handle missing values and ensure data integrity.
✔ Exploratory Data Analysis (EDA) – Visualize relationships using plots and charts.
✔ Data Preprocessing – Scale features with StandardScaler for better model performance.
✔ Model Building – Implement a classification model using LogisticRegression.
✔ Model Evaluation – Assess performance with:

Confusion matrix

Classification report

ROC curve and AUC score

Cross-validation

📦 Technologies Used

Python 3.x

Libraries & Tools:

numpy – Numerical computations

pandas – Data manipulation

matplotlib & seaborn – Visualization

scikit-learn – Machine learning algorithms and evaluation

📈 Results

The project delivers insights into how well the machine learning model can predict heart disease using medical parameters. It provides:

Accuracy metrics

ROC curve visualization

Confusion matrix analysis

Cross-validation results

These evaluations help ensure the model is reliable and can be used for further research or practical applications.
