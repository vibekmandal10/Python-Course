# Chapter 4: Data Structures

## Table of Contents
1. [Introduction to Data Structures](#introduction-to-data-structures)
2. [Lists](#lists)
3. [Tuples](#tuples)
4. [Dictionaries](#dictionaries)
5. [Sets](#sets)
6. [Choosing the Right Data Structure](#choosing-the-right-data-structure)
7. [Advanced Operations](#advanced-operations)
8. [Practice Exercises](#practice-exercises)

## Introduction to Data Structures

Data structures are containers that organize and store data efficiently. Python provides four main built-in data structures:

- **Lists**: Ordered, mutable collections
- **Tuples**: Ordered, immutable collections  
- **Dictionaries**: Unordered, mutable key-value pairs
- **Sets**: Unordered, mutable collections of unique elements

### Comparison Overview

```python
# Creating different data structures
my_list = [1, 2, 3, 2]          # Ordered, allows duplicates, mutable
my_tuple = (1, 2, 3, 2)         # Ordered, allows duplicates, immutable  
my_dict = {"a": 1, "b": 2}      # Key-value pairs, mutable
my_set = {1, 2, 3}              # Unique elements only, mutable

print(f"List: {my_list}")       # [1, 2, 3, 2]
print(f"Tuple: {my_tuple}")     # (1, 2, 3, 2)
print(f"Dictionary: {my_dict}") # {'a': 1, 'b': 2}
print(f"Set: {my_set}")         # {1, 2, 3}
```

## Lists

Lists are the most versatile data structure in Python. They are ordered, mutable, and can contain elements of different data types.

### Creating Lists

```python
# Empty list
empty_list = []
empty_list2 = list()

# List with initial values
numbers = [1, 2, 3, 4, 5]
fruits = ["apple", "banana", "orange"]
mixed = [1, "hello", 3.14, True]

# List from other iterables
string_list = list("hello")        # ['h', 'e', 'l', 'l', 'o']
range_list = list(range(1, 6))     # [1, 2, 3, 4, 5]
tuple_to_list = list((1, 2, 3))    # [1, 2, 3]

print(f"Numbers: {numbers}")
print(f"Fruits: {fruits}")
print(f"Mixed: {mixed}")
print(f"From string: {string_list}")
```

### List Indexing and Slicing

```python
fruits = ["apple", "banana", "orange", "grape", "kiwi"]

# Positive indexing (0-based)
print(f"First fruit: {fruits[0]}")      # apple
print(f"Third fruit: {fruits[2]}")      # orange

# Negative indexing
print(f"Last fruit: {fruits[-1]}")      # kiwi
print(f"Second last: {fruits[-2]}")     # grape

# Slicing [start:end:step]
print(f"First three: {fruits[0:3]}")    # ['apple', 'banana', 'orange']
print(f"From index 2: {fruits[2:]}")    # ['orange', 'grape', 'kiwi']
print(f"Up to index 3: {fruits[:3]}")   # ['apple', 'banana', 'orange']
print(f"Every second: {fruits[::2]}")   # ['apple', 'orange', 'kiwi']
print(f"Reverse: {fruits[::-1]}")       # ['kiwi', 'grape', 'orange', 'banana', 'apple']

# Modifying elements
fruits[1] = "blueberry"
print(f"After modification: {fruits}")

# Modifying slices
fruits[2:4] = ["mango", "peach"]
print(f"After slice modification: {fruits}")
```

### List Methods

```python
# Starting with a list
numbers = [1, 2, 3]
print(f"Original: {numbers}")

# Adding elements
numbers.append(4)                    # Add single element at end
print(f"After append(4): {numbers}")

numbers.extend([5, 6])               # Add multiple elements
print(f"After extend([5, 6]): {numbers}")

numbers.insert(0, 0)                 # Insert at specific position
print(f"After insert(0, 0): {numbers}")

# Removing elements
numbers.remove(3)                    # Remove first occurrence of value
print(f"After remove(3): {numbers}")

popped = numbers.pop()               # Remove and return last element
print(f"Popped: {popped}, List: {numbers}")

popped_index = numbers.pop(1)        # Remove and return element at index
print(f"Popped at index 1: {popped_index}, List: {numbers}")

del numbers[1]                       # Delete element at index
print(f"After del numbers[1]: {numbers}")

# Finding elements
fruits = ["apple", "banana", "apple", "orange"]

print(f"Index of 'banana': {fruits.index('banana')}")
print(f"Count of 'apple': {fruits.count('apple')}")
print(f"'orange' in fruits: {'orange' in fruits}")

# Sorting and reversing
numbers = [3, 1, 4, 1, 5, 9, 2]
print(f"Original: {numbers}")

numbers.sort()                       # Sort in place (ascending)
print(f"After sort(): {numbers}")

numbers.sort(reverse=True)           # Sort in place (descending)
print(f"After sort(reverse=True): {numbers}")

numbers.reverse()                    # Reverse in place
print(f"After reverse(): {numbers}")

# Non-modifying alternatives
original = [3, 1, 4, 1, 5, 9, 2]
sorted_asc = sorted(original)        # Returns new sorted list
sorted_desc = sorted(original, reverse=True)

print(f"Original: {original}")
print(f"Sorted ascending: {sorted_asc}")
print(f"Sorted descending: {sorted_desc}")

# Clear and copy
numbers_copy = numbers.copy()        # Shallow copy
print(f"Copy: {numbers_copy}")

numbers.clear()                      # Remove all elements
print(f"After clear(): {numbers}")
print(f"Copy still exists: {numbers_copy}")
```

### List Comprehensions

```python
# Basic list comprehension
squares = [x**2 for x in range(1, 6)]
print(f"Squares: {squares}")         # [1, 4, 9, 16, 25]

# With condition
even_squares = [x**2 for x in range(1, 11) if x % 2 == 0]
print(f"Even squares: {even_squares}")  # [4, 16, 36, 64, 100]

# String manipulation
words = ["hello", "world", "python"]
uppercase = [word.upper() for word in words]
print(f"Uppercase: {uppercase}")     # ['HELLO', 'WORLD', 'PYTHON']

# Filtering with condition
numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
filtered = [x for x in numbers if x > 5]
print(f"Greater than 5: {filtered}")  # [6, 7, 8, 9, 10]

# Nested list comprehension
matrix = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
flattened = [num for row in matrix for num in row]
print(f"Flattened: {flattened}")    # [1, 2, 3, 4, 5, 6, 7, 8, 9]

# Complex example: Processing student data
students = [
    {"name": "Alice", "grades": [85, 90, 78]},
    {"name": "Bob", "grades": [92, 88, 95]},
    {"name": "Charlie", "grades": [76, 82, 88]}
]

averages = [
    {
        "name": student["name"], 
        "average": sum(student["grades"]) / len(student["grades"])
    }
    for student in students
]

for student in averages:
    print(f"{student['name']}: {student['average']:.2f}")
```

### Advanced List Operations

```python
# List concatenation and repetition
list1 = [1, 2, 3]
list2 = [4, 5, 6]

combined = list1 + list2             # Concatenation
print(f"Combined: {combined}")       # [1, 2, 3, 4, 5, 6]

repeated = list1 * 3                 # Repetition
print(f"Repeated: {repeated}")       # [1, 2, 3, 1, 2, 3, 1, 2, 3]

# Comparing lists
list_a = [1, 2, 3]
list_b = [1, 2, 3]
list_c = [3, 2, 1]

print(f"list_a == list_b: {list_a == list_b}")  # True
print(f"list_a == list_c: {list_a == list_c}")  # False

# Nested lists (2D lists)
matrix = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
]

print(f"Matrix: {matrix}")
print(f"Element at [1][2]: {matrix[1][2]}")  # 6

# Modifying nested lists
matrix[0][1] = 20
print(f"After modification: {matrix}")

# Iterating through nested lists
print("Matrix elements:")
for i, row in enumerate(matrix):
    for j, element in enumerate(row):
        print(f"matrix[{i}][{j}] = {element}")
```

## Tuples

Tuples are ordered collections like lists, but they are immutable (cannot be changed after creation).

### Creating Tuples

```python
# Empty tuple
empty_tuple = ()
empty_tuple2 = tuple()

# Tuple with values
coordinates = (10, 20)
rgb_color = (255, 128, 0)
mixed_tuple = (1, "hello", 3.14, True)

# Single element tuple (note the comma!)
single_element = (42,)              # Comma is required
not_a_tuple = (42)                  # This is just parentheses around an integer

print(f"Coordinates: {coordinates}")
print(f"RGB Color: {rgb_color}")
print(f"Single element: {single_element}")
print(f"Type check: {type(single_element)} vs {type(not_a_tuple)}")

# Tuple from other iterables
list_to_tuple = tuple([1, 2, 3, 4])
string_to_tuple = tuple("hello")
range_to_tuple = tuple(range(5))

print(f"From list: {list_to_tuple}")
print(f"From string: {string_to_tuple}")
print(f"From range: {range_to_tuple}")
```

### Tuple Operations

```python
# Indexing and slicing (same as lists)
fruits = ("apple", "banana", "orange", "grape")

print(f"First fruit: {fruits[0]}")       # apple
print(f"Last fruit: {fruits[-1]}")       # grape
print(f"First two: {fruits[:2]}")        # ('apple', 'banana')
print(f"Reversed: {fruits[::-1]}")       # ('grape', 'orange', 'banana', 'apple')

# Tuple methods (limited compared to lists)
numbers = (1, 2, 3, 2, 4, 2, 5)

print(f"Count of 2: {numbers.count(2)}")     # 3
print(f"Index of 3: {numbers.index(3)}")     # 2

# Membership testing
print(f"4 in numbers: {4 in numbers}")       # True
print(f"10 in numbers: {10 in numbers}")     # False

# Tuple concatenation and repetition
tuple1 = (1, 2, 3)
tuple2 = (4, 5, 6)

combined = tuple1 + tuple2                    # (1, 2, 3, 4, 5, 6)
repeated = tuple1 * 2                         # (1, 2, 3, 1, 2, 3)

print(f"Combined: {combined}")
print(f"Repeated: {repeated}")

# Tuple unpacking
point = (10, 20)
x, y = point                                  # Unpacking
print(f"x: {x}, y: {y}")

# Multiple assignment using tuples
a, b, c = 1, 2, 3                           # Equivalent to (1, 2, 3)
print(f"a: {a}, b: {b}, c: {c}")

# Swapping variables using tuple unpacking
a, b = b, a
print(f"After swap - a: {a}, b: {b}")
```

### Named Tuples

```python
from collections import namedtuple

# Creating a named tuple class
Point = namedtuple('Point', ['x', 'y'])
Student = namedtuple('Student', ['name', 'age', 'grade'])

# Creating instances
p1 = Point(10, 20)
p2 = Point(x=30, y=40)

student1 = Student("Alice", 20, "A")
student2 = Student(name="Bob", age=21, grade="B")

# Accessing fields
print(f"Point 1: x={p1.x}, y={p1.y}")
print(f"Student 1: {student1.name}, Age: {student1.age}, Grade: {student1.grade}")

# Named tuples are still tuples
print(f"Point 1 as tuple: {tuple(p1)}")
print(f"First element: {p1[0]}")

# Named tuple methods
print(f"Point fields: {p1._fields}")
print(f"Point as dict: {p1._asdict()}")

# Creating new instances with some fields changed
p3 = p1._replace(x=50)
print(f"Modified point: {p3}")

# Practical example: RGB Color
Color = namedtuple('Color', ['red', 'green', 'blue'])

red = Color(255, 0, 0)
green = Color(0, 255, 0)
blue = Color(0, 0, 255)
purple = Color(128, 0, 128)

colors = [red, green, blue, purple]

print("Color palette:")
for color in colors:
    print(f"RGB({color.red}, {color.green}, {color.blue})")
```

### When to Use Tuples

```python
# 1. Coordinates and fixed-size data
coordinates = [(0, 0), (10, 5), (20, 10)]
for x, y in coordinates:
    print(f"Point at ({x}, {y})")

# 2. Function returns (multiple values)
def get_name_age():
    return "Alice", 25

name, age = get_name_age()
print(f"Name: {name}, Age: {age}")

# 3. Dictionary keys (tuples are hashable, lists are not)
locations = {
    (0, 0): "Origin",
    (10, 20): "Point A",
    (30, 40): "Point B"
}

print(f"Location at (10, 20): {locations[(10, 20)]}")

# 4. Configuration settings (immutable)
DATABASE_CONFIG = ("localhost", 5432, "mydb", "user", "password")
HOST, PORT, DATABASE, USER, PASSWORD = DATABASE_CONFIG

print(f"Connecting to {HOST}:{PORT}/{DATABASE}")

# 5. Temporary grouping
def process_student_data():
    # Grouping related data temporarily
    students_data = [
        ("Alice", 85, "Computer Science"),
        ("Bob", 92, "Mathematics"),
        ("Charlie", 78, "Physics")
    ]
    
    for name, grade, major in students_data:
        print(f"{name} ({major}): {grade}")

process_student_data()
```

## Dictionaries

Dictionaries store data in key-value pairs. They are unordered (Python 3.7+ maintains insertion order), mutable, and keys must be unique and hashable.

### Creating Dictionaries

```python
# Empty dictionary
empty_dict = {}
empty_dict2 = dict()

# Dictionary with initial values
student = {
    "name": "Alice",
    "age": 20,
    "grade": "A",
    "subjects": ["Math", "Physics", "Chemistry"]
}

# Using dict() constructor
student2 = dict(name="Bob", age=21, grade="B")

# From list of tuples
pairs = [("apple", 5), ("banana", 3), ("orange", 8)]
fruit_counts = dict(pairs)

print(f"Student: {student}")
print(f"Student2: {student2}")
print(f"Fruit counts: {fruit_counts}")

# Dictionary comprehension
squares = {x: x**2 for x in range(1, 6)}
print(f"Squares: {squares}")

# Filtering with comprehension
numbers = {"a": 1, "b": 2, "c": 3, "d": 4, "e": 5}
filtered = {k: v for k, v in numbers.items() if v > 2}
print(f"Filtered: {filtered}")
```

### Dictionary Operations

```python
# Accessing values
student = {"name": "Alice", "age": 20, "grade": "A"}

print(f"Name: {student['name']}")           # Direct access
print(f"Age: {student.get('age')}")         # Using get() method

# Safe access with default
print(f"GPA: {student.get('gpa', 'Not available')}")

# Adding and modifying
student["gpa"] = 3.8                        # Add new key-value pair
student["age"] = 21                         # Modify existing value

print(f"Updated student: {student}")

# Multiple updates
student.update({"major": "Computer Science", "year": 3})
student.update(name="Alice Smith")          # Update existing

print(f"After updates: {student}")

# Removing elements
removed_grade = student.pop("grade")        # Remove and return value
print(f"Removed grade: {removed_grade}")

removed_item = student.popitem()            # Remove and return last item
print(f"Removed item: {removed_item}")

del student["year"]                         # Delete specific key
print(f"After deletions: {student}")
```

### Dictionary Methods

```python
# Sample dictionary
inventory = {
    "apples": 50,
    "bananas": 30,
    "oranges": 25,
    "grapes": 15
}

# Getting keys, values, and items
print(f"Keys: {list(inventory.keys())}")
print(f"Values: {list(inventory.values())}")
print(f"Items: {list(inventory.items())}")

# Iterating through dictionary
print("\nInventory details:")
for item in inventory:                      # Iterates over keys
    print(f"{item}: {inventory[item]}")

print("\nUsing items():")
for item, quantity in inventory.items():
    print(f"{item}: {quantity}")

# Dictionary methods
backup = inventory.copy()                   # Shallow copy
print(f"Backup: {backup}")

# Clear all items
test_dict = {"a": 1, "b": 2}
test_dict.clear()
print(f"After clear: {test_dict}")

# setdefault - get value or set default if key doesn't exist
inventory.setdefault("pears", 0)           # Add pears with default value
existing = inventory.setdefault("apples", 100)  # Won't change existing

print(f"After setdefault: {inventory}")
print(f"Existing apples value: {existing}")

# fromkeys - create dictionary with same value for multiple keys
default_scores = dict.fromkeys(["math", "english", "science"], 0)
print(f"Default scores: {default_scores}")
```

### Nested Dictionaries

```python
# Complex nested structure
school = {
    "students": {
        "S001": {
            "name": "Alice Johnson",
            "age": 20,
            "grades": {
                "math": 95,
                "english": 87,
                "science": 92
            },
            "attendance": 0.95
        },
        "S002": {
            "name": "Bob Smith",
            "age": 19,
            "grades": {
                "math": 88,
                "english": 91,
                "science": 85
            },
            "attendance": 0.88
        }
    },
    "teachers": {
        "T001": {
            "name": "Dr. Wilson",
            "subject": "Mathematics",
            "experience": 15
        },
        "T002": {
            "name": "Ms. Davis",
            "subject": "English",
            "experience": 8
        }
    }
}

# Accessing nested data
alice_math = school["students"]["S001"]["grades"]["math"]
print(f"Alice's math grade: {alice_math}")

# Modifying nested data
school["students"]["S001"]["grades"]["physics"] = 89
school["students"]["S001"]["age"] = 21

# Safe nested access
def get_nested(dictionary, keys, default=None):
    """Safely access nested dictionary values."""
    for key in keys:
        if isinstance(dictionary, dict) and key in dictionary:
            dictionary = dictionary[key]
        else:
            return default
    return dictionary

# Usage examples
physics_grade = get_nested(school, ["students", "S001", "grades", "physics"])
missing_grade = get_nested(school, ["students", "S001", "grades", "history"], "N/A")

print(f"Physics grade: {physics_grade}")
print(f"History grade: {missing_grade}")

# Iterating through nested structure
print("\nStudent Report:")
for student_id, student_data in school["students"].items():
    name = student_data["name"]
    grades = student_data["grades"]
    average = sum(grades.values()) / len(grades)
    
    print(f"\n{name} ({student_id}):")
    for subject, grade in grades.items():
        print(f"  {subject.capitalize()}: {grade}")
    print(f"  Average: {average:.2f}")
    print(f"  Attendance: {student_data['attendance']*100:.1f}%")
```

### Dictionary Advanced Techniques

```python
# Merging dictionaries (Python 3.5+)
dict1 = {"a": 1, "b": 2}
dict2 = {"c": 3, "d": 4}
dict3 = {"b": 20, "e": 5}  # Note: 'b' will override

# Method 1: Using ** operator
merged = {**dict1, **dict2, **dict3}
print(f"Merged: {merged}")

# Method 2: Using update()
combined = dict1.copy()
combined.update(dict2)
combined.update(dict3)
print(f"Combined: {combined}")

# Method 3: Using | operator (Python 3.9+)
# modern_merged = dict1 | dict2 | dict3

# Counting with dictionaries
text = "hello world"
char_count = {}

for char in text:
    if char in char_count:
        char_count[char] += 1
    else:
        char_count[char] = 1

print(f"Character count: {char_count}")

# Better way using get()
text = "hello world"
char_count = {}

for char in text:
    char_count[char] = char_count.get(char, 0) + 1

print(f"Character count (method 2): {char_count}")

# Using collections.Counter (even better)
from collections import Counter

char_count = Counter("hello world")
print(f"Character count (Counter): {dict(char_count)}")

# Most common characters
print(f"Most common: {char_count.most_common(3)}")

# Grouping data
students = [
    {"name": "Alice", "grade": "A", "class": "10A"},
    {"name": "Bob", "grade": "B", "class": "10A"},
    {"name": "Charlie", "grade": "A", "class": "10B"},
    {"name": "Diana", "grade": "B", "class": "10B"},
    {"name": "Eve", "grade": "A", "class": "10A"}
]

# Group by class
by_class = {}
for student in students:
    class_name = student["class"]
    if class_name not in by_class:
        by_class[class_name] = []
    by_class[class_name].append(student)

print("Students by class:")
for class_name, student_list in by_class.items():
    print(f"{class_name}: {[s['name'] for s in student_list]}")

# Group by grade
from collections import defaultdict

by_grade = defaultdict(list)
for student in students:
    by_grade[student["grade"]].append(student["name"])

print(f"Students by grade: {dict(by_grade)}")
```

## Sets

Sets are unordered collections of unique elements. They are mutable but can only contain hashable (immutable) elements.

### Creating Sets

```python
# Empty set
empty_set = set()                    # Note: {} creates empty dict, not set!

# Set with initial values
numbers = {1, 2, 3, 4, 5}
fruits = {"apple", "banana", "orange"}
mixed = {1, "hello", 3.14}          # Mixed types allowed

# Set from other iterables
list_to_set = set([1, 2, 3, 2, 1])  # Duplicates removed: {1, 2, 3}
string_to_set = set("hello")         # {'h', 'e', 'l', 'o'} - duplicates removed
tuple_to_set = set((1, 2, 3))       # {1, 2, 3}

print(f"Numbers: {numbers}")
print(f"From list: {list_to_set}")
print(f"From string: {string_to_set}")

# Set comprehension
squares = {x**2 for x in range(1, 6)}
print(f"Squares: {squares}")

even_squares = {x**2 for x in range(1, 11) if x % 2 == 0}
print(f"Even squares: {even_squares}")
```

### Set Operations

```python
# Basic operations
fruits = {"apple", "banana", "orange"}

# Adding elements
fruits.add("grape")
print(f"After add: {fruits}")

fruits.update(["kiwi", "mango"])     # Add multiple elements
print(f"After update: {fruits}")

# Removing elements
fruits.remove("banana")              # Raises error if not found
print(f"After remove: {fruits}")

fruits.discard("pineapple")          # No error if not found
print(f"After discard: {fruits}")

popped = fruits.pop()                # Remove and return arbitrary element
print(f"Popped: {popped}, Remaining: {fruits}")

# Membership testing
print(f"'apple' in fruits: {'apple' in fruits}")
print(f"'banana' in fruits: {'banana' in fruits}")

# Set size and clearing
print(f"Set size: {len(fruits)}")
backup = fruits.copy()
fruits.clear()
print(f"After clear: {fruits}")
print(f"Backup: {backup}")
```

### Set Mathematical Operations

```python
# Sample sets
set_a = {1, 2, 3, 4, 5}
set_b = {4, 5, 6, 7, 8}
set_c = {1, 2, 3}

print(f"Set A: {set_a}")
print(f"Set B: {set_b}")
print(f"Set C: {set_c}")

# Union (elements in either set)
union1 = set_a | set_b               # Using operator
union2 = set_a.union(set_b)          # Using method
print(f"A ∪ B: {union1}")

# Intersection (elements in both sets)
intersection1 = set_a & set_b        # Using operator
intersection2 = set_a.intersection(set_b)  # Using method
print(f"A ∩ B: {intersection1}")

# Difference (elements in first set but not second)
difference1 = set_a - set_b          # Using operator
difference2 = set_a.difference(set_b)     # Using method
print(f"A - B: {difference1}")
print(f"B - A: {set_b - set_a}")

# Symmetric difference (elements in either set but not both)
sym_diff1 = set_a ^ set_b            # Using operator
sym_diff2 = set_a.symmetric_difference(set_b)  # Using method
print(f"A △ B: {sym_diff1}")

# Subset and superset relationships
print(f"C is subset of A: {set_c.issubset(set_a)}")
print(f"A is superset of C: {set_a.issuperset(set_c)}")
print(f"A and B are disjoint: {set_a.isdisjoint(set_b)}")

# Modifying set operations (update in place)
test_set = {1, 2, 3}
test_set |= {4, 5}                   # Union update
print(f"After |=: {test_set}")

test_set &= {2, 3, 4, 5, 6}         # Intersection update
print(f"After &=: {test_set}")

test_set -= {5}                      # Difference update
print(f"After -=: {test_set}")
```

### Practical Set Examples

```python
# Remove duplicates from list
numbers = [1, 2, 3, 2, 4, 1, 5, 3]
unique_numbers = list(set(numbers))
print(f"Original: {numbers}")
print(f"Unique: {unique_numbers}")

# Find common elements
student1_subjects = {"math", "physics", "chemistry", "english"}
student2_subjects = {"math", "biology", "chemistry", "history"}
student3_subjects = {"math", "physics", "computer_science"}

common_all = student1_subjects & student2_subjects & student3_subjects
common_12 = student1_subjects & student2_subjects

print(f"Common to all students: {common_all}")
print(f"Common to student 1 and 2: {common_12}")

# Unique to each student
unique_1 = student1_subjects - student2_subjects - student3_subjects
unique_2 = student2_subjects - student1_subjects - student3_subjects

print(f"Unique to student 1: {unique_1}")
print(f"Unique to student 2: {unique_2}")

# Validate input data
def validate_email_domains(emails):
    """Check for allowed email domains."""
    allowed_domains = {"gmail.com", "yahoo.com", "outlook.com", "university.edu"}
    
    valid_emails = set()
    invalid_emails = set()
    
    for email in emails:
        if "@" in email:
            domain = email.split("@")[1]
            if domain in allowed_domains:
                valid_emails.add(email)
            else:
                invalid_emails.add(email)
        else:
            invalid_emails.add(email)
    
    return valid_emails, invalid_emails

# Test email validation
email_list = [
    "alice@gmail.com",
    "bob@yahoo.com", 
    "charlie@hotmail.com",  # Invalid domain
    "diana@university.edu",
    "eve@gmail.com",
    "invalid-email"         # Invalid format
]

valid, invalid = validate_email_domains(email_list)
print(f"Valid emails: {valid}")
print(f"Invalid emails: {invalid}")

# Set operations for data analysis
# Survey responses
likes_pizza = {"Alice", "Bob", "Charlie", "Diana", "Eve"}
likes_pasta = {"Bob", "Charlie", "Frank", "Grace"}
likes_salad = {"Alice", "Diana", "Frank", "Grace", "Henry"}

# Analysis
total_respondents = likes_pizza | likes_pasta | likes_salad
likes_all_three = likes_pizza & likes_pasta & likes_salad
likes_only_pizza = likes_pizza - likes_pasta - likes_salad
vegetarian_foods = likes_pasta | likes_salad

print(f"Total respondents: {len(total_respondents)}")
print(f"Likes all three: {likes_all_three}")
print(f"Likes only pizza: {likes_only_pizza}")
print(f"Likes vegetarian options: {len(vegetarian_foods)}")
```

## Choosing the Right Data Structure

```python
# Decision guide with examples

def data_structure_guide():
    """Guide for choosing the right data structure."""
    
    print("CHOOSING THE RIGHT DATA STRUCTURE")
    print("=" * 50)
    
    # Use LIST when:
    print("\n1. Use LIST when:")
    print("   - Order matters")
    print("   - Need to modify elements")
    print("   - Allow duplicate values")
    print("   - Need indexing/slicing")
    
    # Shopping cart example
    shopping_cart = []
    shopping_cart.append("laptop")
    shopping_cart.append("mouse")
    shopping_cart.insert(0, "keyboard")  # Order matters
    print(f"   Example - Shopping cart: {shopping_cart}")
    
    # Use TUPLE when:
    print("\n2. Use TUPLE when:")
    print("   - Order matters")
    print("   - Data should not change")
    print("   - Need hashable type (for dict keys)")
    print("   - Returning multiple values")
    
    # Coordinates example
    def get_location():
        return (40.7128, -74.0060)  # NYC coordinates
    
    lat, lon = get_location()
    locations = {(0, 0): "Origin", (lat, lon): "New York City"}
    print(f"   Example - Coordinates: {lat}, {lon}")
    
    # Use DICTIONARY when:
    print("\n3. Use DICTIONARY when:")
    print("   - Need key-value mapping")
    print("   - Fast lookups by key")
    print("   - Keys are unique")
    print("   - Need to associate data")
    
    # Student records example
    student_grades = {
        "Alice": 95,
        "Bob": 87,
        "Charlie": 92
    }
    print(f"   Example - Student grades: {student_grades}")
    
    # Use SET when:
    print("\n4. Use SET when:")
    print("   - Need unique elements only")
    print("   - Fast membership testing")
    print("   - Mathematical set operations")
    print("   - Remove duplicates")
    
    # Tags example
    article_tags = {"python", "programming", "tutorial", "python"}  # Duplicate removed
    print(f"   Example - Article tags: {article_tags}")

# Run the guide
data_structure_guide()

# Performance comparison
import time

def performance_comparison():
    """Compare performance of different operations."""
    
    print("\n\nPERFORMANCE COMPARISON")
    print("=" * 50)
    
    # Large dataset
    large_list = list(range(100000))
    large_tuple = tuple(range(100000))
    large_set = set(range(100000))
    large_dict = {i: i for i in range(100000)}
    
    search_value = 99999
    
    # List search
    start = time.time()
    result = search_value in large_list
    list_time = time.time() - start
    
    # Tuple search
    start = time.time()
    result = search_value in large_tuple
    tuple_time = time.time() - start
    
    # Set search
    start = time.time()
    result = search_value in large_set
    set_time = time.time() - start
    
    # Dict search
    start = time.time()
    result = search_value in large_dict
    dict_time = time.time() - start
    
    print(f"Search for element in 100,000 items:")
    print(f"List:       {list_time:.6f} seconds")
    print(f"Tuple:      {tuple_time:.6f} seconds")
    print(f"Set:        {set_time:.6f} seconds")
    print(f"Dictionary: {dict_time:.6f} seconds")
    print("\nNote: Sets and Dictionaries use hash tables for O(1) lookup!")

# Run performance comparison
performance_comparison()
```

## Advanced Operations

### Working with Multiple Data Structures

```python
# Complex data processing example
def process_student_data():
    """Process complex student data using multiple data structures."""
    
    # Raw data (list of dictionaries)
    students = [
        {"id": "S001", "name": "Alice Johnson", "subjects": ["Math", "Physics", "Chemistry"], "scores": [95, 88, 92]},
        {"id": "S002", "name": "Bob Smith", "subjects": ["Math", "English", "History"], "scores": [87, 91, 85]},
        {"id": "S003", "name": "Charlie Brown", "subjects": ["Physics", "Chemistry", "Biology"], "scores": [89, 94, 88]},
        {"id": "S004", "name": "Diana Wilson", "subjects": ["Math", "Physics", "English"], "scores": [96, 90, 93]},
        {"id": "S005", "name": "Eve Davis", "subjects": ["Chemistry", "Biology", "English"], "scores": [91, 87, 89]}
    ]
    
    # Process data using different data structures
    
    # 1. Dictionary: Student lookup by ID
    students_by_id = {student["id"]: student for student in students}
    
    # 2. Dictionary: Group students by subject
    students_by_subject = {}
    for student in students:
        for subject in student["subjects"]:
            if subject not in students_by_subject:
                students_by_subject[subject] = []
            students_by_subject[subject].append(student["name"])
    
    # 3. Set: All unique subjects
    all_subjects = set()
    for student in students:
        all_subjects.update(student["subjects"])
    
    # 4. Dictionary: Average scores by subject
    subject_scores = {}
    for student in students:
        for subject, score in zip(student["subjects"], student["scores"]):
            if subject not in subject_scores:
                subject_scores[subject] = []
            subject_scores[subject].append(score)
    
    subject_averages = {subject: sum(scores) / len(scores) 
                       for subject, scores in subject_scores.items()}
    
    # 5. List: Top performers (tuples for sorting)
    student_averages = []
    for student in students:
        avg_score = sum(student["scores"]) / len(student["scores"])
        student_averages.append((avg_score, student["name"], student["id"]))
    
    # Sort by average score (descending)
    student_averages.sort(reverse=True)
    
    # Display results
    print("STUDENT DATA ANALYSIS")
    print("=" * 50)
    
    print(f"\n1. All subjects offered: {sorted(all_subjects)}")
    
    print(f"\n2. Subject averages:")
    for subject in sorted(subject_averages.keys()):
        print(f"   {subject}: {subject_averages[subject]:.2f}")
    
    print(f"\n3. Top 3 students:")
    for i, (avg, name, student_id) in enumerate(student_averages[:3], 1):
        print(f"   {i}. {name} ({student_id}): {avg:.2f}")
    
    print(f"\n4. Students by subject:")
    for subject in sorted(students_by_subject.keys()):
        students_list = students_by_subject[subject]
        print(f"   {subject}: {', '.join(students_list)}")
    
    # 6. Find students taking multiple sciences
    sciences = {"Physics", "Chemistry", "Biology"}
    multi_science_students = []
    
    for student in students:
        science_subjects = set(student["subjects"]) & sciences
        if len(science_subjects) >= 2:
            multi_science_students.append((student["name"], science_subjects))
    
    print(f"\n5. Students taking multiple sciences:")
    for name, subjects in multi_science_students:
        print(f"   {name}: {', '.join(sorted(subjects))}")

# Run the analysis
process_student_data()
```

## Practice Exercises

### Exercise 1: Comprehensive Data Management System

```python
def library_management_system():
    """A comprehensive library management system using all data structures."""
    
    # Initialize data structures
    books = {}          # Dictionary: ISBN -> book info
    members = {}        # Dictionary: member_id -> member info
    borrowed_books = {} # Dictionary: member_id -> set of ISBNs
    available_books = set()  # Set of available ISBNs
    categories = {}     # Dictionary: category -> list of ISBNs
    
    def add_book():
        """Add a new book to the library."""
        isbn = input("Enter ISBN: ").strip()
        if isbn in books:
            print("Book already exists!")
            return
        
        title = input("Enter title: ").strip()
        author = input("Enter author: ").strip()
        category = input("Enter category: ").strip()
        copies = int(input("Enter number of copies: "))
        
        books[isbn] = {
            "title": title,
            "author": author,
            "category": category,
            "total_copies": copies,
            "available_copies": copies
        }
        
        available_books.add(isbn)
        
        if category not in categories:
            categories[category] = []
        categories[category].append(isbn)
        
        print(f"Book '{title}' added successfully!")
    
    def add_member():
        """Add a new library member."""
        member_id = input("Enter member ID: ").strip()
        if member_id in members:
            print("Member already exists!")
            return
        
        name = input("Enter member name: ").strip()
        email = input("Enter email: ").strip()
        phone = input("Enter phone: ").strip()
        
        members[member_id] = {
            "name": name,
            "email": email,
            "phone": phone,
            "join_date": "2024-01-01"  # Simplified
        }
        
        borrowed_books[member_id] = set()
        
        print(f"Member '{name}' added successfully!")
    
    def borrow_book():
        """Process book borrowing."""
        member_id = input("Enter member ID: ").strip()
        if member_id not in members:
            print("Member not found!")
            return
        
        isbn = input("Enter book ISBN: ").strip()
        if isbn not in books:
            print("Book not found!")
            return
        
        if isbn not in available_books:
            print("Book not available!")
            return
        
        if isbn in borrowed_books[member_id]:
            print("Member already borrowed this book!")
            return
        
        # Process borrowing
        borrowed_books[member_id].add(isbn)
        books[isbn]["available_copies"] -= 1
        
        if books[isbn]["available_copies"] == 0:
            available_books.discard(isbn)
        
        member_name = members[member_id]["name"]
        book_title = books[isbn]["title"]
        
        print(f"Book '{book_title}' borrowed by {member_name}")
    
    def return_book():
        """Process book return."""
        member_id = input("Enter member ID: ").strip()
        if member_id not in members:
            print("Member not found!")
            return
        
        isbn = input("Enter book ISBN: ").strip()
        if isbn not in books:
            print("Book not found!")
            return
        
        if isbn not in borrowed_books[member_id]:
            print("Member hasn't borrowed this book!")
            return
        
        # Process return
        borrowed_books[member_id].discard(isbn)
        books[isbn]["available_copies"] += 1
        available_books.add(isbn)
        
        member_name = members[member_id]["name"]
        book_title = books[isbn]["title"]
        
        print(f"Book '{book_title}' returned by {member_name}")
    
    def search_books():
        """Search books by various criteria."""
        print("Search by:")
        print("1. Title")
        print("2. Author") 
        print("3. Category")
        
        choice = input("Enter choice (1-3): ").strip()
        search_term = input("Enter search term: ").strip().lower()
        
        results = []
        
        for isbn, book in books.items():
            if choice == "1" and search_term in book["title"].lower():
                results.append((isbn, book))
            elif choice == "2" and search_term in book["author"].lower():
                results.append((isbn, book))
            elif choice == "3" and search_term in book["category"].lower():
                results.append((isbn, book))
        
        if not results:
            print("No books found!")
            return
        
        print(f"\nSearch Results ({len(results)} found):")
        print("-" * 80)
        print(f"{'ISBN':<15} {'Title':<25} {'Author':<20} {'Available':<10}")
        print("-" * 80)
        
        for isbn, book in results:
            available = "Yes" if isbn in available_books else "No"
            print(f"{isbn:<15} {book['title']:<25} {book['author']:<20} {available:<10}")
    
    def member_report():
        """Generate member borrowing report."""
        member_id = input("Enter member ID: ").strip()
        if member_id not in members:
            print("Member not found!")
            return
        
        member = members[member_id]
        borrowed = borrowed_books[member_id]
        
        print(f"\nMember Report: {member['name']}")
        print("-" * 50)
        print(f"Member ID: {member_id}")
        print(f"Email: {member['email']}")
        print(f"Phone: {member['phone']}")
        print(f"Books borrowed: {len(borrowed)}")
        
        if borrowed:
            print("\nCurrently borrowed books:")
            for isbn in borrowed:
                book = books[isbn]
                print(f"  - {book['title']} by {book['author']}")
        else:
            print("\nNo books currently borrowed.")
    
    def library_statistics():
        """Display library statistics."""
        total_books = len(books)
        total_members = len(members)
        total_borrowed = sum(len(borrowed) for borrowed in borrowed_books.values())
        
        print("\nLibrary Statistics")
        print("=" * 40)
        print(f"Total books in catalog: {total_books}")
        print(f"Total members: {total_members}")
        print(f"Books currently borrowed: {total_borrowed}")
        print(f"Available books: {len(available_books)}")
        
        if categories:
            print("\nBooks by category:")
            for category, book_list in categories.items():
                print(f"  {category}: {len(book_list)} books")
        
        # Popular books (most copies)
        if books:
            popular_books = sorted(books.items(), 
                                 key=lambda x: x[1]["total_copies"], 
                                 reverse=True)[:5]
            
            print("\nBooks with most copies:")
            for isbn, book in popular_books:
                print(f"  {book['title']}: {book['total_copies']} copies")
    
    # Add sample data
    def add_sample_data():
        """Add sample data for testing."""
        sample_books = [
            ("978-0134685991", "Effective Java", "Joshua Bloch", "Programming", 3),
            ("978-0132350884", "Clean Code", "Robert Martin", "Programming", 5),
            ("978-0321125217", "Domain-Driven Design", "Eric Evans", "Programming", 2),
            ("978-0201633612", "Design Patterns", "Gang of Four", "Programming", 4),
            ("978-0596007126", "Head First Design Patterns", "Freeman & Freeman", "Programming", 3)
        ]
        
        sample_members = [
            ("M001", "Alice Johnson", "alice@email.com", "123-456-7890"),
            ("M002", "Bob Smith", "bob@email.com", "234-567-8901"),
            ("M003", "Charlie Brown", "charlie@email.com", "345-678-9012")
        ]
        
        # Add books
        for isbn, title, author, category, copies in sample_books:
            books[isbn] = {
                "title": title,
                "author": author,
                "category": category,
                "total_copies": copies,
                "available_copies": copies
            }
            available_books.add(isbn)
            
            if category not in categories:
                categories[category] = []
            categories[category].append(isbn)
        
        # Add members
        for member_id, name, email, phone in sample_members:
            members[member_id] = {
                "name": name,
                "email": email,
                "phone": phone,
                "join_date": "2024-01-01"
            }
            borrowed_books[member_id] = set()
        
        print("Sample data added successfully!")
    
    # Main menu
    add_sample_data()  # Add sample data automatically
    
    while True:
        print("\n" + "=" * 50)
        print("         LIBRARY MANAGEMENT SYSTEM")
        print("=" * 50)
        print("1. Add Book")
        print("2. Add Member")
        print("3. Borrow Book")
        print("4. Return Book")
        print("5. Search Books")
        print("6. Member Report")
        print("7. Library Statistics")
        print("8. Exit")
        
        choice = input("\nEnter choice (1-8): ").strip()
        
        if choice == "1":
            add_book()
        elif choice == "2":
            add_member()
        elif choice == "3":
            borrow_book()
        elif choice == "4":
            return_book()
        elif choice == "5":
            search_books()
        elif choice == "6":
            member_report()
        elif choice == "7":
            library_statistics()
        elif choice == "8":
            print("Thank you for using Library Management System!")
            break
        else:
            print("Invalid choice! Please select 1-8.")

# Run the library system
library_management_system()
```

### Exercise 2: Data Analysis and Visualization

```python
def sales_data_analyzer():
    """Analyze sales data using various data structures."""
    
    import random
    from datetime import datetime, timedelta
    
    # Generate sample sales data
    products = {
        "P001": {"name": "Laptop", "category": "Electronics", "price": 999.99},
        "P002": {"name": "Mouse", "category": "Electronics", "price": 29.99},
        "P003": {"name": "Book", "category": "Books", "price": 19.99},
        "P004": {"name": "Coffee", "category": "Food", "price": 4.99},
        "P005": {"name": "Phone", "category": "Electronics", "price": 699.99}
    }
    
    # Generate random sales transactions
    sales_data = []
    start_date = datetime(2024, 1, 1)
    
    for i in range(1000):  # Generate 1000 transactions
        transaction_date = start_date + timedelta(days=random.randint(0, 365))
        product_id = random.choice(list(products.keys()))
        quantity = random.randint(1, 5)
        
        sales_data.append({
            "transaction_id": f"T{i+1:04d}",
            "date": transaction_date,
            "product_id": product_id,
            "quantity": quantity,
            "total_amount": products[product_id]["price"] * quantity
        })
    
    def analyze_sales():
        """Perform comprehensive sales analysis."""
        
        # 1. Total sales by product (Dictionary)
        sales_by_product = {}
        for sale in sales_data:
            product_id = sale["product_id"]
            if product_id not in sales_by_product:
                sales_by_product[product_id] = {"quantity": 0, "revenue": 0.0}
            
            sales_by_product[product_id]["quantity"] += sale["quantity"]
            sales_by_product[product_id]["revenue"] += sale["total_amount"]
        
        # 2. Sales by category (Dictionary with Set for tracking unique products)
        category_sales = {}
        category_products = {}
        
        for sale in sales_data:
            product_id = sale["product_id"]
            category = products[product_id]["category"]
            
            if category not in category_sales:
                category_sales[category] = {"quantity": 0, "revenue": 0.0}
                category_products[category] = set()
            
            category_sales[category]["quantity"] += sale["quantity"]
            category_sales[category]["revenue"] += sale["total_amount"]
            category_products[category].add(product_id)
        
        # 3. Monthly sales (Dictionary with Tuple keys for year-month)
        monthly_sales = {}
        for sale in sales_data:
            year_month = (sale["date"].year, sale["date"].month)
            if year_month not in monthly_sales:
                monthly_sales[year_month] = {"transactions": 0, "revenue": 0.0}
            
            monthly_sales[year_month]["transactions"] += 1
            monthly_sales[year_month]["revenue"] += sale["total_amount"]
        
        # 4. Top customers by transaction frequency (Dictionary)
        # Simulate customer data
        customer_transactions = {}
        for sale in sales_data:
            # Assign random customer (in real scenario, this would be actual data)
            customer_id = f"C{hash(sale['transaction_id']) % 100:03d}"
            
            if customer_id not in customer_transactions:
                customer_transactions[customer_id] = {"count": 0, "total_spent": 0.0}
            
            customer_transactions[customer_id]["count"] += 1
            customer_transactions[customer_id]["total_spent"] += sale["total_amount"]
        
        # Display analysis results
        print("SALES DATA ANALYSIS REPORT")
        print("=" * 60)
        
        # Product analysis
        print("\n1. TOP SELLING PRODUCTS (by quantity):")
        print("-" * 60)
        product_ranking = sorted(sales_by_product.items(), 
                               key=lambda x: x[1]["quantity"], 
                               reverse=True)
        
        print(f"{'Rank':<5} {'Product':<20} {'Quantity':<10} {'Revenue':<12}")
        print("-" * 60)
        for i, (product_id, data) in enumerate(product_ranking[:5], 1):
            product_name = products[product_id]["name"]
            print(f"{i:<5} {product_name:<20} {data['quantity']:<10} ${data['revenue']:<11.2f}")
        
        # Category analysis
        print("\n2. SALES BY CATEGORY:")
        print("-" * 60)
        print(f"{'Category':<15} {'Products':<10} {'Quantity':<10} {'Revenue':<12}")
        print("-" * 60)
        for category in sorted(category_sales.keys()):
            data = category_sales[category]
            product_count = len(category_products[category])
            print(f"{category:<15} {product_count:<10} {data['quantity']:<10} ${data['revenue']:<11.2f}")
        
        # Monthly trends
        print("\n3. MONTHLY SALES TRENDS:")
        print("-" * 60)
        print(f"{'Month':<12} {'Transactions':<12} {'Revenue':<12}")
        print("-" * 60)
        
        sorted_months = sorted(monthly_sales.keys())
        for year, month in sorted_months[-6:]:  # Last 6 months
            data = monthly_sales[(year, month)]
            month_name = f"{year}-{month:02d}"
            print(f"{month_name:<12} {data['transactions']:<12} ${data['revenue']:<11.2f}")
        
        # Top customers
        print("\n4. TOP CUSTOMERS:")
        print("-" * 60)
        top_customers = sorted(customer_transactions.items(), 
                             key=lambda x: x[1]["total_spent"], 
                             reverse=True)[:10]
        
        print(f"{'Customer':<12} {'Transactions':<12} {'Total Spent':<12}")
        print("-" * 60)
        for customer_id, data in top_customers:
            print(f"{customer_id:<12} {data['count']:<12} ${data['total_spent']:<11.2f}")
        
        # Summary statistics
        total_revenue = sum(sale["total_amount"] for sale in sales_data)
        total_transactions = len(sales_data)
        avg_transaction = total_revenue / total_transactions if total_transactions > 0 else 0
        
        # Unique products sold
        unique_products_sold = set(sale["product_id"] for sale in sales_data)
        
        print("\n5. SUMMARY STATISTICS:")
        print("-" * 60)
        print(f"Total Revenue: ${total_revenue:.2f}")
        print(f"Total Transactions: {total_transactions}")
        print(f"Average Transaction: ${avg_transaction:.2f}")
        print(f"Unique Products Sold: {len(unique_products_sold)}")
        print(f"Total Products in Catalog: {len(products)}")
        
        # Product performance analysis
        product_performance = []
        for product_id, product_info in products.items():
            if product_id in sales_by_product:
                sales_info = sales_by_product[product_id]
                performance_score = (sales_info["quantity"] * 0.3 + 
                                   sales_info["revenue"] * 0.7)
                product_performance.append((product_id, performance_score))
        
        product_performance.sort(key=lambda x: x[1], reverse=True)
        
        print("\n6. PRODUCT PERFORMANCE RANKING:")
        print("-" * 60)
        print(f"{'Rank':<5} {'Product':<20} {'Score':<10}")
        print("-" * 60)
        for i, (product_id, score) in enumerate(product_performance, 1):
            product_name = products[product_id]["name"]
            print(f"{i:<5} {product_name:<20} {score:<10.2f}")
    
    def product_correlation_analysis():
        """Analyze which products are often bought together."""
        
        # Group transactions by date to find products bought together
        daily_transactions = {}
        for sale in sales_data:
            date_key = sale["date"].date()
            if date_key not in daily_transactions:
                daily_transactions[date_key] = set()
            daily_transactions[date_key].add(sale["product_id"])
        
        # Find product pairs that appear together
        product_pairs = {}
        for products_in_day in daily_transactions.values():
            if len(products_in_day) > 1:
                # Convert to list to create pairs
                product_list = list(products_in_day)
                for i in range(len(product_list)):
                    for j in range(i + 1, len(product_list)):
                        pair = tuple(sorted([product_list[i], product_list[j]]))
                        product_pairs[pair] = product_pairs.get(pair, 0) + 1
        
        print("\n7. PRODUCTS OFTEN BOUGHT TOGETHER:")
        print("-" * 60)
        
        if product_pairs:
            sorted_pairs = sorted(product_pairs.items(), key=lambda x: x[1], reverse=True)
            
            print(f"{'Product 1':<20} {'Product 2':<20} {'Frequency':<10}")
            print("-" * 60)
            
            for (prod1, prod2), frequency in sorted_pairs[:10]:
                name1 = products[prod1]["name"]
                name2 = products[prod2]["name"]
                print(f"{name1:<20} {name2:<20} {frequency:<10}")
        else:
            print("No product correlations found in daily transactions.")
    
    # Run the analysis
    analyze_sales()
    product_correlation_analysis()

# Run the sales analyzer
sales_data_analyzer()
```

## Chapter Summary

In this chapter, you mastered Python's four main data structures:

### **Lists** - Ordered, Mutable Collections
- **Use for**: Sequential data, when order matters, need indexing/slicing
- **Key operations**: append(), extend(), insert(), remove(), pop(), sort()
- **List comprehensions**: Powerful way to create and transform lists
- **Best for**: Shopping carts, student grades, task queues

### **Tuples** - Ordered, Immutable Collections  
- **Use for**: Fixed data, coordinates, function returns, dictionary keys
- **Key features**: Immutable, hashable, memory efficient
- **Named tuples**: Add structure to tuple data
- **Best for**: Coordinates, RGB colors, configuration settings

### **Dictionaries** - Key-Value Mappings
- **Use for**: Fast lookups, associating data, counting, grouping
- **Key operations**: get(), keys(), values(), items(), update()
- **Dictionary comprehensions**: Create dictionaries dynamically
- **Best for**: Student records, word counts, caching, configuration

### **Sets** - Unique Element Collections
- **Use for**: Removing duplicates, fast membership testing, mathematical operations
- **Set operations**: Union (|), intersection (&), difference (-), symmetric difference (^)
- **Mathematical nature**: Perfect for set theory operations
- **Best for**: Tags, unique IDs, finding commonalities

### **Key Decision Factors:**

| Need | Use | Why |
|------|-----|-----|
| Order + Modify | **List** | Mutable sequence |
| Order + Fixed | **Tuple** | Immutable sequence |
| Key-Value lookup | **Dictionary** | Hash table efficiency |
| Unique elements | **Set** | Automatic deduplication |
| Fast search | **Set/Dict** | O(1) average case |
| Index access | **List/Tuple** | Supports indexing |

### **Performance Guidelines:**
- **Search**: Set/Dict (O(1)) > List/Tuple (O(n))
- **Memory**: Tuple < List < Set < Dict
- **Insertion**: List.append() (O(1)) vs List.insert() (O(n))

### **Best Practices:**
1. Choose the right structure for your use case
2. Use comprehensions for clean, readable code
3. Leverage built-in methods for efficiency
4. Consider memory and performance implications
5. Use sets for uniqueness and mathematical operations

### **Next Chapter Preview:**
In Chapter 5, we'll explore **File Handling and I/O** - reading from and writing to files, working with different file formats, and managing data persistence.

---

**Data structures are the foundation of efficient programming. Master them to write better, faster code!**
