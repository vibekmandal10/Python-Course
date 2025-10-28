# Chapter 8: Modules and Packages

## Table of Contents
1. [Introduction to Modules](#introduction-to-modules)
2. [Creating Custom Modules](#creating-custom-modules)
3. [Importing Modules](#importing-modules)
4. [The Python Standard Library](#the-python-standard-library)
5. [Creating Packages](#creating-packages)
6. [Package Installation with pip](#package-installation-with-pip)
7. [Virtual Environments](#virtual-environments)
8. [Module Search Path](#module-search-path)
9. [Best Practices](#best-practices)
10. [Practice Exercises](#practice-exercises)

## Introduction to Modules

A **module** is a file containing Python definitions, statements, and functions. Modules help organize code into logical units, promote code reuse, and avoid naming conflicts.

### Why Use Modules?
- **Code Organization**: Break large programs into manageable files
- **Code Reuse**: Share functionality across multiple programs
- **Namespace Management**: Avoid naming conflicts
- **Maintainability**: Easier to debug and update specific functionality
- **Collaboration**: Team members can work on different modules

### Types of Modules:
```python
# 1. Built-in modules (written in C, compiled into Python)
import sys
print(sys.version)

# 2. Standard library modules (written in Python, come with Python)
import os
import datetime
import json

# 3. Third-party modules (installed via pip)
# import requests
# import numpy
# import pandas

# 4. Custom modules (created by you)
# import my_module
```

## Creating Custom Modules

### Basic Module Creation
```python
# Create a file named 'math_utils.py'
"""
math_utils.py - Custom mathematics utility module

This module provides basic mathematical operations and utilities.
"""

# Module-level variable
PI = 3.14159265359

# Simple functions
def add(a, b):
    """Add two numbers and return the result."""
    return a + b

def subtract(a, b):
    """Subtract second number from first and return the result."""
    return a - b

def multiply(a, b):
    """Multiply two numbers and return the result."""
    return a * b

def divide(a, b):
    """Divide first number by second and return the result."""
    if b == 0:
        raise ValueError("Cannot divide by zero!")
    return a / b

def factorial(n):
    """Calculate factorial of a non-negative integer."""
    if n < 0:
        raise ValueError("Factorial is not defined for negative numbers")
    if n == 0 or n == 1:
        return 1
    
    result = 1
    for i in range(2, n + 1):
        result *= i
    return result

def is_prime(n):
    """Check if a number is prime."""
    if n < 2:
        return False
    if n == 2:
        return True
    if n % 2 == 0:
        return False
    
    for i in range(3, int(n**0.5) + 1, 2):
        if n % i == 0:
            return False
    return True

def circle_area(radius):
    """Calculate the area of a circle."""
    return PI * radius * radius

def circle_circumference(radius):
    """Calculate the circumference of a circle."""
    return 2 * PI * radius

# Module initialization code
print(f"math_utils module loaded with PI = {PI}")

# This code runs when the module is imported
_module_version = "1.0.0"

def get_version():
    """Get the module version."""
    return _module_version
```

### Module with Classes
```python
# Create a file named 'geometry.py'
"""
geometry.py - Geometric shapes and calculations

This module provides classes for basic geometric shapes.
"""

import math

class Point:
    """Represents a 2D point."""
    
    def __init__(self, x=0, y=0):
        self.x = x
        self.y = y
    
    def distance_to(self, other):
        """Calculate distance to another point."""
        return math.sqrt((self.x - other.x)**2 + (self.y - other.y)**2)
    
    def __str__(self):
        return f"Point({self.x}, {self.y})"
    
    def __repr__(self):
        return f"Point({self.x}, {self.y})"

class Rectangle:
    """Represents a rectangle."""
    
    def __init__(self, width, height):
        if width <= 0 or height <= 0:
            raise ValueError("Width and height must be positive")
        self.width = width
        self.height = height
    
    def area(self):
        """Calculate rectangle area."""
        return self.width * self.height
    
    def perimeter(self):
        """Calculate rectangle perimeter."""
        return 2 * (self.width + self.height)
    
    def __str__(self):
        return f"Rectangle({self.width}x{self.height})"

class Circle:
    """Represents a circle."""
    
    def __init__(self, radius):
        if radius <= 0:
            raise ValueError("Radius must be positive")
        self.radius = radius
    
    def area(self):
        """Calculate circle area."""
        return math.pi * self.radius * self.radius
    
    def circumference(self):
        """Calculate circle circumference."""
        return 2 * math.pi * self.radius
    
    def __str__(self):
        return f"Circle(radius={self.radius})"

# Module constants
SHAPES_CREATED = 0

def increment_shape_counter():
    """Increment the global shape counter."""
    global SHAPES_CREATED
    SHAPES_CREATED += 1

# Utility functions
def shapes_summary():
    """Get summary of shapes created."""
    return f"Total shapes created: {SHAPES_CREATED}"
```

## Importing Modules

### Different Import Styles
```python
# 1. Import entire module
import math_utils
result = math_utils.add(5, 3)
print(f"5 + 3 = {result}")
print(f"PI = {math_utils.PI}")

# 2. Import specific functions/variables
from math_utils import add, subtract, PI
result = add(10, 5)
difference = subtract(10, 5)
print(f"Using imported functions: {result}, {difference}")
print(f"PI value: {PI}")

# 3. Import with alias
import math_utils as mu
result = mu.multiply(4, 7)
print(f"4 * 7 = {result}")

# 4. Import specific items with alias
from math_utils import factorial as fact, is_prime as prime
print(f"5! = {fact(5)}")
print(f"17 is prime: {prime(17)}")

# 5. Import all (use cautiously)
from math_utils import *
# This imports all public names (not starting with _)
area = circle_area(5)
print(f"Circle area: {area}")
```

### Import Best Practices Example
```python
# recommended_imports.py - Examples of good import practices

# Good: Explicit imports
from datetime import datetime, timedelta
from collections import defaultdict, Counter
from pathlib import Path

# Good: Standard library imports first
import os
import sys
import json

# Good: Third-party imports second (if available)
# import requests
# import numpy as np
# import pandas as pd

# Good: Local imports last
from math_utils import add, multiply
from geometry import Rectangle, Circle

def demonstrate_good_imports():
    """Demonstrate proper use of imports."""
    
    # Use datetime
    now = datetime.now()
    future = now + timedelta(days=30)
    print(f"Now: {now}")
    print(f"30 days later: {future}")
    
    # Use collections
    word_count = Counter("hello world".split())
    print(f"Word count: {dict(word_count)}")
    
    # Use pathlib
    current_file = Path(__file__)
    print(f"Current file: {current_file.name}")
    
    # Use custom modules
    result = add(5, multiply(3, 4))
    print(f"5 + (3 * 4) = {result}")
    
    # Use geometry classes
    rect = Rectangle(5, 3)
    circle = Circle(4)
    print(f"Rectangle area: {rect.area()}")
    print(f"Circle area: {circle.area():.2f}")

if __name__ == "__main__":
    demonstrate_good_imports()
```

### Conditional Imports
```python
# conditional_imports.py - Handle optional dependencies gracefully

def safe_import_demo():
    """Demonstrate safe importing with fallbacks."""
    
    # Try to import optional library
    try:
        import matplotlib.pyplot as plt
        HAS_MATPLOTLIB = True
        print("Matplotlib available - plotting enabled")
    except ImportError:
        HAS_MATPLOTLIB = False
        print("Matplotlib not available - plotting disabled")
    
    # Try to import another optional library
    try:
        import requests
        HAS_REQUESTS = True
        print("Requests available - HTTP features enabled")
    except ImportError:
        HAS_REQUESTS = False
        print("Requests not available - HTTP features disabled")
    
    # Use features conditionally
    def plot_data(data):
        """Plot data if matplotlib is available."""
        if HAS_MATPLOTLIB:
            plt.plot(data)
            plt.show()
            return True
        else:
            print("Plotting not available - install matplotlib")
            return False
    
    def fetch_data(url):
        """Fetch data if requests is available."""
        if HAS_REQUESTS:
            response = requests.get(url)
            return response.json()
        else:
            print("HTTP requests not available - install requests")
            return None
    
    return plot_data, fetch_data

# Version checking
def check_python_version():
    """Check Python version compatibility."""
    import sys
    
    required_version = (3, 6)
    current_version = sys.version_info[:2]
    
    if current_version >= required_version:
        print(f"Python {'.'.join(map(str, current_version))} - Compatible")
        return True
    else:
        print(f"Python {'.'.join(map(str, current_version))} - Requires {'.'.join(map(str, required_version))}+")
        return False

check_python_version()
```

## The Python Standard Library

### Commonly Used Standard Library Modules
```python
# datetime_demo.py - Working with dates and times
import datetime
from datetime import date, time, datetime, timedelta

def datetime_examples():
    """Demonstrate datetime module functionality."""
    
    # Current date and time
    now = datetime.now()
    today = date.today()
    current_time = datetime.now().time()
    
    print(f"Current datetime: {now}")
    print(f"Today's date: {today}")
    print(f"Current time: {current_time}")
    
    # Creating specific dates
    birthday = date(1990, 5, 15)
    meeting_time = time(14, 30, 0)  # 2:30 PM
    appointment = datetime(2024, 12, 25, 10, 30, 0)
    
    print(f"Birthday: {birthday}")
    print(f"Meeting time: {meeting_time}")
    print(f"Appointment: {appointment}")
    
    # Date arithmetic
    age_days = today - birthday
    next_week = today + timedelta(days=7)
    two_hours_later = now + timedelta(hours=2)
    
    print(f"Age in days: {age_days.days}")
    print(f"Next week: {next_week}")
    print(f"Two hours later: {two_hours_later}")
    
    # Formatting dates
    formatted_date = now.strftime("%Y-%m-%d %H:%M:%S")
    custom_format = now.strftime("%B %d, %Y at %I:%M %p")
    
    print(f"Formatted: {formatted_date}")
    print(f"Custom format: {custom_format}")

# os_demo.py - Operating system interface
import os
import shutil
from pathlib import Path

def os_examples():
    """Demonstrate os module functionality."""
    
    # Environment variables
    python_path = os.environ.get('PYTHONPATH', 'Not set')
    home_dir = os.environ.get('HOME', os.environ.get('USERPROFILE', 'Unknown'))
    
    print(f"Python path: {python_path}")
    print(f"Home directory: {home_dir}")
    
    # Current working directory
    current_dir = os.getcwd()
    print(f"Current directory: {current_dir}")
    
    # Path operations
    file_path = os.path.join(current_dir, "example.txt")
    dir_name = os.path.dirname(file_path)
    base_name = os.path.basename(file_path)
    
    print(f"File path: {file_path}")
    print(f"Directory: {dir_name}")
    print(f"Base name: {base_name}")
    
    # File system operations (using pathlib - more modern)
    test_dir = Path("test_directory")
    test_file = test_dir / "test.txt"
    
    # Create directory and file
    test_dir.mkdir(exist_ok=True)
    test_file.write_text("Hello, World!")
    
    print(f"Created: {test_file}")
    print(f"File exists: {test_file.exists()}")
    print(f"File content: {test_file.read_text()}")
    
    # Cleanup
    shutil.rmtree(test_dir)
    print("Cleaned up test directory")

# json_demo.py - Working with JSON data
import json

def json_examples():
    """Demonstrate json module functionality."""
    
    # Python data structures
    student_data = {
        "name": "Alice Johnson",
        "age": 20,
        "courses": ["Python", "Mathematics", "Physics"],
        "grades": {"Python": 95, "Mathematics": 87, "Physics": 92},
        "active": True,
        "graduation_date": None
    }
    
    # Convert to JSON string
    json_string = json.dumps(student_data, indent=2)
    print("JSON representation:")
    print(json_string)
    
    # Save to file
    with open("student.json", "w") as file:
        json.dump(student_data, file, indent=2)
    
    # Load from file
    with open("student.json", "r") as file:
        loaded_data = json.load(file)
    
    print(f"\nLoaded data: {loaded_data}")
    print(f"Student name: {loaded_data['name']}")
    print(f"Python grade: {loaded_data['grades']['Python']}")
    
    # Parse JSON string
    json_text = '{"temperature": 25.5, "humidity": 60, "location": "New York"}'
    weather_data = json.loads(json_text)
    print(f"Weather: {weather_data}")
    
    # Cleanup
    os.remove("student.json")

# collections_demo.py - Specialized container datatypes
from collections import Counter, defaultdict, namedtuple, deque

def collections_examples():
    """Demonstrate collections module functionality."""
    
    # Counter - count hashable objects
    text = "hello world python programming"
    char_count = Counter(text)
    word_count = Counter(text.split())
    
    print("Character frequencies:")
    for char, count in char_count.most_common(5):
        if char != ' ':
            print(f"  '{char}': {count}")
    
    print(f"Word frequencies: {dict(word_count)}")
    
    # defaultdict - dict with default values
    students_by_grade = defaultdict(list)
    
    student_grades = [
        ("Alice", "A"), ("Bob", "B"), ("Charlie", "A"),
        ("Diana", "B"), ("Eve", "A"), ("Frank", "C")
    ]
    
    for name, grade in student_grades:
        students_by_grade[grade].append(name)
    
    print(f"Students by grade: {dict(students_by_grade)}")
    
    # namedtuple - create tuple subclasses with named fields
    Point = namedtuple('Point', ['x', 'y'])
    Student = namedtuple('Student', ['name', 'age', 'gpa'])
    
    p1 = Point(3, 4)
    s1 = Student("Alice", 20, 3.8)
    
    print(f"Point: {p1}, x={p1.x}, y={p1.y}")
    print(f"Student: {s1}, GPA={s1.gpa}")
    
    # deque - double-ended queue
    queue = deque(["first", "second", "third"])
    
    queue.appendleft("new_first")
    queue.append("new_last")
    
    print(f"Queue: {list(queue)}")
    
    first = queue.popleft()
    last = queue.pop()
    
    print(f"Removed: {first}, {last}")
    print(f"Remaining: {list(queue)}")

# Run examples
print("=== DateTime Examples ===")
datetime_examples()
print("\n=== OS Examples ===")
os_examples()
print("\n=== JSON Examples ===")
json_examples()
print("\n=== Collections Examples ===")
collections_examples()
```

### Random and Math Modules
```python
import random
import math
import statistics

def random_examples():
    """Demonstrate random module functionality."""
    
    # Basic random numbers
    print("Random integers:")
    for _ in range(5):
        print(f"  {random.randint(1, 100)}")
    
    # Random floats
    print(f"Random float [0, 1): {random.random():.3f}")
    print(f"Random float [1, 10]: {random.uniform(1, 10):.3f}")
    
    # Random choices
    colors = ["red", "green", "blue", "yellow", "purple"]
    print(f"Random color: {random.choice(colors)}")
    print(f"Random colors: {random.choices(colors, k=3)}")
    print(f"Random sample: {random.sample(colors, 2)}")
    
    # Shuffle
    numbers = list(range(1, 11))
    print(f"Original: {numbers}")
    random.shuffle(numbers)
    print(f"Shuffled: {numbers}")
    
    # Seed for reproducibility
    random.seed(42)
    print(f"Seeded random: {random.randint(1, 100)}")
    random.seed(42)
    print(f"Same seed: {random.randint(1, 100)}")  # Same result

def math_examples():
    """Demonstrate math module functionality."""
    
    # Constants
    print(f"π (pi): {math.pi}")
    print(f"e: {math.e}")
    print(f"τ (tau): {math.tau}")
    
    # Basic functions
    x = 16
    print(f"sqrt({x}): {math.sqrt(x)}")
    print(f"log({x}): {math.log(x):.3f}")
    print(f"log10({x}): {math.log10(x):.3f}")
    print(f"2^4: {math.pow(2, 4)}")
    
    # Trigonometric functions (work with radians)
    angle_degrees = 45
    angle_radians = math.radians(angle_degrees)
    
    print(f"45° in radians: {angle_radians:.3f}")
    print(f"sin(45°): {math.sin(angle_radians):.3f}")
    print(f"cos(45°): {math.cos(angle_radians):.3f}")
    print(f"tan(45°): {math.tan(angle_radians):.3f}")
    
    # Ceiling, floor, and rounding
    values = [3.2, 3.7, -2.3, -2.8]
    for val in values:
        print(f"Value: {val}")
        print(f"  ceil: {math.ceil(val)}")
        print(f"  floor: {math.floor(val)}")
        print(f"  trunc: {math.trunc(val)}")

def statistics_examples():
    """Demonstrate statistics module functionality."""
    
    # Sample data
    grades = [85, 92, 78, 96, 88, 91, 87, 93, 89, 84]
    
    print(f"Grades: {grades}")
    print(f"Mean: {statistics.mean(grades):.2f}")
    print(f"Median: {statistics.median(grades):.2f}")
    print(f"Mode: {statistics.mode(grades)}")
    
    # More statistics
    print(f"Standard deviation: {statistics.stdev(grades):.2f}")
    print(f"Variance: {statistics.variance(grades):.2f}")
    
    # Quantiles
    print(f"25th percentile: {statistics.quantiles(grades, n=4)[0]:.2f}")
    print(f"75th percentile: {statistics.quantiles(grades, n=4)[2]:.2f}")

print("=== Random Examples ===")
random_examples()
print("\n=== Math Examples ===")
math_examples()
print("\n=== Statistics Examples ===")
statistics_examples()
```

## Creating Packages

### Package Structure
```python
# Create a directory structure like this:
"""
my_package/
    __init__.py
    math_ops/
        __init__.py
        basic.py
        advanced.py
    string_ops/
        __init__.py
        formatters.py
        validators.py
    utils/
        __init__.py
        helpers.py
"""

# my_package/__init__.py
"""
My Package - A collection of utility modules

This package provides mathematical operations, string operations, and utilities.
"""

# Package version
__version__ = "1.0.0"
__author__ = "Your Name"
__email__ = "your.email@example.com"

# Import key functions to package level
from .math_ops.basic import add, subtract, multiply, divide
from .string_ops.formatters import title_case, snake_case
from .utils.helpers import timer

# Package-level variables
PACKAGE_NAME = "my_package"

# Initialize package
print(f"{PACKAGE_NAME} v{__version__} loaded")

# Define what gets imported with "from my_package import *"
__all__ = [
    'add', 'subtract', 'multiply', 'divide',
    'title_case', 'snake_case',
    'timer',
    '__version__'
]
```

### Package Module Files
```python
# my_package/math_ops/__init__.py
"""Mathematical operations subpackage."""

from .basic import add, subtract, multiply, divide
from .advanced import power, factorial, gcd

__all__ = ['add', 'subtract', 'multiply', 'divide', 'power', 'factorial', 'gcd']

# my_package/math_ops/basic.py
"""Basic mathematical operations."""

def add(a, b):
    """Add two numbers."""
    return a + b

def subtract(a, b):
    """Subtract second number from first."""
    return a - b

def multiply(a, b):
    """Multiply two numbers."""
    return a * b

def divide(a, b):
    """Divide first number by second."""
    if b == 0:
        raise ValueError("Cannot divide by zero")
    return a / b

# my_package/math_ops/advanced.py
"""Advanced mathematical operations."""

def power(base, exponent):
    """Calculate base raised to exponent."""
    return base ** exponent

def factorial(n):
    """Calculate factorial of n."""
    if n < 0:
        raise ValueError("Factorial not defined for negative numbers")
    if n <= 1:
        return 1
    return n * factorial(n - 1)

def gcd(a, b):
    """Calculate Greatest Common Divisor using Euclidean algorithm."""
    while b:
        a, b = b, a % b
    return abs(a)

# my_package/string_ops/__init__.py
"""String operations subpackage."""

from .formatters import title_case, snake_case, camel_case
from .validators import is_email, is_phone, is_url

__all__ = ['title_case', 'snake_case', 'camel_case', 'is_email', 'is_phone', 'is_url']

# my_package/string_ops/formatters.py
"""String formatting utilities."""

def title_case(text):
    """Convert text to title case."""
    return ' '.join(word.capitalize() for word in text.split())

def snake_case(text):
    """Convert text to snake_case."""
    import re
    # Replace spaces and hyphens with underscores
    text = re.sub(r'[-\s]+', '_', text)
    # Insert underscores before uppercase letters
    text = re.sub(r'([a-z])([A-Z])', r'\1_\2', text)
    return text.lower()

def camel_case(text):
    """Convert text to camelCase."""
    words = text.replace('_', ' ').replace('-', ' ').split()
    if not words:
        return text
    return words[0].lower() + ''.join(word.capitalize() for word in words[1:])

# my_package/string_ops/validators.py
"""String validation utilities."""

import re

def is_email(email):
    """Check if string is a valid email format."""
    pattern = r'^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$'
    return re.match(pattern, email) is not None

def is_phone(phone):
    """Check if string is a valid phone number format."""
    # Simple US phone number pattern
    pattern = r'^\+?1?[-.\s]?\(?([0-9]{3})\)?[-.\s]?([0-9]{3})[-.\s]?([0-9]{4})$'
    return re.match(pattern, phone) is not None

def is_url(url):
    """Check if string is a valid URL format."""
    pattern = r'^https?://[^\s/$.?#].[^\s]*$'
    return re.match(pattern, url) is not None

# my_package/utils/__init__.py
"""Utility functions subpackage."""

from .helpers import timer, retry, validate_type

__all__ = ['timer', 'retry', 'validate_type']

# my_package/utils/helpers.py
"""Helper utility functions."""

import time
import functools

def timer(func):
    """Decorator to measure function execution time."""
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        start_time = time.time()
        result = func(*args, **kwargs)
        end_time = time.time()
        execution_time = end_time - start_time
        print(f"{func.__name__} executed in {execution_time:.4f} seconds")
        return result
    return wrapper

def retry(max_attempts=3, delay=1):
    """Decorator to retry function execution on failure."""
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            last_exception = None
            
            for attempt in range(max_attempts):
                try:
                    return func(*args, **kwargs)
                except Exception as e:
                    last_exception = e
                    if attempt < max_attempts - 1:
                        print(f"Attempt {attempt + 1} failed: {e}. Retrying in {delay} seconds...")
                        time.sleep(delay)
                    else:
                        print(f"All {max_attempts} attempts failed.")
            
            raise last_exception
        return wrapper
    return decorator

def validate_type(expected_type):
    """Decorator to validate function argument types."""
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            # Simple validation for first argument
            if args and not isinstance(args[0], expected_type):
                raise TypeError(f"Expected {expected_type.__name__}, got {type(args[0]).__name__}")
            return func(*args, **kwargs)
        return wrapper
    return decorator
```

### Using the Package
```python
# test_my_package.py - Testing our custom package

# Different ways to import from package
import my_package
from my_package import add, multiply
from my_package.math_ops import factorial
from my_package.string_ops import is_email, snake_case
from my_package.utils import timer

def test_package_functionality():
    """Test the custom package functionality."""
    
    print(f"Package version: {my_package.__version__}")
    
    # Test math operations
    print("\n=== Math Operations ===")
    result1 = add(5, 3)
    result2 = multiply(4, 7)
    result3 = factorial(5)
    
    print(f"5 + 3 = {result1}")
    print(f"4 * 7 = {result2}")
    print(f"5! = {result3}")
    
    # Test string operations
    print("\n=== String Operations ===")
    text = "Hello World Python"
    snake_text = snake_case(text)
    email_valid = is_email("user@example.com")
    email_invalid = is_email("invalid-email")
    
    print(f"Original: {text}")
    print(f"Snake case: {snake_text}")
    print(f"'user@example.com' is valid email: {email_valid}")
    print(f"'invalid-email' is valid email: {email_invalid}")
    
    # Test utilities
    print("\n=== Utilities ===")
    
    @timer
    def slow_function():
        """A function that takes some time."""
        import time
        time.sleep(0.1)
        return "Done!"
    
    result = slow_function()
    print(f"Function result: {result}")

# Run tests
test_package_functionality()
```

## Package Installation with pip

### Understanding pip and PyPI
```python
# pip_demo.py - Working with pip package manager

def pip_commands_demo():
    """Demonstrate common pip commands (run these in terminal)."""
    
    commands = {
        "List installed packages": "pip list",
        "Show package info": "pip show package_name",
        "Install package": "pip install package_name",
        "Install specific version": "pip install package_name==1.2.3",
        "Install latest version": "pip install --upgrade package_name",
        "Uninstall package": "pip uninstall package_name",
        "Install from requirements": "pip install -r requirements.txt",
        "Generate requirements": "pip freeze > requirements.txt",
        "Install in development mode": "pip install -e .",
        "Install from git": "pip install git+https://github.com/user/repo.git"
    }
    
    print("Common pip commands:")
    print("=" * 50)
    
    for description, command in commands.items():
        print(f"{description}:")
        print(f"  {command}")
        print()

def create_requirements_file():
    """Create a sample requirements.txt file."""
    
    requirements = [
        "# Core dependencies",
        "requests>=2.25.0",
        "numpy>=1.20.0",
        "pandas>=1.3.0",
        "",
        "# Development dependencies",
        "pytest>=6.0.0",
        "black>=21.0.0",
        "flake8>=3.9.0",
        "",
        "# Optional dependencies",
        "matplotlib>=3.4.0  # For plotting",
        "pillow>=8.0.0  # For image processing",
    ]
    
    with open("requirements.txt", "w") as f:
        f.write("\n".join(requirements))
    
    print("Created requirements.txt")
    print("Contents:")
    print("-" * 30)
    with open("requirements.txt", "r") as f:
        print(f.read())

pip_commands_demo()
create_requirements_file()
```

### Creating Setup Files for Distribution
```python
# setup.py - Package distribution setup

from setuptools import setup, find_packages

# Read long description from README
with open("README.md", "r", encoding="utf-8") as fh:
    long_description = fh.read()

# Read requirements
with open("requirements.txt", "r", encoding="utf-8") as fh:
    requirements = [line.strip() for line in fh if line.strip() and not line.startswith("#")]

setup(
    name="my-package",
    version="1.0.0",
    author="Your Name",
    author_email="your.email@example.com",
    description="A sample Python package",
    long_description=long_description,
    long_description_content_type="text/markdown",
    url="https://github.com/yourusername/my-package",
    packages=find_packages(),
    classifiers=[
        "Development Status :: 4 - Beta",
        "Intended Audience :: Developers",
        "License :: OSI Approved :: MIT License",
        "Operating System :: OS Independent",
        "Programming Language :: Python :: 3",
        "Programming Language :: Python :: 3.8",
        "Programming Language :: Python :: 3.9",
        "Programming Language :: Python :: 3.10",
        "Programming Language :: Python :: 3.11",
    ],
    python_requires=">=3.8",
    install_requires=requirements,
    extras_require={
        "dev": ["pytest>=6.0", "black>=21.0", "flake8>=3.9"],
        "plotting": ["matplotlib>=3.4.0"],
        "images": ["pillow>=8.0.0"],
    },
    entry_points={
        "console_scripts": [
            "my-tool=my_package.cli:main",
        ],
    },
    include_package_data=True,
    zip_safe=False,
)

# pyproject.toml - Modern Python packaging (alternative to setup.py)
pyproject_content = '''
[build-system]
requires = ["setuptools>=45", "wheel", "setuptools_scm[toml]>=6.2"]
build-backend = "setuptools.build_meta"

[project]
name = "my-package"
version = "1.0.0"
authors = [
    {name = "Your Name", email = "your.email@example.com"},
]
description = "A sample Python package"
readme = "README.md"
license = {text = "MIT"}
requires-python = ">=3.8"
classifiers = [
    "Development Status :: 4 - Beta",
    "Intended Audience :: Developers",
    "License :: OSI Approved :: MIT License",
    "Operating System :: OS Independent",
    "Programming Language :: Python :: 3",
]
dependencies = [
    "requests>=2.25.0",
    "numpy>=1.20.0",
]

[project.optional-dependencies]
dev = ["pytest>=6.0", "black>=21.0", "flake8>=3.9"]
plotting = ["matplotlib>=3.4.0"]

[project.urls]
Homepage = "https://github.com/yourusername/my-package"
Documentation = "https://my-package.readthedocs.io/"
Repository = "https://github.com/yourusername/my-package.git"
"Bug Tracker" = "https://github.com/yourusername/my-package/issues"

[project.scripts]
my-tool = "my_package.cli:main"
'''

# Create pyproject.toml
with open("pyproject.toml", "w") as f:
    f.write(pyproject_content)

print("Created pyproject.toml for modern Python packaging")
```

## Virtual Environments

### Creating and Managing Virtual Environments
```python
# virtual_env_demo.py - Virtual environment best practices

def virtual_environment_commands():
    """Demonstrate virtual environment commands (run in terminal)."""
    
    print("Virtual Environment Management:")
    print("=" * 40)
    
    venv_commands = [
        ("Create virtual environment", "python -m venv myenv"),
        ("Activate (Windows)", "myenv\\Scripts\\activate"),
        ("Activate (macOS/Linux)", "source myenv/bin/activate"),
        ("Deactivate", "deactivate"),
        ("Install packages", "pip install package_name"),
        ("Create requirements", "pip freeze > requirements.txt"),
        ("Install from requirements", "pip install -r requirements.txt"),
        ("Remove virtual environment", "rm -rf myenv  # or delete folder"),
    ]
    
    for description, command in venv_commands:
        print(f"{description}:")
        print(f"  {command}")
        print()
    
    print("Best Practices:")
    print("-" * 20)
    practices = [
        "Create a new virtual environment for each project",
        "Always activate virtual environment before installing packages",
        "Keep requirements.txt updated",
        "Use descriptive names for virtual environments",
        "Don't commit virtual environment folders to version control",
        "Document Python version requirements",
    ]
    
    for i, practice in enumerate(practices, 1):
        print(f"{i}. {practice}")

def project_structure_example():
    """Show recommended project structure with virtual environment."""
    
    structure = """
my_project/
├── myenv/                 # Virtual environment (don't commit)
├── src/
│   └── my_package/
│       ├── __init__.py
│       ├── main.py
│       └── utils.py
├── tests/
│   ├── __init__.py
│   ├── test_main.py
│   └── test_utils.py
├── docs/
│   ├── README.md
│   └── api.md
├── requirements.txt       # Production dependencies
├── requirements-dev.txt   # Development dependencies
├── setup.py              # Package setup
├── .gitignore            # Git ignore file
└── README.md             # Project documentation
"""
    
    print("Recommended Project Structure:")
    print("=" * 35)
    print(structure)
    
    gitignore_content = """
# Virtual environments
myenv/
venv/
env/
.env

# Python cache
__pycache__/
*.pyc
*.pyo
*.pyd

# IDE files
.vscode/
.idea/
*.swp
*.swo

# OS files
.DS_Store
Thumbs.db

# Distribution
build/
dist/
*.egg-info/
"""
    
    print("\nSample .gitignore content:")
    print("-" * 25)
    print(gitignore_content)

virtual_environment_commands()
print("\n")
project_structure_example()
```

## Module Search Path

### Understanding Python's Import System
```python
# import_system_demo.py - Understanding how Python finds modules

import sys
import os
from pathlib import Path

def show_python_path():
    """Show Python's module search path."""
    
    print("Python Module Search Path:")
    print("=" * 30)
    
    for i, path in enumerate(sys.path, 1):
        print(f"{i:2d}. {path}")
    
    print(f"\nTotal paths: {len(sys.path)}")
    
    # Show important paths
    print(f"\nCurrent working directory: {os.getcwd()}")
    print(f"Python executable: {sys.executable}")
    print(f"Python version: {sys.version}")

def modify_python_path():
    """Demonstrate modifying Python path at runtime."""
    
    print("\nModifying Python Path at Runtime:")
    print("-" * 35)
    
    # Add current directory to path (if not already there)
    current_dir = os.getcwd()
    if current_dir not in sys.path:
        sys.path.insert(0, current_dir)
        print(f"Added current directory: {current_dir}")
    
    # Add custom directory
    custom_dir = Path.home() / "my_python_modules"
    custom_dir_str = str(custom_dir)
    
    if custom_dir_str not in sys.path:
        sys.path.append(custom_dir_str)
        print(f"Added custom directory: {custom_dir_str}")
    
    print(f"\nUpdated path length: {len(sys.path)}")

def demonstrate_import_mechanics():
    """Demonstrate how imports work internally."""
    
    print("\nImport Mechanics:")
    print("-" * 18)
    
    # Import a module and examine it
    import json
    
    print(f"Module name: {json.__name__}")
    print(f"Module file: {json.__file__}")
    print(f"Module package: {getattr(json, '__package__', 'None')}")
    
    # Show module attributes
    print(f"\nModule attributes (first 10):")
    attrs = [attr for attr in dir(json) if not attr.startswith('_')]
    for attr in attrs[:10]:
        print(f"  {attr}")
    
    # Check if module is cached
    print(f"\nModule cached: {'json' in sys.modules}")
    print(f"Total cached modules: {len(sys.modules)}")

def create_dynamic_module():
    """Create and import a module dynamically."""
    
    print("\nDynamic Module Creation:")
    print("-" * 25)
    
    # Create a temporary module file
    module_code = '''
"""
Dynamically created module for demonstration.
"""

def greet(name):
    return f"Hello, {name}!"

def calculate(a, b, operation="add"):
    if operation == "add":
        return a + b
    elif operation == "multiply":
        return a * b
    else:
        return None

VERSION = "1.0.0"
'''
    
    # Write to file
    with open("dynamic_module.py", "w") as f:
        f.write(module_code)
    
    # Import the module
    import dynamic_module
    
    # Use the module
    greeting = dynamic_module.greet("Alice")
    result = dynamic_module.calculate(5, 3, "multiply")
    
    print(f"Dynamic module greeting: {greeting}")
    print(f"Dynamic calculation: {result}")
    print(f"Module version: {dynamic_module.VERSION}")
    
    # Cleanup
    os.remove("dynamic_module.py")
    if "dynamic_module" in sys.modules:
        del sys.modules["dynamic_module"]

def importlib_examples():
    """Demonstrate importlib for advanced importing."""
    
    import importlib
    import importlib.util
    
    print("\nAdvanced Importing with importlib:")
    print("-" * 35)
    
    # Import module by name
    module_name = "math"
    math_module = importlib.import_module(module_name)
    
    print(f"Imported {module_name} module")
    print(f"math.pi = {math_module.pi}")
    
    # Reload a module (useful for development)
    try:
        importlib.reload(math_module)
        print("Module reloaded successfully")
    except Exception as e:
        print(f"Reload failed: {e}")
    
    # Check if module can be imported
    module_spec = importlib.util.find_spec("nonexistent_module")
    if module_spec is None:
        print("Module 'nonexistent_module' not found")
    
    # Import from file path
    spec = importlib.util.spec_from_file_location("temp_module", "temp.py")
    if spec is not None and spec.loader is not None:
        temp_module = importlib.util.module_from_spec(spec)
        # spec.loader.exec_module(temp_module)  # Would execute if file exists

# Run demonstrations
show_python_path()
modify_python_path()
demonstrate_import_mechanics()
create_dynamic_module()
importlib_examples()
```

## Best Practices

### Module and Package Organization
```python
# best_practices_demo.py - Module and package best practices

def module_naming_conventions():
    """Demonstrate good module naming practices."""
    
    print("Module Naming Conventions:")
    print("=" * 30)
    
    good_names = [
        "user_manager.py",
        "database_utils.py",
        "string_helpers.py",
        "config_parser.py",
        "data_validator.py"
    ]
    
    bad_names = [
        "UserManager.py",  # PascalCase (use for classes, not modules)
        "database-utils.py",  # Hyphens not allowed
        "stringHelpers.py",  # camelCase
        "configParser.py",  # camelCase
        "data validator.py"  # Spaces not allowed
    ]
    
    print("✅ Good module names:")
    for name in good_names:
        print(f"  {name}")
    
    print("\n❌ Bad module names:")
    for name in bad_names:
        print(f"  {name}")

def module_structure_guidelines():
    """Demonstrate good module structure."""
    
    example_module = '''
"""
user_manager.py - User management utilities

This module provides functions and classes for managing user accounts,
authentication, and user-related operations.

Example:
    >>> from user_manager import User, authenticate_user
    >>> user = User("alice", "alice@example.com")
    >>> success = authenticate_user("alice", "password123")
"""

# Standard library imports first
import hashlib
import uuid
from datetime import datetime, timedelta

# Third-party imports second
# import requests
# import bcrypt

# Local imports last
# from .database import get_connection
# from .exceptions import AuthenticationError

# Module constants
DEFAULT_SESSION_TIMEOUT = 3600  # 1 hour
MIN_PASSWORD_LENGTH = 8
MAX_LOGIN_ATTEMPTS = 3

# Module-level variables (if needed)
_active_sessions = {}

class User:
    """Represents a user account."""
    
    def __init__(self, username, email):
        self.username = username
        self.email = email
        self.created_at = datetime.now()
        self.last_login = None
    
    def __str__(self):
        return f"User({self.username})"

def hash_password(password):
    """Hash a password securely."""
    salt = uuid.uuid4().hex
    return hashlib.pbkdf2_hmac('sha256', 
                               password.encode('utf-8'), 
                               salt.encode('utf-8'), 
                               100000).hex() + ':' + salt

def verify_password(hashed_password, user_password):
    """Verify a password against its hash."""
    password, salt = hashed_password.split(':')
    return password == hashlib.pbkdf2_hmac('sha256',
                                           user_password.encode('utf-8'),
                                           salt.encode('utf-8'),
                                           100000).hex()

def authenticate_user(username, password):
    """Authenticate user credentials."""
    # Implementation would check against database
    # This is a simplified example
    return True

# Module initialization (if needed)
def _initialize_module():
    """Initialize module on first import."""
    print("User manager module initialized")

# Call initialization
_initialize_module()

# Define public interface
__all__ = ['User', 'hash_password', 'verify_password', 'authenticate_user']
'''
    
    print("Good Module Structure:")
    print("=" * 25)
    print(example_module)

def import_best_practices():
    """Demonstrate import best practices."""
    
    print("Import Best Practices:")
    print("=" * 25)
    
    examples = {
        "✅ Specific imports": [
            "from datetime import datetime, timedelta",
            "from collections import defaultdict, Counter",
            "from pathlib import Path"
        ],
        
        "✅ Aliasing long names": [
            "import numpy as np",
            "import pandas as pd",
            "import matplotlib.pyplot as plt"
        ],
        
        "✅ Organizing imports": [
            "# Standard library",
            "import os",
            "import sys",
            "from datetime import datetime",
            "",
            "# Third-party",
            "import requests",
            "import numpy as np",
            "",
            "# Local imports",
            "from .models import User",
            "from .utils import helper_function"
        ],
        
        "❌ Avoid these patterns": [
            "from module import *  # Pollutes namespace",
            "import very_long_module_name  # Use alias",
            "from . import *  # Too broad"
        ]
    }
    
    for category, items in examples.items():
        print(f"\n{category}")
        for item in items:
            print(f"  {item}")

def documentation_best_practices():
    """Demonstrate documentation best practices."""
    
    print("\nDocumentation Best Practices:")
    print("=" * 35)
    
    documented_function = '''
def calculate_compound_interest(principal, rate, time, compound_frequency=1):
    """
    Calculate compound interest for an investment.
    
    This function computes the future value of an investment based on
    compound interest formula: A = P(1 + r/n)^(nt)
    
    Args:
        principal (float): Initial investment amount in dollars
        rate (float): Annual interest rate as a decimal (e.g., 0.05 for 5%)
        time (float): Investment period in years
        compound_frequency (int, optional): Number of times interest is
            compounded per year. Defaults to 1 (annually).
    
    Returns:
        tuple: A tuple containing:
            - float: Final amount after compound interest
            - float: Total interest earned
    
    Raises:
        ValueError: If principal, rate, or time is negative
        TypeError: If inputs are not numeric
    
    Example:
        >>> final, interest = calculate_compound_interest(1000, 0.05, 10)
        >>> print(f"Final amount: ${final:.2f}")
        Final amount: $1628.89
        
        >>> # Quarterly compounding
        >>> final, interest = calculate_compound_interest(1000, 0.05, 10, 4)
        >>> print(f"Interest earned: ${interest:.2f}")
        Interest earned: $643.62
    
    Note:
        This function assumes constant interest rate and regular compounding.
        For more complex scenarios, consider using financial libraries.
    """
    # Input validation
    if not all(isinstance(x, (int, float)) for x in [principal, rate, time]):
        raise TypeError("All inputs must be numeric")
    
    if principal < 0 or rate < 0 or time < 0:
        raise ValueError("Principal, rate, and time must be non-negative")
    
    if not isinstance(compound_frequency, int) or compound_frequency < 1:
        raise ValueError("Compound frequency must be a positive integer")
    
    # Calculate compound interest
    final_amount = principal * (1 + rate / compound_frequency) ** (compound_frequency * time)
    interest_earned = final_amount - principal
    
    return final_amount, interest_earned
'''
    
    print(documented_function)

# Run all examples
module_naming_conventions()
print("\n")
module_structure_guidelines()
print("\n")
import_best_practices()
documentation_best_practices()
```

## Practice Exercises

### Exercise 1: Create a Personal Library Management Package
```python
# This exercise creates a complete package for managing a personal library

# Create the package structure:
"""
personal_library/
    __init__.py
    models/
        __init__.py
        book.py
        author.py
        library.py
    utils/
        __init__.py
        file_manager.py
        validators.py
    cli/
        __init__.py
        commands.py
"""

# personal_library/__init__.py
"""
Personal Library Management System

A Python package for managing your personal book collection.
"""

__version__ = "1.0.0"
__author__ = "Python Student"

from .models.library import Library
from .models.book import Book
from .models.author import Author

__all__ = ['Library', 'Book', 'Author']

# personal_library/models/__init__.py
"""Models for the personal library system."""

from .book import Book
from .author import Author
from .library import Library

__all__ = ['Book', 'Author', 'Library']

# personal_library/models/book.py
"""Book model for the library system."""

from datetime import date
from ..utils.validators import validate_isbn, validate_year

class Book:
    """Represents a book in the library."""
    
    def __init__(self, title, author, isbn, publication_year, genre="Unknown"):
        self.title = self._validate_title(title)
        self.author = author  # Can be Author object or string
        self.isbn = validate_isbn(isbn)
        self.publication_year = validate_year(publication_year)
        self.genre = genre
        self.date_added = date.today()
        self.is_read = False
        self.rating = None
        self.notes = ""
    
    def _validate_title(self, title):
        """Validate book title."""
        if not isinstance(title, str) or not title.strip():
            raise ValueError("Title must be a non-empty string")
        return title.strip()
    
    def mark_as_read(self, rating=None, notes=""):
        """Mark book as read with optional rating and notes."""
        self.is_read = True
        if rating is not None:
            self.set_rating(rating)
        if notes:
            self.notes = notes
    
    def set_rating(self, rating):
        """Set book rating (1-5 stars)."""
        if not isinstance(rating, (int, float)) or not 1 <= rating <= 5:
            raise ValueError("Rating must be between 1 and 5")
        self.rating = rating
    
    def __str__(self):
        author_name = self.author.name if hasattr(self.author, 'name') else str(self.author)
        status = "✓ Read" if self.is_read else "○ Unread"
        rating_str = f" ({self.rating}★)" if self.rating else ""
        return f"{self.title} by {author_name} [{status}]{rating_str}"
    
    def __repr__(self):
        return f"Book('{self.title}', '{self.author}', '{self.isbn}')"
    
    def to_dict(self):
        """Convert book to dictionary for serialization."""
        return {
            'title': self.title,
            'author': self.author.name if hasattr(self.author, 'name') else str(self.author),
            'isbn': self.isbn,
            'publication_year': self.publication_year,
            'genre': self.genre,
            'date_added': self.date_added.isoformat(),
            'is_read': self.is_read,
            'rating': self.rating,
            'notes': self.notes
        }
    
    @classmethod
    def from_dict(cls, data):
        """Create book from dictionary."""
        book = cls(
            title=data['title'],
            author=data['author'],
            isbn=data['isbn'],
            publication_year=data['publication_year'],
            genre=data.get('genre', 'Unknown')
        )
        
        book.date_added = date.fromisoformat(data.get('date_added', date.today().isoformat()))
        book.is_read = data.get('is_read', False)
        book.rating = data.get('rating')
        book.notes = data.get('notes', '')
        
        return book

# personal_library/models/author.py
"""Author model for the library system."""

from datetime import date

class Author:
    """Represents an author."""
    
    def __init__(self, name, birth_year=None, nationality=None):
        self.name = self._validate_name(name)
        self.birth_year = self._validate_birth_year(birth_year)
        self.nationality = nationality
        self.books = []  # List of books by this author
    
    def _validate_name(self, name):
        """Validate author name."""
        if not isinstance(name, str) or not name.strip():
            raise ValueError("Author name must be a non-empty string")
        return name.strip()
    
    def _validate_birth_year(self, year):
        """Validate birth year."""
        if year is None:
            return None
        
        current_year = date.today().year
        if not isinstance(year, int) or year < 1000 or year > current_year:
            raise ValueError(f"Birth year must be between 1000 and {current_year}")
        
        return year
    
    def add_book(self, book):
        """Add a book to this author's bibliography."""
        if book not in self.books:
            self.books.append(book)
    
    def get_books_count(self):
        """Get number of books by this author."""
        return len(self.books)
    
    def __str__(self):
        year_str = f" (b. {self.birth_year})" if self.birth_year else ""
        country_str = f" ({self.nationality})" if self.nationality else ""
        return f"{self.name}{year_str}{country_str}"
    
    def __repr__(self):
        return f"Author('{self.name}', {self.birth_year})"
    
    def to_dict(self):
        """Convert author to dictionary."""
        return {
            'name': self.name,
            'birth_year': self.birth_year,
            'nationality': self.nationality
        }
    
    @classmethod
    def from_dict(cls, data):
        """Create author from dictionary."""
        return cls(
            name=data['name'],
            birth_year=data.get('birth_year'),
            nationality=data.get('nationality')
        )

# personal_library/models/library.py
"""Library model for managing book collection."""

from datetime import date
from collections import defaultdict
from ..utils.file_manager import save_to_json, load_from_json
from .book import Book
from .author import Author

class Library:
    """Manages a collection of books."""
    
    def __init__(self, name="My Library"):
        self.name = name
        self.books = []
        self.authors = {}  # name -> Author object
        self.created_date = date.today()
    
    def add_book(self, book):
        """Add a book to the library."""
        if not isinstance(book, Book):
            raise TypeError("Only Book objects can be added")
        
        # Check for duplicates (same ISBN)
        if any(existing.isbn == book.isbn for existing in self.books):
            raise ValueError(f"Book with ISBN {book.isbn} already exists")
        
        self.books.append(book)
        
        # Add author if not exists
        author_name = book.author.name if hasattr(book.author, 'name') else str(book.author)
        if author_name not in self.authors:
            if isinstance(book.author, Author):
                self.authors[author_name] = book.author
            else:
                self.authors[author_name] = Author(author_name)
        
        # Link book to author
        self.authors[author_name].add_book(book)
        
        return True
    
    def remove_book(self, isbn):
        """Remove a book by ISBN."""
        for i, book in enumerate(self.books):
            if book.isbn == isbn:
                removed_book = self.books.pop(i)
                
                # Remove from author's book list
                author_name = removed_book.author.name if hasattr(removed_book.author, 'name') else str(removed_book.author)
                if author_name in self.authors:
                    if removed_book in self.authors[author_name].books:
                        self.authors[author_name].books.remove(removed_book)
                
                return removed_book
        
        raise ValueError(f"Book with ISBN {isbn} not found")
    
    def find_books_by_title(self, title):
        """Find books by title (partial match)."""
        title_lower = title.lower()
        return [book for book in self.books 
                if title_lower in book.title.lower()]
    
    def find_books_by_author(self, author_name):
        """Find books by author name."""
        author_lower = author_name.lower()
        results = []
        
        for book in self.books:
            book_author = book.author.name if hasattr(book.author, 'name') else str(book.author)
            if author_lower in book_author.lower():
                results.append(book)
        
        return results
    
    def find_books_by_genre(self, genre):
        """Find books by genre."""
        genre_lower = genre.lower()
        return [book for book in self.books 
                if genre_lower in book.genre.lower()]
    
    def get_unread_books(self):
        """Get all unread books."""
        return [book for book in self.books if not book.is_read]
    
    def get_read_books(self):
        """Get all read books."""
        return [book for book in self.books if book.is_read]
    
    def get_books_by_rating(self, min_rating=1):
        """Get books with rating >= min_rating."""
        return [book for book in self.books 
                if book.rating is not None and book.rating >= min_rating]
    
    def get_statistics(self):
        """Get library statistics."""
        total_books = len(self.books)
        read_books = len(self.get_read_books())
        unread_books = total_books - read_books
        
        # Genre distribution
        genres = defaultdict(int)
        for book in self.books:
            genres[book.genre] += 1
        
        # Rating distribution
        ratings = defaultdict(int)
        rated_books = [book for book in self.books if book.rating is not None]
        for book in rated_books:
            ratings[int(book.rating)] += 1
        
        # Average rating
        avg_rating = sum(book.rating for book in rated_books) / len(rated_books) if rated_books else 0
        
        return {
            'total_books': total_books,
            'read_books': read_books,
            'unread_books': unread_books,
            'total_authors': len(self.authors),
            'genres': dict(genres),
            'ratings': dict(ratings),
            'average_rating': round(avg_rating, 2),
            'reading_progress': round((read_books / total_books * 100), 1) if total_books > 0 else 0
        }
    
    def save_to_file(self, filename):
        """Save library to JSON file."""
        data = {
            'library_name': self.name,
            'created_date': self.created_date.isoformat(),
            'books': [book.to_dict() for book in self.books],
            'authors': {name: author.to_dict() for name, author in self.authors.items()}
        }
        
        return save_to_json(data, filename)
    
    def load_from_file(self, filename):
        """Load library from JSON file."""
        data = load_from_json(filename)
        
        if data:
            self.name = data.get('library_name', 'My Library')
            self.created_date = date.fromisoformat(data.get('created_date', date.today().isoformat()))
            
            # Load authors first
            self.authors = {}
            for name, author_data in data.get('authors', {}).items():
                self.authors[name] = Author.from_dict(author_data)
            
            # Load books
            self.books = []
            for book_data in data.get('books', []):
                book = Book.from_dict(book_data)
                # Link to existing author
                author_name = book_data['author']
                if author_name in self.authors:
                    book.author = self.authors[author_name]
                    self.authors[author_name].add_book(book)
                
                self.books.append(book)
            
            return True
        
        return False
    
    def __len__(self):
        return len(self.books)
    
    def __str__(self):
        return f"Library '{self.name}' with {len(self.books)} books"

# personal_library/utils/__init__.py
"""Utility functions for the personal library system."""

from .file_manager import save_to_json, load_from_json
from .validators import validate_isbn, validate_year

__all__ = ['save_to_json', 'load_from_json', 'validate_isbn', 'validate_year']

# personal_library/utils/file_manager.py
"""File management utilities."""

import json
import os
from pathlib import Path

def save_to_json(data, filename):
    """Save data to JSON file."""
    try:
        # Ensure directory exists
        file_path = Path(filename)
        file_path.parent.mkdir(parents=True, exist_ok=True)
        
        with open(file_path, 'w', encoding='utf-8') as f:
            json.dump(data, f, indent=2, ensure_ascii=False)
        
        return True
    
    except Exception as e:
        print(f"Error saving to {filename}: {e}")
        return False

def load_from_json(filename):
    """Load data from JSON file."""
    try:
        if not os.path.exists(filename):
            return None
        
        with open(filename, 'r', encoding='utf-8') as f:
            return json.load(f)
    
    except Exception as e:
        print(f"Error loading from {filename}: {e}")
        return None

def backup_file(filename):
    """Create a backup of the file."""
    try:
        if os.path.exists(filename):
            backup_name = f"{filename}.backup"
            import shutil
            shutil.copy2(filename, backup_name)
            return backup_name
        return None
    
    except Exception as e:
        print(f"Error creating backup: {e}")
        return None

# personal_library/utils/validators.py
"""Validation utilities."""

import re
from datetime import date

def validate_isbn(isbn):
    """Validate ISBN format."""
    if not isinstance(isbn, str):
        raise TypeError("ISBN must be a string")
    
    # Remove hyphens and spaces
    clean_isbn = re.sub(r'[-\s]', '', isbn)
    
    # Check if it's ISBN-10 or ISBN-13
    if len(clean_isbn) == 10:
        return validate_isbn10(clean_isbn)
    elif len(clean_isbn) == 13:
        return validate_isbn13(clean_isbn)
    else:
        raise ValueError("ISBN must be 10 or 13 digits long")

def validate_isbn10(isbn):
    """Validate ISBN-10 format."""
    if not re.match(r'^\d{9}[\dX]$', isbn):
        raise ValueError("Invalid ISBN-10 format")
    
    # Calculate checksum
    total = 0
    for i, digit in enumerate(isbn[:9]):
        total += int(digit) * (10 - i)
    
    check_digit = isbn[9]
    if check_digit == 'X':
        check_digit = 10
    else:
        check_digit = int(check_digit)
    
    if (total + check_digit) % 11 != 0:
        raise ValueError("Invalid ISBN-10 checksum")
    
    return isbn

def validate_isbn13(isbn):
    """Validate ISBN-13 format."""
    if not re.match(r'^\d{13}$', isbn):
        raise ValueError("Invalid ISBN-13 format")
    
    # Calculate checksum
    total = 0
    for i, digit in enumerate(isbn[:12]):
        multiplier = 1 if i % 2 == 0 else 3
        total += int(digit) * multiplier
    
    check_digit = (10 - (total % 10)) % 10
    
    if check_digit != int(isbn[12]):
        raise ValueError("Invalid ISBN-13 checksum")
    
    return isbn

def validate_year(year):
    """Validate publication year."""
    if year is None:
        return None
    
    if not isinstance(year, int):
        raise TypeError("Year must be an integer")
    
    current_year = date.today().year
    if year < 1000 or year > current_year + 1:  # Allow next year for upcoming releases
        raise ValueError(f"Year must be between 1000 and {current_year + 1}")
    
    return year

# Test the personal library package
def test_personal_library():
    """Test the personal library package."""
    
    print("=== Testing Personal Library Package ===\n")
    
    # Create library
    library = Library("My Programming Library")
    
    # Create authors
    author1 = Author("Eric Matthes", 1975, "American")
    author2 = Author("Robert Martin", 1952, "American")
    
    # Create books
    book1 = Book(
        title="Python Crash Course",
        author=author1,
        isbn="978-1593276034",
        publication_year=2019,
        genre="Programming"
    )
    
    book2 = Book(
        title="Clean Code",
        author=author2,
        isbn="978-0132350884",
        publication_year=2008,
        genre="Programming"
    )
    
    book3 = Book(
        title="Automate the Boring Stuff with Python",
        author="Al Sweigart",  # String author
        isbn="978-1593275990",
        publication_year=2019,
        genre="Programming"
    )
    
    # Add books to library
    library.add_book(book1)
    library.add_book(book2)
    library.add_book(book3)
    
    print(f"Library: {library}")
    print(f"Books in library: {len(library)}\n")
    
    # Mark some books as read
    book1.mark_as_read(rating=5, notes="Excellent for beginners!")
    book2.mark_as_read(rating=4)
    
    # Search functionality
    print("=== Search Tests ===")
    python_books = library.find_books_by_title("Python")
    print(f"Books with 'Python' in title: {len(python_books)}")
    for book in python_books:
        print(f"  {book}")
    
    # Statistics
    print(f"\n=== Library Statistics ===")
    stats = library.get_statistics()
    for key, value in stats.items():
        print(f"{key}: {value}")
    
    # Save and load
    print(f"\n=== File Operations ===")
    filename = "my_library.json"
    
    if library.save_to_file(filename):
        print(f"Library saved to {filename}")
        
        # Create new library and load
        new_library = Library()
        if new_library.load_from_file(filename):
            print(f"Library loaded: {new_library}")
            print(f"Loaded books: {len(new_library)}")
        
        # Cleanup
        os.remove(filename)
        print("Test file cleaned up")

# Run the test
test_personal_library()
```

## Chapter Summary

In this chapter, you mastered **Modules and Packages** - essential for organizing and scaling Python applications:

### **Key Concepts:**

#### **Modules:**
- **Definition**: Files containing Python code (functions, classes, variables)
- **Types**: Built-in, standard library, third-party, custom
- **Purpose**: Code organization, reusability, namespace management

#### **Import Mechanisms:**
```python
import module                    # Import entire module
from module import function     # Import specific items
import module as alias          # Import with alias
from package import module      # Import from package
from package.subpackage import item  # Nested imports
```

#### **Packages:**
- **Structure**: Directories with `__init__.py` files
- **Hierarchy**: Organize related modules together
- **Distribution**: Share code via pip and PyPI

### **Best Practices:**

✅ **Module Design:**
- Use descriptive, lowercase names with underscores
- Keep modules focused on single responsibility
- Include comprehensive docstrings
- Define `__all__` for public interface

✅ **Import Organization:**
- Standard library imports first
- Third-party imports second  
- Local imports last
- Use specific imports over `import *`

✅ **Package Structure:**
- Logical organization of related functionality
- Clear `__init__.py` files
- Proper dependency management
- Version control integration

### **Python Package Ecosystem:**

#### **Package Management:**
- **pip**: Install packages from PyPI
- **requirements.txt**: Specify dependencies
- **Virtual environments**: Isolate project dependencies
- **setup.py/pyproject.toml**: Package configuration

#### **Standard Library Highlights:**
- **datetime**: Date and time handling
- **os/pathlib**: File system operations
- **json**: JSON data processing
- **collections**: Specialized containers
- **random**: Random number generation
- **math/statistics**: Mathematical functions

### **Real-World Applications:**

1. **Project Organization:**
   ```
   project/
   ├── src/
   │   └── myproject/
   │       ├── __init__.py
   │       ├── models/
   │       ├── utils/
   │       └── cli/
   ├── tests/
   ├── requirements.txt
   └── setup.py
   ```

2. **Package Distribution:**
   - Create installable packages
   - Publish to PyPI
   - Semantic versioning
   - Documentation and examples

3. **Dependency Management:**
   - Virtual environments for isolation
   - Requirements files for reproducibility
   - Development vs production dependencies

### **Advanced Topics:**
- **Dynamic imports**: Using `importlib`
- **Module reloading**: Development workflows
- **Namespace packages**: Distributed packages
- **Entry points**: Command-line tools

### **Next Chapter Preview:**
In Chapter 9, we'll explore **Advanced Topics** - decorators, generators, comprehensions, and other powerful Python features that make your code more elegant and efficient.

---

**Modules and packages are the foundation of scalable Python applications. Master these concepts to build maintainable, professional-grade software!**
