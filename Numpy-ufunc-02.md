# **NumPy Mixed Practical Assignment**

Intermediate Level

Practical Exam

50 Marks

**Instructions:**

- Use NumPy for all operations.
- Avoid normal Python loops wherever possible.
- Display original arrays and calculated results.
- Use appropriate NumPy functions.

## **Q1. Sales Performance Analysis (5 Marks)**

A shop records sales for 7 days.

```
import numpy as npsales = np.array([1200, 1500, 1800, 900, 2200, 1700, 2500])
```

Perform the following tasks:

1. Add 10% commission to every sales value using `np.multiply()` and `np.add()`.
2. Find the total sales using `np.sum()`.
3. Find the maximum and minimum sales.
4. Calculate the average sales using `np.mean()`.
5. Find the square root of every sales value using `np.sqrt()`.

## **Q2. Student Result Management (5 Marks)**

```
marks = np.array([    [75, 80, 85],    [45, 55, 60],    [90, 95, 92],    [35, 40, 30],    [88, 78, 82]])
```

Tasks:

1. Add 5 grace marks to every subject.
2. Calculate total marks of each student.
3. Calculate the percentage of every student.
4. Find the highest marks in each subject.

## **Q3. Mathematical UFuncs Challenge (5 Marks)**

```
arr = np.array([-10, 4, 9, 16, 25, 36])
```

Tasks:

1. Convert negative values into positive values.
2. Calculate the square root of all elements.
3. Calculate the cube of all elements using `np.power()`.
4. Find the remainder when each element is divided by 5.
5. Round the square root results to 2 decimal places.

## **Q4. Array Operations (5 Marks)**

```
a = np.array([10, 20, 30, 40, 50])b = np.array([2, 4, 5, 8, 10])
```

Tasks:

1. Perform addition using `np.add()`.
2. Perform subtraction using `np.subtract()`.
3. Perform multiplication using `np.multiply()`.
4. Perform division using `np.divide()`.
5. Find the power of each element of `a` using corresponding elements of `b` with `np.power()`.

## **Q5. Employee Salary Calculator (5 Marks)**

```
salary = np.array([20000, 25000, 30000, 35000, 40000])
```

Tasks:

1. Increase salaries by 15%.
2. Calculate 5% tax on the increased salary.
3. Calculate final salary after tax deduction.
4. Find total salary expenditure using `np.sum()`.

## **Q6. Random Number Analysis (5 Marks)**

Generate random arrays using:

```
from numpy import randoma = random.randint(1, 100, size=10)b = random.normal(loc=50, scale=10, size=10)c = random.exponential(scale=2, size=10)
```

Tasks:

1. Display all three arrays.
2. Find the mean of each array.
3. Find the maximum value of each array.
4. Round the values of `b` to 2 decimal places.
5. Find the standard deviation of `a`.

## **Q7. Array Indexing and Slicing (5 Marks)**

```
arr = np.array([10, 20, 30, 40, 50, 60, 70, 80, 90, 100])
```

Tasks:

1. Display the first five elements.
2. Display the last three elements.
3. Display alternate elements.
4. Replace all values greater than 50 with 500.
5. Extract elements between index 2 and index 7.

## **Q8. Matrix Analysis (5 Marks)**

```
matrix = np.array([    [10, 20, 30],    [40, 50, 60],    [70, 80, 90]])
```

Tasks:

1. Find the sum of each row.
2. Find the sum of each column.
3. Calculate the transpose.
4. Find the maximum value in each row.
5. Calculate the square root of the entire matrix.

## **Q9. Data Cleaning Challenge (5 Marks)**

```
data = np.array([10, 20, -5, 30, -10, 40, 50, -2])
```

Tasks:

1. Identify all negative values using `np.where()`.
2. Replace negative values with zero.
3. Find the mean of the cleaned array.
4. Find values greater than the cleaned array's mean.
5. Calculate the absolute values using `np.absolute()`.

## **Q10. Combined Real-World Challenge (5 Marks)**

A company tracks monthly expenses in three departments.

```
expenses = np.array([    [12000, 15000, 18000, 20000],    [10000, 11000, 13000, 16000],    [18000, 20000, 22000, 25000]])
```

Tasks:

1. Calculate total expenses for each department.
2. Calculate the average monthly expense of each department.
3. Increase all expenses by 8%.
4. Find the department with the highest total expense.
5. Calculate the square root of all increased expenses and round the results to 2 decimal places.
