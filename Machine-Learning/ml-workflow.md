# 🤖 Machine Learning Workflow & Commands

A practical reference for building Machine Learning projects using Python, NumPy, Pandas, Matplotlib, and Scikit-learn.

## 1. Install Essential Libraries

Install common ML libraries:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn
```

Install additional libraries:

```bash
pip install xgboost imbalanced-learn joblib
```

Check installed libraries:

```bash
pip list
pip show scikit-learn
```

## 2. Import Essential Libraries

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler
from sklearn.metrics import accuracy_score, classification_report
```

## 3. Load a Dataset Using Pandas

Load a CSV file:

```python
df = pd.read_csv("data.csv")
```

Load an Excel file:

```python
df = pd.read_excel("data.xlsx")
```

Load a JSON file:

```python
df = pd.read_json("data.json")
```

Save a DataFrame:

```python
df.to_csv("output.csv", index=False)
df.to_excel("output.xlsx", index=False)
```

## 4. Explore the Dataset

View the first five rows:

```python
df.head()
```

View the last five rows:

```python
df.tail()
```

Check dataset dimensions:

```python
df.shape
```

Check column names:

```python
df.columns
```

Check data types and non-null counts:

```python
df.info()
```

Statistical summary:

```python
df.describe()
```

Check missing values:

```python
df.isnull().sum()
```

Check duplicate rows:

```python
df.duplicated().sum()
```

Check unique values:

```python
df["column_name"].unique()
```

Count unique values:

```python
df["column_name"].nunique()
```

Count category frequencies:

```python
df["column_name"].value_counts()
```

## 5. Data Preprocessing

Drop missing values:

```python
df.dropna(inplace=True)
```

Fill missing values:

```python
df["age"] = df["age"].fillna(df["age"].median())
```

Fill categorical missing values:

```python
df["city"] = df["city"].fillna(df["city"].mode()[0])
```

Drop duplicate rows:

```python
df.drop_duplicates(inplace=True)
```

Drop a column:

```python
df.drop(columns=["column_name"], inplace=True)
```

Rename columns:

```python
df.rename(columns={"old_name": "new_name"}, inplace=True)
```

Convert data types:

```python
df["age"] = df["age"].astype(int)
```

## 6. Separate Features and Target

```python
X = df.drop(columns=["target"])
y = df["target"]
```

- `X`: Independent variables or features.
- `y`: Dependent variable or target.

## 7. Train-Test Split

```python
X_train, X_test, y_train, y_test = train_test_split(
    X,
    y,
    test_size=0.2,
    random
