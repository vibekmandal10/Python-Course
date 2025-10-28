# Chapter 2: Control Structures

## Table of Contents
1. [Introduction to Control Flow](#introduction-to-control-flow)
2. [Conditional Statements](#conditional-statements)
3. [Loops](#loops)
4. [Loop Control Statements](#loop-control-statements)
5. [Nested Structures](#nested-structures)
6. [Pattern Matching (Python 3.10+)](#pattern-matching-python-310)
7. [Practice Exercises](#practice-exercises)

## Introduction to Control Flow

Control flow determines the order in which statements are executed in a program. Python provides several control structures:

- **Sequential**: Statements execute one after another (default)
- **Conditional**: Execute different code based on conditions (if/elif/else)
- **Iterative**: Repeat code multiple times (for/while loops)

```python
# Sequential execution
print("Statement 1")
print("Statement 2")
print("Statement 3")

# This is how Python normally executes code - line by line
```

## Conditional Statements

### 1. Simple if Statement

```python
# Basic if statement
age = 18

if age >= 18:
    print("You are eligible to vote!")
    print("Please register yourself.")

print("Thank you!")  # This always executes
```

**Syntax Rules:**
- Condition must evaluate to True or False
- Colon (:) is mandatory after condition
- Indentation is crucial (usually 4 spaces)

### 2. if-else Statement

```python
# if-else example
marks = 75

if marks >= 50:
    print("Congratulations! You passed.")
    grade = "Pass"
else:
    print("Sorry, you failed.")
    grade = "Fail"

print(f"Your grade: {grade}")
```

### 3. if-elif-else Statement

```python
# Multiple conditions with elif
marks = int(input("Enter your marks: "))

if marks >= 90:
    grade = "A+"
    message = "Excellent!"
elif marks >= 80:
    grade = "A"  
    message = "Very Good!"
elif marks >= 70:
    grade = "B"
    message = "Good!"
elif marks >= 60:
    grade = "C"
    message = "Average"
elif marks >= 50:
    grade = "D"
    message = "Below Average"
else:
    grade = "F"
    message = "Fail"

print(f"Grade: {grade}")
print(f"Remark: {message}")
```

### 4. Nested if Statements

```python
# Nested if example - College Admission System
age = int(input("Enter your age: "))
percentage = float(input("Enter your 12th percentage: "))

if age >= 17:
    print("Age requirement satisfied.")
    
    if percentage >= 75:
        print("Academic requirement satisfied.")
        
        if percentage >= 90:
            print("Eligible for Merit Scholarship!")
        else:
            print("Regular admission granted.")
    else:
        print("Academic requirement not satisfied.")
        print("Minimum 75% required.")
else:
    print("Age requirement not satisfied.")
    print("Minimum age: 17 years")
```

### 5. Conditional Expressions (Ternary Operator)

```python
# Ternary operator: value_if_true if condition else value_if_false

age = 20
status = "Adult" if age >= 18 else "Minor"
print(status)  # Adult

# Traditional if-else equivalent
if age >= 18:
    status = "Adult"
else:
    status = "Minor"

# Multiple ternary operators
marks = 85
grade = "A" if marks >= 90 else "B" if marks >= 80 else "C" if marks >= 70 else "F"
print(grade)  # B

# Practical example
def max_of_two(a, b):
    return a if a > b else b

result = max_of_two(10, 20)
print(result)  # 20
```

### 6. Logical Operators in Conditions

```python
# Complex conditions with logical operators
username = input("Enter username: ")
password = input("Enter password: ")
age = int(input("Enter age: "))

# AND operator
if len(username) >= 5 and len(password) >= 8 and age >= 18:
    print("Account created successfully!")
else:
    print("Account creation failed!")
    
    # Detailed feedback
    if len(username) < 5:
        print("- Username must be at least 5 characters")
    if len(password) < 8:
        print("- Password must be at least 8 characters")
    if age < 18:
        print("- Must be at least 18 years old")

# OR operator  
day = input("Enter day: ").lower()

if day == "saturday" or day == "sunday":
    print("It's weekend! No classes today.")
else:
    print("It's a weekday. Time for classes!")

# NOT operator
is_raining = False

if not is_raining:
    print("Let's go for a walk!")
else:
    print("Stay inside.")
```

## Loops

### 1. for Loop

#### Basic for Loop with range()

```python
# Basic for loop
print("Counting from 1 to 5:")
for i in range(1, 6):
    print(f"Count: {i}")

# range() variations
print("\nrange(5):")          # 0 to 4
for i in range(5):
    print(i, end=" ")

print("\nrange(2, 8):")       # 2 to 7  
for i in range(2, 8):
    print(i, end=" ")

print("\nrange(1, 10, 2):")   # 1 to 9, step 2
for i in range(1, 10, 2):
    print(i, end=" ")

print("\nrange(10, 0, -1):")  # 10 to 1, reverse
for i in range(10, 0, -1):
    print(i, end=" ")
```

#### Iterating over Strings

```python
# Loop through string characters
word = "Python"

print("Characters in 'Python':")
for char in word:
    print(f"Character: {char}")

# With index using enumerate()
print("\nWith index:")
for index, char in enumerate(word):
    print(f"Index {index}: {char}")

# Manual indexing
print("\nManual indexing:")
for i in range(len(word)):
    print(f"word[{i}] = {word[i]}")
```

#### Iterating over Lists

```python
# Loop through lists
fruits = ["apple", "banana", "orange", "grape"]

print("Fruits list:")
for fruit in fruits:
    print(f"I like {fruit}")

# With index
print("\nWith index:")
for i, fruit in enumerate(fruits):
    print(f"{i+1}. {fruit}")

# Modifying list elements (be careful!)
numbers = [1, 2, 3, 4, 5]
print(f"Original: {numbers}")

# Create new list instead of modifying during iteration
squared = []
for num in numbers:
    squared.append(num ** 2)
    
print(f"Squared: {squared}")
```

### 2. while Loop

#### Basic while Loop

```python
# Basic while loop
count = 1

print("Counting with while loop:")
while count <= 5:
    print(f"Count: {count}")
    count += 1  # Important: update the counter!

print("Loop finished!")

# Infinite loop prevention
# while count <= 5:  # This would be infinite without count += 1
#     print(f"Count: {count}")
#     # Missing: count += 1
```

#### User Input Validation

```python
# Input validation with while loop
while True:
    try:
        age = int(input("Enter your age (1-120): "))
        if 1 <= age <= 120:
            break  # Exit loop when valid input
        else:
            print("Age must be between 1 and 120!")
    except ValueError:
        print("Please enter a valid number!")

print(f"Your age is: {age}")

# Menu-driven program
while True:
    print("\n=== Calculator Menu ===")
    print("1. Addition")
    print("2. Subtraction") 
    print("3. Multiplication")
    print("4. Division")
    print("5. Exit")
    
    choice = input("Enter your choice (1-5): ")
    
    if choice == "5":
        print("Thank you for using calculator!")
        break
    elif choice in ["1", "2", "3", "4"]:
        try:
            num1 = float(input("Enter first number: "))
            num2 = float(input("Enter second number: "))
            
            if choice == "1":
                result = num1 + num2
                print(f"Result: {num1} + {num2} = {result}")
            elif choice == "2":
                result = num1 - num2
                print(f"Result: {num1} - {num2} = {result}")
            elif choice == "3":
                result = num1 * num2
                print(f"Result: {num1} * {num2} = {result}")
            elif choice == "4":
                if num2 != 0:
                    result = num1 / num2
                    print(f"Result: {num1} / {num2} = {result}")
                else:
                    print("Error: Division by zero!")
        except ValueError:
            print("Error: Invalid number input!")
    else:
        print("Invalid choice! Please select 1-5.")
```

## Loop Control Statements

### 1. break Statement

```python
# break: Exit loop completely
print("Finding first even number:")
numbers = [1, 3, 5, 8, 9, 12, 15]

for num in numbers:
    print(f"Checking: {num}")
    if num % 2 == 0:
        print(f"Found first even number: {num}")
        break
else:
    # This executes only if loop completes without break
    print("No even number found!")

# break in while loop
print("\nGuessing game:")
secret_number = 7
attempts = 0

while True:
    attempts += 1
    guess = int(input(f"Attempt {attempts} - Guess the number (1-10): "))
    
    if guess == secret_number:
        print(f"Congratulations! You guessed it in {attempts} attempts!")
        break
    elif guess < secret_number:
        print("Too low!")
    else:
        print("Too high!")
        
    if attempts >= 3:
        print(f"Game over! The number was {secret_number}")
        break
```

### 2. continue Statement

```python
# continue: Skip current iteration, continue with next
print("Printing only odd numbers:")
for i in range(1, 11):
    if i % 2 == 0:
        continue  # Skip even numbers
    print(f"Odd number: {i}")

# Practical example: Processing valid data only
student_grades = [85, -5, 92, 150, 78, 88, -10, 95]

print("\nProcessing valid grades (0-100):")
total = 0
valid_count = 0

for grade in student_grades:
    if grade < 0 or grade > 100:
        print(f"Invalid grade {grade} - skipping")
        continue
    
    print(f"Valid grade: {grade}")
    total += grade
    valid_count += 1

if valid_count > 0:
    average = total / valid_count
    print(f"\nAverage of valid grades: {average:.2f}")
```

### 3. pass Statement

```python
# pass: Do nothing (placeholder)
def future_function():
    pass  # TODO: Implement this later

# Placeholder in loops
for i in range(5):
    if i == 2:
        pass  # TODO: Special handling for i=2
    else:
        print(f"Processing: {i}")

# Empty class definition
class FutureClass:
    pass

# Conditional placeholder
user_type = "admin"

if user_type == "admin":
    # TODO: Admin functionality
    pass
elif user_type == "user":
    print("Regular user access")
else:
    print("Unknown user type")
```

## Nested Structures

### 1. Nested Loops

```python
# Multiplication table
print("Multiplication Table (1-5):")
print("-" * 30)

for i in range(1, 6):
    for j in range(1, 6):
        product = i * j
        print(f"{product:4d}", end="")  # Format with width 4
    print()  # New line after each row

# Pattern printing
print("\nStar Pattern:")
rows = 5
for i in range(1, rows + 1):
    for j in range(i):
        print("*", end="")
    print()

print("\nNumber Pattern:")
for i in range(1, 6):
    for j in range(1, i + 1):
        print(j, end="")
    print()

# Matrix operations
print("\nMatrix Addition:")
matrix1 = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
matrix2 = [[9, 8, 7], [6, 5, 4], [3, 2, 1]]
result = []

for i in range(len(matrix1)):
    row = []
    for j in range(len(matrix1[i])):
        row.append(matrix1[i][j] + matrix2[i][j])
    result.append(row)

print("Matrix 1 + Matrix 2 =")
for row in result:
    print(row)
```

### 2. Nested Conditionals in Loops

```python
# Grade processing system
students = [
    {"name": "Alice", "marks": [85, 92, 78, 88, 91]},
    {"name": "Bob", "marks": [76, 84, 69, 93, 87]},
    {"name": "Charlie", "marks": [45, 52, 48, 41, 39]},
    {"name": "Diana", "marks": [95, 98, 94, 97, 96]}
]

print("Student Grade Report:")
print("=" * 50)

for student in students:
    name = student["name"]
    marks = student["marks"]
    
    # Calculate average
    total = 0
    for mark in marks:
        total += mark
    average = total / len(marks)
    
    # Determine grade and honors
    if average >= 90:
        grade = "A+"
        if average >= 95:
            honors = "Summa Cum Laude"
        else:
            honors = "Magna Cum Laude"
    elif average >= 80:
        grade = "A"
        honors = "Cum Laude"
    elif average >= 70:
        grade = "B"
        honors = None
    elif average >= 60:
        grade = "C"
        honors = None
    elif average >= 50:
        grade = "D"
        honors = None
    else:
        grade = "F"
        honors = None
    
    # Print results
    print(f"Student: {name}")
    print(f"Marks: {marks}")
    print(f"Average: {average:.2f}")
    print(f"Grade: {grade}")
    
    if honors:
        print(f"Honors: {honors}")
    
    if grade == "F":
        print("Status: FAIL - Needs to retake")
    else:
        print("Status: PASS")
    
    print("-" * 30)
```

## Pattern Matching (Python 3.10+)

```python
# Modern pattern matching with match-case
def process_grade(grade):
    match grade:
        case "A+" | "A":
            return "Excellent performance!"
        case "B":
            return "Good job!"
        case "C":
            return "Average performance"
        case "D":
            return "Below average"
        case "F":
            return "Failed - need improvement"
        case _:  # Default case
            return "Invalid grade"

# Test pattern matching
grades = ["A+", "B", "F", "X"]
for grade in grades:
    result = process_grade(grade)
    print(f"Grade {grade}: {result}")

# Pattern matching with conditions
def categorize_number(x):
    match x:
        case n if n < 0:
            return "Negative number"
        case 0:
            return "Zero"
        case n if n > 0 and n <= 10:
            return "Small positive number"
        case n if n > 10 and n <= 100:
            return "Medium number"  
        case _:
            return "Large number"

# Test number categorization
numbers = [-5, 0, 3, 25, 150]
for num in numbers:
    category = categorize_number(num)
    print(f"{num}: {category}")
```

## Practice Exercises

### Exercise 1: Number Guessing Game

```python
import random

def number_guessing_game():
    """Enhanced number guessing game with multiple difficulty levels."""
    
    print("=== Number Guessing Game ===")
    print("1. Easy (1-10, 5 attempts)")
    print("2. Medium (1-50, 7 attempts)")  
    print("3. Hard (1-100, 10 attempts)")
    
    while True:
        choice = input("Select difficulty (1-3): ")
        if choice == "1":
            max_num, max_attempts = 10, 5
            break
        elif choice == "2":
            max_num, max_attempts = 50, 7
            break
        elif choice == "3":
            max_num, max_attempts = 100, 10
            break
        else:
            print("Invalid choice! Please select 1, 2, or 3.")
    
    secret_number = random.randint(1, max_num)
    attempts = 0
    
    print(f"\nI'm thinking of a number between 1 and {max_num}")
    print(f"You have {max_attempts} attempts to guess it!")
    
    while attempts < max_attempts:
        try:
            attempts += 1
            guess = int(input(f"\nAttempt {attempts}/{max_attempts} - Enter your guess: "))
            
            if guess < 1 or guess > max_num:
                print(f"Please enter a number between 1 and {max_num}")
                attempts -= 1  # Don't count invalid input
                continue
            
            if guess == secret_number:
                print(f"\n🎉 Congratulations! You guessed it in {attempts} attempts!")
                
                # Calculate score
                score = max_attempts - attempts + 1
                print(f"Your score: {score}/{max_attempts}")
                break
            elif guess < secret_number:
                print("Too low! Try a higher number.")
            else:
                print("Too high! Try a lower number.")
                
        except ValueError:
            print("Please enter a valid number!")
            attempts -= 1  # Don't count invalid input
    else:
        print(f"\n💔 Game Over! The number was {secret_number}")
        print("Better luck next time!")

# Run the game
number_guessing_game()
```

### Exercise 2: Student Management System

```python
def student_management_system():
    """Simple student management system with menu-driven interface."""
    
    students = []
    
    while True:
        print("\n=== Student Management System ===")
        print("1. Add Student")
        print("2. Display All Students")
        print("3. Search Student")
        print("4. Calculate Class Average")
        print("5. Display Grade Distribution")
        print("6. Exit")
        
        choice = input("Enter your choice (1-6): ")
        
        if choice == "1":
            # Add student
            name = input("Enter student name: ").strip()
            if not name:
                print("Name cannot be empty!")
                continue
                
            try:
                roll_no = int(input("Enter roll number: "))
                marks = float(input("Enter marks (0-100): "))
                
                if not (0 <= marks <= 100):
                    print("Marks must be between 0 and 100!")
                    continue
                
                # Check if roll number already exists
                for student in students:
                    if student["roll_no"] == roll_no:
                        print("Roll number already exists!")
                        break
                else:
                    # Determine grade
                    if marks >= 90:
                        grade = "A+"
                    elif marks >= 80:
                        grade = "A"
                    elif marks >= 70:
                        grade = "B"
                    elif marks >= 60:
                        grade = "C"
                    elif marks >= 50:
                        grade = "D"
                    else:
                        grade = "F"
                    
                    student = {
                        "name": name,
                        "roll_no": roll_no,
                        "marks": marks,
                        "grade": grade
                    }
                    students.append(student)
                    print(f"Student {name} added successfully!")
                    
            except ValueError:
                print("Please enter valid numeric values!")
        
        elif choice == "2":
            # Display all students
            if not students:
                print("No students found!")
            else:
                print(f"\n{'Name':<15} {'Roll No':<10} {'Marks':<8} {'Grade':<5}")
                print("-" * 40)
                for student in students:
                    print(f"{student['name']:<15} {student['roll_no']:<10} {student['marks']:<8.1f} {student['grade']:<5}")
        
        elif choice == "3":
            # Search student
            if not students:
                print("No students found!")
                continue
                
            search_term = input("Enter name or roll number to search: ").strip()
            found = False
            
            for student in students:
                if (search_term.lower() in student['name'].lower() or 
                    search_term == str(student['roll_no'])):
                    print(f"\nStudent Found:")
                    print(f"Name: {student['name']}")
                    print(f"Roll No: {student['roll_no']}")
                    print(f"Marks: {student['marks']}")
                    print(f"Grade: {student['grade']}")
                    found = True
            
            if not found:
                print("Student not found!")
        
        elif choice == "4":
            # Calculate class average
            if not students:
                print("No students found!")
            else:
                total_marks = 0
                for student in students:
                    total_marks += student['marks']
                
                average = total_marks / len(students)
                print(f"\nClass Statistics:")
                print(f"Total Students: {len(students)}")
                print(f"Class Average: {average:.2f}")
                
                # Find highest and lowest
                highest = max(students, key=lambda x: x['marks'])
                lowest = min(students, key=lambda x: x['marks'])
                
                print(f"Highest Score: {highest['marks']} ({highest['name']})")
                print(f"Lowest Score: {lowest['marks']} ({lowest['name']})")
        
        elif choice == "5":
            # Grade distribution
            if not students:
                print("No students found!")
            else:
                grade_count = {"A+": 0, "A": 0, "B": 0, "C": 0, "D": 0, "F": 0}
                
                for student in students:
                    grade_count[student['grade']] += 1
                
                print(f"\nGrade Distribution:")
                for grade, count in grade_count.items():
                    if count > 0:
                        percentage = (count / len(students)) * 100
                        print(f"Grade {grade}: {count} students ({percentage:.1f}%)")
        
        elif choice == "6":
            print("Thank you for using Student Management System!")
            break
        
        else:
            print("Invalid choice! Please select 1-6.")

# Run the system
student_management_system()
```

### Exercise 3: Pattern Generator

```python
def pattern_generator():
    """Generate various patterns based on user input."""
    
    while True:
        print("\n=== Pattern Generator ===")
        print("1. Right Triangle Stars")
        print("2. Inverted Triangle Stars") 
        print("3. Pyramid Stars")
        print("4. Diamond Pattern")
        print("5. Number Triangle")
        print("6. Floyd's Triangle")
        print("7. Exit")
        
        choice = input("Select pattern (1-7): ")
        
        if choice == "7":
            print("Goodbye!")
            break
        
        try:
            n = int(input("Enter number of rows: "))
            if n <= 0:
                print("Please enter a positive number!")
                continue
        except ValueError:
            print("Please enter a valid number!")
            continue
        
        print()
        
        if choice == "1":
            # Right triangle
            for i in range(1, n + 1):
                for j in range(i):
                    print("*", end="")
                print()
        
        elif choice == "2":
            # Inverted triangle
            for i in range(n, 0, -1):
                for j in range(i):
                    print("*", end="")
                print()
        
        elif choice == "3":
            # Pyramid
            for i in range(1, n + 1):
                # Print spaces
                for j in range(n - i):
                    print(" ", end="")
                # Print stars
                for j in range(2 * i - 1):
                    print("*", end="")
                print()
        
        elif choice == "4":
            # Diamond
            # Upper half (including middle)
            for i in range(1, n + 1):
                for j in range(n - i):
                    print(" ", end="")
                for j in range(2 * i - 1):
                    print("*", end="")
                print()
            
            # Lower half
            for i in range(n - 1, 0, -1):
                for j in range(n - i):
                    print(" ", end="")
                for j in range(2 * i - 1):
                    print("*", end="")
                print()
        
        elif choice == "5":
            # Number triangle
            for i in range(1, n + 1):
                for j in range(1, i + 1):
                    print(j, end="")
                print()
        
        elif choice == "6":
            # Floyd's triangle
            num = 1
            for i in range(1, n + 1):
                for j in range(i):
                    print(f"{num:3d}", end="")
                    num += 1
                print()
        
        else:
            print("Invalid choice!")

# Run pattern generator
pattern_generator()
```

### Exercise 4: Prime Number Operations

```python
def prime_operations():
    """Various operations involving prime numbers."""
    
    def is_prime(n):
        """Check if a number is prime."""
        if n < 2:
            return False
        if n == 2:
            return True
        if n % 2 == 0:
            return False
        
        # Check odd divisors up to sqrt(n)
        for i in range(3, int(n**0.5) + 1, 2):
            if n % i == 0:
                return False
        return True
    
    while True:
        print("\n=== Prime Number Operations ===")
        print("1. Check if a number is prime")
        print("2. Generate prime numbers in a range")
        print("3. Find prime factors of a number")
        print("4. Find twin primes in a range")
        print("5. Sum of primes in a range")
        print("6. Exit")
        
        choice = input("Select operation (1-6): ")
        
        if choice == "6":
            print("Goodbye!")
            break
        
        elif choice == "1":
            try:
                num = int(input("Enter a number: "))
                if is_prime(num):
                    print(f"{num} is a prime number!")
                else:
                    print(f"{num} is not a prime number.")
            except ValueError:
                print("Please enter a valid integer!")
        
        elif choice == "2":
            try:
                start = int(input("Enter start range: "))
                end = int(input("Enter end range: "))
                
                if start > end:
                    print("Start should be less than or equal to end!")
                    continue
                
                primes = []
                for num in range(start, end + 1):
                    if is_prime(num):
                        primes.append(num)
                
                if primes:
                    print(f"Prime numbers between {start} and {end}:")
                    for i, prime in enumerate(primes):
                        print(f"{prime:4d}", end="")
                        if (i + 1) % 10 == 0:  # New line every 10 numbers
                            print()
                    print(f"\nTotal primes found: {len(primes)}")
                else:
                    print(f"No prime numbers found between {start} and {end}")
                    
            except ValueError:
                print("Please enter valid integers!")
        
        elif choice == "3":
            try:
                num = int(input("Enter a number: "))
                if num <= 1:
                    print("Please enter a number greater than 1!")
                    continue
                
                original_num = num
                factors = []
                
                # Check for factor 2
                while num % 2 == 0:
                    factors.append(2)
                    num //= 2
                
                # Check for odd factors
                for i in range(3, int(num**0.5) + 1, 2):
                    while num % i == 0:
                        factors.append(i)
                        num //= i
                
                # If num is still greater than 2, it's a prime factor
                if num > 2:
                    factors.append(num)
                
                print(f"Prime factors of {original_num}: {factors}")
                
                # Show factorization
                factor_str = " × ".join(map(str, factors))
                print(f"Factorization: {original_num} = {factor_str}")
                
            except ValueError:
                print("Please enter a valid integer!")
        
        elif choice == "4":
            try:
                start = int(input("Enter start range: "))
                end = int(input("Enter end range: "))
                
                twin_primes = []
                for num in range(start, end - 1):
                    if is_prime(num) and is_prime(num + 2):
                        twin_primes.append((num, num + 2))
                
                if twin_primes:
                    print(f"Twin primes between {start} and {end}:")
                    for pair in twin_primes:
                        print(f"({pair[0]}, {pair[1]})")
                    print(f"Total twin prime pairs: {len(twin_primes)}")
                else:
                    print(f"No twin primes found between {start} and {end}")
                    
            except ValueError:
                print("Please enter valid integers!")
        
        elif choice == "5":
            try:
                start = int(input("Enter start range: "))
                end = int(input("Enter end range: "))
                
                prime_sum = 0
                prime_count = 0
                
                for num in range(start, end + 1):
                    if is_prime(num):
                        prime_sum += num
                        prime_count += 1
                
                if prime_count > 0:
                    print(f"Sum of primes between {start} and {end}: {prime_sum}")
                    print(f"Count of primes: {prime_count}")
                    print(f"Average of primes: {prime_sum / prime_count:.2f}")
                else:
                    print(f"No prime numbers found between {start} and {end}")
                    
            except ValueError:
                print("Please enter valid integers!")
        
        else:
            print("Invalid choice!")

# Run prime operations
prime_operations()
```

## Chapter Summary

In this chapter, you learned about:

### **Conditional Statements:**
1. **if**: Execute code based on a condition
2. **if-else**: Choose between two alternatives  
3. **if-elif-else**: Multiple conditional branches
4. **Nested conditions**: Conditions inside conditions
5. **Ternary operator**: Compact conditional expressions

### **Loops:**
1. **for loop**: Iterate over sequences (strings, lists, ranges)
2. **while loop**: Repeat while condition is true
3. **range()**: Generate number sequences
4. **enumerate()**: Get index and value pairs

### **Loop Control:**
1. **break**: Exit loop completely
2. **continue**: Skip current iteration
3. **pass**: Placeholder statement
4. **else clause**: Execute if loop completes normally

### **Advanced Concepts:**
1. **Nested loops**: Loops inside loops
2. **Pattern matching**: Modern switch-case alternative (Python 3.10+)

### **Key Programming Concepts:**
- **Input validation**: Always validate user input
- **Menu-driven programs**: Interactive applications
- **Error handling**: Use try-except for robust code
- **Code organization**: Break complex logic into smaller parts

### **Best Practices:**
- Always update loop variables to prevent infinite loops
- Use meaningful variable names
- Add comments for complex logic
- Validate input before processing
- Use appropriate loop type (for vs while)

### **Next Chapter Preview:**
In Chapter 3, we'll learn about **Functions** - how to create reusable blocks of code, pass parameters, return values, and understand scope and lifetime of variables.

---

**Practice the exercises to master control structures! They are fundamental to all programming logic.**
