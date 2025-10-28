# Chapter 5: File Handling and I/O

## Table of Contents
1. [Introduction to File Handling](#introduction-to-file-handling)
2. [Opening and Closing Files](#opening-and-closing-files)
3. [Reading Files](#reading-files)
4. [Writing Files](#writing-files)
5. [File Modes and Operations](#file-modes-and-operations)
6. [Context Managers (with statement)](#context-managers-with-statement)
7. [Working with Different File Formats](#working-with-different-file-formats)
8. [File and Directory Operations](#file-and-directory-operations)
9. [Error Handling in File Operations](#error-handling-in-file-operations)
10. [Practice Exercises](#practice-exercises)

## Introduction to File Handling

File handling allows programs to store and retrieve data persistently. Python provides built-in functions and methods to work with files efficiently.

### Why File Handling is Important:
- **Data Persistence**: Store data between program runs
- **Data Exchange**: Share data between different programs
- **Configuration**: Store application settings
- **Logging**: Record program activities
- **Data Processing**: Handle large datasets

### Common File Operations:
```python
# Basic file operations overview
print("Common File Operations:")
print("1. Creating files")
print("2. Reading from files")  
print("3. Writing to files")
print("4. Appending to files")
print("5. Modifying file content")
print("6. Deleting files")
print("7. Working with directories")
```

## Opening and Closing Files

### Basic File Opening
```python
# Opening a file
file = open("example.txt", "r")  # Open for reading
content = file.read()
file.close()  # Always close files!

print("File opened, read, and closed successfully")

# File opening syntax:
# open(filename, mode, buffering, encoding, errors, newline, closefd, opener)
```

### File Opening Modes
```python
# Different file modes
modes = {
    "r": "Read only (default)",
    "w": "Write only (overwrites existing file)",
    "a": "Append only", 
    "x": "Create new file (fails if exists)",
    "r+": "Read and write",
    "w+": "Write and read (overwrites existing)",
    "a+": "Append and read",
    
    # Binary modes (add 'b' to any mode)
    "rb": "Read binary",
    "wb": "Write binary",
    "ab": "Append binary",
    
    # Text mode (default, can add 't' explicitly)
    "rt": "Read text (explicit)",
    "wt": "Write text (explicit)"
}

print("File Opening Modes:")
for mode, description in modes.items():
    print(f"'{mode}': {description}")

# Examples of opening files with different modes
try:
    # Reading mode
    with open("sample.txt", "r") as file:
        content = file.read()
    
    # Writing mode (creates new file or overwrites)
    with open("output.txt", "w") as file:
        file.write("Hello, World!")
    
    # Appending mode
    with open("log.txt", "a") as file:
        file.write("New log entry\n")
    
    print("File operations completed successfully")
    
except FileNotFoundError:
    print("One or more files not found")
except PermissionError:
    print("Permission denied to access file")
```

### File Object Properties
```python
def demonstrate_file_properties():
    """Demonstrate file object properties and methods."""
    
    # Create a sample file first
    with open("demo.txt", "w") as file:
        file.write("Line 1\nLine 2\nLine 3\n")
    
    # Open and examine properties
    with open("demo.txt", "r") as file:
        print(f"File name: {file.name}")
        print(f"File mode: {file.mode}")
        print(f"File closed?: {file.closed}")
        print(f"File readable?: {file.readable()}")
        print(f"File writable?: {file.writable()}")
        print(f"File seekable?: {file.seekable()}")
    
    print(f"File closed after 'with' block?: {file.closed}")

demonstrate_file_properties()
```

## Reading Files

### Different Ways to Read Files

#### 1. Reading Entire File
```python
def read_entire_file():
    """Demonstrate reading entire file at once."""
    
    # Create sample file
    sample_content = """Python is a powerful programming language.
It is easy to learn and versatile.
Perfect for beginners and experts alike.
Used in web development, data science, AI, and more."""
    
    with open("sample_text.txt", "w") as file:
        file.write(sample_content)
    
    # Read entire file
    with open("sample_text.txt", "r") as file:
        content = file.read()
        print("=== Entire File Content ===")
        print(content)
        print(f"\nTotal characters: {len(content)}")

read_entire_file()
```

#### 2. Reading Line by Line
```python
def read_line_by_line():
    """Demonstrate different ways to read files line by line."""
    
    # Create sample file with multiple lines
    lines = [
        "First line of the file\n",
        "Second line with some data\n", 
        "Third line with numbers: 123\n",
        "Fourth line with symbols: @#$%\n",
        "Final line without newline"
    ]
    
    with open("multiline.txt", "w") as file:
        file.writelines(lines)
    
    print("=== Reading Line by Line ===")
    
    # Method 1: readline()
    print("\n1. Using readline():")
    with open("multiline.txt", "r") as file:
        line_number = 1
        while True:
            line = file.readline()
            if not line:  # End of file
                break
            print(f"Line {line_number}: {line.strip()}")
            line_number += 1
    
    # Method 2: readlines()
    print("\n2. Using readlines():")
    with open("multiline.txt", "r") as file:
        all_lines = file.readlines()
        for i, line in enumerate(all_lines, 1):
            print(f"Line {i}: {line.strip()}")
    
    # Method 3: Iterating over file object (most Pythonic)
    print("\n3. Iterating over file object:")
    with open("multiline.txt", "r") as file:
        for line_number, line in enumerate(file, 1):
            print(f"Line {line_number}: {line.strip()}")

read_line_by_line()
```

#### 3. Reading Specific Amounts
```python
def read_specific_amounts():
    """Demonstrate reading specific amounts of data."""
    
    # Create sample file
    content = "ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789"
    with open("alphabet.txt", "w") as file:
        file.write(content)
    
    print("=== Reading Specific Amounts ===")
    
    with open("alphabet.txt", "r") as file:
        # Read first 10 characters
        chunk1 = file.read(10)
        print(f"First 10 chars: '{chunk1}'")
        
        # Read next 5 characters
        chunk2 = file.read(5)  
        print(f"Next 5 chars: '{chunk2}'")
        
        # Check current position
        position = file.tell()
        print(f"Current file position: {position}")
        
        # Seek to beginning
        file.seek(0)
        print(f"After seek(0), position: {file.tell()}")
        
        # Read from position 20
        file.seek(20)
        chunk3 = file.read(10)
        print(f"From position 20, next 10 chars: '{chunk3}'")

read_specific_amounts()
```

### Reading Different File Types

#### Text Files with Different Encodings
```python
def handle_different_encodings():
    """Demonstrate handling different text encodings."""
    
    # Sample text with special characters
    text_with_unicode = "Hello! 🐍 Python supports Unicode: café, naïve, résumé"
    
    # Write with UTF-8 encoding
    with open("unicode_text.txt", "w", encoding="utf-8") as file:
        file.write(text_with_unicode)
    
    # Read with UTF-8 encoding
    with open("unicode_text.txt", "r", encoding="utf-8") as file:
        content = file.read()
        print("=== Unicode Content ===")
        print(content)
    
    # Demonstrate encoding issues
    try:
        # Try to read UTF-8 file with ASCII encoding
        with open("unicode_text.txt", "r", encoding="ascii") as file:
            content = file.read()
    except UnicodeDecodeError as e:
        print(f"\nEncoding error: {e}")
        print("Solution: Use correct encoding (utf-8)")
    
    # Safe reading with error handling
    with open("unicode_text.txt", "r", encoding="utf-8", errors="replace") as file:
        content = file.read()
        print(f"\nSafely read content: {content}")

handle_different_encodings()
```

#### Binary Files
```python
def read_binary_files():
    """Demonstrate reading binary files."""
    
    # Create a simple binary file
    binary_data = bytes([65, 66, 67, 68, 69])  # ASCII A, B, C, D, E
    
    with open("binary_file.bin", "wb") as file:
        file.write(binary_data)
    
    # Read binary file
    with open("binary_file.bin", "rb") as file:
        data = file.read()
        print("=== Binary File Content ===")
        print(f"Raw bytes: {data}")
        print(f"As integers: {list(data)}")
        print(f"As text: {data.decode('ascii')}")
    
    # Working with larger binary data
    import struct
    
    # Write structured binary data
    with open("structured.bin", "wb") as file:
        # Pack integers and floats into binary format
        data = struct.pack("iif", 42, 100, 3.14159)
        file.write(data)
    
    # Read structured binary data  
    with open("structured.bin", "rb") as file:
        data = file.read()
        # Unpack binary data back to Python objects
        integer1, integer2, float_val = struct.unpack("iif", data)
        print(f"\nStructured data: {integer1}, {integer2}, {float_val:.5f}")

read_binary_files()
```

## Writing Files

### Different Ways to Write Files

#### 1. Writing Text
```python
def write_text_files():
    """Demonstrate various ways to write text files."""
    
    print("=== Writing Text Files ===")
    
    # Method 1: write()
    with open("output1.txt", "w") as file:
        file.write("Hello, World!\n")
        file.write("This is line 2.\n")
        file.write("Python file handling is easy!")
    
    print("Created output1.txt using write()")
    
    # Method 2: writelines()
    lines = [
        "Line 1\n",
        "Line 2\n", 
        "Line 3\n"
    ]
    
    with open("output2.txt", "w") as file:
        file.writelines(lines)
    
    print("Created output2.txt using writelines()")
    
    # Method 3: print() to file
    with open("output3.txt", "w") as file:
        print("Using print() function", file=file)
        print("Multiple", "arguments", "separated", file=file)
        print(f"Formatted: {42}", file=file)
    
    print("Created output3.txt using print()")
    
    # Verify files were created
    for filename in ["output1.txt", "output2.txt", "output3.txt"]:
        with open(filename, "r") as file:
            print(f"\n{filename} contents:")
            print(file.read())

write_text_files()
```

#### 2. Appending to Files
```python
def demonstrate_appending():
    """Demonstrate appending to existing files."""
    
    # Create initial file
    with open("log_file.txt", "w") as file:
        file.write("Log started\n")
    
    # Append to file multiple times
    log_entries = [
        "User logged in",
        "Database connection established", 
        "Processing data...",
        "Task completed successfully",
        "User logged out"
    ]
    
    for entry in log_entries:
        with open("log_file.txt", "a") as file:
            from datetime import datetime
            timestamp = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
            file.write(f"[{timestamp}] {entry}\n")
    
    # Display final log file
    print("=== Log File Contents ===")
    with open("log_file.txt", "r") as file:
        print(file.read())

demonstrate_appending()
```

#### 3. Writing Formatted Data
```python
def write_formatted_data():
    """Demonstrate writing formatted data to files."""
    
    # Student data
    students = [
        {"name": "Alice Johnson", "age": 20, "grade": 95.5, "major": "Computer Science"},
        {"name": "Bob Smith", "age": 19, "grade": 87.2, "major": "Mathematics"},
        {"name": "Charlie Brown", "age": 21, "grade": 92.8, "major": "Physics"},
        {"name": "Diana Wilson", "age": 20, "grade": 89.1, "major": "Chemistry"}
    ]
    
    # Write formatted report
    with open("student_report.txt", "w") as file:
        file.write("STUDENT GRADE REPORT\n")
        file.write("=" * 60 + "\n")
        file.write(f"{'Name':<20} {'Age':<5} {'Grade':<8} {'Major':<15}\n")
        file.write("-" * 60 + "\n")
        
        for student in students:
            file.write(f"{student['name']:<20} {student['age']:<5} "
                      f"{student['grade']:<8.1f} {student['major']:<15}\n")
        
        # Summary statistics
        total_students = len(students)
        avg_grade = sum(s['grade'] for s in students) / total_students
        
        file.write("-" * 60 + "\n")
        file.write(f"Total Students: {total_students}\n")
        file.write(f"Average Grade: {avg_grade:.2f}\n")
    
    print("=== Student Report Generated ===")
    with open("student_report.txt", "r") as file:
        print(file.read())

write_formatted_data()
```

## File Modes and Operations

### Comprehensive File Mode Examples
```python
def demonstrate_file_modes():
    """Demonstrate different file modes with examples."""
    
    print("=== File Mode Demonstrations ===")
    
    # Prepare test content
    original_content = "Original line 1\nOriginal line 2\nOriginal line 3\n"
    
    # 1. 'w' mode - Write (overwrites existing)
    with open("test_modes.txt", "w") as file:
        file.write(original_content)
    print("1. Created file with 'w' mode")
    
    # 2. 'r' mode - Read only
    with open("test_modes.txt", "r") as file:
        content = file.read()
        print(f"2. Read with 'r' mode: {len(content)} characters")
    
    # 3. 'a' mode - Append
    with open("test_modes.txt", "a") as file:
        file.write("Appended line 4\n")
    print("3. Appended with 'a' mode")
    
    # 4. 'r+' mode - Read and write
    with open("test_modes.txt", "r+") as file:
        content = file.read()
        file.write("Added at end with r+\n")
        
        # Go back to beginning and overwrite
        file.seek(0)
        file.write("MODIFIED")  # This overwrites first 8 characters
    print("4. Modified with 'r+' mode")
    
    # 5. 'w+' mode - Write and read (truncates first)
    with open("test_w_plus.txt", "w+") as file:
        file.write("New content for w+ mode\n")
        file.seek(0)  # Go to beginning to read
        content = file.read()
        print(f"5. 'w+' mode content: {content.strip()}")
    
    # 6. 'a+' mode - Append and read
    with open("test_a_plus.txt", "w") as file:
        file.write("Initial content\n")
    
    with open("test_a_plus.txt", "a+") as file:
        file.write("Appended content\n")
        file.seek(0)  # Go to beginning to read
        content = file.read()
        print(f"6. 'a+' mode content:\n{content}")
    
    # Show final results
    print("\nFinal file contents:")
    with open("test_modes.txt", "r") as file:
        print("test_modes.txt:")
        print(file.read())

demonstrate_file_modes()
```

### File Position and Seeking
```python
def demonstrate_file_positioning():
    """Demonstrate file position management and seeking."""
    
    # Create a test file with known content
    content = "0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ"
    with open("position_test.txt", "w") as file:
        file.write(content)
    
    print("=== File Position and Seeking ===")
    
    with open("position_test.txt", "r") as file:
        # Initial position
        print(f"Initial position: {file.tell()}")
        
        # Read some characters
        chunk = file.read(10)
        print(f"Read '{chunk}', position now: {file.tell()}")
        
        # Seek to specific position
        file.seek(5)
        print(f"After seek(5), position: {file.tell()}")
        
        chunk = file.read(5)
        print(f"Read '{chunk}' from position 5")
        
        # Seek relative to current position
        file.seek(10, 1)  # 10 bytes from current position
        print(f"After seek(10, 1), position: {file.tell()}")
        
        # Seek from end of file
        file.seek(-5, 2)  # 5 bytes before end
        print(f"After seek(-5, 2), position: {file.tell()}")
        
        chunk = file.read()
        print(f"Read from near end: '{chunk}'")
        
        # Get file size
        file.seek(0, 2)  # Go to end
        file_size = file.tell()
        print(f"File size: {file_size} bytes")

demonstrate_file_positioning()
```

## Context Managers (with statement)

### Why Use Context Managers
```python
def demonstrate_context_managers():
    """Demonstrate the importance of context managers."""
    
    print("=== Context Managers ===")
    
    # BAD: Manual file handling (error-prone)
    def bad_file_handling():
        """Demonstrate problematic manual file handling."""
        try:
            file = open("manual_test.txt", "w")
            file.write("Some content")
            # What if an error occurs here?
            # file.close() might not be called!
            result = 10 / 0  # This will cause an error
        except ZeroDivisionError:
            print("Error occurred - file might not be closed!")
        finally:
            # We should close the file here, but it's easy to forget
            if 'file' in locals() and not file.closed:
                file.close()
    
    # GOOD: Using context managers (automatic cleanup)
    def good_file_handling():
        """Demonstrate proper file handling with context managers."""
        try:
            with open("context_test.txt", "w") as file:
                file.write("Some content")
                # Even if an error occurs here, file will be automatically closed
                # result = 10 / 0  # Uncomment to test error handling
            # File is automatically closed here
            print("File handled safely with context manager")
        except ZeroDivisionError:
            print("Error occurred - but file was still closed properly!")
    
    print("1. Demonstrating bad practice:")
    bad_file_handling()
    
    print("\n2. Demonstrating good practice:")
    good_file_handling()

demonstrate_context_managers()
```

### Multiple Files with Context Managers
```python
def multiple_files_context():
    """Demonstrate working with multiple files using context managers."""
    
    # Create source files
    with open("source1.txt", "w") as file:
        file.write("Content from source file 1\n")
    
    with open("source2.txt", "w") as file:
        file.write("Content from source file 2\n")
    
    # Method 1: Nested context managers
    print("=== Multiple Files - Nested Context ===")
    with open("source1.txt", "r") as file1:
        with open("source2.txt", "r") as file2:
            with open("merged.txt", "w") as output:
                output.write("=== Merged Content ===\n")
                output.write("From file 1:\n")
                output.write(file1.read())
                output.write("\nFrom file 2:\n")
                output.write(file2.read())
    
    # Method 2: Multiple context managers in one statement (Python 2.7+)
    print("Multiple Files - Single Statement:")
    with open("source1.txt", "r") as file1, \
         open("source2.txt", "r") as file2, \
         open("combined.txt", "w") as output:
        
        content1 = file1.read()
        content2 = file2.read()
        output.write(f"File 1: {content1}")
        output.write(f"File 2: {content2}")
    
    # Verify results
    with open("merged.txt", "r") as file:
        print("Merged file contents:")
        print(file.read())

multiple_files_context()
```

### Custom Context Managers
```python
def custom_context_managers():
    """Demonstrate creating custom context managers."""
    
    # Method 1: Using class with __enter__ and __exit__
    class FileManager:
        def __init__(self, filename, mode):
            self.filename = filename
            self.mode = mode
            self.file = None
        
        def __enter__(self):
            print(f"Opening {self.filename} in {self.mode} mode")
            self.file = open(self.filename, self.mode)
            return self.file
        
        def __exit__(self, exc_type, exc_val, exc_tb):
            print(f"Closing {self.filename}")
            if self.file:
                self.file.close()
            if exc_type:
                print(f"Exception occurred: {exc_type.__name__}: {exc_val}")
            return False  # Don't suppress exceptions
    
    # Method 2: Using contextlib.contextmanager decorator
    from contextlib import contextmanager
    
    @contextmanager
    def file_manager(filename, mode):
        print(f"Opening {filename} in {mode} mode")
        file = None
        try:
            file = open(filename, mode)
            yield file
        except Exception as e:
            print(f"Exception occurred: {e}")
            raise
        finally:
            if file:
                print(f"Closing {filename}")
                file.close()
    
    print("=== Custom Context Managers ===")
    
    # Using class-based context manager
    print("1. Class-based context manager:")
    with FileManager("custom1.txt", "w") as file:
        file.write("Using custom class context manager\n")
    
    # Using decorator-based context manager
    print("\n2. Decorator-based context manager:")
    with file_manager("custom2.txt", "w") as file:
        file.write("Using custom decorator context manager\n")
    
    # Verify files were created
    for filename in ["custom1.txt", "custom2.txt"]:
        with open(filename, "r") as file:
            print(f"{filename}: {file.read().strip()}")

custom_context_managers()
```

## Working with Different File Formats

### CSV Files
```python
import csv

def work_with_csv():
    """Demonstrate working with CSV files."""
    
    print("=== Working with CSV Files ===")
    
    # Sample data
    students = [
        ["Name", "Age", "Grade", "Major"],
        ["Alice Johnson", 20, 95.5, "Computer Science"],
        ["Bob Smith", 19, 87.2, "Mathematics"], 
        ["Charlie Brown", 21, 92.8, "Physics"],
        ["Diana Wilson", 20, 89.1, "Chemistry"]
    ]
    
    # Writing CSV file
    with open("students.csv", "w", newline="") as file:
        writer = csv.writer(file)
        writer.writerows(students)
    print("1. Created students.csv")
    
    # Reading CSV file
    print("2. Reading CSV file:")
    with open("students.csv", "r") as file:
        reader = csv.reader(file)
        for row_num, row in enumerate(reader):
            print(f"Row {row_num}: {row}")
    
    # Working with DictReader and DictWriter
    print("\n3. Using DictReader and DictWriter:")
    
    # Convert to dictionary format
    student_dicts = [
        {"name": "Eve Davis", "age": 22, "grade": 91.5, "major": "Biology"},
        {"name": "Frank Miller", "age": 19, "grade": 88.7, "major": "English"}
    ]
    
    # Write using DictWriter
    fieldnames = ["name", "age", "grade", "major"]
    with open("students_dict.csv", "w", newline="") as file:
        writer = csv.DictWriter(file, fieldnames=fieldnames)
        writer.writeheader()
        writer.writerows(student_dicts)
    
    # Read using DictReader
    with open("students_dict.csv", "r") as file:
        reader = csv.DictReader(file)
        print("CSV as dictionaries:")
        for row in reader:
            print(f"Name: {row['name']}, Grade: {row['grade']}")

work_with_csv()
```

### JSON Files
```python
import json

def work_with_json():
    """Demonstrate working with JSON files."""
    
    print("=== Working with JSON Files ===")
    
    # Sample data structure
    school_data = {
        "school_name": "Tech University",
        "location": "Silicon Valley",
        "students": [
            {
                "id": "S001",
                "name": "Alice Johnson",
                "age": 20,
                "grades": {"math": 95, "physics": 88, "chemistry": 92},
                "active": True
            },
            {
                "id": "S002", 
                "name": "Bob Smith",
                "age": 19,
                "grades": {"math": 87, "english": 91, "history": 85},
                "active": True
            }
        ],
        "teachers": {
            "T001": {"name": "Dr. Wilson", "subject": "Mathematics"},
            "T002": {"name": "Ms. Davis", "subject": "Physics"}
        }
    }
    
    # Writing JSON file
    with open("school_data.json", "w") as file:
        json.dump(school_data, file, indent=2)  # indent for pretty formatting
    print("1. Created school_data.json with pretty formatting")
    
    # Reading JSON file
    with open("school_data.json", "r") as file:
        loaded_data = json.load(file)
    
    print("2. Loaded JSON data:")
    print(f"School: {loaded_data['school_name']}")
    print(f"Location: {loaded_data['location']}")
    print(f"Number of students: {len(loaded_data['students'])}")
    
    # Working with JSON strings
    json_string = json.dumps(school_data, indent=2)
    print(f"3. JSON as string (first 200 chars):\n{json_string[:200]}...")
    
    # Parsing JSON string
    parsed_data = json.loads(json_string)
    print(f"4. Parsed back from string: {parsed_data['school_name']}")
    
    # Handling different data types in JSON
    complex_data = {
        "string": "Hello",
        "integer": 42,
        "float": 3.14159,
        "boolean": True,
        "null_value": None,
        "list": [1, 2, 3],
        "nested_object": {"key": "value"}
    }
    
    with open("complex_data.json", "w") as file:
        json.dump(complex_data, file, indent=2)
    
    print("5. Created complex_data.json with various data types")

work_with_json()
```

### Configuration Files (INI format)
```python
import configparser

def work_with_config():
    """Demonstrate working with configuration files."""
    
    print("=== Working with Configuration Files ===")
    
    # Create configuration
    config = configparser.ConfigParser()
    
    # Add sections and options
    config['DEFAULT'] = {
        'debug': 'False',
        'log_level': 'INFO'
    }
    
    config['database'] = {
        'host': 'localhost',
        'port': '5432',
        'username': 'admin',
        'password': 'secret123',
        'database_name': 'myapp_db'
    }
    
    config['web_server'] = {
        'host': '0.0.0.0',
        'port': '8080',
        'max_connections': '100'
    }
    
    # Write configuration file
    with open('app_config.ini', 'w') as file:
        config.write(file)
    
    print("1. Created app_config.ini")
    
    # Read configuration file
    config_reader = configparser.ConfigParser()
    config_reader.read('app_config.ini')
    
    print("2. Reading configuration:")
    print(f"Debug mode: {config_reader['DEFAULT']['debug']}")
    print(f"Database host: {config_reader['database']['host']}")
    print(f"Web server port: {config_reader['web_server']['port']}")
    
    # Get values with type conversion
    debug_mode = config_reader['DEFAULT'].getboolean('debug')
    db_port = config_reader['database'].getint('port')
    web_port = config_reader['web_server'].getint('port')
    
    print(f"\n3. With type conversion:")
    print(f"Debug (boolean): {debug_mode} ({type(debug_mode)})")
    print(f"DB port (int): {db_port} ({type(db_port)})")
    print(f"Web port (int): {web_port} ({type(web_port)})")
    
    # Show configuration file content
    with open('app_config.ini', 'r') as file:
        print("\n4. Configuration file contents:")
        print(file.read())

work_with_config()
```

## File and Directory Operations

### Working with Paths
```python
import os
from pathlib import Path

def work_with_paths():
    """Demonstrate path operations using os and pathlib."""
    
    print("=== Working with Paths ===")
    
    # Current working directory
    current_dir = os.getcwd()
    print(f"Current directory: {current_dir}")
    
    # Using os.path
    print("\n1. Using os.path:")
    file_path = os.path.join("data", "files", "example.txt")
    print(f"Joined path: {file_path}")
    print(f"Directory name: {os.path.dirname(file_path)}")
    print(f"Base name: {os.path.basename(file_path)}")
    print(f"File extension: {os.path.splitext(file_path)[1]}")
    
    # Using pathlib (modern approach)
    print("\n2. Using pathlib (recommended):")
    path = Path("data") / "files" / "example.txt"
    print(f"Path object: {path}")
    print(f"Parent directory: {path.parent}")
    print(f"File name: {path.name}")
    print(f"File stem: {path.stem}")
    print(f"File suffix: {path.suffix}")
    print(f"Absolute path: {path.absolute()}")
    
    # Check path properties
    print(f"Exists: {path.exists()}")
    print(f"Is file: {path.is_file()}")
    print(f"Is directory: {path.is_dir()}")

work_with_paths()
```

### Directory Operations
```python
import os
import shutil
from pathlib import Path

def directory_operations():
    """Demonstrate directory operations."""
    
    print("=== Directory Operations ===")
    
    # Create directories
    print("1. Creating directories:")
    
    # Create single directory
    Path("test_dir").mkdir(exist_ok=True)
    print("Created test_dir/")
    
    # Create nested directories
    Path("data/processed/2024").mkdir(parents=True, exist_ok=True)
    print("Created nested directories: data/processed/2024/")
    
    # List directory contents
    print("\n2. Listing directory contents:")
    current_files = list(Path(".").iterdir())
    print("Current directory contents:")
    for item in sorted(current_files):
        item_type = "DIR" if item.is_dir() else "FILE"
        print(f"  {item_type}: {item.name}")
    
    # Walk through directory tree
    print("\n3. Walking through directory tree:")
    for root, dirs, files in os.walk("."):
        level = root.replace(".", "").count(os.sep)
        indent = " " * 2 * level
        print(f"{indent}{os.path.basename(root)}/")
        subindent = " " * 2 * (level + 1)
        for file in files[:3]:  # Show only first 3 files
            print(f"{subindent}{file}")
        if len(files) > 3:
            print(f"{subindent}... and {len(files) - 3} more files")
    
    # Copy and move operations
    print("\n4. Copy and move operations:")
    
    # Create a test file
    test_file = Path("test_dir/sample.txt")
    test_file.write_text("This is a sample file for testing.")
    
    # Copy file
    shutil.copy2(test_file, "test_dir/sample_copy.txt")
    print("Copied sample.txt to sample_copy.txt")
    
    # Move/rename file
    shutil.move("test_dir/sample_copy.txt", "test_dir/renamed_sample.txt")
    print("Moved sample_copy.txt to renamed_sample.txt")
    
    # Copy entire directory
    if not Path("test_dir_backup").exists():
        shutil.copytree("test_dir", "test_dir_backup")
        print("Copied entire test_dir to test_dir_backup")

directory_operations()
```

### File Information and Metadata
```python
import os
import stat
from datetime import datetime
from pathlib import Path

def file_information():
    """Demonstrate getting file information and metadata."""
    
    print("=== File Information and Metadata ===")
    
    # Create a test file
    test_file = Path("file_info_test.txt")
    test_file.write_text("This file is used to demonstrate file information.")
    
    print(f"File: {test_file}")
    
    # Basic information
    print("\n1. Basic Information:")
    print(f"Exists: {test_file.exists()}")
    print(f"Is file: {test_file.is_file()}")
    print(f"Is directory: {test_file.is_dir()}")
    print(f"File size: {test_file.stat().st_size} bytes")
    
    # Timestamps
    print("\n2. Timestamps:")
    stat_info = test_file.stat()
    
    created_time = datetime.fromtimestamp(stat_info.st_ctime)
    modified_time = datetime.fromtimestamp(stat_info.st_mtime)
    accessed_time = datetime.fromtimestamp(stat_info.st_atime)
    
    print(f"Created: {created_time}")
    print(f"Modified: {modified_time}")
    print(f"Accessed: {accessed_time}")
    
    # File permissions
    print("\n3. File Permissions:")
    mode = stat_info.st_mode
    permissions = stat.filemode(mode)
    print(f"Permissions: {permissions}")
    
    # Check specific permissions
    readable = os.access(test_file, os.R_OK)
    writable = os.access(test_file, os.W_OK)
    executable = os.access(test_file, os.X_OK)
    
    print(f"Readable: {readable}")
    print(f"Writable: {writable}")
    print(f"Executable: {executable}")
    
    # Disk usage
    print("\n4. Disk Usage:")
    if hasattr(shutil, 'disk_usage'):  # Python 3.3+
        import shutil
        total, used, free = shutil.disk_usage(".")
        print(f"Total disk space: {total // (1024**3)} GB")
        print(f"Used disk space: {used // (1024**3)} GB")
        print(f"Free disk space: {free // (1024**3)} GB")

file_information()
```

## Error Handling in File Operations

### Common File Errors
```python
def handle_file_errors():
    """Demonstrate common file errors and how to handle them."""
    
    print("=== File Error Handling ===")
    
    # 1. FileNotFoundError
    print("1. Handling FileNotFoundError:")
    try:
        with open("nonexistent_file.txt", "r") as file:
            content = file.read()
    except FileNotFoundError:
        print("   File not found - creating it now")
        with open("nonexistent_file.txt", "w") as file:
            file.write("Created new file!")
    
    # 2. PermissionError
    print("\n2. Handling PermissionError:")
    try:
        # Try to write to a read-only location (this might not work on all systems)
        with open("/etc/test_file.txt", "w") as file:
            file.write("This will likely fail")
    except PermissionError:
        print("   Permission denied - using alternative location")
        with open("temp_file.txt", "w") as file:
            file.write("Using writable location instead")
    except Exception as e:
        print(f"   Other error: {e}")
    
    # 3. UnicodeDecodeError
    print("\n3. Handling UnicodeDecodeError:")
    # Create a file with non-UTF8 encoding
    with open("encoded_file.txt", "wb") as file:
        file.write("Café".encode("latin-1"))
    
    try:
        with open("encoded_file.txt", "r", encoding="utf-8") as file:
            content = file.read()
    except UnicodeDecodeError as e:
        print(f"   Unicode error: {e}")
        print("   Trying different encoding...")
        with open("encoded_file.txt", "r", encoding="latin-1") as file:
            content = file.read()
        print(f"   Success with latin-1: {content}")
    
    # 4. IsADirectoryError
    print("\n4. Handling IsADirectoryError:")
    Path("test_directory").mkdir(exist_ok=True)
    
    try:
        with open("test_directory", "r") as file:
            content = file.read()
    except IsADirectoryError:
        print("   Cannot read directory as file")
        print(f"   Directory contents: {list(Path('test_directory').iterdir())}")
    
    # 5. Comprehensive error handling function
    def safe_file_operation(filename, operation="read"):
        """Safely perform file operations with comprehensive error handling."""
        try:
            if operation == "read":
                with open(filename, "r") as file:
                    return file.read()
            elif operation == "write":
                with open(filename, "w") as file:
                    file.write("Safe operation completed")
                return "Write successful"
        
        except FileNotFoundError:
            return f"Error: File '{filename}' not found"
        except PermissionError:
            return f"Error: Permission denied for '{filename}'"
        except UnicodeDecodeError as e:
            return f"Error: Unicode decode error - {e}"
        except IsADirectoryError:
            return f"Error: '{filename}' is a directory, not a file"
        except OSError as e:
            return f"Error: OS error - {e}"
        except Exception as e:
            return f"Error: Unexpected error - {e}"
    
    print("\n5. Safe file operation examples:")
    print(f"   Reading existing file: {safe_file_operation('nonexistent_file.txt')}")
    print(f"   Reading missing file: {safe_file_operation('missing.txt')}")
    print(f"   Reading directory: {safe_file_operation('test_directory')}")

handle_file_errors()
```

### Robust File Processing
```python
def robust_file_processor():
    """Demonstrate robust file processing with proper error handling."""
    
    def process_log_file(filename):
        """Process a log file with robust error handling."""
        
        stats = {
            "total_lines": 0,
            "error_lines": 0,
            "warning_lines": 0,
            "info_lines": 0,
            "errors": []
        }
        
        try:
            with open(filename, "r", encoding="utf-8") as file:
                for line_num, line in enumerate(file, 1):
                    try:
                        stats["total_lines"] += 1
                        line = line.strip()
                        
                        if not line:  # Skip empty lines
                            continue
                        
                        # Categorize log lines
                        if "ERROR" in line.upper():
                            stats["error_lines"] += 1
                        elif "WARNING" in line.upper():
                            stats["warning_lines"] += 1
                        elif "INFO" in line.upper():
                            stats["info_lines"] += 1
                    
                    except Exception as e:
                        stats["errors"].append(f"Line {line_num}: {e}")
        
        except FileNotFoundError:
            stats["errors"].append(f"File '{filename}' not found")
        except PermissionError:
            stats["errors"].append(f"Permission denied: '{filename}'")
        except UnicodeDecodeError as e:
            stats["errors"].append(f"Unicode error: {e}")
        except Exception as e:
            stats["errors"].append(f"Unexpected error: {e}")
        
        return stats
    
    # Create sample log file
    log_content = """
2024-01-01 10:00:00 INFO Application started
2024-01-01 10:01:00 INFO User login: alice@example.com
2024-01-01 10:02:00 WARNING High memory usage detected
2024-01-01 10:03:00 ERROR Database connection failed
2024-01-01 10:04:00 INFO Retrying database connection
2024-01-01 10:05:00 ERROR Authentication timeout
2024-01-01 10:06:00 INFO System backup completed
""".strip()
    
    with open("sample.log", "w") as file:
        file.write(log_content)
    
    print("=== Robust File Processing ===")
    
    # Process the log file
    results = process_log_file("sample.log")
    
    print("Log file analysis results:")
    print(f"Total lines: {results['total_lines']}")
    print(f"Info lines: {results['info_lines']}")
    print(f"Warning lines: {results['warning_lines']}")
    print(f"Error lines: {results['error_lines']}")
    
    if results["errors"]:
        print("Processing errors:")
        for error in results["errors"]:
            print(f"  - {error}")
    else:
        print("No processing errors encountered")

robust_file_processor()
```

## Practice Exercises

### Exercise 1: File-Based Student Management System
```python
def student_file_management():
    """Complete student management system using file operations."""
    
    import json
    import csv
    from datetime import datetime
    from pathlib import Path
    
    # Create data directory
    data_dir = Path("student_data")
    data_dir.mkdir(exist_ok=True)
    
    students_file = data_dir / "students.json"
    grades_file = data_dir / "grades.csv"
    log_file = data_dir / "operations.log"
    
    def log_operation(message):
        """Log operations to file."""
        timestamp = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
        with open(log_file, "a") as file:
            file.write(f"[{timestamp}] {message}\n")
    
    def load_students():
        """Load students from JSON file."""
        if students_file.exists():
            try:
                with open(students_file, "r") as file:
                    return json.load(file)
            except (json.JSONDecodeError, FileNotFoundError):
                log_operation("Error loading students file, starting fresh")
        return {}
    
    def save_students(students):
        """Save students to JSON file."""
        try:
            with open(students_file, "w") as file:
                json.dump(students, file, indent=2)
            log_operation("Students data saved successfully")
        except Exception as e:
            log_operation(f"Error saving students: {e}")
    
    def add_student():
        """Add a new student."""
        students = load_students()
        
        student_id = input("Enter student ID: ").strip()
        if student_id in students:
            print("Student ID already exists!")
            return
        
        name = input("Enter student name: ").strip()
        age = int(input("Enter age: "))
        major = input("Enter major: ").strip()
        
        students[student_id] = {
            "name": name,
            "age": age,
            "major": major,
            "enrollment_date": datetime.now().strftime("%Y-%m-%d")
        }
        
        save_students(students)
        log_operation(f"Added student: {student_id} - {name}")
        print("Student added successfully!")
    
    def add_grade():
        """Add grade for a student."""
        students = load_students()
        
        if not students:
            print("No students found!")
            return
        
        student_id = input("Enter student ID: ").strip()
        if student_id not in students:
            print("Student not found!")
            return
        
        subject = input("Enter subject: ").strip()
        grade = float(input("Enter grade: "))
        
        # Append to CSV file
        with open(grades_file, "a", newline="") as file:
            writer = csv.writer(file)
            writer.writerow([
                student_id,
                students[student_id]["name"],
                subject,
                grade,
                datetime.now().strftime("%Y-%m-%d")
            ])
        
        log_operation(f"Added grade for {student_id}: {subject} = {grade}")
        print("Grade added successfully!")
    
    def generate_report():
        """Generate comprehensive student report."""
        students = load_students()
        
        if not students:
            print("No students found!")
            return
        
        # Read grades from CSV
        student_grades = {}
        if grades_file.exists():
            with open(grades_file, "r") as file:
                reader = csv.reader(file)
                for row in reader:
                    if len(row) >= 4:
                        sid, name, subject, grade = row[:4]
                        if sid not in student_grades:
                            student_grades[sid] = []
                        student_grades[sid].append((subject, float(grade)))
        
        # Generate report
        report_file = data_dir / "student_report.txt"
        with open(report_file, "w") as file:
            file.write("COMPREHENSIVE STUDENT REPORT\n")
            file.write("=" * 50 + "\n")
            file.write(f"Generated on: {datetime.now().strftime('%Y-%m-%d %H:%M:%S')}\n\n")
            
            for student_id, info in students.items():
                file.write(f"Student ID: {student_id}\n")
                file.write(f"Name: {info['name']}\n")
                file.write(f"Age: {info['age']}\n")
                file.write(f"Major: {info['major']}\n")
                file.write(f"Enrollment Date: {info['enrollment_date']}\n")
                
                if student_id in student_grades:
                    file.write("Grades:\n")
                    total_grade = 0
                    grade_count = 0
                    for subject, grade in student_grades[student_id]:
                        file.write(f"  {subject}: {grade}\n")
                        total_grade += grade
                        grade_count += 1
                    
                    if grade_count > 0:
                        average = total_grade / grade_count
                        file.write(f"Average Grade: {average:.2f}\n")
                else:
                    file.write("No grades recorded\n")
                
                file.write("-" * 30 + "\n\n")
        
        log_operation("Generated comprehensive report")
        print(f"Report generated: {report_file}")
        
        # Also display summary
        print("\nSummary:")
        print(f"Total students: {len(students)}")
        print(f"Students with grades: {len(student_grades)}")
    
    def backup_data():
        """Create backup of all data files."""
        backup_dir = Path("backups")
        backup_dir.mkdir(exist_ok=True)
        
        timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
        backup_folder = backup_dir / f"backup_{timestamp}"
        backup_folder.mkdir(exist_ok=True)
        
        import shutil
        
        # Copy data files
        for file_path in data_dir.glob("*"):
            if file_path.is_file():
                shutil.copy2(file_path, backup_folder)
        
        log_operation(f"Data backed up to {backup_folder}")
        print(f"Backup created: {backup_folder}")
    
    def view_logs():
        """Display recent log entries."""
        if not log_file.exists():
            print("No log file found!")
            return
        
        print("Recent Operations (last 10):")
        print("-" * 50)
        
        with open(log_file, "r") as file:
            lines = file.readlines()
            for line in lines[-10:]:  # Show last 10 entries
                print(line.strip())
    
    # Initialize files with headers if they don't exist
    if not grades_file.exists():
        with open(grades_file, "w", newline="") as file:
            writer = csv.writer(file)
            writer.writerow(["Student_ID", "Name", "Subject", "Grade", "Date"])
    
    # Main menu
    log_operation("System started")
    
    while True:
        print("\n" + "=" * 50)
        print("STUDENT FILE MANAGEMENT SYSTEM")
        print("=" * 50)
        print("1. Add Student")
        print("2. Add Grade")
        print("3. Generate Report")
        print("4. Backup Data")
        print("5. View Logs")
        print("6. Exit")
        
        choice = input("\nEnter choice (1-6): ").strip()
        
        try:
            if choice == "1":
                add_student()
            elif choice == "2":
                add_grade()
            elif choice == "3":
                generate_report()
            elif choice == "4":
                backup_data()
            elif choice == "5":
                view_logs()
            elif choice == "6":
                log_operation("System shutdown")
                print("Goodbye!")
                break
            else:
                print("Invalid choice!")
        
        except Exception as e:
            error_msg = f"Error in operation: {e}"
            log_operation(error_msg)
            print(error_msg)

# Run the student management system
student_file_management()
```

### Exercise 2: Log File Analyzer
```python
def log_file_analyzer():
    """Advanced log file analysis tool."""
    
    import re
    from collections import Counter, defaultdict
    from datetime import datetime
    import json
    
    def create_sample_logs():
        """Create sample log files for analysis."""
        
        log_entries = [
            "2024-01-01 08:00:00 INFO [AUTH] User alice@company.com logged in from 192.168.1.100",
            "2024-01-01 08:01:15 INFO [DB] Database connection established",
            "2024-01-01 08:02:30 WARNING [MEMORY] High memory usage: 85%",
            "2024-01-01 08:03:45 ERROR [DB] Connection timeout to database server",
            "2024-01-01 08:04:00 INFO [AUTH] User bob@company.com logged in from 192.168.1.101", 
            "2024-01-01 08:05:15 ERROR [NETWORK] Failed to connect to external API",
            "2024-01-01 08:06:30 WARNING [SECURITY] Multiple failed login attempts from 192.168.1.200",
            "2024-01-01 08:07:45 INFO [BACKUP] Automated backup started",
            "2024-01-01 08:08:00 ERROR [SECURITY] Potential brute force attack detected",
            "2024-01-01 08:09:15 INFO [BACKUP] Backup completed successfully",
            "2024-01-01 08:10:30 WARNING [DISK] Low disk space: 15% remaining",
            "2024-01-01 08:11:45 INFO [AUTH] User charlie@company.com logged in from 192.168.1.102",
            "2024-01-01 08:12:00 ERROR [DB] Query execution failed: timeout",
            "2024-01-01 08:13:15 WARNING [PERFORMANCE] Slow response time detected",
            "2024-01-01 08:14:30 INFO [SYSTEM] System health check completed"
        ]
        
        # Create main log file
        with open("application.log", "w") as file:
            file.write("\n".join(log_entries))
        
        # Create error-specific log
        error_entries = [entry for entry in log_entries if "ERROR" in entry]
        with open("errors.log", "w") as file:
            file.write("\n".join(error_entries))
        
        print("Sample log files created: application.log, errors.log")
    
    def parse_log_entry(line):
        """Parse a single log entry into components."""
        
        # Regular expression to parse log format
        pattern = r'(\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2}) (\w+) \[(\w+)\] (.+)'
        match = re.match(pattern, line.strip())
        
        if match:
            timestamp_str, level, component, message = match.groups()
            timestamp = datetime.strptime(timestamp_str, "%Y-%m-%d %H:%M:%S")
            
            return {
                "timestamp": timestamp,
                "level": level,
                "component": component,
                "message": message,
                "raw": line.strip()
            }
        return None
    
    def analyze_log_file(filename):
        """Analyze log file and return comprehensive statistics."""
        
        if not Path(filename).exists():
            return {"error": f"File {filename} not found"}
        
        analysis = {
            "total_entries": 0,
            "levels": Counter(),
            "components": Counter(),
            "hourly_distribution": defaultdict(int),
            "ip_addresses": Counter(),
            "users": Counter(),
            "errors": [],
            "warnings": [],
            "timeline": []
        }
        
        try:
            with open(filename, "r") as file:
                for line_num, line in enumerate(file, 1):
                    if not line.strip():
                        continue
                    
                    entry = parse_log_entry(line)
                    if not entry:
                        continue
                    
                    analysis["total_entries"] += 1
                    analysis["levels"][entry["level"]] += 1
                    analysis["components"][entry["component"]] += 1
                    
                    # Hourly distribution
                    hour = entry["timestamp"].hour
                    analysis["hourly_distribution"][hour] += 1
                    
                    # Extract IP addresses
                    ip_pattern = r'\b\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}\b'
                    ips = re.findall(ip_pattern, entry["message"])
                    for ip in ips:
                        analysis["ip_addresses"][ip] += 1
                    
                    # Extract user emails
                    email_pattern = r'\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}\b'
                    emails = re.findall(email_pattern, entry["message"])
                    for email in emails:
                        analysis["users"][email] += 1
                    
                    # Store errors and warnings
                    if entry["level"] == "ERROR":
                        analysis["errors"].append(entry)
                    elif entry["level"] == "WARNING":
                        analysis["warnings"].append(entry)
                    
                    # Timeline for graphing
                    analysis["timeline"].append({
                        "time": entry["timestamp"].strftime("%H:%M:%S"),
                        "level": entry["level"]
                    })
        
        except Exception as e:
            analysis["error"] = str(e)
        
        return analysis
    
    def generate_analysis_report(analysis, output_file="analysis_report.txt"):
        """Generate comprehensive analysis report."""
        
        with open(output_file, "w") as file:
            file.write("LOG FILE ANALYSIS REPORT\n")
            file.write("=" * 50 + "\n")
            file.write(f"Generated: {datetime.now().strftime('%Y-%m-%d %H:%M:%S')}\n\n")
            
            if "error" in analysis:
                file.write(f"ERROR: {analysis['error']}\n")
                return
            
            # Basic statistics
            file.write(f"BASIC STATISTICS\n")
            file.write("-" * 20 + "\n")
            file.write(f"Total log entries: {analysis['total_entries']}\n")
            file.write(f"Error count: {analysis['levels']['ERROR']}\n")
            file.write(f"Warning count: {analysis['levels']['WARNING']}\n")
            file.write(f"Info count: {analysis['levels']['INFO']}\n\n")
            
            # Log levels distribution
            file.write("LOG LEVELS DISTRIBUTION\n")
            file.write("-" * 25 + "\n")
            for level, count in analysis['levels'].most_common():
                percentage = (count / analysis['total_entries']) * 100
                file.write(f"{level:<10}: {count:>5} ({percentage:>5.1f}%)\n")
            file.write("\n")
            
            # Components analysis
            file.write("COMPONENTS ANALYSIS\n")
            file.write("-" * 20 + "\n")
            for component, count in analysis['components'].most_common():
                percentage = (count / analysis['total_entries']) * 100
                file.write(f"{component:<12}: {count:>5} ({percentage:>5.1f}%)\n")
            file.write("\n")
            
            # Hourly distribution
            file.write("HOURLY DISTRIBUTION\n")
            file.write("-" * 20 + "\n")
            for hour in sorted(analysis['hourly_distribution'].keys()):
                count = analysis['hourly_distribution'][hour]
                file.write(f"{hour:02d}:00-{hour:02d}:59: {count:>5} entries\n")
            file.write("\n")
            
            # Top IP addresses
            if analysis['ip_addresses']:
                file.write("TOP IP ADDRESSES\n")
                file.write("-" * 17 + "\n")
                for ip, count in analysis['ip_addresses'].most_common(10):
                    file.write(f"{ip:<15}: {count:>5} occurrences\n")
                file.write("\n")
            
            # Active users
            if analysis['users']:
                file.write("ACTIVE USERS\n")
                file.write("-" * 12 + "\n")
                for user, count in analysis['users'].most_common():
                    file.write(f"{user:<30}: {count:>3} activities\n")
                file.write("\n")
            
            # Recent errors
            if analysis['errors']:
                file.write("RECENT ERRORS (Last 5)\n")
                file.write("-" * 22 + "\n")
                for error in analysis['errors'][-5:]:
                    file.write(f"{error['timestamp'].strftime('%H:%M:%S')} [{error['component']}] {error['message']}\n")
                file.write("\n")
            
            # Warnings summary
            if analysis['warnings']:
                file.write("WARNING SUMMARY\n")
                file.write("-" * 15 + "\n")
                warning_types = Counter([w['message'].split(':')[0] for w in analysis['warnings']])
                for warning_type, count in warning_types.most_common():
                    file.write(f"{warning_type:<30}: {count:>3} occurrences\n")
        
        print(f"Analysis report generated: {output_file}")
    
    def export_analysis_json(analysis, output_file="analysis_data.json"):
        """Export analysis data to JSON for further processing."""
        
        # Convert Counter objects to regular dicts for JSON serialization
        json_data = {
            "total_entries": analysis["total_entries"],
            "levels": dict(analysis["levels"]),
            "components": dict(analysis["components"]),
            "hourly_distribution": dict(analysis["hourly_distribution"]),
            "ip_addresses": dict(analysis["ip_addresses"]),
            "users": dict(analysis["users"]),
            "error_count": len(analysis["errors"]),
            "warning_count": len(analysis["warnings"]),
            "analysis_timestamp": datetime.now().isoformat()
        }
        
        with open(output_file, "w") as file:
            json.dump(json_data, file, indent=2)
        
        print(f"Analysis data exported to JSON: {output_file}")
    
    def security_analysis(analysis):
        """Perform security-focused analysis."""
        
        security_report = {
            "suspicious_ips": [],
            "failed_logins": 0,
            "brute_force_attempts": 0,
            "security_warnings": len([w for w in analysis['warnings'] if 'SECURITY' in w['raw']])
        }
        
        # Analyze IP addresses for suspicious activity
        for ip, count in analysis['ip_addresses'].items():
            if count > 3:  # More than 3 activities might be suspicious
                security_report["suspicious_ips"].append((ip, count))
        
        # Count security-related events
        for error in analysis['errors']:
            if 'brute force' in error['message'].lower():
                security_report["brute_force_attempts"] += 1
            elif 'failed login' in error['message'].lower():
                security_report["failed_logins"] += 1
        
        # Generate security report
        with open("security_report.txt", "w") as file:
            file.write("SECURITY ANALYSIS REPORT\n")
            file.write("=" * 30 + "\n")
            file.write(f"Analysis Date: {datetime.now().strftime('%Y-%m-%d %H:%M:%S')}\n\n")
            
            file.write(f"Security Warnings: {security_report['security_warnings']}\n")
            file.write(f"Brute Force Attempts: {security_report['brute_force_attempts']}\n")
            file.write(f"Failed Logins: {security_report['failed_logins']}\n\n")
            
            if security_report["suspicious_ips"]:
                file.write("SUSPICIOUS IP ADDRESSES:\n")
                for ip, count in security_report["suspicious_ips"]:
                    file.write(f"  {ip}: {count} activities\n")
        
        print("Security analysis completed: security_report.txt")
    
    # Main execution
    print("=== LOG FILE ANALYZER ===")
    
    # Create sample logs
    create_sample_logs()
    
    # Analyze main log file
    print("\nAnalyzing application.log...")
    analysis = analyze_log_file("application.log")
    
    if "error" not in analysis:
        print(f"Analysis complete! Found {analysis['total_entries']} log entries")
        
        # Generate reports
        generate_analysis_report(analysis)
        export_analysis_json(analysis)
        security_analysis(analysis)
        
        # Display summary
        print(f"\nSUMMARY:")
        print(f"Total entries: {analysis['total_entries']}")
        print(f"Errors: {analysis['levels']['ERROR']}")
        print(f"Warnings: {analysis['levels']['WARNING']}")
        print(f"Unique IPs: {len(analysis['ip_addresses'])}")
        print(f"Active users: {len(analysis['users'])}")
        
    else:
        print(f"Analysis failed: {analysis['error']}")

# Run the log analyzer
log_file_analyzer()
```

## Chapter Summary

In this chapter, you mastered **File Handling and I/O** - a crucial skill for data persistence and processing:

### **Key File Operations:**

1. **Opening and Closing Files:**
   - File modes: r, w, a, x, r+, w+, a+, rb, wb, ab
   - Always close files or use context managers
   - File object properties and methods

2. **Reading Files:**
   - `read()`: Entire file or specific bytes
   - `readline()`: Single line at a time
   - `readlines()`: All lines as list
   - Iteration: Most Pythonic approach

3. **Writing Files:**
   - `write()`: Write string to file
   - `writelines()`: Write list of strings
   - `print()`: Direct printing to file
   - Appending vs overwriting

4. **Context Managers:**
   - `with` statement for automatic cleanup
   - Custom context managers
   - Multiple file handling

### **File Formats:**

| Format | Use Case | Python Module |
|--------|----------|---------------|
| **Text** | Human-readable data | Built-in `open()` |
| **CSV** | Tabular data | `csv` module |
| **JSON** | Structured data exchange | `json` module |
| **INI** | Configuration files | `configparser` |
| **Binary** | Non-text data | `open()` with 'b' mode |

### **Advanced Operations:**
- **Path handling**: `os.path` vs `pathlib` (prefer pathlib)
- **Directory operations**: Create, list, copy, move
- **File metadata**: Size, timestamps, permissions
- **Error handling**: FileNotFoundError, PermissionError, UnicodeDecodeError

### **Best Practices:**

1. **Always use context managers** (`with` statement)
2. **Handle exceptions** gracefully
3. **Specify encoding** explicitly for text files
4. **Use pathlib** for modern path operations
5. **Validate file operations** before processing
6. **Log operations** for debugging and auditing
7. **Backup important data** before modifications

### **Error Handling Strategy:**
```python
try:
    with open("file.txt", "r", encoding="utf-8") as file:
        content = file.read()
except FileNotFoundError:
    # Handle missing file
except PermissionError:
    # Handle access denied
except UnicodeDecodeError:
    # Handle encoding issues
except Exception as e:
    # Handle unexpected errors
```

### **Common Patterns:**

- **Configuration management**: JSON/INI for settings
- **Data processing**: CSV for spreadsheet data
- **Logging**: Append-mode for continuous logging
- **Backup/archiving**: Copy operations with timestamps
- **Data analysis**: Read large files in chunks

### **Performance Tips:**
- Use appropriate file modes for your needs
- Read large files line by line to save memory
- Use binary mode for non-text files
- Buffer operations when writing many small pieces

### **Next Chapter Preview:**
In Chapter 6, we'll explore **Object-Oriented Programming** - classes, objects, inheritance, and encapsulation - the foundation of modern software design.

---

**File handling is essential for real-world applications. Practice with different formats and error scenarios!**
