# Chapter 9: Advanced Topics

## Table of Contents
1. [List Comprehensions](#list-comprehensions)
2. [Dictionary and Set Comprehensions](#dictionary-and-set-comprehensions)
3. [Generator Expressions](#generator-expressions)
4. [Decorators](#decorators)
5. [Context Managers](#context-managers)
6. [Iterators and Generators](#iterators-and-generators)
7. [Lambda Functions and Functional Programming](#lambda-functions-and-functional-programming)
8. [Regular Expressions](#regular-expressions)
9. [Advanced Function Features](#advanced-function-features)
10. [Metaclasses and Advanced OOP](#metaclasses-and-advanced-oop)
11. [Practice Exercises](#practice-exercises)

## List Comprehensions

List comprehensions provide a concise way to create lists based on existing sequences.

### Basic Syntax
```python
# Basic list comprehension syntax:
# [expression for item in iterable if condition]

# Traditional approach
squares = []
for x in range(10):
    squares.append(x**2)

# List comprehension approach
squares = [x**2 for x in range(10)]
print(f"Squares: {squares}")

# With condition
even_squares = [x**2 for x in range(10) if x % 2 == 0]
print(f"Even squares: {even_squares}")

# String processing
words = ["hello", "world", "python", "programming"]
uppercase_words = [word.upper() for word in words]
long_words = [word for word in words if len(word) > 5]

print(f"Uppercase: {uppercase_words}")
print(f"Long words: {long_words}")
```

### Advanced List Comprehensions
```python
# Nested loops in list comprehension
matrix = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]

# Flatten matrix
flattened = [num for row in matrix for num in row]
print(f"Flattened: {flattened}")

# Create multiplication table
multiplication_table = [(i, j, i*j) for i in range(1, 4) for j in range(1, 4)]
print("Multiplication table:")
for i, j, product in multiplication_table:
    print(f"{i} × {j} = {product}")

# Complex filtering and transformation
students = [
    {"name": "Alice", "grades": [85, 90, 78]},
    {"name": "Bob", "grades": [92, 88, 95]},
    {"name": "Charlie", "grades": [76, 82, 88]},
    {"name": "Diana", "grades": [95, 98, 94]}
]

# Students with average grade > 85
high_performers = [
    student["name"] 
    for student in students 
    if sum(student["grades"]) / len(student["grades"]) > 85
]
print(f"High performers: {high_performers}")

# Create grade summary
grade_summary = [
    {
        "name": student["name"],
        "average": round(sum(student["grades"]) / len(student["grades"]), 2),
        "total_points": sum(student["grades"])
    }
    for student in students
]

print("Grade Summary:")
for summary in grade_summary:
    print(f"  {summary['name']}: Avg {summary['average']}, Total {summary['total_points']}")
```

### Conditional Expressions in Comprehensions
```python
# Conditional expressions (ternary operator) in comprehensions
numbers = [-3, -1, 0, 2, 5, -8, 10]

# Absolute values with sign indicator
abs_with_sign = [f"{abs(n)}({'positive' if n > 0 else 'negative' if n < 0 else 'zero'})" 
                 for n in numbers]

print("Numbers with signs:")
for item in abs_with_sign:
    print(f"  {item}")

# Grade letters
scores = [95, 87, 92, 78, 65, 88, 91]
grade_letters = [
    'A' if score >= 90 else 
    'B' if score >= 80 else 
    'C' if score >= 70 else 
    'D' if score >= 60 else 'F'
    for score in scores
]

print(f"Scores: {scores}")
print(f"Grades: {grade_letters}")

# Processing file lines
sample_text = """apple,5.99
banana,2.49
orange,3.79
grape,6.99"""

# Parse CSV-like data
products = [
    {"name": line.split(',')[0], "price": float(line.split(',')[1])}
    for line in sample_text.split('\n')
    if ',' in line
]

print("Products:")
for product in products:
    print(f"  {product['name']}: ${product['price']}")

# Expensive products (>= $5.00)
expensive_products = [
    product['name'] 
    for product in products 
    if product['price'] >= 5.00
]
print(f"Expensive products: {expensive_products}")
```

## Dictionary and Set Comprehensions

### Dictionary Comprehensions
```python
# Basic dictionary comprehension
# {key_expression: value_expression for item in iterable if condition}

# Create dictionary from lists
names = ["Alice", "Bob", "Charlie", "Diana"]
ages = [25, 30, 35, 28]

name_age_dict = {name: age for name, age in zip(names, ages)}
print(f"Name-Age mapping: {name_age_dict}")

# Square numbers
squares_dict = {x: x**2 for x in range(1, 6)}
print(f"Squares dictionary: {squares_dict}")

# String length mapping
words = ["apple", "banana", "cherry", "date"]
length_dict = {word: len(word) for word in words}
print(f"Word lengths: {length_dict}")

# Conditional dictionary comprehension
even_squares = {x: x**2 for x in range(10) if x % 2 == 0}
print(f"Even squares: {even_squares}")
```

### Advanced Dictionary Comprehensions
```python
# Transform existing dictionary
original_prices = {"apple": 1.20, "banana": 0.50, "orange": 0.80, "grape": 2.00}

# Apply discount
discounted_prices = {item: price * 0.9 for item, price in original_prices.items()}
print(f"Discounted prices: {discounted_prices}")

# Filter and transform
expensive_items = {
    item: f"${price:.2f}" 
    for item, price in original_prices.items() 
    if price > 1.00
}
print(f"Expensive items: {expensive_items}")

# Invert dictionary (swap keys and values)
inverted_dict = {value: key for key, value in name_age_dict.items()}
print(f"Age-Name mapping: {inverted_dict}")

# Group data
students_data = [
    ("Alice", "Math", 85),
    ("Alice", "Science", 92),
    ("Bob", "Math", 78),
    ("Bob", "Science", 88),
    ("Charlie", "Math", 95),
    ("Charlie", "Science", 89)
]

# Group grades by student
student_grades = {}
for name, subject, grade in students_data:
    if name not in student_grades:
        student_grades[name] = {}
    student_grades[name][subject] = grade

print("Student grades:")
for student, grades in student_grades.items():
    print(f"  {student}: {grades}")

# Calculate averages using dictionary comprehension
student_averages = {
    student: sum(grades.values()) / len(grades.values())
    for student, grades in student_grades.items()
}
print(f"Student averages: {student_averages}")
```

### Set Comprehensions
```python
# Basic set comprehension
# {expression for item in iterable if condition}

# Unique squares
unique_squares = {x**2 for x in range(-5, 6)}
print(f"Unique squares: {unique_squares}")

# Unique word lengths
text = "the quick brown fox jumps over the lazy dog"
unique_lengths = {len(word) for word in text.split()}
print(f"Unique word lengths: {unique_lengths}")

# Extract unique characters
sentence = "hello world"
unique_chars = {char.lower() for char in sentence if char.isalpha()}
print(f"Unique characters: {unique_chars}")

# Find common elements across multiple lists
list1 = [1, 2, 3, 4, 5]
list2 = [4, 5, 6, 7, 8]
list3 = [3, 4, 5, 8, 9]

# Common elements
common_elements = {
    x for x in list1 
    if x in list2 and x in list3
}
print(f"Common elements: {common_elements}")

# Extract domain names from emails
emails = [
    "alice@gmail.com",
    "bob@yahoo.com", 
    "charlie@gmail.com",
    "diana@outlook.com",
    "eve@gmail.com"
]

domains = {email.split('@')[1] for email in emails}
print(f"Email domains: {domains}")

# Filter and deduplicate
numbers = [1, 2, 2, 3, 3, 3, 4, 4, 4, 4, 5]
unique_evens = {x for x in numbers if x % 2 == 0}
print(f"Unique even numbers: {unique_evens}")
```

## Generator Expressions

### Basic Generator Expressions
```python
# Generator expressions are like list comprehensions but create generators
# (expression for item in iterable if condition)

# Memory efficient for large datasets
squares_gen = (x**2 for x in range(1000000))
print(f"Generator object: {squares_gen}")

# Generators are lazy - values computed on demand
print(f"First 5 squares: {[next(squares_gen) for _ in range(5)]}")

# File processing with generator (memory efficient)
def process_large_file_simulation():
    """Simulate processing a large file line by line."""
    
    # Simulate file lines
    lines = [f"Line {i}: Some data here" for i in range(1, 11)]
    
    # Generator expression for processing
    processed_lines = (
        line.upper().replace("SOME", "PROCESSED")
        for line in lines
        if "data" in line.lower()
    )
    
    print("Processing lines on demand:")
    for i, processed_line in enumerate(processed_lines, 1):
        print(f"  {i}: {processed_line}")
        if i >= 3:  # Process only first 3 matching lines
            break

process_large_file_simulation()

# Sum using generator (memory efficient)
def sum_squares_efficiently(n):
    """Calculate sum of squares efficiently using generator."""
    squares_sum = sum(x**2 for x in range(n))
    return squares_sum

result = sum_squares_efficiently(100)
print(f"Sum of squares 1-99: {result}")

# Chain multiple generators
def chain_generators_demo():
    """Demonstrate chaining generators for complex processing."""
    
    # Sample data
    data = range(1, 21)  # Numbers 1-20
    
    # Chain of transformations using generators
    evens = (x for x in data if x % 2 == 0)
    squares = (x**2 for x in evens)
    filtered = (x for x in squares if x > 50)
    
    result = list(filtered)
    print(f"Even numbers squared > 50: {result}")

chain_generators_demo()
```

### Advanced Generator Usage
```python
# Generator for reading configuration
def parse_config_lines():
    """Generator for parsing configuration-like data."""
    
    config_text = """
    # Database configuration
    host=localhost
    port=5432
    database=myapp
    
    # Cache configuration  
    cache_enabled=true
    cache_timeout=300
    
    # Debug settings
    debug=false
    log_level=info
    """
    
    # Generator to parse key-value pairs
    config_pairs = (
        line.strip().split('=', 1)
        for line in config_text.strip().split('\n')
        if line.strip() and not line.strip().startswith('#')
    )
    
    # Convert to dictionary
    config_dict = {key.strip(): value.strip() for key, value in config_pairs}
    
    return config_dict

config = parse_config_lines()
print("Parsed configuration:")
for key, value in config.items():
    print(f"  {key}: {value}")

# Generator pipeline for data processing
def data_processing_pipeline():
    """Demonstrate generator pipeline for data processing."""
    
    # Sample sales data
    sales_data = [
        {"date": "2024-01-01", "product": "laptop", "amount": 1200, "region": "north"},
        {"date": "2024-01-02", "product": "mouse", "amount": 25, "region": "south"},
        {"date": "2024-01-03", "product": "laptop", "amount": 1200, "region": "north"},
        {"date": "2024-01-04", "product": "keyboard", "amount": 75, "region": "east"},
        {"date": "2024-01-05", "product": "laptop", "amount": 1200, "region": "west"},
    ]
    
    # Pipeline: filter -> transform -> aggregate
    
    # Step 1: Filter high-value transactions
    high_value = (
        transaction for transaction in sales_data 
        if transaction["amount"] > 100
    )
    
    # Step 2: Add calculated fields
    enriched = (
        {**transaction, "category": "electronics", "tax": transaction["amount"] * 0.08}
        for transaction in high_value
    )
    
    # Step 3: Group by product
    products_summary = {}
    for transaction in enriched:
        product = transaction["product"]
        if product not in products_summary:
            products_summary[product] = {"count": 0, "total": 0, "tax_total": 0}
        
        products_summary[product]["count"] += 1
        products_summary[product]["total"] += transaction["amount"]
        products_summary[product]["tax_total"] += transaction["tax"]
    
    return products_summary

summary = data_processing_pipeline()
print("\nSales Summary (High-value items):")
for product, data in summary.items():
    print(f"  {product.title()}: {data['count']} units, "
          f"${data['total']:.2f} total, ${data['tax_total']:.2f} tax")
```

## Decorators

### Basic Decorators
```python
# Decorators modify or enhance functions without changing their code
# Basic decorator syntax: @decorator_name

def timer_decorator(func):
    """Decorator to measure function execution time."""
    import time
    import functools
    
    @functools.wraps(func)  # Preserve original function metadata
    def wrapper(*args, **kwargs):
        start_time = time.time()
        result = func(*args, **kwargs)
        end_time = time.time()
        
        execution_time = end_time - start_time
        print(f"{func.__name__} executed in {execution_time:.4f} seconds")
        return result
    
    return wrapper

def logger_decorator(func):
    """Decorator to log function calls."""
    import functools
    
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        print(f"Calling function: {func.__name__}")
        print(f"  Arguments: args={args}, kwargs={kwargs}")
        
        result = func(*args, **kwargs)
        
        print(f"  Result: {result}")
        return result
    
    return wrapper

# Using decorators
@timer_decorator
def fibonacci(n):
    """Calculate nth Fibonacci number."""
    if n <= 1:
        return n
    return fibonacci(n-1) + fibonacci(n-2)

@logger_decorator
def calculate_area(length, width):
    """Calculate rectangle area."""
    return length * width

# Test decorated functions
print("=== Decorator Examples ===")
result1 = fibonacci(10)
print(f"Fibonacci(10) = {result1}\n")

result2 = calculate_area(5, 3)
print(f"\nArea result: {result2}")
```

### Decorators with Parameters
```python
def retry_decorator(max_attempts=3, delay=1):
    """Decorator with parameters for retrying failed operations."""
    import time
    import functools
    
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
                        print(f"Attempt {attempt + 1} failed: {e}")
                        print(f"Retrying in {delay} seconds...")
                        time.sleep(delay)
                    else:
                        print(f"All {max_attempts} attempts failed.")
            
            raise last_exception
        
        return wrapper
    return decorator

def validate_types(*expected_types):
    """Decorator to validate function argument types."""
    import functools
    
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            # Validate positional arguments
            for i, (arg, expected_type) in enumerate(zip(args, expected_types)):
                if not isinstance(arg, expected_type):
                    raise TypeError(
                        f"Argument {i+1} must be {expected_type.__name__}, "
                        f"got {type(arg).__name__}"
                    )
            
            return func(*args, **kwargs)
        
        return wrapper
    return decorator

# Using parameterized decorators
@retry_decorator(max_attempts=3, delay=0.5)
def unreliable_network_call():
    """Simulate an unreliable network call."""
    import random
    
    if random.random() < 0.7:  # 70% chance of failure
        raise ConnectionError("Network timeout")
    
    return "Data retrieved successfully"

@validate_types(int, int)
def add_numbers(a, b):
    """Add two integers."""
    return a + b

# Test parameterized decorators
print("\n=== Parameterized Decorators ===")

try:
    network_result = unreliable_network_call()
    print(f"Network call result: {network_result}")
except Exception as e:
    print(f"Network call failed: {e}")

try:
    sum_result = add_numbers(5, 3)
    print(f"5 + 3 = {sum_result}")
    
    # This will raise TypeError
    sum_result = add_numbers("5", 3)
except TypeError as e:
    print(f"Type validation error: {e}")
```

### Class-Based Decorators and Advanced Usage
```python
class RateLimiter:
    """Class-based decorator for rate limiting."""
    
    def __init__(self, max_calls=5, time_window=60):
        self.max_calls = max_calls
        self.time_window = time_window
        self.calls = []
    
    def __call__(self, func):
        import functools
        import time
        
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            current_time = time.time()
            
            # Remove old calls outside the time window
            self.calls = [
                call_time for call_time in self.calls
                if current_time - call_time < self.time_window
            ]
            
            # Check if rate limit exceeded
            if len(self.calls) >= self.max_calls:
                raise Exception(
                    f"Rate limit exceeded: {self.max_calls} calls per "
                    f"{self.time_window} seconds"
                )
            
            # Record this call
            self.calls.append(current_time)
            
            return func(*args, **kwargs)
        
        return wrapper

def memoize(func):
    """Decorator for memoization (caching function results)."""
    import functools
    
    cache = {}
    
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        # Create cache key from arguments
        key = str(args) + str(sorted(kwargs.items()))
        
        if key in cache:
            print(f"Cache hit for {func.__name__}{args}")
            return cache[key]
        
        print(f"Computing {func.__name__}{args}")
        result = func(*args, **kwargs)
        cache[key] = result
        
        return result
    
    return wrapper

# Multiple decorators (applied bottom to top)
@timer_decorator
@memoize
def expensive_fibonacci(n):
    """Expensive Fibonacci calculation with memoization."""
    if n <= 1:
        return n
    return expensive_fibonacci(n-1) + expensive_fibonacci(n-2)

@RateLimiter(max_calls=3, time_window=10)
def api_call(endpoint):
    """Simulate an API call with rate limiting."""
    return f"Data from {endpoint}"

# Test advanced decorators
print("\n=== Advanced Decorators ===")

# Test memoization
print("Fibonacci with memoization:")
result = expensive_fibonacci(8)
print(f"Result: {result}\n")

# Call again to see cache hits
result = expensive_fibonacci(8)
print(f"Cached result: {result}\n")

# Test rate limiting
print("Rate limiting test:")
for i in range(5):
    try:
        result = api_call(f"/api/data/{i}")
        print(f"  {result}")
    except Exception as e:
        print(f"  Rate limited: {e}")
        break
```

## Context Managers

### Built-in Context Managers
```python
# Context managers ensure proper resource management
# Most common: file handling

print("=== Context Manager Examples ===")

# File handling with context manager
def file_context_example():
    """Demonstrate file handling with context managers."""
    
    # Write to file
    with open("sample.txt", "w") as file:
        file.write("Hello, World!\n")
        file.write("This is a sample file.\n")
        file.write("Context managers ensure proper cleanup.\n")
    # File is automatically closed here
    
    # Read from file
    with open("sample.txt", "r") as file:
        content = file.read()
        print("File content:")
        print(content)
    # File is automatically closed here
    
    # File operations with error handling
    try:
        with open("nonexistent.txt", "r") as file:
            content = file.read()
    except FileNotFoundError:
        print("File not found - but file handle was still properly managed")

file_context_example()

# Cleanup
import os
if os.path.exists("sample.txt"):
    os.remove("sample.txt")
```

### Custom Context Managers
```python
class DatabaseConnection:
    """Custom context manager for database connections."""
    
    def __init__(self, db_name):
        self.db_name = db_name
        self.connection = None
        self.is_connected = False
    
    def __enter__(self):
        """Called when entering the 'with' block."""
        print(f"Connecting to database: {self.db_name}")
        # Simulate database connection
        self.connection = f"Connection to {self.db_name}"
        self.is_connected = True
        return self
    
    def __exit__(self, exc_type, exc_value, traceback):
        """Called when exiting the 'with' block."""
        print("Closing database connection")
        self.connection = None
        self.is_connected = False
        
        # Handle exceptions
        if exc_type:
            print(f"Exception occurred: {exc_type.__name__}: {exc_value}")
            return False  # Don't suppress the exception
        
        return True
    
    def execute_query(self, query):
        """Simulate query execution."""
        if self.is_connected:
            return f"Result of '{query}' from {self.db_name}"
        else:
            raise RuntimeError("Not connected to database")

# Function-based context manager using contextlib
from contextlib import contextmanager
import time

@contextmanager
def timer_context(operation_name):
    """Context manager for timing operations."""
    print(f"Starting operation: {operation_name}")
    start_time = time.time()
    
    try:
        yield start_time  # This is what gets returned to 'as' variable
    finally:
        end_time = time.time()
        duration = end_time - start_time
        print(f"Operation '{operation_name}' completed in {duration:.4f} seconds")

@contextmanager
def temporary_directory():
    """Context manager for temporary directory."""
    import tempfile
    import shutil
    
    temp_dir = tempfile.mkdtemp()
    print(f"Created temporary directory: {temp_dir}")
    
    try:
        yield temp_dir
    finally:
        print(f"Cleaning up temporary directory: {temp_dir}")
        shutil.rmtree(temp_dir)

# Using custom context managers
print("\n=== Custom Context Managers ===")

# Database context manager
try:
    with DatabaseConnection("user_database") as db:
        result = db.execute_query("SELECT * FROM users")
        print(f"Query result: {result}")
except Exception as e:
    print(f"Database error: {e}")

# Timer context manager
with timer_context("Data Processing"):
    # Simulate some work
    time.sleep(0.1)
    data = [x**2 for x in range(1000)]
    result = sum(data)

print(f"Processing result: {result}")

# Temporary directory context manager
with temporary_directory() as temp_dir:
    # Create a file in temporary directory
    temp_file = os.path.join(temp_dir, "temp_data.txt")
    with open(temp_file, "w") as file:
        file.write("Temporary data")
    
    print(f"Created temporary file: {temp_file}")
    print(f"File exists: {os.path.exists(temp_file)}")
# Directory and file are automatically cleaned up here
```

### Multiple Context Managers
```python
from contextlib import ExitStack

def multiple_context_managers():
    """Demonstrate handling multiple context managers."""
    
    # Method 1: Nested context managers
    print("=== Nested Context Managers ===")
    with timer_context("File Operations"):
        with open("file1.txt", "w") as f1:
            with open("file2.txt", "w") as f2:
                f1.write("Content for file 1")
                f2.write("Content for file 2")
                print("Both files written")
    
    # Method 2: Multiple context managers in one statement
    print("\n=== Multiple Context Managers ===")
    with timer_context("Batch File Processing"), \
         open("file1.txt", "r") as f1, \
         open("file2.txt", "r") as f2:
        
        content1 = f1.read()
        content2 = f2.read()
        print(f"File 1: {content1}")
        print(f"File 2: {content2}")
    
    # Method 3: ExitStack for dynamic context managers
    print("\n=== Dynamic Context Managers with ExitStack ===")
    
    filenames = ["file1.txt", "file2.txt"]
    
    with ExitStack() as stack:
        files = [
            stack.enter_context(open(filename, "r"))
            for filename in filenames
        ]
        
        # Add timer context
        stack.enter_context(timer_context("ExitStack Operations"))
        
        # Process all files
        for i, file in enumerate(files):
            content = file.read()
            print(f"File {i+1} content: {content}")
    
    # Cleanup
    for filename in ["file1.txt", "file2.txt"]:
        if os.path.exists(filename):
            os.remove(filename)

multiple_context_managers()
```

## Iterators and Generators

### Understanding Iterators
```python
# Iterators implement the iterator protocol: __iter__ and __next__

class NumberSequence:
    """Custom iterator for number sequences."""
    
    def __init__(self, start, end, step=1):
        self.current = start
        self.end = end
        self.step = step
    
    def __iter__(self):
        return self
    
    def __next__(self):
        if self.current >= self.end:
            raise StopIteration
        
        result = self.current
        self.current += self.step
        return result

class FibonacciIterator:
    """Iterator for Fibonacci sequence."""
    
    def __init__(self, max_count=None):
        self.max_count = max_count
        self.count = 0
        self.a, self.b = 0, 1
    
    def __iter__(self):
        return self
    
    def __next__(self):
        if self.max_count and self.count >= self.max_count:
            raise StopIteration
        
        if self.count == 0:
            self.count += 1
            return self.a
        elif self.count == 1:
            self.count += 1
            return self.b
        else:
            self.count += 1
            next_val = self.a + self.b
            self.a, self.b = self.b, next_val
            return next_val

# Using custom iterators
print("=== Custom Iterators ===")

# Number sequence
print("Number sequence (2 to 10, step 2):")
for num in NumberSequence(2, 10, 2):
    print(f"  {num}")

# Fibonacci sequence
print("\nFibonacci sequence (first 8 numbers):")
for fib in FibonacciIterator(8):
    print(f"  {fib}")

# Manual iteration
print("\nManual iteration:")
fib_iter = FibonacciIterator(5)
iterator = iter(fib_iter)

try:
    while True:
        value = next(iterator)
        print(f"  Next Fibonacci: {value}")
except StopIteration:
    print("  Iterator exhausted")
```

### Generator Functions
```python
# Generators are functions that use 'yield' instead of 'return'

def simple_generator():
    """Simple generator function."""
    print("Starting generator")
    yield 1
    print("Between yields")
    yield 2
    print("Generator ending")
    yield 3

def fibonacci_generator(max_count=None):
    """Generator for Fibonacci sequence."""
    a, b = 0, 1
    count = 0
    
    while max_count is None or count < max_count:
        yield a
        a, b = b, a + b
        count += 1

def file_reader_generator(filename):
    """Generator for reading file lines."""
    try:
        with open(filename, 'r') as file:
            for line_num, line in enumerate(file, 1):
                yield line_num, line.strip()
    except FileNotFoundError:
        print(f"File {filename} not found")

# Using generators
print("\n=== Generator Functions ===")

# Simple generator
print("Simple generator:")
gen = simple_generator()
for value in gen:
    print(f"  Generated: {value}")

# Fibonacci generator
print("\nFibonacci generator (first 10):")
for i, fib in enumerate(fibonacci_generator()):
    if i >= 10:
        break
    print(f"  F({i}): {fib}")

# File reading generator
print("\nFile reading generator:")

# Create sample file
with open("sample_data.txt", "w") as f:
    f.write("Line 1: Hello\n")
    f.write("Line 2: World\n")
    f.write("Line 3: Python\n")

for line_num, content in file_reader_generator("sample_data.txt"):
    print(f"  Line {line_num}: {content}")

# Cleanup
os.remove("sample_data.txt")
```

### Advanced Generator Techniques
```python
def infinite_sequence():
    """Generate infinite sequence."""
    num = 0
    while True:
        yield num
        num += 1

def take(n, generator):
    """Take first n items from generator."""
    for _ in range(n):
        yield next(generator)

def pipeline_example():
    """Demonstrate generator pipeline."""
    
    # Data source
    def numbers():
        for i in range(1, 101):  # 1 to 100
            yield i
    
    # Pipeline stages
    def squares(nums):
        for n in nums:
            yield n * n
    
    def evens_only(nums):
        for n in nums:
            if n % 2 == 0:
                yield n
    
    def greater_than(nums, threshold):
        for n in nums:
            if n > threshold:
                yield n
    
    # Build pipeline
    result = greater_than(
        evens_only(
            squares(numbers())
        ), 
        1000
    )
    
    # Execute pipeline
    results_list = list(take(10, result))
    return results_list

print("\n=== Advanced Generator Techniques ===")

# Infinite sequence with take
print("First 5 numbers from infinite sequence:")
infinite_gen = infinite_sequence()
first_five = list(take(5, infinite_gen))
print(f"  {first_five}")

# Generator pipeline
print("\nGenerator pipeline (even squares > 1000, first 10):")
pipeline_results = pipeline_example()
print(f"  {pipeline_results}")

# Generator expressions in functions
def process_data_efficiently(data):
    """Process data using generator expressions."""
    
    # Chain of generator expressions
    filtered = (x for x in data if x > 0)
    squared = (x**2 for x in filtered)
    formatted = (f"Value: {x}" for x in squared)
    
    return list(formatted)

sample_data = [-2, -1, 0, 1, 2, 3, 4, 5]
processed = process_data_efficiently(sample_data)
print(f"\nProcessed data: {processed[:5]}...")  # Show first 5
```

## Lambda Functions and Functional Programming

### Lambda Function Basics
```python
# Lambda functions: small anonymous functions
# Syntax: lambda arguments: expression

print("=== Lambda Functions ===")

# Basic lambda functions
square = lambda x: x**2
add = lambda x, y: x + y
is_even = lambda x: x % 2 == 0

print(f"Square of 5: {square(5)}")
print(f"Add 3 and 7: {add(3, 7)}")
print(f"Is 8 even? {is_even(8)}")

# Lambda with conditional expression
max_of_two = lambda a, b: a if a > b else b
absolute = lambda x: x if x >= 0 else -x

print(f"Max of 15 and 9: {max_of_two(15, 9)}")
print(f"Absolute value of -7: {absolute(-7)}")

# Lambda functions with built-in functions
numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

# map() with lambda
squares = list(map(lambda x: x**2, numbers))
print(f"Squares: {squares}")

# filter() with lambda
evens = list(filter(lambda x: x % 2 == 0, numbers))
print(f"Even numbers: {evens}")

# sorted() with lambda
students = [("Alice", 85), ("Bob", 92), ("Charlie", 78), ("Diana", 96)]

# Sort by grade
by_grade = sorted(students, key=lambda student: student[1])
print(f"Students by grade: {by_grade}")

# Sort by name
by_name = sorted(students, key=lambda student: student[0])
print(f"Students by name: {by_name}")
```

### Functional Programming Concepts
```python
from functools import reduce, partial
import operator

def functional_programming_examples():
    """Demonstrate functional programming concepts."""
    
    print("\n=== Functional Programming ===")
    
    # reduce() function
    numbers = [1, 2, 3, 4, 5]
    
    # Sum using reduce
    total = reduce(lambda acc, x: acc + x, numbers, 0)
    print(f"Sum using reduce: {total}")
    
    # Product using reduce
    product = reduce(lambda acc, x: acc * x, numbers, 1)
    print(f"Product using reduce: {product}")
    
    # Find maximum using reduce
    maximum = reduce(lambda acc, x: acc if acc > x else x, numbers)
    print(f"Maximum using reduce: {maximum}")
    
    # Using operator module (more efficient)
    total_op = reduce(operator.add, numbers)
    product_op = reduce(operator.mul, numbers)
    print(f"Sum with operator.add: {total_op}")
    print(f"Product with operator.mul: {product_op}")
    
    # Partial function application
    multiply_by_two = partial(operator.mul, 2)
    power_of_two = partial(operator.pow, 2)
    
    print(f"Multiply 5 by 2: {multiply_by_two(5)}")
    print(f"2 to the power of 3: {power_of_two(3)}")
    
    # Chaining operations functionally
    data = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
    
    result = reduce(
        operator.add,
        map(
            lambda x: x**2,
            filter(lambda x: x % 2 == 0, data)
        )
    )
    
    print(f"Sum of squares of even numbers: {result}")

functional_programming_examples()

# Higher-order functions
def create_multiplier(factor):
    """Higher-order function that returns a function."""
    return lambda x: x * factor

def apply_operation(numbers, operation):
    """Apply operation to all numbers."""
    return [operation(num) for num in numbers]

def compose(f, g):
    """Function composition: compose(f, g)(x) = f(g(x))."""
    return lambda x: f(g(x))

print("\n=== Higher-Order Functions ===")

# Create specialized functions
double = create_multiplier(2)
triple = create_multiplier(3)

numbers = [1, 2, 3, 4, 5]
doubled = apply_operation(numbers, double)
tripled = apply_operation(numbers, triple)

print(f"Original: {numbers}")
print(f"Doubled: {doubled}")
print(f"Tripled: {tripled}")

# Function composition
add_one = lambda x: x + 1
square = lambda x: x**2

# Compose functions: square then add one
square_then_add = compose(add_one, square)
add_then_square = compose(square, add_one)

value = 4
print(f"Square {value} then add 1: {square_then_add(value)}")  # (4^2) + 1 = 17
print(f"Add 1 to {value} then square: {add_then_square(value)}")  # (4+1)^2 = 25
```

## Regular Expressions

### Basic Regular Expression Patterns
```python
import re

def regex_basics():
    """Demonstrate basic regular expression patterns."""
    
    print("=== Regular Expression Basics ===")
    
    # Basic pattern matching
    text = "The quick brown fox jumps over the lazy dog"
    
    # Simple search
    match = re.search(r'fox', text)
    if match:
        print(f"Found 'fox' at position: {match.start()}-{match.end()}")
    
    # Case-insensitive search
    match = re.search(r'FOX', text, re.IGNORECASE)
    if match:
        print(f"Found 'FOX' (case-insensitive): {match.group()}")
    
    # Find all matches
    words = re.findall(r'\w+', text)
    print(f"All words: {words}")
    
    # Find words starting with specific letters
    t_words = re.findall(r'\bt\w*', text, re.IGNORECASE)
    print(f"Words starting with 't': {t_words}")
    
    # Pattern substitution
    new_text = re.sub(r'fox', 'cat', text)
    print(f"Replaced 'fox' with 'cat': {new_text}")
    
    # Split text
    sentences = "Hello world. How are you? Fine, thanks!"
    parts = re.split(r'[.?!]', sentences)
    print(f"Split sentences: {[part.strip() for part in parts if part.strip()]}")

regex_basics()

def regex_patterns():
    """Demonstrate various regex patterns."""
    
    print("\n=== Regular Expression Patterns ===")
    
    # Email validation
    def validate_email(email):
        pattern = r'^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$'
        return bool(re.match(pattern, email))
    
    emails = [
        "user@example.com",
        "john.doe+test@company.co.uk", 
        "invalid-email",
        "user@domain",
        "user.name@sub.domain.com"
    ]
    
    print("Email validation:")
    for email in emails:
        is_valid = validate_email(email)
        print(f"  {email}: {'Valid' if is_valid else 'Invalid'}")
    
    # Phone number extraction
    text = "Call me at 123-456-7890 or (555) 123-4567, or text 555.987.6543"
    
    phone_pattern = r'(\(?\d{3}\)?[-.\s]?\d{3}[-.\s]?\d{4})'
    phones = re.findall(phone_pattern, text)
    print(f"\nPhone numbers found: {phones}")
    
    # URL extraction
    web_text = "Visit https://www.python.org or http://github.com for more info"
    
    url_pattern = r'https?://[^\s]+'
    urls = re.findall(url_pattern, web_text)
    print(f"URLs found: {urls}")
    
    # Extract numbers from text
    number_text = "The price is $29.99 and quantity is 5 units"
    
    # All numbers
    all_numbers = re.findall(r'\d+\.?\d*', number_text)
    print(f"Numbers found: {all_numbers}")
    
    # Currency amounts
    currency = re.findall(r'\$(\d+\.?\d*)', number_text)
    print(f"Currency amounts: ${currency}")

regex_patterns()

def advanced_regex():
    """Demonstrate advanced regex features."""
    
    print("\n=== Advanced Regular Expressions ===")
    
    # Named groups
    log_line = "2024-01-15 10:30:45 ERROR Failed to connect to database"
    
    log_pattern = r'(?P<date>\d{4}-\d{2}-\d{2}) (?P<time>\d{2}:\d{2}:\d{2}) (?P<level>\w+) (?P<message>.*)'
    
    match = re.match(log_pattern, log_line)
    if match:
        print("Log parsing with named groups:")
        print(f"  Date: {match.group('date')}")
        print(f"  Time: {match.group('time')}")
        print(f"  Level: {match.group('level')}")
        print(f"  Message: {match.group('message')}")
    
    # Lookahead and lookbehind
    password_text = "password123 myPassword! weak"
    
    # Password with at least one digit (lookahead)
    strong_passwords = re.findall(r'\b\w*(?=\w*\d)\w*\b', password_text)
    print(f"Passwords with digits: {strong_passwords}")
    
    # Text processing with regex
    def clean_text(text):
        """Clean text using regex."""
        # Remove extra whitespace
        text = re.sub(r'\s+', ' ', text)
        
        # Remove special characters except basic punctuation
        text = re.sub(r'[^\w\s,.!?-]', '', text)
        
        # Capitalize sentences
        text = re.sub(r'(^|[.!?]\s+)([a-z])', 
                     lambda m: m.group(1) + m.group(2).upper(), text)
        
        return text.strip()
    
    messy_text = "  this   is    messy!!! text...   with   @#$% characters.    new sentence here.  "
    cleaned = clean_text(messy_text)
    print(f"\nText cleaning:")
    print(f"Original: {repr(messy_text)}")
    print(f"Cleaned: {cleaned}")
    
    # Data extraction from structured text
    data_text = """
    Name: John Doe
    Age: 30
    Email: john@example.com
    Phone: (555) 123-4567
    Address: 123 Main St, City, State 12345
    """
    
    patterns = {
        'name': r'Name:\s*(.+)',
        'age': r'Age:\s*(\d+)',
        'email': r'Email:\s*([^\s]+)',
        'phone': r'Phone:\s*(.+)',
        'address': r'Address:\s*(.+)'
    }
    
    extracted_data = {}
    for field, pattern in patterns.items():
        match = re.search(pattern, data_text)
        if match:
            extracted_data[field] = match.group(1).strip()
    
    print(f"\nExtracted data:")
    for field, value in extracted_data.items():
        print(f"  {field.title()}: {value}")

advanced_regex()
```

## Advanced Function Features

### Function Annotations and Type Hints
```python
from typing import List, Dict, Optional, Union, Callable, Any
from functools import wraps
import inspect

def advanced_function_features():
    """Demonstrate advanced function features."""
    
    print("=== Advanced Function Features ===")
    
    # Function annotations and type hints
    def calculate_statistics(numbers: List[float]) -> Dict[str, float]:
        """Calculate basic statistics for a list of numbers.
        
        Args:
            numbers: List of numeric values
            
        Returns:
            Dictionary containing mean, median, and standard deviation
        """
        if not numbers:
            return {"mean": 0.0, "median": 0.0, "std_dev": 0.0}
        
        sorted_numbers = sorted(numbers)
        n = len(numbers)
        
        # Mean
        mean = sum(numbers) / n
        
        # Median
        if n % 2 == 0:
            median = (sorted_numbers[n//2 - 1] + sorted_numbers[n//2]) / 2
        else:
            median = sorted_numbers[n//2]
        
        # Standard deviation
        variance = sum((x - mean) ** 2 for x in numbers) / n
        std_dev = variance ** 0.5
        
        return {
            "mean": round(mean, 2),
            "median": round(median, 2),
            "std_dev": round(std_dev, 2)
        }
    
    # Function with optional parameters and Union types
    def process_data(
        data: Union[List[int], List[str]], 
        operation: str = "count",
        filter_func: Optional[Callable[[Any], bool]] = None
    ) -> Union[int, List[Any]]:
        """Process data with various operations.
        
        Args:
            data: Input data (list of integers or strings)
            operation: Operation to perform ('count', 'filter', 'transform')
            filter_func: Optional filter function
            
        Returns:
            Processed result based on operation
        """
        if filter_func:
            data = [item for item in data if filter_func(item)]
        
        if operation == "count":
            return len(data)
        elif operation == "filter":
            return data
        elif operation == "transform":
            if isinstance(data[0], str):
                return [item.upper() for item in data]
            else:
                return [item * 2 for item in data]
        
        return data
    
    # Test type-annotated functions
    sample_numbers = [1.5, 2.7, 3.2, 4.8, 5.1, 2.9, 3.7]
    stats = calculate_statistics(sample_numbers)
    print(f"Statistics: {stats}")
    
    # Test processing functions
    string_data = ["hello", "world", "python"]
    result1 = process_data(string_data, "transform")
    print(f"Transformed strings: {result1}")
    
    number_data = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
    result2 = process_data(
        number_data, 
        "filter", 
        filter_func=lambda x: x % 2 == 0
    )
    print(f"Filtered even numbers: {result2}")
    
    # Inspect function signatures
    print(f"\nFunction signature inspection:")
    sig = inspect.signature(calculate_statistics)
    print(f"calculate_statistics signature: {sig}")
    
    for param_name, param in sig.parameters.items():
        print(f"  Parameter '{param_name}': {param.annotation}")
    
    print(f"Return type: {sig.return_annotation}")

advanced_function_features()

# Decorators with type hints
def validate_arguments(func: Callable) -> Callable:
    """Decorator to validate function arguments based on type hints."""
    
    @wraps(func)
    def wrapper(*args, **kwargs):
        sig = inspect.signature(func)
        bound_args = sig.bind(*args, **kwargs)
        bound_args.apply_defaults()
        
        for param_name, value in bound_args.arguments.items():
            param = sig.parameters[param_name]
            
            if param.annotation != inspect.Parameter.empty:
                expected_type = param.annotation
                
                # Handle Union types (simplified)
                if hasattr(expected_type, '__origin__') and expected_type.__origin__ is Union:
                    type_args = expected_type.__args__
                    if not any(isinstance(value, t) for t in type_args if t != type(None)):
                        raise TypeError(f"Argument '{param_name}' must be one of {type_args}, got {type(value)}")
                elif not isinstance(value, expected_type):
                    raise TypeError(f"Argument '{param_name}' must be {expected_type}, got {type(value)}")
        
        return func(*args, **kwargs)
    
    return wrapper

@validate_arguments
def typed_function(name: str, age: int, score: float) -> str:
    """Function with type validation."""
    return f"{name} is {age} years old with score {score:.1f}"

print("\n=== Type Validation ===")

try:
    result = typed_function("Alice", 25, 95.5)
    print(f"Valid call: {result}")
    
    # This will raise TypeError
    result = typed_function("Bob", "25", 88.0)
except TypeError as e:
    print(f"Type validation error: {e}")
```

## Metaclasses and Advanced OOP

### Understanding Metaclasses
```python
# Metaclasses control how classes are created
# "Classes are objects too" - they have a type (their metaclass)

def metaclass_basics():
    """Demonstrate basic metaclass concepts."""
    
    print("=== Metaclass Basics ===")
    
    # Everything in Python has a type
    print(f"Type of 42: {type(42)}")
    print(f"Type of 'hello': {type('hello')}")
    print(f"Type of [1, 2, 3]: {type([1, 2, 3])}")
    
    # Classes have types too
    class MyClass:
        pass
    
    obj = MyClass()
    print(f"Type of MyClass instance: {type(obj)}")
    print(f"Type of MyClass: {type(MyClass)}")
    print(f"Type of type: {type(type)}")
    
    # Create class dynamically using type()
    # type(name, bases, dict) creates a new class
    
    def init_method(self, value):
        self.value = value
    
    def str_method(self):
        return f"DynamicClass(value={self.value})"
    
    DynamicClass = type(
        'DynamicClass',
        (object,),
        {
            '__init__': init_method,
            '__str__': str_method,
            'class_variable': 'I was created dynamically!'
        }
    )
    
    # Use dynamically created class
    dynamic_obj = DynamicClass(42)
    print(f"Dynamic object: {dynamic_obj}")
    print(f"Class variable: {dynamic_obj.class_variable}")

metaclass_basics()

# Custom metaclass
class SingletonMeta(type):
    """Metaclass that creates singleton classes."""
    
    _instances = {}
    
    def __call__(cls, *args, **kwargs):
        if cls not in cls._instances:
            cls._instances[cls] = super().__call__(*args, **kwargs)
        return cls._instances[cls]

class AttributeTrackingMeta(type):
    """Metaclass that tracks attribute access."""
    
    def __new__(mcs, name, bases, attrs):
        # Modify class creation
        attrs['_attribute_access_count'] = {}
        
        # Wrap all methods to track access
        for attr_name, attr_value in list(attrs.items()):
            if callable(attr_value) and not attr_name.startswith('_'):
                attrs[attr_name] = mcs._track_access(attr_name, attr_value)
        
        return super().__new__(mcs, name, bases, attrs)
    
    @staticmethod
    def _track_access(method_name, method):
        def wrapper(self, *args, **kwargs):
            if method_name not in self._attribute_access_count:
                self._attribute_access_count[method_name] = 0
            self._attribute_access_count[method_name] += 1
            return method(self, *args, **kwargs)
        return wrapper

# Using metaclasses
class DatabaseConnection(metaclass=SingletonMeta):
    """Singleton database connection."""
    
    def __init__(self):
        print("Creating database connection...")
        self.connected = True
    
    def query(self, sql):
        return f"Result of: {sql}"

class TrackedClass(metaclass=AttributeTrackingMeta):
    """Class with method access tracking."""
    
    def method_a(self):
        return "Called method_a"
    
    def method_b(self):
        return "Called method_b"
    
    def get_access_stats(self):
        return self._attribute_access_count

print("\n=== Custom Metaclasses ===")

# Test singleton
db1 = DatabaseConnection()
db2 = DatabaseConnection()
print(f"Same instance: {db1 is db2}")

# Test attribute tracking
tracked = TrackedClass()
tracked.method_a()
tracked.method_a()
tracked.method_b()

print(f"Access statistics: {tracked.get_access_stats()}")
```

### Descriptors and Properties
```python
class ValidatedAttribute:
    """Descriptor for validated attributes."""
    
    def __init__(self, name, validator=None, default=None):
        self.name = name
        self.validator = validator
        self.default = default
    
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        return obj.__dict__.get(self.name, self.default)
    
    def __set__(self, obj, value):
        if self.validator and not self.validator(value):
            raise ValueError(f"Invalid value for {self.name}: {value}")
        obj.__dict__[self.name] = value
    
    def __delete__(self, obj):
        if self.name in obj.__dict__:
            del obj.__dict__[self.name]

class Temperature:
    """Class demonstrating descriptors and properties."""
    
    # Descriptor for validated celsius temperature
    celsius = ValidatedAttribute(
        'celsius',
        validator=lambda x: isinstance(x, (int, float)) and x >= -273.15,
        default=0
    )
    
    def __init__(self, celsius=0):
        self.celsius = celsius
    
    @property
    def fahrenheit(self):
        """Get temperature in Fahrenheit."""
        return (self.celsius * 9/5) + 32
    
    @fahrenheit.setter
    def fahrenheit(self, value):
        """Set temperature from Fahrenheit."""
        if not isinstance(value, (int, float)):
            raise TypeError("Temperature must be a number")
        self.celsius = (value - 32) * 5/9
    
    @property
    def kelvin(self):
        """Get temperature in Kelvin."""
        return self.celsius + 273.15
    
    def __str__(self):
        return f"Temperature: {self.celsius:.1f}°C ({self.fahrenheit:.1f}°F, {self.kelvin:.1f}K)"

print("\n=== Descriptors and Properties ===")

# Test temperature class
temp = Temperature(25)
print(temp)

# Set via Fahrenheit
temp.fahrenheit = 100
print(f"After setting to 100°F: {temp}")

# Test validation
try:
    temp.celsius = -300  # Below absolute zero
except ValueError as e:
    print(f"Validation error: {e}")

# Advanced property usage
class Circle:
    """Circle class with computed properties."""
    
    def __init__(self, radius):
        self._radius = radius
    
    @property
    def radius(self):
        return self._radius
    
    @radius.setter
    def radius(self, value):
        if value <= 0:
            raise ValueError("Radius must be positive")
        self._radius = value
    
    @property
    def diameter(self):
        return self._radius * 2
    
    @property
    def area(self):
        import math
        return math.pi * self._radius ** 2
    
    @property
    def circumference(self):
        import math
        return 2 * math.pi * self._radius
    
    def __str__(self):
        return (f"Circle(radius={self.radius}, area={self.area:.2f}, "
                f"circumference={self.circumference:.2f})")

# Test circle
circle = Circle(5)
print(f"\nCircle: {circle}")

circle.radius = 10
print(f"After radius change: {circle}")
```

## Practice Exercises

### Exercise 1: Advanced Data Processing Pipeline
```python
import json
import csv
from datetime import datetime, timedelta
from functools import reduce, wraps
from typing import List, Dict, Any, Optional, Generator
import re

class DataPipeline:
    """Advanced data processing pipeline using multiple advanced features."""
    
    def __init__(self):
        self.processors = []
        self.cache = {}
    
    def add_processor(self, func):
        """Add a processor function to the pipeline."""
        self.processors.append(func)
        return self
    
    def process(self, data):
        """Process data through the pipeline."""
        return reduce(lambda d, processor: processor(d), self.processors, data)
    
    def cached_process(self, cache_key: str):
        """Decorator for caching pipeline results."""
        def decorator(func):
            @wraps(func)
            def wrapper(*args, **kwargs):
                if cache_key in self.cache:
                    print(f"Cache hit for {cache_key}")
                    return self.cache[cache_key]
                
                result = func(*args, **kwargs)
                self.cache[cache_key] = result
                print(f"Cached result for {cache_key}")
                return result
            return wrapper
        return decorator

# Sample data generators
def generate_sales_data() -> Generator[Dict[str, Any], None, None]:
    """Generate sample sales data."""
    import random
    
    products = ["laptop", "mouse", "keyboard", "monitor", "webcam"]
    regions = ["north", "south", "east", "west"]
    
    start_date = datetime(2024, 1, 1)
    
    for i in range(100):
        yield {
            "id": f"SALE_{i+1:04d}",
            "date": (start_date + timedelta(days=random.randint(0, 365))).isoformat(),
            "product": random.choice(products),
            "region": random.choice(regions),
            "amount": round(random.uniform(50, 2000), 2),
            "quantity": random.randint(1, 10),
            "customer_type": random.choice(["regular", "premium", "vip"])
        }

# Advanced processing functions using various Python features
def filter_high_value(threshold: float = 1000):
    """Return a function that filters high-value transactions."""
    return lambda data: [
        item for item in data 
        if item.get("amount", 0) >= threshold
    ]

def enrich_with_metadata():
    """Enrich data with computed metadata."""
    def enricher(data):
        enriched_data = []
        for item in data:
            # Calculate derived fields
            unit_price = item["amount"] / item["quantity"]
            
            # Determine season from date
            date_obj = datetime.fromisoformat(item["date"])
            month = date_obj.month
            if month in [12, 1, 2]:
                season = "winter"
            elif month in [3, 4, 5]:
                season = "spring"
            elif month in [6, 7, 8]:
                season = "summer"
            else:
                season = "fall"
            
            # Add metadata
            enriched_item = {
                **item,
                "unit_price": round(unit_price, 2),
                "season": season,
                "month": date_obj.month,
                "day_of_week": date_obj.strftime("%A"),
                "is_weekend": date_obj.weekday() >= 5,
                "processed_at": datetime.now().isoformat()
            }
            
            enriched_data.append(enriched_item)
        
        return enriched_data
    
    return enricher

def group_by_attribute(attribute: str):
    """Group data by specified attribute."""
    def grouper(data):
        groups = {}
        for item in data:
            key = item.get(attribute, "unknown")
            if key not in groups:
                groups[key] = []
            groups[key].append(item)
        return groups
    
    return grouper

def calculate_aggregates():
    """Calculate aggregates for grouped data."""
    def aggregator(grouped_data):
        results = {}
        
        for group_key, items in grouped_data.items():
            # Use list comprehensions and functional programming
            amounts = [item["amount"] for item in items]
            quantities = [item["quantity"] for item in items]
            
            results[group_key] = {
                "count": len(items),
                "total_amount": sum(amounts),
                "avg_amount": sum(amounts) / len(amounts) if amounts else 0,
                "max_amount": max(amounts) if amounts else 0,
                "min_amount": min(amounts) if amounts else 0,
                "total_quantity": sum(quantities),
                "avg_unit_price": sum(item["unit_price"] for item in items) / len(items) if items else 0
            }
            
            # Round numeric values
            for key, value in results[group_key].items():
                if isinstance(value, float):
                    results[group_key][key] = round(value, 2)
        
        return results
    
    return aggregator

# Text processing with regex
def extract_insights_from_text():
    """Extract insights from text data using regex."""
    def text_processor(data):
        insights = {
            "product_mentions": {},
            "region_patterns": {},
            "customer_segments": {}
        }
        
        # Sample text data (would normally come from customer feedback, etc.)
        sample_texts = [
            "Great laptop performance in northern region",
            "Mouse quality excellent for premium customers", 
            "Keyboard issues reported in southern markets",
            "Monitor displays amazing for VIP clients",
            "Webcam clarity perfect for regular users"
        ]
        
        # Extract product mentions
        product_pattern = r'\b(laptop|mouse|keyboard|monitor|webcam)\b'
        for text in sample_texts:
            matches = re.findall(product_pattern, text, re.IGNORECASE)
            for match in matches:
                product = match.lower()
                insights["product_mentions"][product] = insights["product_mentions"].get(product, 0) + 1
        
        # Extract sentiment indicators (simplified)
        positive_words = ["great", "excellent", "amazing", "perfect"]
        negative_words = ["issues", "problems", "poor", "bad"]
        
        sentiment_scores = {}
        for text in sample_texts:
            words = text.lower().split()
            score = sum(1 for word in words if word in positive_words)
            score -= sum(1 for word in words if word in negative_words)
            
            # Extract product from text
            product_matches = re.findall(product_pattern, text, re.IGNORECASE)
            if product_matches:
                product = product_matches[0].lower()
                sentiment_scores[product] = sentiment_scores.get(product, 0) + score
        
        insights["sentiment_scores"] = sentiment_scores
        
        return {**data, "text_insights": insights}
    
    return text_processor

# Context manager for timing operations
@contextmanager
def timer_context(operation_name):
    """Context manager for timing operations."""
    import time
    print(f"Starting {operation_name}...")
    start_time = time.time()
    try:
        yield
    finally:
        end_time = time.time()
        print(f"{operation_name} completed in {end_time - start_time:.4f} seconds")

def advanced_data_processing_demo():
    """Demonstrate advanced data processing pipeline."""
    
    print("=== Advanced Data Processing Pipeline ===")
    
    with timer_context("Data Generation"):
        # Generate sample data using generator
        raw_data = list(generate_sales_data())
    
    print(f"Generated {len(raw_data)} sales records")
    
    # Create processing pipeline
    pipeline = DataPipeline()
    
    # Add processors to pipeline
    pipeline.add_processor(filter_high_value(500))  # Filter amounts >= $500
    pipeline.add_processor(enrich_with_metadata())   # Add computed fields
    
    with timer_context("Pipeline Processing"):
        # Process data through pipeline
        processed_data = pipeline.process(raw_data)
    
    print(f"After filtering: {len(processed_data)} records")
    
    # Group and aggregate data
    with timer_context("Grouping and Aggregation"):
        # Group by product
        product_pipeline = DataPipeline()
        product_pipeline.add_processor(group_by_attribute("product"))
        product_pipeline.add_processor(calculate_aggregates())
        
        product_results = product_pipeline.process(processed_data)
    
    # Group by region
    with timer_context("Region Analysis"):
        region_pipeline = DataPipeline()
        region_pipeline.add_processor(group_by_attribute("region"))
        region_pipeline.add_processor(calculate_aggregates())
        
        region_results = region_pipeline.process(processed_data)
    
    # Display results using comprehensions and functional programming
    print(f"\n=== Product Analysis ===")
    sorted_products = sorted(
        product_results.items(), 
        key=lambda x: x[1]["total_amount"], 
        reverse=True
    )
    
    for product, stats in sorted_products:
        print(f"{product.title()}:")
        print(f"  Total Sales: ${stats['total_amount']:,.2f}")
        print(f"  Average Sale: ${stats['avg_amount']:,.2f}")
        print(f"  Transaction Count: {stats['count']}")
        print(f"  Total Units: {stats['total_quantity']}")
    
    print(f"\n=== Region Analysis ===")
    for region, stats in region_results.items():
        print(f"{region.title()} Region:")
        print(f"  Revenue: ${stats['total_amount']:,.2f}")
        print(f"  Transactions: {stats['count']}")
        print(f"  Avg Transaction: ${stats['avg_amount']:,.2f}")
    
    # Advanced analytics using lambda functions and functional programming
    print(f"\n=== Advanced Analytics ===")
    
    # Calculate market share using functional programming
    total_revenue = sum(stats["total_amount"] for stats in product_results.values())
    
    market_share = {
        product: round((stats["total_amount"] / total_revenue) * 100, 1)
        for product, stats in product_results.items()
    }
    
    print("Market Share by Product:")
    for product, share in sorted(market_share.items(), key=lambda x: x[1], reverse=True):
        print(f"  {product.title()}: {share}%")
    
    # Seasonal analysis using comprehensions
    seasonal_data = {}
    for item in processed_data:
        season = item["season"]
        if season not in seasonal_data:
            seasonal_data[season] = {"count": 0, "revenue": 0}
        seasonal_data[season]["count"] += 1
        seasonal_data[season]["revenue"] += item["amount"]
    
    print(f"\nSeasonal Analysis:")
    for season in ["spring", "summer", "fall", "winter"]:
        if season in seasonal_data:
            data = seasonal_data[season]
            avg_revenue = data["revenue"] / data["count"]
            print(f"  {season.title()}: {data['count']} transactions, "
                  f"${data['revenue']:,.2f} revenue, ${avg_revenue:.2f} avg")
    
    # Text analysis
    with timer_context("Text Analysis"):
        text_pipeline = DataPipeline()
        text_pipeline.add_processor(extract_insights_from_text())
        
        # Apply to aggregated results
        final_results = text_pipeline.process(product_results)
    
    if "text_insights" in final_results:
        insights = final_results["text_insights"]
        print(f"\n=== Text Analytics ===")
        print("Product Mentions:", insights.get("product_mentions", {}))
        print("Sentiment Scores:", insights.get("sentiment_scores", {}))
    
    # Save results to files
    with timer_context("File Export"):
        # Save to JSON
        with open("sales_analysis.json", "w") as f:
            # Convert results for JSON serialization
            json_results = {
                "product_analysis": product_results,
                "region_analysis": region_results,
                "market_share": market_share,
                "seasonal_analysis": seasonal_data,
                "metadata": {
                    "generated_at": datetime.now().isoformat(),
                    "total_records_processed": len(processed_data),
                    "total_revenue": total_revenue
                }
            }
            json.dump(json_results, f, indent=2, default=str)
        
        # Save to CSV
        with open("top_products.csv", "w", newline="") as f:
            writer = csv.writer(f)
            writer.writerow(["Product", "Total_Revenue", "Transaction_Count", "Avg_Sale", "Market_Share"])
            
            for product, stats in sorted_products:
                writer.writerow([
                    product.title(),
                    stats["total_amount"],
                    stats["count"],
                    stats["avg_amount"],
                    f"{market_share[product]}%"
                ])
    
    print(f"\nResults exported to sales_analysis.json and top_products.csv")

# Run the advanced demo
advanced_data_processing_demo()

# Cleanup
import os
for file in ["sales_analysis.json", "top_products.csv"]:
    if os.path.exists(file):
        os.remove(file)
```

## Chapter Summary

In this chapter, you mastered **Advanced Python Topics** - powerful features that make Python elegant and efficient:

### **Key Advanced Features:**

#### **Comprehensions:**
- **List**: `[expr for item in iterable if condition]`
- **Dict**: `{key_expr: value_expr for item in iterable if condition}`
- **Set**: `{expr for item in iterable if condition}`
- **Generator**: `(expr for item in iterable if condition)`

#### **Decorators:**
- **Function enhancement** without modifying original code
- **Parameterized decorators** for flexible behavior
- **Class-based decorators** for stateful decoration
- **Multiple decorators** applied in sequence

#### **Generators and Iterators:**
- **Memory-efficient** data processing
- **Lazy evaluation** for large datasets
- **Custom iterator protocol** implementation
- **Generator pipelines** for data transformation

#### **Functional Programming:**
- **Lambda functions** for short, anonymous operations
- **map(), filter(), reduce()** for data transformation
- **Higher-order functions** and composition
- **Partial functions** for specialized behavior

### **Advanced Concepts:**

#### **Context Managers:**
- **Resource management** with `with` statements
- **Custom context managers** using `__enter__` and `__exit__`
- **contextlib.contextmanager** decorator
- **Multiple context managers** and ExitStack

#### **Regular Expressions:**
- **Pattern matching** and text processing
- **Named groups** and advanced features
- **Data extraction** from unstructured text
- **Text cleaning** and validation

#### **Metaclasses and Advanced OOP:**
- **Class creation control** with metaclasses
- **Descriptors** for attribute access control
- **Properties** for computed attributes
- **Type annotations** and validation

### **Real-World Applications:**

✅ **Use Cases:**
- **Data Processing**: ETL pipelines with generators
- **Web Development**: Decorators for authentication/caching
- **Configuration**: Context managers for resource handling
- **Text Processing**: Regular expressions for parsing
- **API Development**: Type hints for better documentation

### **Performance Benefits:**
- **Memory Efficiency**: Generators vs lists for large data
- **Code Reusability**: Decorators for cross-cutting concerns
- **Readability**: Comprehensions vs traditional loops
- **Maintainability**: Type hints for better code documentation

### **Best Practices:**

1. **Comprehensions vs Loops:**
   - Use comprehensions for simple transformations
   - Use traditional loops for complex logic

2. **Generator Usage:**
   - For large datasets or infinite sequences
   - When you don't need all results at once

3. **Decorator Guidelines:**
   - Keep decorators focused and single-purpose
   - Use `functools.wraps` to preserve metadata

4. **Type Hints:**
   - Use for public APIs and complex functions
   - Helps with IDE support and documentation

### **Advanced Python Mastery:**
By mastering these advanced topics, you can:
- Write more **elegant and efficient** code
- Build **scalable data processing** pipelines  
- Create **reusable and maintainable** applications
- Leverage Python's **full power** for complex problems

---

**Congratulations! You've completed the comprehensive Python tutorial. You now have the skills to tackle real-world programming challenges with confidence and expertise!**
