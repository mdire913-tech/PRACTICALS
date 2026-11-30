# Experiment No. 1

## Aim
To identify different types of data and classify them into Structured, Semi-Structured, and Unstructured formats using real-world examples.

## Theory
Data is a collection of facts, figures, observations, or information that can be stored and processed by computers. Every organization collects data to make decisions.

Examples: Student Records, Bank Transactions, Hospital Records, Social Media Posts, Images, Videos, Emails.

Since different types of data have different structures, they are classified into three categories.

### 1. Structured Data
- Structured data is organized in rows and columns.
- It follows a predefined schema.
- It can easily be stored inside databases.

### 2. Semi-Structured Data
- Semi-structured data does not follow tables but contains tags or key-value pairs.
- Examples include: JSON, XML, HTML, and Email.

### 3. Unstructured Data
- Unstructured data has no predefined format.
- Examples: Images, Videos, Audio, PDF, Social Media Posts.
- Example: "Artificial Intelligence is transforming education."

## Algorithm
1. Start.
2. Prepare sample data.
3. Identify the format.
4. Check whether rows and columns exist.
5. If yes, classify as Structured Data.
6. Otherwise, check whether tags or key-value pairs exist.
7. If yes, classify as Semi-Structured Data.
8. Otherwise, classify as Unstructured Data.
9. Display classification.
10. Stop.

## Python Program
```python
# Program to classify different types of data

structured = {
    "Roll No": [101, 102, 103],
    "Name": ["Amit", "Neha", "Rahul"],
    "Marks": [85, 91, 78]
}

semi_structured = {
    "Student": {
        "Name": "Amit",
        "Age": 20,
        "City": "Pune"
    }
}

unstructured = "Artificial Intelligence is changing the world."

print("Structured Data")
print(structured)

print("\\nSemi-Structured Data")
print(semi_structured)

print("\\nUnstructured Data")
print(unstructured)
```

## Output
```text
Structured Data
{'Roll No': [101, 102, 103], 'Name': ['Amit', 'Neha', 'Rahul'], 'Marks': [85, 91, 78]}

Semi-Structured Data
{'Student': {'Name': 'Amit', 'Age': 20, 'City': 'Pune'}}

Unstructured Data
Artificial Intelligence is changing the world.
```

## Conclusion
The experiment successfully identified and classified data into Structured, Semi-Structured, and Unstructured formats. Structured data is suitable for relational databases; semi-structured data is commonly used in web services and APIs, while unstructured data is widely used in AI and machine learning applications. Proper classification is the first step in effective data analysis.
