# **NumPy Practical Assignment – Complete Solution**

**Topic:** Universal Functions (UFuncs)\
**Level:** Intermediate\
**Total Marks:** 50 + Bonus

First, import NumPy:

```
import numpy as np
```

## **Section A: Basic UFuncs (10 Marks)**

### **Q1. Square Root –&#x20;**`np.sqrt()`

```
arr = np.array([16, 25, 36, 49, 64])result = np.sqrt(arr)print("Square Root:", result)
```

**Output:**

```
Square Root: [4. 5. 6. 7. 8.]
```

### **Q2. Power Function –&#x20;**`np.power()`

```
arr = np.array([2, 3, 4, 5, 6])result = np.power(arr, 3)print("Cube:", result)
```

**Output:**

```
Cube: [  8  27  64 125 216]
```

### **Q3. Absolute Values –&#x20;**`np.absolute()`

```
arr = np.array([-10, -20, 15, -30, 40])result = np.absolute(arr)print("Absolute Values:", result)
```

**Output:**

```
Absolute Values: [10 20 15 30 40]
```

## **Section B: Mathematical UFuncs (15 Marks)**

Use these two arrays for Q4–Q7:

```
arr1 = np.array([10, 20, 30, 40])arr2 = np.array([5, 10, 15, 20])
```

### **Q4. Addition –&#x20;**`np.add()`

```
result = np.add(arr1, arr2)print("Addition:", result)
```

**Output:**

```
Addition: [15 30 45 60]
```

### **Q5. Subtraction –&#x20;**`np.subtract()`

```
result = np.subtract(arr1, arr2)print("Subtraction:", result)
```

**Output:**

```
Subtraction: [ 5 10 15 20]
```

### **Q6. Multiplication –&#x20;**`np.multiply()`

```
result = np.multiply(arr1, arr2)print("Multiplication:", result)
```

**Output:**

```
Multiplication: [ 50 200 450 800]
```

### **Q7. Division –&#x20;**`np.divide()`

```
result = np.divide(arr1, arr2)print("Division:", result)
```

**Output:**

```
Division: [2. 2. 2. 2.]
```

### **Q8. Remainder –&#x20;**`np.mod()`

```
arr = np.array([10, 15, 20, 25, 30])result = np.mod(arr, 3)print("Remainder:", result)
```

**Output:**

```
Remainder: [1 0 2 1 0]
```

## **Section C: Advanced Mathematical UFuncs (15 Marks)**

### **Q9. Exponential Function –&#x20;**`np.exp()`

```
arr = np.array([1, 2, 3, 4, 5])result = np.exp(arr)print("Exponential:", result)
```

**Output:**

```
Exponential: [  2.71828183   7.3890561   20.08553692
  54.59815003 148.4131591 ]
```

### **Q10. Natural Logarithm –&#x20;**`np.log()`

```
arr = np.array([1, 10, 100, 1000])result = np.log(arr)print("Natural Logarithm:", result)
```

**Output:**

```
Natural Logarithm: [0.         2.30258509 4.60517019 6.90775528]
```

### **Q11. Trigonometric Functions**

```
arr = np.array([0, 30, 45, 60, 90])# Convert degrees into radiansradians = np.deg2rad(arr)# Calculate sinesine = np.sin(radians)# Calculate cosinecosine = np.cos(radians)print("Radians:", radians)print("Sine:", sine)print("Cosine:", cosine)
```

**Output:**

```
Radians: [0.         0.52359878 0.78539816 1.04719755 1.57079633]

Sine: [0.         0.5        0.70710678 0.8660254  1.        ]

Cosine: [1.000000e+00 8.660254e-01 7.071068e-01
        5.000000e-01 6.123234e-17]
```

Note: The cosine of 90° is mathematically zero. The tiny value displayed is caused by floating-point precision.

### **Q12. Floor and Ceiling**

```
arr = np.array([2.3, 4.7, 5.1, 7.8, 9.5])floor_values = np.floor(arr)ceil_values = np.ceil(arr)print("Floor Values:", floor_values)print("Ceiling Values:", ceil_values)
```

**Output:**

```
Floor Values: [2. 4. 5. 7. 9.]
Ceiling Values: [ 3.  5.  6.  8. 10.]
```

