# Experiment No. 5

## Aim
To write and execute basic Python program using lists, dictionaries, loops, and functions for simple data handling and processing.

## Theory
Python provides several built-in programming concepts that are useful for storing and processing data.

### 1. Lists
A list is an ordered and mutable collection of elements. Lists are written using square brackets `[]` and can store multiple values.

Example:
```python
marks = [85, 90, 78, 92]
```

### 2. Dictionaries
A dictionary stores data in key-value pairs. It is written using curly brackets `{}` and is useful for representing structured records.

Example:
```python
student = {"Name": "Amit", "Marks": 85}
```

### 3. Loops
Loops are used to execute a block of code repeatedly. Python mainly provides `for` and `while` loops.

Example:
```python
for mark in marks:
    print(mark)
```

### 4. Functions
A function is a reusable block of code that performs a specific task. It is defined using the `def` keyword.

Example:
```python
def add(a, b):
    return a + b
```

These concepts are fundamental for data handling, processing, and analysis in Python and are widely used in Data Science.

## Algorithm
1. Start the program.
2. Create a list containing student names and marks.
3. Display the list elements using a loop.
4. Create a dictionary containing student information.
5. Access and display dictionary values.
6. Define a function to calculate the average marks.
7. Pass the marks list to the function.
8. Calculate and display the average.
9. Stop the program.

## Python Program
```python
# Basic Python program using lists, dictionaries, loops, and functions

# 1. Creating a list
students = ["Amit", "Neha", "Rahul", "Sneha", "Rohit"]

print("Student Names:")
for student in students:
    print(student)

# 2. Creating a list of marks
marks = [85, 92, 78, 88, 95]

print("\\nStudent Marks:")
for mark in marks:
    print(mark)

# 3. Creating a dictionary
student = {
    "RollNo": 101,
    "Name": "Amit",
    "Course": "BCA",
    "Marks": 85
}

print("\\nStudent Details:")
print(student)

# 4. Accessing dictionary values
print("\\nStudent Name:", student["Name"])
print("Student Marks:", student["Marks"])

# 5. Creating a function
def calculate_average(values):
    total = 0

    for value in values:
        total = total + value

    average = total / len(values)
    return average

# 6. Calling the function
average_marks = calculate_average(marks)

print("\\nAverage Marks:", average_marks)
```

## Output
```text
Student Names:
Amit
Neha
Rahul
Sneha
Rohit

Student Marks:
85
92
78
88
95

Student Details:
{'RollNo': 101, 'Name': 'Amit', 'Course': 'BCA', 'Marks': 85}

Student Name: Amit
Student Marks: 85

Average Marks: 87.6
```

## Conclusion
The experiment successfully demonstrated basic Python programming using lists, dictionaries, loops, and functions. Lists were used to store multiple values, dictionaries were used to represent structured information, loops were used for repeated processing, and functions were used to perform reusable calculations. These concepts provide a basic foundation for further Data Science programming.
