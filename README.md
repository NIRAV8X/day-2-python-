# day-2-python-# 
🐍 Python Strings – Basics and String Functions

Welcome to my Python learning journey! 🚀

In this program, I learned the basics of **Python Strings**, including string length, concatenation, indexing, slicing, and built-in string functions.

## 📚 Topics Covered

1. String Length (`len()`)
2. String Concatenation (`+`)
3. String Indexing
4. String Slicing
5. Negative Indexing
6. String Functions
7. User Input
8. Counting Characters (`count()`)

---

## 1. String Length – `len()`

The `len()` function returns the total number of characters in a string, including spaces.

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

## 2. String Concatenation

Concatenation means joining two or more strings using the `+` operator.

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

## 3. String Indexing

Indexing is used to access individual characters from a string.

Python indexing starts from `0`.

```python
str = "nirav gavit"

print(str[2])
print(str[3:5])
```

**Output:**
```text
r
av
```

## 4. String Slicing

Slicing is used to extract a specific part of a string.

Syntax: `string[start:end]`

The ending index is not included.

```python
str = "nirav gavit"

print(str[-3:-1])
print(str[-5:])
```

**Output:**
```text
vi
gavit
```

## 5. String Functions

### a) endswith()

Checks whether a string ends with a particular word or character. Returns `True` or `False`.

```python
str = "i am learning python from nirav gavit"

print(str.endswith("vit"))
```

**Output:**
```text
True
```

### b) capitalize()

Converts the first character of a string to uppercase and the remaining characters to lowercase.

```python
str = "I am learning python from nirav gavit"

print(str.capitalize())
print(str)
```

**Output:**
```text
I am learning python from nirav gavit
I am learning python from nirav gavit
```

### c) replace()

Replaces a particular character or word with another.

```python
str = "i am learning python from nirav gavit"

print(str.replace("n", "x"))
```

### d) find()

Returns the starting index of a specified word or character. Returns `-1` if it is not found.

```python
str = "i am learning python from nirav gavit"

print(str.find("python"))
```

**Output:**
```text
13
```

## 6. Taking User Input

The `input()` function takes information from the user.

```python
name = input("Enter your name: ")

print("Length of your name is:", len(name))
```

**Example Output:**
```text
Enter your name: Nirav
Length of your name is: 5
```

## 7. Counting Characters – `count()`

The `count()` function counts how many times a particular character or word appears in a string.

```python
str = "hi, $i am nirav $gavit $99.99"

print(str.count("$"))
```

**Output:**
```text
3
```

---

## 🧠 What I Learned

- How to create and store strings.
- How to calculate string length.
- How to join two strings.
- How to access characters using indexing.
- How to extract text using slicing.
- How to use built-in Python string functions.
- How to accept input from users.
- How to count specific characters.

## 🛠️ Technologies Used

- **Language:** Python
- **Editor:** VS Code
- **Platform:** Windows 11

## 🎯 Learning Goal

I am learning Python step by step to improve my programming skills, understand Data Structures and Algorithms (DSA), and become a better software developer.

---

⭐ **This is part of my daily Python learning journey. More programs coming soon!**

#Python #PythonBasics #PythonStrings #LearningPython #CodingJourney
