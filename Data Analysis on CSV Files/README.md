# Task 5 – Sales Data Analysis

## 📌 Overview
This project analyzes sales data using **Python**, **Pandas**, and **Matplotlib** in Google Colab.  
It demonstrates how to load CSV data, perform grouping and aggregation, visualize results, and export processed data.

---

## 📂 Dataset
**File:** `sales_data.csv`  
**Columns:**
- `Date` – Date of the sale  
- `Product` – Name of the product sold  
- `Category` – Product category (e.g., Stationery, Accessories)  
- `Quantity` – Number of units sold  
- `Price` – Price per unit  

---

## 🛠 Tools & Libraries
- Python  
- Pandas  
- Matplotlib  
- Google Colab  

---

## 📊 Steps Performed
1. Load CSV file into a Pandas DataFrame  
2. Explore dataset (shape, summary statistics, missing values)  
3. Add a `Total` column (`Quantity × Price`)  
4. Group data by `Category` to calculate total sales  
5. Visualize results using a bar chart  
6. Export grouped results to `sales_summary.csv`

---

## 📈 Sample Visualization
Bar chart showing **Total Sales by Category**.

---

## 🚀 How to Run
1. Open the notebook in **Google Colab**  
2. Upload `sales_data.csv`  
3. Run all cells to see results and visualizations  
4. Download `sales_summary.csv` for final processed data  

---

## 📤 Repository Contents
- `task5_sales_analysis.ipynb` – Colab notebook with code and results  
- `sales_data.csv` – Original dataset  
- `sales_summary.csv` – Processed output file  
- `README.md` – Project documentation

---

## 📚 Interview Questions & Answers

**1. What is Pandas used for?**  
Pandas is a Python library used for data analysis and manipulation.

**2. What’s a DataFrame?**  
A DataFrame is a 2D labeled data structure in Pandas, similar to a table in Excel.

**3. How do you read a CSV file?**  
Using `pd.read_csv('filename.csv')`.

**4. What is groupby()?**  
`groupby()` is used to group data based on one or more columns and apply aggregation functions.

**5. How do you filter rows?**  
By using conditions, e.g., `df[df['Column'] > value]`.

**6. Difference between loc[] and iloc[]?**  
- `loc[]` uses labels (column/row names)  
- `iloc[]` uses integer positions (index numbers)

**7. What does .head() do?**  
Displays the first 5 rows of the DataFrame by default.

**8. How can you create a bar chart?**  
Using `.plot(kind='bar')` or `matplotlib.pyplot.bar()`.

**9. What’s the shape of a DataFrame?**  
Number of rows and columns, accessible via `df.shape`.

**10. What is NaN?**  
NaN stands for "Not a Number", representing missing or undefined values.

---
