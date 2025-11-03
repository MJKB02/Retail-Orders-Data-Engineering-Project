## 📘 Overview

This project demonstrates a **mini end-to-end ETL (Extract, Transform, Load) pipeline** using **Python**, **Pandas**, and **Microsoft SQL Server**.  
It automates the process of downloading retail order data from **Kaggle**, cleaning and transforming it, deriving key business metrics like **profit and sale price**, and finally loading the clean data into an **SQL Server** table for analytics.

---

## 🧠 Objectives

- ✅ Practice real-world **data engineering concepts** using Python  
- ✅ Perform **data cleaning** and handle missing values  
- ✅ Perform **feature engineering** (discount, sale price, profit)  
- ✅ Convert and manage **datetime columns**  
- ✅ Load processed data into **SQL Server** using SQLAlchemy  

---

## 🚀 Tech Stack

| Category | Technology |
|-----------|-------------|
| **Language** | Python |
| **Libraries** | pandas, zipfile, sqlalchemy, kaggle |
| **Database** | Microsoft SQL Server |
| **Driver** | ODBC Driver 17 for SQL Server |
| **Environment** | Jupyter Notebook / VS Code |

---

## 📂 Folder Structure

```

retail-orders-etl/
│
├── README.md                 # Project documentation
├── retail_orders_etl.ipynb   # Jupyter Notebook / Python Script
├── orders.csv.zip            # Downloaded Kaggle dataset
├── orders.csv                # Extracted dataset
├── requirements.txt          # List of dependencies
├── .gitignore                # Ignored files for Git
└── output/                   # Optional output or logs

````

---


### 🔹 Step 1 Download Dataset from Kaggle

Ensure your Kaggle API key (`kaggle.json`) is saved in:

```
C:\Users\<username>\.kaggle\kaggle.json
```

Then run:

```python
!pip install kaggle
import kaggle

!kaggle datasets download ankitbansal06/retail-orders -f orders.csv
```

---

### 🔹 Step 3: Extract CSV File

```python
import zipfile

with zipfile.ZipFile('orders.csv.zip') as zip_ref:
    zip_ref.extractall()
```

---

### 🔹 Step 4: Read and Clean Data

```python
import pandas as pd

df = pd.read_csv('orders.csv', na_values=['Not Available', 'unknown'])
df.columns = df.columns.str.strip().str.lower().str.replace(' ', '_')
```

---

### 🔹 Step 5: Feature Engineering

```python
df['discount'] = df['list_price'] * df['discount_percent'] * 0.01
df['sale_price'] = df['list_price'] - df['discount']
df['profit'] = df['sale_price'] - df['cost_price']
```

---

### 🔹 Step 6: Data Transformation

```python
df['order_date'] = pd.to_datetime(df['order_date'], errors='coerce')
df.drop(columns=['list_price', 'cost_price', 'discount_percent'], inplace=True)
```

---

### 🔹 Step 7: Load Data into SQL Server

Make sure your SQL Server instance is running and accessible.

```python
import sqlalchemy as sal

engine = sal.create_engine(
    "mssql+pyodbc://@ANKIT\\SQLEXPRESS/retail_db?driver=ODBC+Driver+17+for+SQL+Server"
)

with engine.begin() as conn:
    df.to_sql('df_orders', con=conn, index=False, if_exists='append')
```

---

## 📊 Sample Output

| order_id       | order_date | ship_mode      | sale_price | profit |
| -------------- | ---------- | -------------- | ---------- | ------ |
| CA-2016-152156 | 2016-11-08 | Second Class   | 261.96     | 41.96  |
| TX-2016-121755 | 2016-11-08 | Standard Class | 731.94     | 219.94 |
| US-2015-108966 | 2015-06-12 | First Class    | 957.58     | 307.58 |

---

## ⚙️ Requirements

Add these dependencies to a file named `requirements.txt`:

```
pandas
sqlalchemy
pyodbc
kaggle
```

Install them with:

```bash
pip install -r requirements.txt
```

---
