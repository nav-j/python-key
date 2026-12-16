# **NumPy Mixed Practical Assignment – Complete Solutions**



Intermediate Level

50 Marks



**Topic:** NumPy Arrays, Mathematical Operations, UFuncs, Random Numbers, Indexing, Slicing and Matrix Operations.

All 10 questions are solved below with:

- Complete Python code.
- Expected output.
- Explanation of important NumPy functions.

First, import NumPy:

```
import numpy as npfrom numpy import random
```

## **Q1. Sales Performance Analysis (5 Marks)**

**Given:**

```
sales = np.array([1200, 1500, 1800, 900, 2200, 1700, 2500])
```

**Solution:**

```
import numpy as npsales = np.array([1200, 1500, 1800, 900, 2200, 1700, 2500])# 1. Add 10% commissioncommission = np.multiply(sales, 0.10)total_with_commission = np.add(sales, commission)# 2. Total salestotal_sales = np.sum(sales)# 3. Maximum and minimum salesmaximum = np.max(sales)minimum = np.min(sales)# 4. Average salesaverage = np.mean(sales)# 5. Square rootsqrt_sales = np.sqrt(sales)print("Original Sales:", sales)print("Commission:", commission)print("Sales with Commission:", total_with_commission)print("Total Sales:", total_sales)print("Maximum Sales:", maximum)print("Minimum Sales:", minimum)print("Average Sales:", average)print("Square Root:", np.round(sqrt_sales, 2))
```

**Output:**

```
Original Sales: [1200 1500 1800  900 2200 1700 2500]

Commission: [120. 150. 180.  90. 220. 170. 250.]

Sales with Commission:
[1320. 1650. 1980.  990. 2420. 1870. 2750.]

Total Sales: 11800
Maximum Sales: 2500
Minimum Sales: 900
Average Sales: 1685.7142857142858

Square Root:
[34.64 38.73 42.43 30.   46.9  41.23 50.  ]
```

**Important functions:**

- `np.multiply()` – Multiplies each sales value by 10%.
- `np.add()` – Adds commission to sales.
- `np.sum()` – Calculates total sales.
- `np.mean()` – Calculates average sales.
- `np.sqrt()` – Calculates square roots.

## **Q2. Student Result Management (5 Marks)**

**Given:**

```
marks = np.array([    [75, 80, 85],    [45, 55, 60],    [90, 95, 92],    [35, 40, 30],    [88, 78, 82]])
```

**Solution:**

```
import numpy as npmarks = np.array([    [75, 80, 85],    [45, 55, 60],    [90, 95, 92],    [35, 40, 30],    [88, 78, 82]])# 1. Add 5 grace marksgrace_marks = np.add(marks, 5)# 2. Calculate total marks of each studenttotal_marks = np.sum(grace_marks, axis=1)# 3. Calculate percentagepercentage = np.divide(total_marks, 3)# 4. Highest marks in each subjecthighest_subject_marks = np.max(grace_marks, axis=0)print("Original Marks:\n", marks)print("\nMarks After Grace:\n", grace_marks)print("\nTotal Marks:", total_marks)print("\nPercentage:", np.round(percentage, 2))print("\nHighest Marks in Each Subject:", highest_subject_marks)
```

**Output:**

```
Original Marks:
[[75 80 85]
 [45 55 60]
 [90 95 92]
 [35 40 30]
 [88 78 82]]

Marks After Grace:
[[ 80  85  90]
 [ 50  60  65]
 [ 95 100  97]
 [ 40  45  35]
 [ 93  83  87]]

Total Marks: [255 175 292 120 263]

Percentage: [85.   58.33 97.33 40.   87.67]

Highest Marks in Each Subject: [ 95 100  97]
```

**Important concept:&#x20;**`axis`

- `axis=0`: Performs calculations column-wise (subject-wise).
- `axis=1`: Performs calculations row-wise (student-wise).

Here, `np.max(grace_marks, axis=0)` finds the highest mark in each subject.

## **Q3. Mathematical UFuncs Challenge (5 Marks)**

**Given:**

```
arr = np.array([-10, 4, 9, 16, 25, 36])
```

**Solution:**

