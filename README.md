# 🐍 Python Learning Journey

Welcome to my Python Learning Journey! 🚀

I am learning Python from scratch and documenting my daily progress through practical coding examples.

This repository contains my Day 1 and Day 2 Python programs, concepts, and practice exercises.

---

# 📅 Day 1 – Python Operators & Type Conversion

## 📚 Topics Covered

- Arithmetic Operators
- Relational Operators
- Assignment Operators
- Logical Operators
- Type Conversion
- User Input
- Basic Mathematical Calculations

### 1. Arithmetic Operators

Arithmetic operators are used to perform mathematical calculations.

| Operator | Meaning | Example |
|---|---|---|
| `+` | Addition | 5 + 2 = 7 |
| `-` | Subtraction | 5 - 2 = 3 |
| `*` | Multiplication | 5 * 2 = 10 |
| `/` | Division | 5 / 2 = 2.5 |
| `%` | Modulus | 5 % 2 = 1 |
| `**` | Exponentiation | 5 ** 2 = 25 |

**Code:**

```python
a = 5
b = 2

print(a + b)
print(a - b)
print(a * b)
print(a / b)
print(a % b)
print(a ** b)
```

**Output:**

```text
7
3
10
2.5
1
25
```

### 2. Relational Operators

Relational operators compare two values and return `True` or `False`.

| Operator | Meaning |
|---|---|
| `==` | Equal to |
| `!=` | Not equal to |
| `>` | Greater than |
| `<` | Less than |
| `>=` | Greater than or equal to |
| `<=` | Less than or equal to |

**Code:**

```python
a = 50
b = 20

print(a == b)
print(a != b)
print(a >= b)
print(a > b)
print(a <= b)
print(a < b)
```

**Output:**

```text
False
True
True
True
False
False
```

### 3. Assignment Operators

Assignment operators are used to assign or update values in variables.

```python
num = 10

num **= 5

print("num:", num)
```

**Output:**

```text
num: 100000
```

### 4. Logical Operators

Logical operators are used to combine or reverse conditions.

| Operator | Meaning |
|---|---|
| `and` | True if both conditions are True |
| `or` | True if at least one condition is True |
| `not` | Reverses the result |

**Code:**

```python
a = 50
b = 30

print(not False)
print(not (a > b))

val1 = False
val2 = False

print("and operator:", val1 and val2)

print("or operator:", (a == b) or (a > b))
```

**Output:**

```text
True
False
and operator: False
or operator: True
```

### 5. Type Conversion

Type conversion means changing one data type into another.

Common functions:

- `int()` – Converts a value to an integer.
- `float()` – Converts a value to a float.
- `str()` – Converts a value to a string.

**Code:**

```python
a = float("5")
b = 4.25

print(type(a))
print(type(b))

print(a + b)
```

**Output:**

```text
<class 'float'>
<class 'float'>
9.25
```

### 6. Taking User Input

The `input()` function takes input from the user. Type conversion helps us store input as integers or floats.

```python
name = input("Enter your name: ")
age = int(input("Enter your age: "))
marks = float(input("Enter your marks: "))

print("Welcome", name)
print("Your age is", age)
print("Your marks are", marks)
```

### 7. Addition of Two Numbers

```python
x = int(input("Enter first number: "))
y = int(input("Enter second number: "))

print("Sum =", x + y)
```

### 8. Area of a Square

```python
side = int(input("Enter side of square: "))

area = side * side

print("Area of square =", area)
```

**Formula:**

Area = Side × Side

---

# 📅 Day 2 – Python Strings

## 📚 Topics Covered

- String Creation
- String Length (`len()`)
- String Concatenation
- String Indexing
- String Slicing
- Negative Indexing
- String Functions
- User Input
- Counting Characters

### 1. String Length – `len()`

The `len()` function returns the total number of characters in a string.

```python
str1 = "nirav"
len1 = len(str1)
print(len1)

str2 = "gavit"
len2 = len(str2)
print(len2)
```

**Output:**

```text
5
5
```

### 2. String Concatenation

Concatenation means joining two strings using the `+` operator.

```python
str1 = "nirav"
str2 = "gavit"

final_str = str1 + " " + str2

print(final_str)
print(len(final_str))
```

**Output:**

```text
nirav gavit
11
```

### 3. String Indexing

Indexing is used to access individual characters from a string.

Python indexing starts from `0`.

```python
my_string = "nirav gavit"

print(my_string[2])
print(my_string[3:5])
```

**Output:**

```text
r
av
```

### 4. String Slicing

Slicing is used to extract a specific part of a string.

Syntax: `string[start:end]`

The ending index is not included.

```python
my_string = "nirav gavit"

print(my_string[-3:-1])
print(my_string[-5:])
```

**Output:**

```text
vi
gavit
```

### 5. String Functions

**a) endswith()**

Checks whether a string ends with specific text.

```python
my_string = "i am learning python from nirav gavit"

print(my_string.endswith("vit"))
```

Output: `True`

**b) capitalize()**

Converts the first character to uppercase and the remaining characters to lowercase.

```python
my_string = "I am learning python from nirav gavit"

print(my_string.capitalize())
print(my_string)
```

**c) replace()**

Replaces a character or word with another.

```python
my_string = "i am learning python from nirav gavit"

print(my_string.replace("n", "x"))
```

**d) find()**

Returns the starting index of a particular word or character.

```python
my_string = "i am learning python from nirav gavit"

print(my_string.find("python"))
```

Output: `13`

**e) count()**

Counts how many times a particular character or word appears.

```python
my_string = "hi, $i am nirav $gavit $99.99"

print(my_string.count("$"))
```

Output: `3`

### 6. Taking User Input

```python
name = input("Enter your name: ")

print("Length of your name is:", len(name))
```

---

# 📊 Learning Progress

| Day | Topics | Status |
|---|---|---|
| Day 1 | Operators & Type Conversion | ✅ Completed |
| Day 2 | Strings & String Functions | ✅ Completed |
| Day 3 | Conditional Statements | 🔜 Upcoming |

# 🛠️ Technologies Used

- Python 3
- Visual Studio Code
- Windows 11
- Git & GitHub

# 📂 Repository Structure

```text
Python-Learning-Journey/
│
├── README.md
│
├── Day-01/
│   └── operators.py
│
├── Day-02/
│   └── strings.py
│
└── Day-03/
    └── conditional_statements.py
```

# 🎯 My Goal

My goal is to become a skilled software developer by:

- Learning Python step by step.
- Practising coding every day.
- Building real-world projects.
- Improving problem-solving skills.
- Learning Data Structures and Algorithms (DSA).

---

## 💻 My Coding Journey

**Day by day. Code by code. Getting better every day!**

⭐ If you find this repository useful, feel free to explore it.

#Python #PythonLearning #CodingJourney #100DaysOfCode #BeginnerProgrammer

#Python #PythonBasics #PythonStrings #LearningPython #CodingJourney
