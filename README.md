# eye-stage-classification-snowflake
# Snowflake to Google Colab – Machine Learning Classification Project

## 📌 Project Overview

This project demonstrates how to:

1. Connect **Snowflake** to **Google Colab** using Python
2. Query data from Snowflake tables
3. Load the data into **Pandas**
4. Train a **Machine Learning classification model**
5. Evaluate model performance

This workflow reflects a **real-world data engineering + ML pipeline**.

---

## 🛠️ Tech Stack

* **Snowflake** – Cloud Data Warehouse
* **Google Colab** – Python execution environment
* **Python 3**
* **Libraries**:

  * `snowflake-connector-python`
  * `pandas`
  * `scikit-learn`

---

## 📂 Data Source

* **Database:** EYESTAGE
* **Schema:** PUBLIC
* **Table:** EYE_STAGE_DATA

Data is uploaded into Snowflake and queried directly from Colab.

---

## 🔐 Authentication

This project uses **username & password authentication** for Snowflake connection (recommended for Colab environments).

---

## 🚀 Setup Instructions

### 1️⃣ Install Required Libraries

Run this in Google Colab:

```python
!pip install snowflake-connector-python pandas scikit-learn
```

---

### 2️⃣ Connect to Snowflake

```python
import snowflake.connector

conn = snowflake.connector.connect(
    user="YOUR_USERNAME",
    password="YOUR_PASSWORD",
    account="YOUR_ACCOUNT_IDENTIFIER",
    warehouse="COMPUTE_WH",
    database="EYESTAGE",
    schema="PUBLIC",
    role="ACCOUNTADMIN"
)
```

---

### 3️⃣ Query Data from Snowflake

```python
import pandas as pd

query = "SELECT * FROM EYE_STAGE_DATA"
df = pd.read_sql(query, conn)
df.head()
```

---

## 🤖 Machine Learning Pipeline

### 4️⃣ Data Preparation

```python
df = df.dropna()
X = df.drop("label", axis=1)
y = df["label"]
```

---

### 5️⃣ Train-Test Split

```python
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)
```

---

### 6️⃣ Train Classification Model (Logistic Regression)

```python
from sklearn.linear_model import LogisticRegression

model = LogisticRegression(max_iter=1000)
model.fit(X_train, y_train)
```

---

### 7️⃣ Model Evaluation

```python
from sklearn.metrics import accuracy_score, classification_report

y_pred = model.predict(X_test)

print("Accuracy:", accuracy_score(y_test, y_pred))
print(classification_report(y_test, y_pred))
```

---

## 📊 Output

* Model accuracy score
* Precision, recall, and F1-score
* Predictions on unseen test data

---

## ✅ Best Practices

* Perform **filtering and aggregation in Snowflake (SQL)** before loading data
* Never train on full data without splitting
* Close Snowflake connections after use

```python
conn.close()
```

---

## 📈 Future Enhancements

* Feature engineering
* Hyperparameter tuning
* Handling categorical features
* Writing predictions back to Snowflake
* Deploying the model

---

## 👩‍💻 Author

**Poojasri (pooj)**
Machine Learning & Data Engineering Enthusiast

---

## ⭐ Acknowledgment

This project follows an **industry-style workflow** combining Snowflake and Machine Learning for real-world use cases.
