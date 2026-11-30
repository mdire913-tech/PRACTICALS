# Experiment No. 2

## Aim
To study various data collection methods and collect a small sample dataset for data analysis using different sources.

## Theory
Data collection is the process of gathering information from different sources for analysis and decision-making. It is the first step in the Data Science process because the quality of collected data directly affects the accuracy of results.

Well-organized and accurate data helps in identifying patterns, making predictions, and solving real-world problems.

Data can be collected in two ways:

### 1. Primary Data
Primary data is collected directly by the researcher for a specific purpose.

Examples: Surveys, Interviews, Questionnaires, Observations, Experiments.

### 2. Secondary Data
Secondary data is collected by someone else and is reused for analysis.

Examples: Government reports, Research papers, College records, Kaggle datasets, UC Irvine Machine Learning Repository.

### Common Data Collection Methods
- **Survey:** Collecting information from many people using questionnaires.
- **Interview:** Asking questions directly to individuals.
- **Observation:** Collecting data by observing people or events.
- **Questionnaire:** A set of written questions answered by participants.
- **Online Sources:** Collecting data from websites, Google Forms, APIs, and databases.

## Algorithm
1. Start.
2. Define the objective of data collection.
3. Select an appropriate data collection method.
4. Collect student information.
5. Store the collected data in lists.
6. Display the collected dataset.
7. Stop.

## Python Program
```python
# Study different data collection methods and collect a small sample dataset

students = [
    ["101", "Amit", 19, "Male", 90, 22, 75],
    ["102", "Neha", 20, "Female", 95, 24, 82],
    ["103", "Rahul", 19, "Male", 80, 20, 70],
    ["104", "Sneha", 20, "Female", 88, 23, 78],
    ["105", "Rohit", 19, "Male", 92, 25, 85]
]

print("Student Dataset")
print("-" * 85)

print(f"{'ID':<6}{'Name':<10}{'Age':<6}{'Gender':<10}{'Attendance':<15}{'Internal':<12}{'Final':<8}")

print("-" * 85)

for student in students:
    print(f"{student[0]:<6}{student[1]:<10}{student[2]:<6}{student[3]:<10}{student[4]:<15}{student[5]:<12}{student[6]:<8}")

print("-" * 85)
print("Total Students:", len(students))
```

## Output
```text
Student Dataset
-------------------------------------------------------------------------------------
ID    Name      Age   Gender    Attendance     Internal    Final
-------------------------------------------------------------------------------------
101   Amit      19    Male      90             22          75
102   Neha      20    Female    95             24          82
103   Rahul     19    Male      80             20          70
104   Sneha     20    Female    88             23          78
105   Rohit     19    Male      92             25          85
-------------------------------------------------------------------------------------
Total Students: 5
```

## Conclusion
The experiment successfully demonstrated different data collection methods such as surveys, interviews, observations, questionnaires, and online data sources. A small student dataset was created and displayed using Python. This experiment highlights that accurate and systematic data collection is the foundation of data analysis, visualization, and machine learning. High-quality data enables reliable insights and better decision-making.