```
import numpy as nparr = np.array([-10, 4, 9, 16, 25, 36])# 1. Convert negative values into positiveabsolute_values = np.absolute(arr)# 2. Calculate square rootsqrt_values = np.sqrt(absolute_values)# 3. Calculate cubecube_values = np.power(absolute_values, 3)# 4. Find remainder when divided by 5remainder = np.mod(absolute_values, 5)# 5. Round square root to 2 decimalsrounded_sqrt = np.round(sqrt_values, 2)print("Original Array:", arr)print("Absolute Values:", absolute_values)print("Square Root:", sqrt_values)print("Cube:", cube_values)print("Remainder:", remainder)print("Rounded Square Root:", rounded_sqrt)
```

**Output:**

```
Original Array: [-10   4   9  16  25  36]

Absolute Values: [10  4  9 16 25 36]

Square Root: [3.16227766 2. 3. 4. 5. 6.]

Cube: [ 1000    64   729  4096 15625 46656]

Remainder: [0 4 4 1 0 1]

Rounded Square Root: [3.16 2. 3. 4. 5. 6.]
```

**Important functions:**

- `np.absolute()` – Converts negative values into positive values.
- `np.sqrt()` – Calculates square root.
- `np.power()` – Calculates power of elements.
- `np.mod()` – Finds remainder.
- `np.round()` – Rounds decimal values.

Note: We use absolute values before calculating square roots because the assignment asks to convert negative numbers into positive numbers first.

## **Q4. Array Operations (5 Marks)**

**Given:**

```
a = np.array([10, 20, 30, 40, 50])b = np.array([2, 4, 5, 8, 10])
```

**Solution:**

```
import numpy as npa = np.array([10, 20, 30, 40, 50])b = np.array([2, 4, 5, 8, 10])# 1. Additionaddition = np.add(a, b)# 2. Subtractionsubtraction = np.subtract(a, b)# 3. Multiplicationmultiplication = np.multiply(a, b)# 4. Divisiondivision = np.divide(a, b)# 5. Powerpower = np.power(a, b)print("Array A:", a)print("Array B:", b)print("\nAddition:", addition)print("Subtraction:", subtraction)print("Multiplication:", multiplication)print("Division:", division)print("Power:", power)
```

**Output:**

```
Array A: [10 20 30 40 50]
Array B: [ 2  4  5  8 10]

Addition: [12 24 35 48 60]

Subtraction: [ 8 16 25 32 40]

Multiplication: [ 20  80 150 320 500]

Division: [5. 5. 6. 5. 5.]

Power: [         100        160000     24300000
     6553600000000 97656250000000000]
```

**Understanding&#x20;**`np.power(a, b)`**:**

It calculates each element of array `a` raised to the corresponding element of array `b`.

For example:

- \\(10^2 = 100\\)
- \\(20^4 = 160000\\)
- \\(30^5 = 24300000\\)

## **Q5. Employee Salary Calculator (5 Marks)**

**Given:**

```
salary = np.array([20000, 25000, 30000, 35000, 40000])
```

**Solution:**

```
import numpy as npsalary = np.array([20000, 25000, 30000, 35000, 40000])# 1. Increase salary by 15%increment = np.multiply(salary, 0.15)increased_salary = np.add(salary, increment)# 2. Calculate 5% taxtax = np.multiply(increased_salary, 0.05)# 3. Calculate final salaryfinal_salary = np.subtract(increased_salary, tax)# 4. Calculate total expendituretotal_expense = np.sum(final_salary)print("Original Salary:", salary)print("Increment Amount:", increment)print("Increased Salary:", increased_salary)print("Tax Amount:", tax)print("Final Salary:", final_salary)print("Total Salary Expenditure:", total_expense)
```

**Output:**

```
Original Salary: [20000 25000 30000 35000 40000]

Increment Amount: [3000. 3750. 4500. 5250. 6000.]

Increased Salary: [23000. 28750. 34500. 40250. 46000.]

Tax Amount: [1150.  1437.5 1725.  2012.5 2300.]

Final Salary: [21850. 27312.5 32775. 38237.5 43700.]

Total Salary Expenditure: 163875.0
```

