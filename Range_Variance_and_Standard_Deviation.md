# Experiment No. 7

## Aim
To calculate the Range, Variance, and Standard Deviation of a given sample dataset using Python.

## Theory
Measures of dispersion show how much the data values vary or spread around the central value.

### 1. Range
Range is the difference between the largest and smallest values.

```text
Range = Maximum - Minimum
```

### 2. Variance
Variance measures how far the values are spread from the mean.

For sample data:

```text
s² = Σ(x - x̄)² / (n - 1)
```

Where:
- `x` = individual value
- `x̄` = sample mean
- `n` = number of observations

### 3. Standard Deviation
Standard deviation is the square root of variance.

```text
s = √s²
```

A small standard deviation means the values are close to the mean, while a large standard deviation means the values are more spread out.

## Algorithm
1. Start the program.
2. Create a sample dataset.
3. Find the maximum and minimum values.
4. Calculate the range.
5. Calculate the sample variance.
6. Calculate the sample standard deviation.
7. Display all results.
8. Stop.

## Python Program
```python
# Calculate Range, Variance and Standard Deviation

import statistics

# Sample dataset
data = [10, 12, 15, 18, 20]

# Calculate Range
data_range = max(data) - min(data)

# Calculate Sample Variance
variance = statistics.variance(data)

# Calculate Sample Standard Deviation
standard_deviation = statistics.stdev(data)

# Display results
print("Sample Data:", data)
print("Range:", data_range)
print("Sample Variance:", variance)
print("Sample Standard Deviation:", standard_deviation)
```

## Output
```text
Sample Data: [10, 12, 15, 18, 20]
Range: 10
Sample Variance: 17
Sample Standard Deviation: 4.123105625617661
```

## Conclusion
The experiment successfully calculated the Range, Sample Variance, and Sample Standard Deviation using Python. These measures help understand the spread and variability of data and are important in statistical analysis and Data Science.
