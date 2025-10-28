# Chapter 3: Functions and Scope

## Table of Contents
1. [Introduction to Functions](#introduction-to-functions)
2. [Function Definition and Calling](#function-definition-and-calling)
3. [Parameters and Arguments](#parameters-and-arguments)
4. [Return Statements](#return-statements)
5. [Variable Scope and Lifetime](#variable-scope-and-lifetime)
6. [Lambda Functions](#lambda-functions)
7. [Recursive Functions](#recursive-functions)
8. [Function Documentation](#function-documentation)
9. [Built-in Functions](#built-in-functions)
10. [Practice Exercises](#practice-exercises)

## Introduction to Functions

A **function** is a reusable block of code that performs a specific task. Functions help in:

- **Code Reusability**: Write once, use many times
- **Modularity**: Break complex problems into smaller parts
- **Maintainability**: Easier to debug and modify
- **Readability**: Makes code more organized and understandable

### Why Use Functions?

```python
# Without functions (repetitive code)
print("Welcome to Calculator!")
print("=" * 20)
num1 = 10
num2 = 5
result = num1 + num2
print(f"Result: {result}")
print("-" * 20)

print("Welcome to Calculator!")
print("=" * 20)
num1 = 15
num2 = 3
result = num1 - num2
print(f"Result: {result}")
print("-" * 20)

# With functions (clean and reusable)
def display_header():
    print("Welcome to Calculator!")
    print("=" * 20)

def display_footer():
    print("-" * 20)

def calculate_and_display(num1, num2, operation):
    if operation == "add":
        result = num1 + num2
    elif operation == "subtract":
        result = num1 - num2
    print(f"Result: {result}")

# Usage
display_header()
calculate_and_display(10, 5, "add")
display_footer()

display_header()
calculate_and_display(15, 3, "subtract")
display_footer()
```

## Function Definition and Calling

### Basic Function Syntax

```python
def function_name(parameters):
    """Optional docstring"""
    # Function body
    return value  # Optional

# Function call
result = function_name(arguments)
```

### Simple Function Examples

```python
# Function without parameters
def greet():
    print("Hello, World!")
    print("Welcome to Python programming!")

# Calling the function
greet()
greet()  # Can be called multiple times

# Function with parameters
def greet_person(name):
    print(f"Hello, {name}!")
    print("Welcome to Python programming!")

# Calling with arguments
greet_person("Alice")
greet_person("Bob")

# Function with multiple parameters
def greet_person_with_age(name, age):
    print(f"Hello, {name}!")
    print(f"You are {age} years old.")
    print("Welcome to Python programming!")

# Calling with multiple arguments
greet_person_with_age("Charlie", 25)
greet_person_with_age("Diana", 22)
```

### Function Naming Conventions

```python
# Good function names (descriptive and clear)
def calculate_area(length, width):
    return length * width

def is_even(number):
    return number % 2 == 0

def convert_celsius_to_fahrenheit(celsius):
    return (celsius * 9/5) + 32

def get_student_grade(marks):
    if marks >= 90:
        return "A+"
    elif marks >= 80:
        return "A"
    else:
        return "B"

# Poor function names (avoid these)
def calc(l, w):  # Not descriptive
    return l * w

def func1(x):    # Meaningless name
    return x % 2 == 0
```

## Parameters and Arguments

### Types of Parameters

#### 1. Required (Positional) Parameters

```python
def calculate_rectangle_area(length, width):
    """Calculate area of rectangle with required parameters."""
    area = length * width
    print(f"Length: {length}, Width: {width}")
    print(f"Area: {area}")
    return area

# Must provide both arguments in correct order
area1 = calculate_rectangle_area(10, 5)  # length=10, width=5
area2 = calculate_rectangle_area(7, 3)   # length=7, width=3

# This will cause an error:
# area3 = calculate_rectangle_area(10)  # Missing width argument
```

#### 2. Default Parameters

```python
def greet_with_title(name, title="Mr./Ms."):
    """Greet person with optional title."""
    print(f"Hello, {title} {name}!")

# Using default title
greet_with_title("Smith")        # Hello, Mr./Ms. Smith!

# Providing custom title  
greet_with_title("Smith", "Dr.") # Hello, Dr. Smith!
greet_with_title("Johnson", "Prof.") # Hello, Prof. Johnson!

def calculate_power(base, exponent=2):
    """Calculate power with default exponent of 2."""
    result = base ** exponent
    print(f"{base}^{exponent} = {result}")
    return result

# Using default exponent (square)
square = calculate_power(5)      # 5^2 = 25

# Custom exponent
cube = calculate_power(5, 3)     # 5^3 = 125
fourth_power = calculate_power(2, 4)  # 2^4 = 16
```

#### 3. Keyword Arguments

```python
def create_student_profile(name, age, course, year=1, gpa=0.0):
    """Create student profile with keyword arguments."""
    print(f"Student Profile:")
    print(f"Name: {name}")
    print(f"Age: {age}")
    print(f"Course: {course}")
    print(f"Year: {year}")
    print(f"GPA: {gpa}")
    print("-" * 20)

# Positional arguments
create_student_profile("Alice", 20, "Computer Science")

# Mixed positional and keyword arguments
create_student_profile("Bob", 21, "Mathematics", year=2, gpa=3.5)

# All keyword arguments (order doesn't matter)
create_student_profile(
    gpa=3.8,
    name="Charlie", 
    course="Physics",
    age=22,
    year=3
)
```

#### 4. Variable-Length Arguments (*args)

```python
def calculate_sum(*numbers):
    """Calculate sum of any number of arguments."""
    total = 0
    print(f"Numbers received: {numbers}")  # numbers is a tuple
    
    for num in numbers:
        total += num
    
    print(f"Sum: {total}")
    return total

# Different number of arguments
calculate_sum(1, 2, 3)           # Sum: 6
calculate_sum(10, 20, 30, 40)    # Sum: 100
calculate_sum(5)                 # Sum: 5
calculate_sum()                  # Sum: 0

def find_maximum(*numbers):
    """Find maximum among any number of arguments."""
    if not numbers:
        return None
    
    max_num = numbers[0]
    for num in numbers[1:]:
        if num > max_num:
            max_num = num
    
    return max_num

print(find_maximum(10, 5, 8, 12, 3))  # 12
print(find_maximum(100))              # 100
```

#### 5. Keyword Variable-Length Arguments (**kwargs)

```python
def create_user_account(username, **details):
    """Create user account with flexible additional details."""
    print(f"Creating account for: {username}")
    print(f"Additional details: {details}")  # details is a dictionary
    
    for key, value in details.items():
        print(f"{key.title()}: {value}")
    print("-" * 30)

# Different keyword arguments
create_user_account("alice123", email="alice@email.com", age=25)

create_user_account(
    "bob456", 
    email="bob@email.com", 
    phone="123-456-7890",
    city="New York",
    occupation="Engineer"
)

def format_message(message, **formatting):
    """Format message with various options."""
    result = message
    
    if formatting.get('uppercase', False):
        result = result.upper()
    
    if formatting.get('reverse', False):
        result = result[::-1]
    
    border_char = formatting.get('border', None)
    if border_char:
        border = border_char * len(result)
        result = f"{border}\n{result}\n{border}"
    
    return result

# Different formatting options
msg1 = format_message("Hello World", uppercase=True)
print(msg1)

msg2 = format_message("Python", border="*", uppercase=True)
print(msg2)
```

#### 6. Combining All Parameter Types

```python
def advanced_function(pos_arg, *args, default_param="default", **kwargs):
    """Demonstrate all parameter types together."""
    print(f"Positional argument: {pos_arg}")
    print(f"Variable args (*args): {args}")
    print(f"Default parameter: {default_param}")
    print(f"Keyword args (**kwargs): {kwargs}")
    print("-" * 40)

# Various calls
advanced_function("required")

advanced_function("required", 1, 2, 3)

advanced_function("required", 1, 2, 3, default_param="custom")

advanced_function(
    "required", 
    1, 2, 3, 
    default_param="custom",
    extra1="value1",
    extra2="value2"
)
```

## Return Statements

### Functions with Return Values

```python
# Simple return
def add_numbers(a, b):
    result = a + b
    return result

sum_result = add_numbers(10, 5)
print(f"Sum: {sum_result}")  # Sum: 15

# Multiple return statements
def get_grade(marks):
    if marks >= 90:
        return "A+"
    elif marks >= 80:
        return "A"
    elif marks >= 70:
        return "B"
    elif marks >= 60:
        return "C"
    else:
        return "F"

grade = get_grade(85)
print(f"Grade: {grade}")  # Grade: A

# Early return for validation
def divide_numbers(a, b):
    if b == 0:
        return "Error: Division by zero!"
    
    result = a / b
    return result

print(divide_numbers(10, 2))  # 5.0
print(divide_numbers(10, 0))  # Error: Division by zero!
```

### Returning Multiple Values

```python
def get_rectangle_info(length, width):
    """Return multiple values as tuple."""
    area = length * width
    perimeter = 2 * (length + width)
    diagonal = (length**2 + width**2)**0.5
    
    return area, perimeter, diagonal

# Unpacking returned values
area, perimeter, diagonal = get_rectangle_info(3, 4)
print(f"Area: {area}")
print(f"Perimeter: {perimeter}")
print(f"Diagonal: {diagonal:.2f}")

# Or get as tuple
rect_info = get_rectangle_info(5, 12)
print(f"Rectangle info: {rect_info}")

def analyze_numbers(numbers):
    """Analyze a list of numbers and return statistics."""
    if not numbers:
        return None, None, None, None
    
    total = sum(numbers)
    average = total / len(numbers)
    minimum = min(numbers)
    maximum = max(numbers)
    
    return total, average, minimum, maximum

# Test with data
data = [85, 92, 78, 96, 88, 91]
total, avg, min_val, max_val = analyze_numbers(data)

print(f"Numbers: {data}")
print(f"Total: {total}")
print(f"Average: {avg:.2f}")
print(f"Minimum: {min_val}")
print(f"Maximum: {max_val}")
```

### Functions Without Return (None)

```python
# Functions that don't return values implicitly return None
def print_student_info(name, grade):
    print(f"Student: {name}")
    print(f"Grade: {grade}")
    # No return statement

result = print_student_info("Alice", "A+")
print(f"Function returned: {result}")  # Function returned: None

# Explicit None return
def validate_age(age):
    if age < 0:
        print("Invalid age: Cannot be negative")
        return None
    elif age > 150:
        print("Invalid age: Too old")
        return None
    else:
        print(f"Valid age: {age}")
        return True

# Test validation
result1 = validate_age(25)   # Valid age: 25
result2 = validate_age(-5)   # Invalid age: Cannot be negative
result3 = validate_age(200)  # Invalid age: Too old

print(f"Results: {result1}, {result2}, {result3}")  # Results: True, None, None
```

## Variable Scope and Lifetime

### Local vs Global Scope

```python
# Global variable
global_var = "I am global"

def demonstrate_scope():
    # Local variable
    local_var = "I am local"
    
    print(f"Inside function - Global: {global_var}")
    print(f"Inside function - Local: {local_var}")

demonstrate_scope()

print(f"Outside function - Global: {global_var}")
# print(f"Outside function - Local: {local_var}")  # This would cause NameError

# Variable shadowing
x = 10  # Global x

def shadow_example():
    x = 20  # Local x (shadows global x)
    print(f"Inside function: x = {x}")

shadow_example()  # Inside function: x = 20
print(f"Outside function: x = {x}")  # Outside function: x = 10
```

### Global Keyword

```python
counter = 0  # Global variable

def increment_counter():
    global counter  # Declare global to modify
    counter += 1
    print(f"Counter incremented to: {counter}")

def get_counter():
    # Can read global without global keyword
    return counter

# Test global modification
print(f"Initial counter: {get_counter()}")  # 0
increment_counter()  # Counter incremented to: 1
increment_counter()  # Counter incremented to: 2
print(f"Final counter: {get_counter()}")    # 2

# Example: Global configuration
DEBUG_MODE = True
LOG_LEVEL = "INFO"

def log_message(message, level="INFO"):
    global LOG_LEVEL
    
    if DEBUG_MODE:
        if level == LOG_LEVEL or LOG_LEVEL == "DEBUG":
            print(f"[{level}] {message}")

def set_debug_mode(mode):
    global DEBUG_MODE, LOG_LEVEL
    DEBUG_MODE = mode
    if mode:
        LOG_LEVEL = "DEBUG"
    else:
        LOG_LEVEL = "INFO"

# Test logging
log_message("Application started")
set_debug_mode(True)
log_message("Debug information", "DEBUG")
```

### Nonlocal Keyword (Nested Functions)

```python
def outer_function():
    x = 10  # Enclosing scope variable
    
    def inner_function():
        nonlocal x  # Refer to enclosing scope x
        x += 1
        print(f"Inner function: x = {x}")
    
    print(f"Before inner call: x = {x}")
    inner_function()
    print(f"After inner call: x = {x}")

outer_function()

# Practical example: Counter with closure
def create_counter():
    count = 0
    
    def increment():
        nonlocal count
        count += 1
        return count
    
    def decrement():
        nonlocal count
        count -= 1
        return count
    
    def get_count():
        return count
    
    # Return multiple functions
    return increment, decrement, get_count

# Create counter instance
inc, dec, get = create_counter()

print(f"Initial count: {get()}")  # 0
print(f"After increment: {inc()}")  # 1
print(f"After increment: {inc()}")  # 2
print(f"After decrement: {dec()}")  # 1
print(f"Current count: {get()}")    # 1
```

### LEGB Rule (Local, Enclosing, Global, Built-in)

```python
# Built-in: len, print, etc.
# Global scope
global_var = "Global"

def outer():
    # Enclosing scope
    enclosing_var = "Enclosing"
    
    def inner():
        # Local scope
        local_var = "Local"
        
        print(f"Local: {local_var}")
        print(f"Enclosing: {enclosing_var}")
        print(f"Global: {global_var}")
        print(f"Built-in function: {len('hello')}")  # Built-in
    
    inner()

outer()

# Name resolution example
x = "global x"

def demo_legb():
    x = "enclosing x"
    
    def nested():
        x = "local x"
        print(f"In nested(): {x}")  # local x
    
    nested()
    print(f"In demo_legb(): {x}")   # enclosing x

demo_legb()
print(f"In global scope: {x}")     # global x
```

## Lambda Functions

### Basic Lambda Syntax

```python
# Lambda syntax: lambda arguments: expression

# Regular function
def square(x):
    return x ** 2

# Equivalent lambda function
square_lambda = lambda x: x ** 2

print(square(5))        # 25
print(square_lambda(5)) # 25

# Multiple parameters
add = lambda x, y: x + y
print(add(3, 7))  # 10

# With default parameters
greet = lambda name, greeting="Hello": f"{greeting}, {name}!"
print(greet("Alice"))           # Hello, Alice!
print(greet("Bob", "Hi"))       # Hi, Bob!
```

### Lambda with Built-in Functions

```python
# map() function with lambda
numbers = [1, 2, 3, 4, 5]

# Square all numbers
squared = list(map(lambda x: x**2, numbers))
print(f"Squared: {squared}")  # [1, 4, 9, 16, 25]

# Convert to strings
str_numbers = list(map(lambda x: str(x), numbers))
print(f"Strings: {str_numbers}")  # ['1', '2', '3', '4', '5']

# filter() function with lambda
numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

# Filter even numbers
even_numbers = list(filter(lambda x: x % 2 == 0, numbers))
print(f"Even numbers: {even_numbers}")  # [2, 4, 6, 8, 10]

# Filter numbers greater than 5
greater_than_5 = list(filter(lambda x: x > 5, numbers))
print(f"Greater than 5: {greater_than_5}")  # [6, 7, 8, 9, 10]

# sorted() function with lambda
students = [
    {"name": "Alice", "grade": 85},
    {"name": "Bob", "grade": 92},
    {"name": "Charlie", "grade": 78},
    {"name": "Diana", "grade": 96}
]

# Sort by grade
sorted_by_grade = sorted(students, key=lambda x: x["grade"])
print("Sorted by grade:")
for student in sorted_by_grade:
    print(f"{student['name']}: {student['grade']}")

# Sort by name
sorted_by_name = sorted(students, key=lambda x: x["name"])
print("\nSorted by name:")
for student in sorted_by_name:
    print(f"{student['name']}: {student['grade']}")
```

### When to Use Lambda vs Regular Functions

```python
# Use lambda for simple, one-line functions
# Good use of lambda
operations = {
    'add': lambda x, y: x + y,
    'subtract': lambda x, y: x - y,
    'multiply': lambda x, y: x * y,
    'divide': lambda x, y: x / y if y != 0 else None
}

result = operations['multiply'](5, 3)
print(result)  # 15

# Don't use lambda for complex logic (use regular function instead)
# Bad: Complex lambda
# process_data = lambda data: [item.upper() for item in data if len(item) > 3 and item.isalpha()]

# Good: Regular function for complex logic
def process_data(data):
    """Process data with multiple conditions."""
    result = []
    for item in data:
        if len(item) > 3 and item.isalpha():
            result.append(item.upper())
    return result
```

## Recursive Functions

### Basic Recursion

```python
def factorial(n):
    """Calculate factorial using recursion."""
    # Base case
    if n == 0 or n == 1:
        return 1
    
    # Recursive case
    return n * factorial(n - 1)

# Test factorial
print(f"5! = {factorial(5)}")  # 5! = 120
print(f"0! = {factorial(0)}")  # 0! = 1

def fibonacci(n):
    """Calculate nth Fibonacci number using recursion."""
    # Base cases
    if n <= 1:
        return n
    
    # Recursive case
    return fibonacci(n - 1) + fibonacci(n - 2)

# Test Fibonacci
print("Fibonacci sequence:")
for i in range(10):
    print(f"F({i}) = {fibonacci(i)}")
```

### Recursion vs Iteration

```python
# Recursive approach
def sum_recursive(n):
    """Sum numbers from 1 to n using recursion."""
    if n <= 1:
        return n
    return n + sum_recursive(n - 1)

# Iterative approach
def sum_iterative(n):
    """Sum numbers from 1 to n using iteration."""
    total = 0
    for i in range(1, n + 1):
        total += i
    return total

# Compare performance for large numbers
import time

n = 1000

start_time = time.time()
result_recursive = sum_recursive(n)
recursive_time = time.time() - start_time

start_time = time.time()
result_iterative = sum_iterative(n)
iterative_time = time.time() - start_time

print(f"Recursive result: {result_recursive}")
print(f"Iterative result: {result_iterative}")
print(f"Recursive time: {recursive_time:.6f} seconds")
print(f"Iterative time: {iterative_time:.6f} seconds")
```

### Advanced Recursion Examples

```python
def binary_search(arr, target, left=0, right=None):
    """Binary search using recursion."""
    if right is None:
        right = len(arr) - 1
    
    # Base case: element not found
    if left > right:
        return -1
    
    mid = (left + right) // 2
    
    # Base case: element found
    if arr[mid] == target:
        return mid
    
    # Recursive cases
    if arr[mid] > target:
        return binary_search(arr, target, left, mid - 1)
    else:
        return binary_search(arr, target, mid + 1, right)

# Test binary search
sorted_list = [1, 3, 5, 7, 9, 11, 13, 15, 17, 19]
target = 11

index = binary_search(sorted_list, target)
if index != -1:
    print(f"Found {target} at index {index}")
else:
    print(f"{target} not found in the list")

def tower_of_hanoi(n, source, destination, auxiliary):
    """Solve Tower of Hanoi puzzle recursively."""
    if n == 1:
        print(f"Move disk 1 from {source} to {destination}")
        return
    
    # Move n-1 disks to auxiliary
    tower_of_hanoi(n - 1, source, auxiliary, destination)
    
    # Move largest disk to destination
    print(f"Move disk {n} from {source} to {destination}")
    
    # Move n-1 disks from auxiliary to destination
    tower_of_hanoi(n - 1, auxiliary, destination, source)

# Solve for 3 disks
print("Tower of Hanoi solution for 3 disks:")
tower_of_hanoi(3, "A", "C", "B")
```

## Function Documentation

### Docstrings

```python
def calculate_compound_interest(principal, rate, time, compound_frequency=1):
    """
    Calculate compound interest.
    
    Args:
        principal (float): Initial amount of money
        rate (float): Annual interest rate (as decimal, e.g., 0.05 for 5%)
        time (float): Time period in years
        compound_frequency (int, optional): Number of times interest is 
                                          compounded per year. Defaults to 1.
    
    Returns:
        tuple: A tuple containing (final_amount, compound_interest)
        
    Example:
        >>> principal, rate, time = 1000, 0.05, 3
        >>> amount, interest = calculate_compound_interest(principal, rate, time)
        >>> print(f"Amount: ${amount:.2f}, Interest: ${interest:.2f}")
        Amount: $1157.63, Interest: $157.63
        
    Raises:
        ValueError: If principal, rate, or time is negative
        
    Note:
        Formula used: A = P(1 + r/n)^(nt)
        where A = final amount, P = principal, r = rate, 
              n = compound frequency, t = time
    """
    # Input validation
    if principal < 0 or rate < 0 or time < 0:
        raise ValueError("Principal, rate, and time must be non-negative")
    
    if compound_frequency <= 0:
        raise ValueError("Compound frequency must be positive")
    
    # Calculate compound interest
    amount = principal * (1 + rate/compound_frequency) ** (compound_frequency * time)
    interest = amount - principal
    
    return amount, interest

# Access docstring
print(calculate_compound_interest.__doc__)

# Help function
help(calculate_compound_interest)
```

### Type Hints (Python 3.5+)

```python
from typing import List, Tuple, Optional, Dict, Union

def process_grades(grades: List[float]) -> Dict[str, Union[float, int]]:
    """
    Process a list of grades and return statistics.
    
    Args:
        grades: List of grade values (0-100)
        
    Returns:
        Dictionary containing statistics about the grades
    """
    if not grades:
        return {"count": 0, "average": 0.0, "highest": 0.0, "lowest": 0.0}
    
    return {
        "count": len(grades),
        "average": sum(grades) / len(grades),
        "highest": max(grades),
        "lowest": min(grades)
    }

def find_student(students: List[Dict[str, Union[str, int]]], 
                name: str) -> Optional[Dict[str, Union[str, int]]]:
    """
    Find a student by name in the students list.
    
    Args:
        students: List of student dictionaries
        name: Name to search for
        
    Returns:
        Student dictionary if found, None otherwise
    """
    for student in students:
        if student["name"].lower() == name.lower():
            return student
    return None

# Example usage with type hints
student_list: List[Dict[str, Union[str, int]]] = [
    {"name": "Alice", "age": 20, "grade": 85},
    {"name": "Bob", "age": 21, "grade": 92}
]

found_student: Optional[Dict[str, Union[str, int]]] = find_student(student_list, "Alice")
if found_student:
    print(f"Found: {found_student}")
```

## Built-in Functions

### Common Built-in Functions

```python
# Mathematical functions
numbers = [1, 2, 3, 4, 5]

print(f"Sum: {sum(numbers)}")      # Sum: 15
print(f"Min: {min(numbers)}")      # Min: 1  
print(f"Max: {max(numbers)}")      # Max: 5
print(f"Length: {len(numbers)}")   # Length: 5
print(f"Absolute: {abs(-10)}")     # Absolute: 10
print(f"Round: {round(3.14159, 2)}")  # Round: 3.14

# Type conversion functions
print(f"int('123'): {int('123')}")           # int('123'): 123
print(f"float('3.14'): {float('3.14')}")     # float('3.14'): 3.14
print(f"str(456): {str(456)}")               # str(456): 456
print(f"bool(1): {bool(1)}")                 # bool(1): True
print(f"list('hello'): {list('hello')}")     # list('hello'): ['h', 'e', 'l', 'l', 'o']

# Input/Output functions
name = input("Enter your name: ")
print(f"Hello, {name}!")

# Iteration functions
for i, value in enumerate(numbers):
    print(f"Index {i}: {value}")

for pair in zip(['a', 'b', 'c'], [1, 2, 3]):
    print(pair)  # ('a', 1), ('b', 2), ('c', 3)

# Range function
print(list(range(5)))        # [0, 1, 2, 3, 4]
print(list(range(2, 8)))     # [2, 3, 4, 5, 6, 7]
print(list(range(1, 10, 2))) # [1, 3, 5, 7, 9]
```

### Advanced Built-in Functions

```python
# all() and any()
grades = [85, 90, 78, 92, 88]
passing_grades = [grade >= 50 for grade in grades]

print(f"All passed: {all(passing_grades)}")    # All passed: True
print(f"Any failed: {any(grade < 50 for grade in grades)}")  # Any failed: False

# sorted() and reversed()
students = ["Charlie", "Alice", "Bob"]
print(f"Sorted: {sorted(students)}")           # Sorted: ['Alice', 'Bob', 'Charlie']
print(f"Reversed: {list(reversed(students))}")  # Reversed: ['Bob', 'Alice', 'Charlie']

# map(), filter(), zip()
numbers = [1, 2, 3, 4, 5]
squares = list(map(lambda x: x**2, numbers))
evens = list(filter(lambda x: x % 2 == 0, numbers))

print(f"Squares: {squares}")  # Squares: [1, 4, 9, 16, 25]
print(f"Evens: {evens}")      # Evens: [2, 4]

# Multiple iterables with zip
names = ["Alice", "Bob", "Charlie"]
ages = [20, 21, 22]
grades = [85, 92, 78]

student_info = list(zip(names, ages, grades))
print("Student Information:")
for name, age, grade in student_info:
    print(f"{name}: Age {age}, Grade {grade}")
```

## Practice Exercises

### Exercise 1: Calculator with Functions

```python
def calculator():
    """A comprehensive calculator using functions."""
    
    def add(x, y):
        return x + y
    
    def subtract(x, y):
        return x - y
    
    def multiply(x, y):
        return x * y
    
    def divide(x, y):
        if y == 0:
            return "Error: Division by zero!"
        return x / y
    
    def power(x, y):
        return x ** y
    
    def square_root(x):
        if x < 0:
            return "Error: Cannot calculate square root of negative number!"
        return x ** 0.5
    
    def factorial(n):
        if n < 0:
            return "Error: Factorial not defined for negative numbers!"
        if n == 0 or n == 1:
            return 1
        result = 1
        for i in range(2, n + 1):
            result *= i
        return result
    
    def get_numbers():
        """Get two numbers from user with validation."""
        while True:
            try:
                x = float(input("Enter first number: "))
                y = float(input("Enter second number: "))
                return x, y
            except ValueError:
                print("Please enter valid numbers!")
    
    def get_single_number():
        """Get one number from user with validation."""
        while True:
            try:
                return float(input("Enter number: "))
            except ValueError:
                print("Please enter a valid number!")
    
    operations = {
        '1': ('Addition', add),
        '2': ('Subtraction', subtract),
        '3': ('Multiplication', multiply),
        '4': ('Division', divide),
        '5': ('Power', power),
        '6': ('Square Root', square_root),
        '7': ('Factorial', factorial)
    }
    
    while True:
        print("\n" + "="*40)
        print("         SCIENTIFIC CALCULATOR")
        print("="*40)
        
        for key, (name, _) in operations.items():
            print(f"{key}. {name}")
        print("8. Exit")
        
        choice = input("\nSelect operation (1-8): ").strip()
        
        if choice == '8':
            print("Thank you for using the calculator!")
            break
        
        if choice not in operations:
            print("Invalid choice! Please select 1-8.")
            continue
        
        operation_name, operation_func = operations[choice]
        
        try:
            if choice in ['6', '7']:  # Single number operations
                num = get_single_number()
                if choice == '7':  # Factorial needs integer
                    if not num.is_integer() or num < 0:
                        print("Factorial requires a non-negative integer!")
                        continue
                    num = int(num)
                result = operation_func(num)
            else:  # Two number operations
                x, y = get_numbers()
                result = operation_func(x, y)
            
            print(f"\nResult: {result}")
            
            # Store in history (simple implementation)
            if choice not in ['6', '7']:
                print(f"Operation: {x} {operation_name.lower()} {y} = {result}")
            else:
                print(f"Operation: {operation_name.lower()}({num}) = {result}")
        
        except Exception as e:
            print(f"An error occurred: {e}")

# Run the calculator
calculator()
```

### Exercise 2: Grade Management System

```python
def grade_management_system():
    """Comprehensive grade management system using functions."""
    
    students = {}  # Dictionary to store student data
    
    def add_student():
        """Add a new student to the system."""
        student_id = input("Enter student ID: ").strip()
        
        if student_id in students:
            print("Student ID already exists!")
            return
        
        name = input("Enter student name: ").strip()
        if not name:
            print("Name cannot be empty!")
            return
        
        students[student_id] = {
            'name': name,
            'grades': {}
        }
        print(f"Student {name} added successfully!")
    
    def add_grade():
        """Add grade for a student in a subject."""
        if not students:
            print("No students in the system!")
            return
        
        student_id = input("Enter student ID: ").strip()
        if student_id not in students:
            print("Student not found!")
            return
        
        subject = input("Enter subject name: ").strip()
        if not subject:
            print("Subject name cannot be empty!")
            return
        
        try:
            grade = float(input("Enter grade (0-100): "))
            if not (0 <= grade <= 100):
                print("Grade must be between 0 and 100!")
                return
        except ValueError:
            print("Please enter a valid number!")
            return
        
        students[student_id]['grades'][subject] = grade
        print(f"Grade {grade} added for {students[student_id]['name']} in {subject}")
    
    def calculate_average(grades_dict):
        """Calculate average grade from grades dictionary."""
        if not grades_dict:
            return 0
        return sum(grades_dict.values()) / len(grades_dict)
    
    def get_letter_grade(average):
        """Convert numerical average to letter grade."""
        if average >= 97:
            return "A+"
        elif average >= 93:
            return "A"
        elif average >= 90:
            return "A-"
        elif average >= 87:
            return "B+"
        elif average >= 83:
            return "B"
        elif average >= 80:
            return "B-"
        elif average >= 77:
            return "C+"
        elif average >= 73:
            return "C"
        elif average >= 70:
            return "C-"
        elif average >= 67:
            return "D+"
        elif average >= 65:
            return "D"
        else:
            return "F"
    
    def display_student_report(student_id):
        """Display detailed report for a single student."""
        if student_id not in students:
            print("Student not found!")
            return
        
        student = students[student_id]
        print(f"\n{'='*50}")
        print(f"STUDENT REPORT")
        print(f"{'='*50}")
        print(f"ID: {student_id}")
        print(f"Name: {student['name']}")
        print(f"{'-'*50}")
        
        if not student['grades']:
            print("No grades recorded for this student.")
            return
        
        print(f"{'Subject':<20} {'Grade':<10}")
        print(f"{'-'*30}")
        
        for subject, grade in student['grades'].items():
            print(f"{subject:<20} {grade:<10.1f}")
        
        average = calculate_average(student['grades'])
        letter_grade = get_letter_grade(average)
        
        print(f"{'-'*30}")
        print(f"Average: {average:.2f}")
        print(f"Letter Grade: {letter_grade}")
        print(f"{'='*50}")
    
    def display_all_students():
        """Display summary of all students."""
        if not students:
            print("No students in the system!")
            return
        
        print(f"\n{'='*80}")
        print(f"ALL STUDENTS SUMMARY")
        print(f"{'='*80}")
        print(f"{'ID':<10} {'Name':<20} {'Subjects':<10} {'Average':<10} {'Grade':<5}")
        print(f"{'-'*80}")
        
        for student_id, student_data in students.items():
            name = student_data['name']
            grades = student_data['grades']
            subject_count = len(grades)
            
            if subject_count > 0:
                average = calculate_average(grades)
                letter_grade = get_letter_grade(average)
                print(f"{student_id:<10} {name:<20} {subject_count:<10} {average:<10.2f} {letter_grade:<5}")
            else:
                print(f"{student_id:<10} {name:<20} {subject_count:<10} {'N/A':<10} {'N/A':<5}")
        
        print(f"{'='*80}")
    
    def class_statistics():
        """Display class-wide statistics."""
        if not students:
            print("No students in the system!")
            return
        
        all_averages = []
        subject_grades = {}
        
        for student_data in students.values():
            grades = student_data['grades']
            if grades:
                avg = calculate_average(grades)
                all_averages.append(avg)
                
                for subject, grade in grades.items():
                    if subject not in subject_grades:
                        subject_grades[subject] = []
                    subject_grades[subject].append(grade)
        
        if not all_averages:
            print("No grades recorded in the system!")
            return
        
        print(f"\n{'='*60}")
        print(f"CLASS STATISTICS")
        print(f"{'='*60}")
        print(f"Total Students: {len(students)}")
        print(f"Students with Grades: {len(all_averages)}")
        print(f"Class Average: {sum(all_averages) / len(all_averages):.2f}")
        print(f"Highest Average: {max(all_averages):.2f}")
        print(f"Lowest Average: {min(all_averages):.2f}")
        
        print(f"\nSUBJECT AVERAGES:")
        print(f"{'-'*30}")
        for subject, grades in subject_grades.items():
            subject_avg = sum(grades) / len(grades)
            print(f"{subject:<20}: {subject_avg:.2f}")
        
        print(f"{'='*60}")
    
    def search_student():
        """Search for student by ID or name."""
        if not students:
            print("No students in the system!")
            return
        
        search_term = input("Enter student ID or name: ").strip().lower()
        found_students = []
        
        for student_id, student_data in students.items():
            if (search_term == student_id.lower() or 
                search_term in student_data['name'].lower()):
                found_students.append((student_id, student_data))
        
        if not found_students:
            print("No matching students found!")
            return
        
        print(f"\nSearch Results:")
        print(f"{'-'*40}")
        for student_id, student_data in found_students:
            grades_count = len(student_data['grades'])
            print(f"ID: {student_id}, Name: {student_data['name']}, Subjects: {grades_count}")
        
        if len(found_students) == 1:
            choice = input("\nShow detailed report? (y/n): ").strip().lower()
            if choice == 'y':
                display_student_report(found_students[0][0])
    
    # Main menu loop
    while True:
        print(f"\n{'='*50}")
        print(f"     GRADE MANAGEMENT SYSTEM")
        print(f"{'='*50}")
        print("1. Add Student")
        print("2. Add Grade")
        print("3. Student Report")
        print("4. All Students Summary")
        print("5. Class Statistics")
        print("6. Search Student")
        print("7. Exit")
        
        choice = input("\nSelect option (1-7): ").strip()
        
        if choice == '1':
            add_student()
        elif choice == '2':
            add_grade()
        elif choice == '3':
            if not students:
                print("No students in the system!")
                continue
            student_id = input("Enter student ID: ").strip()
            display_student_report(student_id)
        elif choice == '4':
            display_all_students()
        elif choice == '5':
            class_statistics()
        elif choice == '6':
            search_student()
        elif choice == '7':
            print("Thank you for using Grade Management System!")
            break
        else:
            print("Invalid choice! Please select 1-7.")

# Run the system
grade_management_system()
```

### Exercise 3: Mathematical Functions Library

```python
def mathematical_functions_demo():
    """Demonstrate various mathematical functions."""
    
    import math
    
    def is_prime(n):
        """Check if a number is prime."""
        if n < 2:
            return False
        if n == 2:
            return True
        if n % 2 == 0:
            return False
        
        for i in range(3, int(math.sqrt(n)) + 1, 2):
            if n % i == 0:
                return False
        return True
    
    def generate_primes(limit):
        """Generate all prime numbers up to limit using Sieve of Eratosthenes."""
        sieve = [True] * (limit + 1)
        sieve[0] = sieve[1] = False
        
        for i in range(2, int(math.sqrt(limit)) + 1):
            if sieve[i]:
                for j in range(i*i, limit + 1, i):
                    sieve[j] = False
        
        return [i for i in range(2, limit + 1) if sieve[i]]
    
    def gcd(a, b):
        """Calculate Greatest Common Divisor using Euclidean algorithm."""
        while b:
            a, b = b, a % b
        return abs(a)
    
    def lcm(a, b):
        """Calculate Least Common Multiple."""
        return abs(a * b) // gcd(a, b) if a and b else 0
    
    def fibonacci_sequence(n):
        """Generate first n Fibonacci numbers."""
        if n <= 0:
            return []
        elif n == 1:
            return [0]
        elif n == 2:
            return [0, 1]
        
        fib = [0, 1]
        for i in range(2, n):
            fib.append(fib[i-1] + fib[i-2])
        
        return fib
    
    def perfect_numbers(limit):
        """Find all perfect numbers up to limit."""
        perfect = []
        for n in range(2, limit + 1):
            divisors_sum = sum(i for i in range(1, n) if n % i == 0)
            if divisors_sum == n:
                perfect.append(n)
        return perfect
    
    def statistics_calculator(*numbers):
        """Calculate various statistics for a set of numbers."""
        if not numbers:
            return None
        
        n = len(numbers)
        total = sum(numbers)
        
        # Mean
        mean = total / n
        
        # Median
        sorted_nums = sorted(numbers)
        if n % 2 == 0:
            median = (sorted_nums[n//2 - 1] + sorted_nums[n//2]) / 2
        else:
            median = sorted_nums[n//2]
        
        # Mode
        from collections import Counter
        counts = Counter(numbers)
        max_count = max(counts.values())
        modes = [num for num, count in counts.items() if count == max_count]
        
        # Range
        data_range = max(numbers) - min(numbers)
        
        # Variance and Standard Deviation
        variance = sum((x - mean) ** 2 for x in numbers) / n
        std_dev = math.sqrt(variance)
        
        return {
            'count': n,
            'sum': total,
            'mean': mean,
            'median': median,
            'mode': modes if len(modes) < n else ['No mode'],
            'range': data_range,
            'variance': variance,
            'std_dev': std_dev,
            'min': min(numbers),
            'max': max(numbers)
        }
    
    # Demo the functions
    print("=== MATHEMATICAL FUNCTIONS LIBRARY ===\n")
    
    # Prime number demo
    print("1. Prime Numbers:")
    test_numbers = [17, 25, 29, 100]
    for num in test_numbers:
        result = "is prime" if is_prime(num) else "is not prime"
        print(f"   {num} {result}")
    
    primes_up_to_50 = generate_primes(50)
    print(f"   Primes up to 50: {primes_up_to_50}")
    
    # GCD and LCM demo
    print("\n2. GCD and LCM:")
    pairs = [(48, 18), (100, 25), (17, 13)]
    for a, b in pairs:
        print(f"   GCD({a}, {b}) = {gcd(a, b)}, LCM({a}, {b}) = {lcm(a, b)}")
    
    # Fibonacci demo
    print("\n3. Fibonacci Sequence:")
    fib_10 = fibonacci_sequence(10)
    print(f"   First 10 Fibonacci numbers: {fib_10}")
    
    # Perfect numbers demo
    print("\n4. Perfect Numbers:")
    perfect_up_to_1000 = perfect_numbers(1000)
    print(f"   Perfect numbers up to 1000: {perfect_up_to_1000}")
    
    # Statistics demo
    print("\n5. Statistics:")
    sample_data = [85, 92, 78, 96, 85, 88, 91, 85, 94, 87]
    stats = statistics_calculator(*sample_data)
    
    print(f"   Data: {sample_data}")
    print(f"   Count: {stats['count']}")
    print(f"   Sum: {stats['sum']}")
    print(f"   Mean: {stats['mean']:.2f}")
    print(f"   Median: {stats['median']:.2f}")
    print(f"   Mode: {stats['mode']}")
    print(f"   Range: {stats['range']}")
    print(f"   Variance: {stats['variance']:.2f}")
    print(f"   Standard Deviation: {stats['std_dev']:.2f}")
    print(f"   Min: {stats['min']}")
    print(f"   Max: {stats['max']}")

# Run the demo
mathematical_functions_demo()
```

## Chapter Summary

In this chapter, you learned about **functions** - the building blocks of modular programming:

### **Key Concepts:**

1. **Function Basics:**
   - Definition with `def` keyword
   - Function calling and execution
   - Return values and None

2. **Parameters and Arguments:**
   - Required (positional) parameters
   - Default parameters
   - Keyword arguments
   - Variable-length arguments (*args, **kwargs)

3. **Variable Scope:**
   - Local vs Global scope
   - LEGB rule (Local, Enclosing, Global, Built-in)
   - `global` and `nonlocal` keywords

4. **Advanced Function Concepts:**
   - Lambda functions for simple operations
   - Recursive functions and their applications
   - Function documentation with docstrings
   - Type hints for better code clarity

5. **Built-in Functions:**
   - Mathematical: sum(), min(), max(), abs()
   - Type conversion: int(), float(), str(), bool()
   - Iteration: enumerate(), zip(), map(), filter()

### **Best Practices:**
- Use descriptive function names
- Keep functions focused on a single task
- Document functions with docstrings
- Use type hints for clarity
- Validate input parameters
- Prefer returning values over printing (when possible)

### **When to Use:**
- **Regular functions**: For complex logic, multiple statements
- **Lambda functions**: For simple, one-line operations with map(), filter(), sorted()
- **Recursion**: For problems with recursive structure (mathematical sequences, tree traversal)

### **Next Chapter Preview:**
In Chapter 4, we'll explore **Data Structures** - lists, tuples, dictionaries, and sets - the containers that hold and organize your data effectively.

---

**Functions are fundamental to writing clean, reusable, and maintainable code. Practice creating functions for different tasks!**
