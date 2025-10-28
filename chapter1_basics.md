# Chapter 1: Python Basics

## Table of Contents
1. [Introduction to Python](#introduction-to-python)
2. [Installation and Setup](#installation-and-setup)
3. [Running Python Code](#running-python-code)
4. [Variables and Assignment](#variables-and-assignment)
5. [Data Types](#data-types)
6. [Operators](#operators)
7. [Input and Output](#input-and-output)
8. [Comments and Documentation](#comments-and-documentation)
9. [Practice Exercises](#practice-exercises)

## Introduction to Python

Python is a high-level, interpreted programming language known for its:
- **Simple syntax**: Easy to read and write
- **Versatility**: Used in web development, data science, AI, automation
- **Large community**: Extensive libraries and support
- **Cross-platform**: Runs on Windows, Mac, Linux

### Why Python for B.Tech Students?
- Industry demand is high
- Excellent for prototyping
- Strong in emerging technologies (AI/ML, Data Science)
- Good foundation for learning other languages

## Installation and Setup

### Windows Installation
1. Go to [python.org](https://python.org)
2. Download Python 3.11+ (latest stable version)
3. **Important**: Check "Add Python to PATH" during installation
4. Verify installation: Open Command Prompt and type:

```bash
python --version
```

### Setting up Development Environment
**Recommended**: Visual Studio Code with Python extension

```bash
# Install VS Code extensions
# Python extension by Microsoft
# Python Indent
# autoDocstring
```

## Running Python Code

### 1. Interactive Mode (Python Shell)
```bash
python
```

```python
>>> print("Hello, World!")
Hello, World!
>>> 2 + 3
5
>>> exit()
```

### 2. Script Mode
Create file `hello.py`:
```python
print("Hello, World!")
```

Run it:
```bash
python hello.py
```

### 3. IDE/Editor
Use VS Code, PyCharm, or any text editor

## Variables and Assignment

### Variable Basics
```python
# Variable assignment
name = "Alice"
age = 20
height = 5.6
is_student = True

# Multiple assignment
x, y, z = 1, 2, 3

# Same value to multiple variables
a = b = c = 100
```

### Variable Naming Rules
```python
# Valid variable names
student_name = "John"
age2 = 25
_private_var = "hidden"
CONSTANT_VALUE = 3.14

# Invalid variable names (will cause errors)
# 2age = 25        # Can't start with number
# student-name = "John"  # No hyphens allowed  
# class = "Python"       # Reserved keyword
```

### Variable Best Practices
```python
# Use descriptive names
total_marks = 85          # Good
tm = 85                  # Poor

# Use snake_case for variables
student_roll_number = 123  # Good
StudentRollNumber = 123   # Not conventional

# Constants in UPPER_CASE
MAX_STUDENTS = 50
PI = 3.14159
```

## Data Types

### 1. Numbers

#### Integers (int)
```python
# Integer examples
age = 25
negative_num = -10
large_num = 1000000

# Integer operations
print(type(age))        # <class 'int'>
print(age + 5)          # 30
print(age * 2)          # 50

# Binary, Octal, Hexadecimal
binary_num = 0b1010     # Binary (10 in decimal)
octal_num = 0o12        # Octal (10 in decimal)  
hex_num = 0xA           # Hexadecimal (10 in decimal)

print(binary_num, octal_num, hex_num)  # 10 10 10
```

#### Floating Point (float)
```python
# Float examples
height = 5.9
temperature = -2.5
scientific = 1.5e2     # 150.0

# Float operations
print(type(height))     # <class 'float'>
print(height + 0.1)     # 6.0
print(round(height, 1)) # 5.9

# Float precision issues
print(0.1 + 0.2)        # 0.30000000000000004
print(round(0.1 + 0.2, 2))  # 0.3
```

#### Complex Numbers (complex)
```python
# Complex number examples
z1 = 3 + 4j
z2 = complex(5, 6)      # 5 + 6j

print(z1.real)          # 3.0
print(z1.imag)          # 4.0
print(abs(z1))          # 5.0 (magnitude)
```

### 2. Strings (str)

#### String Creation
```python
# Different ways to create strings
name = "Alice"
message = 'Hello World'
multiline = """This is a
multiline string"""

# String with quotes
quote = "He said, 'Hello!'"
quote2 = 'She said, "Hi!"'
quote3 = "She said, \"Hi!\""  # Escape character
```

#### String Operations
```python
first_name = "John"
last_name = "Doe"

# Concatenation
full_name = first_name + " " + last_name
print(full_name)        # John Doe

# Repetition  
laugh = "ha" * 3
print(laugh)            # hahaha

# Length
print(len(full_name))   # 8

# Case methods
print(full_name.upper())     # JOHN DOE
print(full_name.lower())     # john doe
print(full_name.title())     # John Doe
```

#### String Indexing and Slicing
```python
text = "Python"

# Indexing (0-based)
print(text[0])          # P
print(text[1])          # y
print(text[-1])         # n (last character)
print(text[-2])         # o (second last)

# Slicing [start:end:step]
print(text[0:3])        # Pyt
print(text[2:])         # thon
print(text[:4])         # Pyth
print(text[::2])        # Pto (every 2nd character)
print(text[::-1])       # nohtyP (reverse)
```

#### String Formatting
```python
name = "Alice"
age = 25
marks = 92.5

# f-strings (Python 3.6+) - Recommended
message = f"Name: {name}, Age: {age}, Marks: {marks}"
print(message)

# .format() method
message = "Name: {}, Age: {}, Marks: {}".format(name, age, marks)
print(message)

# % formatting (older style)
message = "Name: %s, Age: %d, Marks: %.1f" % (name, age, marks)
print(message)

# Advanced f-string formatting
pi = 3.14159
print(f"Pi rounded: {pi:.2f}")      # Pi rounded: 3.14
print(f"Age in hex: {age:x}")       # Age in hex: 19
```

### 3. Boolean (bool)
```python
# Boolean values
is_student = True
is_graduated = False

# Boolean from comparisons
print(5 > 3)            # True
print(10 == 5)          # False
print("hello" == "hello")  # True

# Boolean operations
print(True and False)   # False
print(True or False)    # True  
print(not True)         # False

# Truthy and Falsy values
print(bool(1))          # True
print(bool(0))          # False
print(bool(""))         # False (empty string)
print(bool("hello"))    # True
print(bool([]))         # False (empty list)
print(bool([1, 2]))     # True
```

### 4. NoneType
```python
# None represents absence of value
result = None
print(type(result))     # <class 'NoneType'>

# Common use cases
def search_student(name):
    # If not found, return None
    return None

found = search_student("John")
if found is None:
    print("Student not found")
```

## Operators

### 1. Arithmetic Operators
```python
a = 15
b = 4

print(f"a = {a}, b = {b}")

# Basic arithmetic
print(f"Addition: {a} + {b} = {a + b}")        # 19
print(f"Subtraction: {a} - {b} = {a - b}")     # 11
print(f"Multiplication: {a} * {b} = {a * b}")  # 60
print(f"Division: {a} / {b} = {a / b}")        # 3.75

# Special division and modulo
print(f"Floor Division: {a} // {b} = {a // b}") # 3
print(f"Modulo: {a} % {b} = {a % b}")           # 3
print(f"Exponentiation: {a} ** {b} = {a ** b}") # 50625

# Operator precedence examples
result = 2 + 3 * 4      # 14 (not 20)
result = (2 + 3) * 4    # 20
result = 2 ** 3 ** 2    # 512 (2^(3^2), not (2^3)^2)
```

### 2. Comparison Operators
```python
x = 10
y = 5

print(f"x = {x}, y = {y}")

# Comparison operators
print(f"Equal: {x} == {y} is {x == y}")           # False
print(f"Not equal: {x} != {y} is {x != y}")       # True  
print(f"Greater than: {x} > {y} is {x > y}")      # True
print(f"Less than: {x} < {y} is {x < y}")         # False
print(f"Greater or equal: {x} >= {y} is {x >= y}") # True
print(f"Less or equal: {x} <= {y} is {x <= y}")   # False

# Chained comparisons
age = 20
print(f"18 <= {age} <= 60 is {18 <= age <= 60}")  # True

# String comparisons (lexicographic)
print("apple" < "banana")   # True
print("Apple" < "apple")    # True (ASCII values)
```

### 3. Logical Operators
```python
# Logical operators
a = True
b = False

print(f"a = {a}, b = {b}")

print(f"a and b = {a and b}")    # False
print(f"a or b = {a or b}")      # True
print(f"not a = {not a}")        # False

# Practical examples
age = 20
has_license = True

can_drive = age >= 18 and has_license
print(f"Can drive: {can_drive}")  # True

# Short-circuit evaluation
x = 5
result = x > 0 and 10/x > 1  # Second part evaluated only if first is True
print(result)  # True
```

### 4. Assignment Operators
```python
# Basic assignment
x = 10

# Compound assignment operators
x += 5    # x = x + 5, now x = 15
x -= 3    # x = x - 3, now x = 12  
x *= 2    # x = x * 2, now x = 24
x /= 4    # x = x / 4, now x = 6.0
x //= 2   # x = x // 2, now x = 3.0
x %= 2    # x = x % 2, now x = 1.0
x **= 3   # x = x ** 3, now x = 1.0

print(f"Final value of x: {x}")
```

### 5. Identity and Membership Operators
```python
# Identity operators (is, is not)
x = [1, 2, 3]
y = [1, 2, 3]
z = x

print(f"x is y: {x is y}")      # False (different objects)
print(f"x is z: {x is z}")      # True (same object)
print(f"x == y: {x == y}")      # True (same content)

# None checking
result = None
print(f"result is None: {result is None}")  # True

# Membership operators (in, not in)
text = "Hello World"
print(f"'Hello' in text: {'Hello' in text}")      # True
print(f"'Python' not in text: {'Python' not in text}")  # True

numbers = [1, 2, 3, 4, 5]
print(f"3 in numbers: {3 in numbers}")            # True
print(f"6 not in numbers: {6 not in numbers}")    # True
```

## Input and Output

### Output with print()
```python
# Basic print
print("Hello, World!")

# Multiple values
name = "Alice"
age = 25
print("Name:", name, "Age:", age)

# Separator and end parameters
print("A", "B", "C", sep="-")           # A-B-C
print("Hello", end=" ")
print("World")                          # Hello World

# Formatted output
pi = 3.14159
print(f"Pi: {pi:.2f}")                  # Pi: 3.14
```

### Input with input()
```python
# Basic input (always returns string)
name = input("Enter your name: ")
print(f"Hello, {name}!")

# Converting input to numbers
age_str = input("Enter your age: ")
age = int(age_str)

# Or in one line
age = int(input("Enter your age: "))
height = float(input("Enter your height: "))

# Input validation example
while True:
    try:
        marks = float(input("Enter marks (0-100): "))
        if 0 <= marks <= 100:
            break
        else:
            print("Please enter marks between 0 and 100")
    except ValueError:
        print("Please enter a valid number")

print(f"You entered: {marks}")
```

## Comments and Documentation

### Single Line Comments
```python
# This is a single line comment
age = 25  # Age of the student

# Use comments to explain complex logic
# Calculate compound interest
principal = 1000  # Initial amount
rate = 0.05      # 5% annual rate  
time = 3         # 3 years
amount = principal * (1 + rate) ** time
```

### Multi-line Comments
```python
"""
This is a multi-line comment
used for detailed explanations
or documentation
"""

'''
You can also use single quotes
for multi-line comments
'''
```

### Docstrings
```python
def calculate_area(length, width):
    """
    Calculate the area of a rectangle.
    
    Args:
        length (float): Length of the rectangle
        width (float): Width of the rectangle
        
    Returns:
        float: Area of the rectangle
        
    Example:
        >>> calculate_area(5, 3)
        15
    """
    return length * width
```

## Practice Exercises

### Exercise 1: Variable Operations
```python
# Create variables for a student record
student_name = "Your Name"
student_id = 12345
cgpa = 8.75
is_scholarship = True

# Print student information in a formatted way
print(f"Student Information:")
print(f"Name: {student_name}")  
print(f"ID: {student_id}")
print(f"CGPA: {cgpa}")
print(f"Scholarship: {'Yes' if is_scholarship else 'No'}")
```

### Exercise 2: Arithmetic Calculator
```python
# Get two numbers from user
num1 = float(input("Enter first number: "))
num2 = float(input("Enter second number: "))

# Perform all arithmetic operations
print(f"\nResults:")
print(f"{num1} + {num2} = {num1 + num2}")
print(f"{num1} - {num2} = {num1 - num2}")
print(f"{num1} * {num2} = {num1 * num2}")

if num2 != 0:
    print(f"{num1} / {num2} = {num1 / num2}")
    print(f"{num1} // {num2} = {num1 // num2}")
    print(f"{num1} % {num2} = {num1 % num2}")
else:
    print("Cannot divide by zero!")

print(f"{num1} ** {num2} = {num1 ** num2}")
```

### Exercise 3: String Manipulation
```python
# Get user input
sentence = input("Enter a sentence: ")

# String analysis
print(f"\nString Analysis:")
print(f"Length: {len(sentence)}")
print(f"Uppercase: {sentence.upper()}")
print(f"Lowercase: {sentence.lower()}")
print(f"Title Case: {sentence.title()}")
print(f"First character: {sentence[0] if sentence else 'Empty string'}")
print(f"Last character: {sentence[-1] if sentence else 'Empty string'}")
print(f"Reversed: {sentence[::-1]}")

# Count vowels
vowels = "aeiouAEIOU"
vowel_count = sum(1 for char in sentence if char in vowels)
print(f"Vowel count: {vowel_count}")
```

### Exercise 4: BMI Calculator
```python
# BMI Calculator
name = input("Enter your name: ")
weight = float(input("Enter weight (kg): "))
height = float(input("Enter height (m): "))

# Calculate BMI
bmi = weight / (height ** 2)

# Determine category
if bmi < 18.5:
    category = "Underweight"
elif bmi < 25:
    category = "Normal weight"
elif bmi < 30:
    category = "Overweight"  
else:
    category = "Obese"

# Display results
print(f"\nBMI Report for {name}:")
print(f"Weight: {weight} kg")
print(f"Height: {height} m")
print(f"BMI: {bmi:.2f}")
print(f"Category: {category}")
```

### Exercise 5: Grade Calculator
```python
# Grade Calculator for 5 subjects
print("Enter marks for 5 subjects:")

subjects = ["Mathematics", "Physics", "Chemistry", "English", "Computer Science"]
total_marks = 0

for subject in subjects:
    marks = float(input(f"{subject}: "))
    total_marks += marks

# Calculate percentage and grade
percentage = (total_marks / 500) * 100

if percentage >= 90:
    grade = "A+"
elif percentage >= 80:
    grade = "A"
elif percentage >= 70:
    grade = "B"
elif percentage >= 60:
    grade = "C"
elif percentage >= 50:
    grade = "D"
else:
    grade = "F"

# Display results
print(f"\nResult Summary:")
print(f"Total Marks: {total_marks}/500")
print(f"Percentage: {percentage:.2f}%")
print(f"Grade: {grade}")
```

## Chapter Summary

In this chapter, you learned:

1. **Python Installation**: Setting up Python environment
2. **Variables**: Creating, naming, and using variables
3. **Data Types**: int, float, str, bool, complex, None
4. **Operators**: Arithmetic, comparison, logical, assignment, identity, membership
5. **Input/Output**: Using print() and input() functions
6. **Comments**: Single-line, multi-line, and docstrings

### Key Takeaways:
- Python is dynamically typed (no need to declare variable types)
- Variables are case-sensitive
- Use meaningful variable names
- f-strings are the preferred way for string formatting
- Always validate user input in real applications

### Next Chapter Preview:
In Chapter 2, we'll learn about **Control Structures** - making decisions with if/elif/else statements and creating loops with for and while statements.

---

**Practice makes perfect! Try all the exercises and experiment with the code examples.**
