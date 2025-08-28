📊 Telecom Customer Churn Prediction

This project focuses on predicting customer churn in a telecom company using Machine Learning. Churn refers to customers leaving the service, and predicting it helps businesses take preventive actions to improve customer retention.

📁 Dataset

The dataset combines customer details (gender, dependents, senior citizens, etc.) and service details (contract type, payment method, monthly charges, internet services, etc.).

Target Variable: Churn (1 = customer left, 0 = customer stayed)

Features: Demographics, subscription type, payment method, and service usage.

⚙️ Steps Performed

Data Cleaning & Preprocessing

Handled categorical variables using one-hot encoding

Converted target variable (Churn) into binary (0/1)

Removed irrelevant features like customerID

Exploratory Data Analysis (EDA)

Analyzed churn distribution across different features

Identified high-risk churn segments (e.g., month-to-month contracts, electronic check payments)

Modeling

Applied Random Forest Classifier

Used GridSearchCV for hyperparameter tuning

Evaluated using Accuracy, ROC-AUC, and OOB score

Feature Importance

Top predictors of churn:

Tenure

Total Charges

Monthly Charges

Contract Type

Tech Support & Online Security

📈 Results

OOB Score: ~78.5%

ROC-AUC: ~0.85

Key insights:

Short tenure + high monthly charges → higher churn risk

Month-to-month contracts → most churn-prone

Electronic check payments → strongly linked with churn

Lack of tech support/online security → increases churn probability

🚀 Business Impact

Retention strategies should focus on high-risk customers (month-to-month, electronic check, high charges).

Incentivizing longer contracts and value-added services (like tech support) can reduce churn.

Data-driven churn prediction enables proactive customer engagement and helps minimize revenue loss.

📌 Tech Stack

Python 🐍

Pandas, NumPy

Scikit-learn

Matplotlib, Seaborn

🏁 Conclusion

This project demonstrates how machine learning can help telecom companies predict and prevent customer churn. With accurate predictions, companies can create targeted retention strategies, ultimately leading to improved customer satisfaction and stable revenue growth.
