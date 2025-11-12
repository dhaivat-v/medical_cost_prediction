🏥 Medical Cost Prediction – Linear Regression Project


📊 Overview
This project analyses and predicts individual medical insurance charges using a linear regression model.
The goal is to identify which factors most influence healthcare costs — such as age, BMI, smoking status, number of children, and region — using a real-world dataset from Kaggle’s Medical Cost Personal Dataset
.

💡 Objectives
-Determine which variables most strongly affect medical charges.

-Build and evaluate a linear regression model to predict charges.

-Visualise key relationships such as smoking, BMI, and age with healthcare cost.

🧰 Tools and Libraries

-Python 3.10+

-Pandas – data handling and preprocessing

-Matplotlib / Seaborn – visualisation

-Scikit-learn – regression modelling

-NumPy – mathematical operations

🧩 Data Description
Column	Description
-Age of the insured individual
-Sex (male, female)
-bmi	Body Mass Index — an indicator of body fat

-Number of dependents covered by insurance
-smoker	Whether the individual is a smoker (yes, no)
-region	Residential area (northeast, northwest, southeast, southwest)
-charges: Individual medical costs billed by health insurance

🔍 Exploratory Data Analysis (EDA)

Key findings:

Smokers consistently have higher medical charges than non-smokers.

Higher BMI is associated with moderately higher medical costs.

Age is positively correlated with healthcare costs, reflecting greater medical needs with age.

🤖 Model Development

A linear regression model was trained using age, sex, bmi, children, smoker, and region as predictors.
The data was split into 80% training and 20% testing sets.

Performance metrics:

R² Score: 0.78

Mean Squared Error: 33,596,915

Root Mean Squared Error (RMSE): ≈ $5,796

📈 Model Evaluation

A scatter plot comparing actual vs. predicted charges shows that most predictions fall close to the perfect prediction line, indicating strong model performance.
Some outliers suggest that additional features (like lifestyle or chronic conditions) could further improve accuracy.

🚀 Future Work

Add features such as years of smoking, diet quality, or physical activity.

Try Random Forest or Gradient Boosting models for comparison.

Apply regularization (Ridge or Lasso regression) to enhance performance.

🧠 Key Takeaways

Smoking has the largest impact on healthcare costs.

BMI and age also influence charges, but to a lesser extent.

Linear regression provides a simple, interpretable baseline for medical cost prediction.

👤 Author

Dhaivat Vyas
🎓 Bachelor of Health Science (Public Health & Health Promotion) — Deakin University
📜 Google Data Analytics Certified | IBM Data Science Learner | Deloitte Job Simulation Certified
📍 Based in Australia