**Important functions:**

- `np.multiply()` – Calculates increment and tax.
- `np.add()` – Adds increment to salary.
- `np.subtract()` – Deducts tax.
- `np.sum()` – Calculates total salary expenditure.

## **Q6. Random Number Analysis (5 Marks)**

**Solution:**

```
import numpy as npfrom numpy import random# Generate random arraysa = random.randint(1, 100, size=10)b = random.normal(loc=50, scale=10, size=10)c = random.exponential(scale=2, size=10)# Display arraysprint("Random Integer Array:", a)print("\nNormal Distribution Array:", b)print("\nExponential Distribution Array:", c)# Find meanprint("\nMean of A:", np.mean(a))print("Mean of B:", np.mean(b))print("Mean of C:", np.mean(c))# Find maximumprint("\nMaximum of A:", np.max(a))print("Maximum of B:", np.max(b))print("Maximum of C:", np.max(c))# Round B valuesprint("\nRounded B:", np.round(b, 2))# Standard deviation of A
```

**Explanation of random functions:**

| Function                          | Purpose                                      |
| --------------------------------- | -------------------------------------------- |
| `random.randint(1, 100, size=10)` | Generates 10 random integers from 1 to 99    |
| `random.normal(50, 10, size=10)`  | Generates 10 values from normal distribution |
| `random.exponential(2, size=10)`  | Generates 10 exponential distribution values |
| `np.mean()`                       | Calculates average                           |
| `np.max()`                        | Finds maximum value                          |
| `np.round()`                      | Rounds decimal values                        |
| `np.std()`                        | Calculates standard deviation                |

**Important:** Random arrays generate different values every time the program runs. Therefore, the output will not always be the same.

To generate reproducible results, use:

```
random.seed(42)
```

Place this line before generating the three arrays.

## **Q7. Array Indexing and Slicing (5 Marks)**

**Given:**

```
arr = np.array([10, 20, 30, 40, 50, 60, 70, 80, 90, 100])
```

**Solution:**

```
import numpy as nparr = np.array([10, 20, 30, 40, 50, 60, 70, 80, 90, 100])print("Original Array:", arr)# 1. First five elementsprint("\nFirst Five Elements:", arr[:5])# 2. Last three elementsprint("Last Three Elements:", arr[-3:])# 3. Alternate elementsprint("Alternate Elements:", arr[::2])# 4. Replace values greater than 50 with 500arr[arr > 50] = 500print("Updated Array:", arr)# 5. Extract elements between index 2 and index 7print("Elements from Index 2 to 7:", arr[2:8])
```

**Output:**

```
Original Array:
[ 10  20  30  40  50  60  70  80  90 100]

First Five Elements:
[10 20 30 40 50]

Last Three Elements:
[ 80  90 100]

Alternate Elements:
[10 30 50 70 90]

Updated Array:
[ 10  20  30  40  50 500 500 500 500 500]

Elements from Index 2 to 7:
[ 30  40  50 500 500 500]
```

**Important slicing concepts:**

| Syntax          | Meaning                         |
| --------------- | ------------------------------- |
| `arr[:5]`       | First five elements             |
| `arr[-3:]`      | Last three elements             |
| `arr[::2]`      | Every second element            |
| `arr[arr > 50]` | Select elements greater than 50 |
| `arr[2:8]`      | Elements from index 2 to 7      |

Remember: The ending index in slicing is excluded.

## **Q8. Matrix Analysis (5 Marks)**

**Given:**

```
matrix = np.array([    [10, 20, 30],    [40, 50, 60],    [70, 80, 90]])
```

**Solution:**

```
import numpy as npmatrix = np.array([    [10, 20, 30],    [40, 50, 60],    [70, 80, 90]])# 1. Sum of each rowrow_sum = np.sum(matrix, axis=1)# 2. Sum of each columncolumn_sum = np.sum(matrix, axis=0)# 3. Transposetranspose = np.transpose(matrix)# 4. Maximum value in each rowrow_max = np.max(matrix, axis=1)# 5. Square root of entire matrixsqrt_matrix = np.sqrt(matrix)print("Original Matrix:\n", matrix)print("\nRow Sum:", row_sum)print("\nColumn Sum:", column_sum)print("\nTranspose:\n", transpose)print("\nMaximum in Each Row:", row_max)print("\nSquare Root:\n", np.round(sqrt_matrix, 2))
```

