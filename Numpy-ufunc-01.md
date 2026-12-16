# **NumPy Practical Assignment: Universal Functions (UFuncs)**

Practical Task

Intermediate Level

50 Marks

## **1. Introduction**

NumPy UFuncs (Universal Functions) are functions that perform mathematical operations on NumPy arrays element by element.

Example:

```
import numpy as nparr = np.array([10, 20, 30, 40])result = np.sqrt(arr)print(result)
```

Output:

```
[3.162 4.472 5.477 6.325]
```

## **2. Practical Questions**

### **Section A: Basic UFuncs (10 Marks)**

**Q1. Square Root**

Create an array:

```
arr = np.array([16, 25, 36, 49, 64])
```

\- Find the square root of every element using `np.sqrt()`.

**Q2. Power Function**

Create an array:

```
arr = np.array([2, 3, 4, 5, 6])
```

\- Calculate the cube of every element using `np.power()`.

**Q3. Absolute Values**

Create an array:

```
arr = np.array([-10, -20, 15, -30, 40])
```

\- Convert all negative values into positive values using `np.absolute()`.

### **Section B: Mathematical UFuncs (15 Marks)**

**Q4. Addition**

```
arr1 = np.array([10, 20, 30, 40])arr2 = np.array([5, 10, 15, 20])
```

\- Add both arrays using `np.add()`.

**Q5. Subtraction**

\- Subtract `arr2` from `arr1` using `np.subtract()`.

**Q6. Multiplication**

\- Multiply both arrays using `np.multiply()`.

**Q7. Division**

\- Divide `arr1` by `arr2` using `np.divide()`.

**Q8. Remainder**

```
arr = np.array([10, 15, 20, 25, 30])
```

\- Find the remainder when every element is divided by 3 using `np.mod()`.

### **Section C: Advanced Mathematical UFuncs (15 Marks)**

**Q9. Exponential Function**

```
arr = np.array([1, 2, 3, 4, 5])
```

\- Calculate the exponential of each element using `np.exp()`.

**Q10. Logarithm**

```
arr = np.array([1, 10, 100, 1000])
```

\- Calculate the natural logarithm using `np.log()`.

**Q11. Trigonometric Functions**

```
arr = np.array([0, 30, 45, 60, 90])
```

- Convert degrees into radians using `np.deg2rad()`.
- Calculate sine using `np.sin()`.
- Calculate cosine using `np.cos()`.

**Q12. Floor and Ceiling**

```
arr = np.array([2.3, 4.7, 5.1, 7.8, 9.5])
```

- Find the floor values using `np.floor()`.
- Find the ceiling values using `np.ceil()`.

### **Section D: Real-World Application (10 Marks)**

**Q13. Student Marks Analysis**

A teacher has collected marks of five students in three subjects.

```
marks = np.array([    [75, 80, 85],    [60, 65, 70],    [90, 95, 92],    [45, 55, 50],    [88, 78, 82]])
```

Perform the following operations:

1. Add 5 grace marks to every subject using `np.add()`.
2. Calculate the percentage of every student (assuming each subject is out of 100).
3. Round percentages to 2 decimal places using `np.round()`.
4. Find the square root of every student's percentage using `np.sqrt()`.
5. Find the highest subject mark for each student using `np.max()`.
6. Find the lowest subject mark for each student using `np.min()`.

## **3. Important NumPy UFuncs Reference**

| Function        | Purpose                     |
| --------------- | --------------------------- |
| `np.add()`      | Addition                    |
| `np.subtract()` | Subtraction                 |
| `np.multiply()` | Multiplication              |
| `np.divide()`   | Division                    |
| `np.power()`    | Power                       |
| `np.mod()`      | Remainder                   |
| `np.sqrt()`     | Square root                 |
| `np.absolute()` | Absolute value              |
| `np.exp()`      | Exponential                 |
| `np.log()`      | Natural logarithm           |
| `np.sin()`      | Sine                        |
| `np.cos()`      | Cosine                      |
| `np.floor()`    | Round down                  |
| `np.ceil()`     | Round up                    |
| `np.round()`    | Round to specified decimals |

## **4. Bonus Challenge**

**Q14. Salary Calculator**

A company has the following employee salaries:

```
salary = np.array([25000, 30000, 35000, 40000, 45000])
```

Perform these operations:

1. Increase every salary by 10%.
2. Calculate 5% tax on the increased salary.
3. Subtract tax from the increased salary.
4. Round the final salaries to 2 decimal places.
5. Find the total salary expense using `np.sum()`.