## **Section D: Real-World Application (10 Marks)**

### **Q13. Student Marks Analysis**

**Complete Python code:**

```
import numpy as npmarks = np.array([    [75, 80, 85],    [60, 65, 70],    [90, 95, 92],    [45, 55, 50],    [88, 78, 82]])# 1. Add 5 grace marksgrace_marks = np.add(marks, 5)# 2. Calculate percentagepercentage = np.sum(grace_marks, axis=1) / 3# 3. Round percentage to 2 decimalspercentage = np.round(percentage, 2)# 4. Square root of percentagesqrt_percentage = np.sqrt(percentage)# 5. Highest marks of each studenthighest_marks = np.max(grace_marks, axis=1)# 6. Lowest marks of each studentlowest_marks = np.min(grace_marks, axis=1)print("Original Marks:\n", marks)print("\nMarks After Grace:\n", grace_marks)print("\nStudent Percentages:", percentage)print("\nSquare Root:", sqrt_percentage)print("\nHighest Marks:", highest_marks)print("\nLowest Marks:", lowest_marks)
```

**Output:**

```
Original Marks:
 [[75 80 85]
  [60 65 70]
  [90 95 92]
  [45 55 50]
  [88 78 82]]

Marks After Grace:
 [[ 80  85  90]
  [ 65  70  75]
  [ 95 100  97]
  [ 50  60  55]
  [ 93  83  87]]

Student Percentages: [85.   70.   97.33 55.   87.67]

Square Root:
 [9.21954446 8.36660027 9.86559761 7.41619849 9.3632253 ]

Highest Marks: [ 90  75 100  60  93]

Lowest Marks: [80 65 95 50 83]
```

**Important concept: Understanding&#x20;**`axis=1`

- `axis=0`: Performs calculations column-wise.
- `axis=1`: Performs calculations row-wise.

Here, every row represents one student, so we use `axis=1` to calculate the total marks of each student.

## **Bonus Challenge**

### **Q14. Salary Calculator**

**Complete Python code:**

```
import numpy as npsalary = np.array([25000, 30000, 35000, 40000, 45000])# 1. Increase salary by 10%increased_salary = salary + (salary * 0.10)# 2. Calculate 5% taxtax = increased_salary * 0.05# 3. Subtract taxfinal_salary = increased_salary - tax# 4. Round final salaryfinal_salary = np.round(final_salary, 2)# 5. Calculate total salary expensetotal_expense = np.sum(final_salary)print("Original Salary:", salary)print("\nIncreased Salary:", increased_salary)print("\nTax Amount:", tax)print("\nFinal Salary:", final_salary)print("\nTotal Salary Expense:", total_expense)
```

**Output:**

```
Original Salary: [25000 30000 35000 40000 45000]

Increased Salary: [27500. 33000. 38500. 44000. 49500.]

Tax Amount: [1375. 1650. 1925. 2200. 2475.]

Final Salary: [26125. 31350. 36575. 41800. 47025.]

Total Salary Expense: 172875.0
```

## **Quick Revision Table – NumPy Functions**

| Function        | Purpose            |
| --------------- | ------------------ |
| `np.sqrt()`     | Square root        |
| `np.power()`    | Power              |
| `np.absolute()` | Absolute value     |
| `np.add()`      | Addition           |
| `np.subtract()` | Subtraction        |
| `np.multiply()` | Multiplication     |
| `np.divide()`   | Division           |
| `np.mod()`      | Remainder          |
| `np.exp()`      | Exponential        |
| `np.log()`      | Natural logarithm  |
| `np.deg2rad()`  | Degrees to radians |
| `np.sin()`      | Sine               |
| `np.cos()`      | Cosine             |
| `np.floor()`    | Round down         |
| `np.ceil()`     | Round up           |
| `np.round()`    | Decimal rounding   |
| `np.sum()`      | Sum of elements    |
| `np.max()`      | Maximum value      |
| `np.min()`      | Minimum value      |

**Teaching suggestion:** After students complete all 14 questions, ask them to create a single Python program combining all the UFuncs. This is a good intermediate-level practical exercise to test their understanding of NumPy arrays and mathematical operations.
