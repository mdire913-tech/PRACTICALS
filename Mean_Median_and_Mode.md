# Experiment No. 6

## Aim
To calculate the Mean, Median, and Mode of a given dataset using Python and understand their use as measures of central tendency.

## Theory
Measures of central tendency are statistical methods used to find a central or typical value in a dataset.

The three commonly used measures are:
1. **Mean:** Mean is the average of all values.
2. **Median:** Median is the middle value of a dataset after arranging the values in ascending or descending order.
3. **Mode:** Mode is the value that occurs most frequently in a dataset.

## Algorithm
1. Start the program.
2. Create a dataset.
3. Calculate the sum of all observations.
4. Calculate the number of observations.
5. Calculate the mean.
6. Arrange the data in ascending order.
7. Find the median.
8. Count the frequency of each value.
9. Find the most frequently occurring value as the mode.
10. Display Mean, Median, and Mode.
11. Stop.

## Python Program
```python
# Calculation of Mean, Median and Mode
from statistics import mean, median, mode

# Given dataset
data = [10, 20, 20, 30, 30, 30, 40, 50, 60]

# Calculate Mean
mean_value = mean(data)

# Calculate Median
median_value = median(data)

# Calculate Mode
mode_value = mode(data)

# Display results
print("Dataset:", data)
print("Mean:", mean_value)
print("Median:", median_value)
print("Mode:", mode_value)
```

## Output
```text
Dataset: [10, 20, 20, 30, 30, 30, 40, 50, 60]
Mean: 32.22222222222222
Median: 30
Mode: 30
```

## Conclusion
The experiment successfully calculated the Mean, Median, and Mode of a given dataset using Python. It was observed that each measure provides different information about the center of the data. Mean is useful for finding the average, median is useful when extreme values are present, and mode is useful for identifying the most frequently occurring value.