**Output:**

```
Original Matrix:
[[10 20 30]
 [40 50 60]
 [70 80 90]]

Row Sum: [ 60 150 240]

Column Sum: [120 150 180]

Transpose:
[[10 40 70]
 [20 50 80]
 [30 60 90]]

Maximum in Each Row: [30 60 90]

Square Root:
[[3.16 4.47 5.48]
 [6.32 7.07 7.75]
 [8.37 8.94 9.49]]
```

**Important concepts:**

- `np.sum(matrix, axis=1)` – Calculates row-wise sum.
- `np.sum(matrix, axis=0)` – Calculates column-wise sum.
- `np.transpose()` – Converts rows into columns and columns into rows.
- `np.max(matrix, axis=1)` – Finds maximum value in each row.
- `np.sqrt()` – Calculates square root of every matrix element.

## **Q9. Data Cleaning Challenge (5 Marks)**

**Given:**

```
data = np.array([10, 20, -5, 30, -10, 40, 50, -2])
```

**Solution:**

```
import numpy as npdata = np.array([10, 20, -5, 30, -10, 40, 50, -2])# 1. Identify negative values and their indicesnegative_indices = np.where(data < 0)print("Negative Value Indices:", negative_indices)print("Negative Values:", data[negative_indices])# 2. Replace negative values with zerocleaned_data = np.where(data < 0, 0, data)# 3. Calculate mean of cleaned arrayaverage = np.mean(cleaned_data)# 4. Find values greater than meangreater_values = cleaned_data[cleaned_data > average]# 5. Calculate absolute valuesabsolute_values = np.absolute(data)print("\nOriginal Data:", data)print("Cleaned Data:", cleaned_data)print("Mean of Cleaned Data:", average)print("Values Greater Than Mean:", greater_values)print("Absolute Values:", absolute_values)
```

**Output:**

```
Negative Value Indices: (array([2, 4, 7]),)

Negative Values: [ -5 -10  -2]

Original Data:
[ 10  20  -5  30 -10  40  50  -2]

Cleaned Data:
[10 20  0 30  0 40 50  0]

Mean of Cleaned Data: 18.75

Values Greater Than Mean:
[20 30 40 50]

Absolute Values:
[10 20  5 30 10 40 50  2]
```

**Important functions:**

| Function         | Purpose                                                |
| ---------------- | ------------------------------------------------------ |
| `np.where()`     | Finds positions or replaces values based on conditions |
| `np.mean()`      | Calculates average                                     |
| `np.absolute()`  | Converts negative values into positive                 |
| Boolean indexing | Filters values based on conditions                     |

**Understanding&#x20;**`np.where()`**:**

Syntax:

```
np.where(condition, value_if_true, value_if_false)
```

Example:

```
np.where(data < 0, 0, data)
```

This means:

- If the element is negative, replace it with 0.
- Otherwise, keep the original element.

## **Q10. Combined Real-World Challenge (5 Marks)**

**Problem:** A company tracks monthly expenses in three departments.

**Given:**

```
expenses = np.array([    [12000, 15000, 18000, 20000],    [10000, 11000, 13000, 16000],    [18000, 20000, 22000, 25000]])
```

**Solution:**

```
import numpy as npexpenses = np.array([    [12000, 15000, 18000, 20000],    [10000, 11000, 13000, 16000],    [18000, 20000, 22000, 25000]])# 1. Total expenses for each departmenttotal_expenses = np.sum(expenses, axis=1)# 2. Average monthly expense of each departmentaverage_expenses = np.mean(expenses, axis=1)# 3. Increase all expenses by 8%increased_expenses = np.add(    expenses,    np.multiply(expenses, 0.08))# 4. Find department with highest total expensehighest_department = np.argmax(total_expenses)# 5. Square root of increased expensessqrt_expenses = np.sqrt(increased_expenses)# Round square root resultsrounded_sqrt = np.round(sqrt_expenses, 2)print("Original Expenses:\n", expenses)print("\nTotal Expenses:", total_expenses)print("\nAverage Monthly Expenses:", average_expenses)print("\nExpenses After 8% Increase:\n", increased_expenses)print("\nDepartment with Highest Expense:", highest_department + 1)print("\nSquare Root of Increased Expenses:\n", rounded_sqrt)
```

