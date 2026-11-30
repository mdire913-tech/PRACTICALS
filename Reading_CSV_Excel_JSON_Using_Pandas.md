# Experiment No. 3

## Aim
To learn how to read and explore CSV, Excel, and JSON files using Python and the Pandas library for basic data analysis.

## Theory

### Introduction
Data in Data Science is stored in different file formats such as CSV, Excel, and JSON. Python provides the Pandas library to read, organize, and analyze these files efficiently. Before performing data analysis, it is important to understand the structure and contents of the dataset.

### 1. CSV (Comma-Separated Values)
A CSV file stores data in rows and columns, where each value is separated by a comma. It is simple, lightweight, and widely used for storing tabular data.

Example: Student records, sales reports, attendance data.

### 2. Excel File (.xlsx)
An Excel file stores data in worksheets and supports tables, formulas, charts, and formatting. It is commonly used in educational institutions and businesses.

Example: Employee records, financial reports, examination results.

### 3. JSON (JavaScript Object Notation)
JSON stores data in key-value pairs and is mainly used for web applications, APIs, and data exchange between systems.

Example: API responses, website data, configuration files.

### Pandas Library
Pandas is a Python library used for reading, manipulating, and analyzing datasets. It stores data in a DataFrame, which is a two-dimensional table with rows and columns.

| Function | Purpose |
|---|---|
| `read_csv()` | Reads a CSV file |
| `read_excel()` | Reads an Excel file |
| `read_json()` | Reads a JSON file |
| `head()` | Displays the first five rows |
| `info()` | Displays dataset information |
| `describe()` | Displays statistical summary |

## Algorithm
1. Start.
2. Import the Pandas library.
3. Read the CSV file using `read_csv()`.
4. Read the Excel file using `read_excel()`.
5. Read the JSON file using `read_json()`.
6. Display the datasets.
7. Stop.

## Python Program
```python
import pandas as pd

# Sample DataFrame
data = {
    'Name': ['Vivek', 'Amit', 'Riya', 'Sneha', 'Rahul'],
    'Age': [22, 23, 21, 24, 25],
    'Marks': [85, 90, 78, 92, 88]
}

df = pd.DataFrame(data)
print("Original DataFrame:\\n", df)

# 1. Write DataFrame to CSV
df.to_csv("students.csv", index=False)
print("\\nData written to students.csv")

# 2. Read DataFrame from CSV
csv_df = pd.read_csv("students.csv")
print("\\nData read from CSV:\\n", csv_df)

# 3. Write DataFrame to Excel
df.to_excel("students.xlsx", sheet_name="Sheet1", index=False)
print("\\nData written to students.xlsx")

# 4. Read DataFrame from Excel
excel_df = pd.read_excel("students.xlsx", sheet_name="Sheet1")
print("\\nData read from Excel:\\n", excel_df)

# 5. Write DataFrame to JSON
df.to_json("students.json", orient="records", indent=4)
print("\\nData written to students.json")

# 6. Read DataFrame from JSON
json_df = pd.read_json("students.json")
print("\\nData read from JSON:\\n", json_df)
```

## Output
```text
Original DataFrame:
    Name  Age  Marks
0  Vivek   22     85
1   Amit   23     90
2   Riya   21     78
3  Sneha   24     92
4  Rahul   25     88

Data written to students.csv
Data read from CSV:
    Name  Age  Marks
0  Vivek   22     85
1   Amit   23     90
2   Riya   21     78
3  Sneha   24     92
4  Rahul   25     88

Data written to students.xlsx
Data read from Excel:
    Name  Age  Marks
0  Vivek   22     85
1   Amit   23     90
2   Riya   21     78
3  Sneha   24     92
4  Rahul   25     88

Data written to students.json
Data read from JSON:
    Name  Age  Marks
0  Vivek   22     85
1   Amit   23     90
2   Riya   21     78
3  Sneha   24     92
4  Rahul   25     88
```

## Conclusion
The experiment successfully demonstrated how to read and explore CSV, Excel, and JSON files using Python with the help of the Pandas library. The datasets were loaded into DataFrames and explored using functions such as `head()`, `info()`, `describe()`, `shape`, and `columns`. The experiment also highlighted the differences between CSV, Excel, and JSON file formats and their applications in data storage and exchange. Understanding how to import and examine data is an essential first step in the data analysis process, as it helps identify the structure, data types, and basic statistical properties of a dataset before performing data cleaning, visualization, or machine learning tasks.
