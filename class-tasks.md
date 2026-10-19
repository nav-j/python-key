##  Basic Class Tasks

### Task 1: Student Class

Create a class named `Student` with:

* `name`
* `age`
* `course`

Create an object and print all the information.

**Expected Output:**

```text
Name: Rohit
Age: 20
Course: Python
```

### Task 2: Car Class

Create a class `Car` with:

* `brand`
* `model`
* `year`

Create an object and display the car details.

**Example:**

```text
Brand: Toyota
Model: Fortuner
Year: 2024
```

---

### Task 3: Mobile Class

Create a class `Mobile` with:

* `brand`
* `model`
* `price`

Create two mobile objects and display their details.

---

##  Part 2: Classes with Methods

### Task 4: Student Result

Create a class `Student` with:

* `name`
* `marks`

Create a method called `display_result()` that prints:

```text
Student Name: Rohit
Marks: 85
```

---

### Task 5: Rectangle Class

Create a class `Rectangle` with:

* `length`
* `width`

Create two methods:

```python
area()
perimeter()
```

Calculate and display the area and perimeter.

**Formula:**

```text
Area = length × width

Perimeter = 2 × (length + width)
```

---

# Python Classes – Solutions

Here are the solutions to all 5 Python class tasks with simple code suitable for beginners.

## Task 1: Student Class

```
class Student:    def __init__(self, name, age, course):        self.name = name        self.age = age        self.course = courses1 = Student("Rohit", 20, "Python")print("Name:", s1.name)print("Age:", s1.age)print("Course:", s1.course)
```

Output:

```
Name: Rohit
Age: 20
Course: Python
```

Explanation:

- `class Student` creates a class.
- `__init__()` initializes the object's attributes.
- `self.name`, `self.age`, and `self.course` store the object's information.
- `s1` is an object of the `Student` class.

## Task 2: Car Class

```
class Car:    def __init__(self, brand, model, year):        self.brand = brand        self.model = model        self.year = yearc1 = Car("Toyota", "Fortuner", 2024)print("Brand:", c1.brand)print("Model:", c1.model)print("Year:", c1.year)
```

Output:

```
Brand: Toyota
Model: Fortuner
Year: 2024
```

Explanation: The `Car` class stores the brand, model, and year. The object `c1` contains the details of a Toyota Fortuner.

## Task 3: Mobile Class

Create two mobile objects and display their details.

```
class Mobile:    def __init__(self, brand, model, price):        self.brand = brand        self.model = model        self.price = pricem1 = Mobile("Apple", "iPhone 16", 70000)m2 = Mobile("Samsung", "Galaxy S25", 80000)print("Mobile 1 Details:")print("Brand:", m1.brand)print("Model:", m1.model)print("Price:", m1.price)print("\nMobile 2 Details:")print("Brand:", m2.brand)print("Model:", m2.model)print("Price:", m2.price)
```

Output:

```
Mobile 1 Details:
Brand: Apple
Model: iPhone 16
Price: 70000

Mobile 2 Details:
Brand: Samsung
Model: Galaxy S25
Price: 80000
```

Explanation:

- `m1` and `m2` are two different objects of the same class.
- Each object stores its own brand, model, and price.
- The same class can be used to create many objects with different values.

## Task 4: Student Result

Create a `display_result()` method to print the student's name and marks.

```
class Student:    def __init__(self, name, marks):        self.name = name        self.marks = marks    def display_result(self):        print("Student Name:", self.name)        print("Marks:", self.marks)s1 = Student("Rohit", 85)s1.display_result()
```

Output:

```
Student Name: Rohit
Marks: 85
```

Explanation:

- `display_result()` is a method defined inside the class.
- `s1.display_result()` calls that method using the object.
- The method accesses the object's attributes through `self`.

## Task 5: Rectangle Class

Calculate the area and perimeter using two methods.

```
class Rectangle:    def __init__(self, length, width):        self.length = length        self.width = width    def area(self):        return self.length * self.width    def perimeter(self):        return 2 * (self.length + self.width)r1 = Rectangle(10, 5)print("Length:", r1.length)print("Width:", r1.width)print("Area:", r1.area())print("Perimeter:", r1.perimeter())
```

Output:

```
Length: 10
Width: 5
Area: 50
Perimeter: 30
```

Explanation:

- `area()` calculates length × width and returns the result.
- `perimeter()` calculates 2 × (length + width) and returns the result.
- `return` sends the calculated value back to the place where the method was called.

For a rectangle with length `10` and width `5`:

- Area = 10 × 5 = 50
- Perimeter = 2 × (10 + 5) = 30

## Important concepts to remember

| Concept      | Meaning                                  |
| ------------ | ---------------------------------------- |
| `class`      | Defines a class or blueprint.            |
| `object`     | An instance of a class.                  |
| `__init__()` | Initializes an object's attributes.      |
| `self`       | Refers to the current object.            |
| `attribute`  | A variable that stores an object's data. |
| `method`     | A function defined inside a class.       |
| `return`     | Sends a value back to the caller.        |

Teaching tip: Tasks 1–3 demonstrate classes and objects, while Tasks 4–5 introduce methods. Students should understand these concepts before moving on to inheritance and other advanced OOP topics.