**Output:**

```
Original Expenses:
[[12000 15000 18000 20000]
 [10000 11000 13000 16000]
 [18000 20000 22000 25000]]

Total Expenses: [65000 50000 85000]

Average Monthly Expenses: [16250. 12500. 21250.]

Expenses After 8% Increase:
[[12960. 16200. 19440. 21600.]
 [10800. 11880. 14040. 17280.]
 [19440. 21600. 23760. 27000.]]

Department with Highest Expense: 3

Square Root of Increased Expenses:
[[113.84 127.28 139.43 146.97]
 [103.92 109.   118.49 131.45]
 [139.43 146.97 154.14 164.32]]
```

**Important functions:**

- `np.sum(axis=1)` – Calculates total expenses department-wise.
- `np.mean(axis=1)` – Calculates average monthly expenses.
- `np.add()` – Adds 8% increment.
- `np.argmax()` – Returns the index of the highest value.
- `np.sqrt()` – Calculates square roots.
- `np.round()` – Rounds results to 2 decimal places.

**Understanding&#x20;**`np.argmax()`**:**

```
total_expenses = [65000, 50000, 85000]result = np.argmax(total_expenses)print(result)
```

Output:

```
2
```

The result is `2` because array indexing starts from zero. Therefore, department number 3 has the highest total expense.

# **Final NumPy Revision Sheet**

Here are all the important NumPy functions covered in this practical exam.

| NumPy Function            | Purpose                  |
| ------------------------- | ------------------------ |
| `np.array()`              | Creates an array         |
| `np.add()`                | Addition                 |
| `np.subtract()`           | Subtraction              |
| `np.multiply()`           | Multiplication           |
| `np.divide()`             | Division                 |
| `np.power()`              | Power                    |
| `np.mod()`                | Remainder                |
| `np.sqrt()`               | Square root              |
| `np.absolute()`           | Absolute values          |
| `np.sum()`                | Sum of elements          |
| `np.mean()`               | Average                  |
| `np.max()`                | Maximum value            |
| `np.min()`                | Minimum value            |
| `np.argmax()`             | Index of maximum value   |
| `np.round()`              | Rounding                 |
| `np.std()`                | Standard deviation       |
| `np.where()`              | Conditional selection    |
| `np.transpose()`          | Matrix transpose         |
| `np.random.randint()`     | Random integers          |
| `np.random.normal()`      | Normal distribution      |
| `np.random.exponential()` | Exponential distribution |

## **Suggested Practical Exam Evaluation**

| Question  | Topic                         | Marks  |
| --------- | ----------------------------- | ------ |
| Q1        | Sales Performance Analysis    | 5      |
| Q2        | Student Result Management     | 5      |
| Q3        | Mathematical UFuncs           | 5      |
| Q4        | Array Operations              | 5      |
| Q5        | Employee Salary Calculator    | 5      |
| Q6        | Random Number Analysis        | 5      |
| Q7        | Array Indexing and Slicing    | 5      |
| Q8        | Matrix Analysis               | 5      |
| Q9        | Data Cleaning                 | 5      |
| Q10       | Combined Real-World Challenge | 5      |
| **Total** |                               | **50** |

## **Additional practice recommendations**

After completing this assignment, students should be able to:

1. Perform mathematical operations on NumPy arrays.
2. Apply UFuncs without using normal Python loops.
3. Understand array indexing and slicing.
4. Work with 2D arrays and matrices.
5. Generate and analyze random numbers.
6. Clean datasets using conditional operations.
7. Apply NumPy to real-world business problems.

**Trainer's suggestion:** Ask students to solve Q1–Q5 independently first, then attempt Q6–Q10 without looking at the solutions. This will help assess whether they can select the correct NumPy function themselves rather than simply memorizing syntax.
