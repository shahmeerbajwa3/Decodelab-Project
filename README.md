# Decodelab-Project
End-to-end data analytics project: data cleaning, SQL querying, and executive dashboard visualization on retail order data using Python.
# Retail Order Data Analytics – End-to-End Project

A complete data analytics pipeline on a retail order dataset, covering **data cleaning**, **exploratory analysis**, **SQL querying**, and **explanatory visualization**. Built with Python (Pandas, SQLite, Matplotlib, Seaborn).

---

## 📁 Dataset
- **File:** `Dataset for Data Analytics.xlsx`
- **Records:** 1,200+ orders
- **Columns:** OrderID, Date, CustomerID, Product, Quantity, UnitPrice, PaymentMethod, OrderStatus, TotalPrice, etc.

---

## 🧹 1. Data Cleaning
- Filled missing `CouponCode` with `"None"`  
- Converted `Date` to datetime and numeric columns to proper types  
- Trimmed whitespace from all text fields  
- Recalculated `TotalPrice = Quantity × UnitPrice` to fix floating‑point errors  
- Verified **no duplicate** OrderIDs or exact duplicate rows  

**Output:** `Dataset_cleaned.xlsx`

---

## 📊 2. Descriptive Analysis
- Calculated **mean, median, count, quartiles** for numeric columns  
- Detected outliers using the **IQR method**  
- Summarized categorical distributions (Product, OrderStatus, PaymentMethod)  
- Found monthly trends and top revenue‑generating products  

**Key findings:**  
- Total revenue: **~$2.8M**  
- Average order value: **~$2,350**  
- Most common product: **Monitor**  
- Most common order status: **Delivered**

---

## 🗃️ 3. SQL Querying (SQLite)
- Created an in‑memory SQLite database from the cleaned data (no external DB required)  
- Ran queries using:
  - `SELECT`, `WHERE`, `ORDER BY`, `GROUP BY`
  - Aggregations: `COUNT`, `SUM`, `AVG`  
- Explored revenue by product, monthly order counts, high‑value orders, and status distribution  
- **Interactive mode** available to run your own custom SQL queries

---

## 📈 4. Data Visualization (Explanatory)
Clean, executive‑ready charts with **action titles** and **direct labeling**:

| Chart Type | Key Insight |
|------------|-------------|
| Pie Chart | Most orders are *Delivered* or *Shipped* |
| Bar Chart | Top 5 products generate ~38% of total revenue |
| Line Chart | Orders are steadily growing over the last year |
| Bar Chart | *Monitor* and *Desk* have the highest average order value |
| Bar Chart | *Credit Card* and *Debit Card* are the most popular payment methods |
| Boxplot | *Delivered* orders show the widest value variation |

All charts are exported as high‑resolution `.png` files.

---

## 🛠️ Tech Stack
- **Python 3** – core language  
- **Pandas / NumPy** – data manipulation  
- **SQLite3** – in‑memory SQL engine  
- **Matplotlib / Seaborn** – visualization  
- **OpenPyXL** – Excel file handling  

---

## 🚀 How to Run

1. Clone this repository.
2. Install dependencies:
   ```bash
   pip install pandas numpy openpyxl matplotlib seaborn
