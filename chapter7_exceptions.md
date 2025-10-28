# Chapter 7: Exception Handling

## Table of Contents
1. [Introduction to Exception Handling](#introduction-to-exception-handling)
2. [Types of Errors](#types-of-errors)
3. [Try-Except Block](#try-except-block)
4. [Handling Multiple Exceptions](#handling-multiple-exceptions)
5. [Else and Finally Clauses](#else-and-finally-clauses)
6. [Raising Custom Exceptions](#raising-custom-exceptions)
7. [Custom Exception Classes](#custom-exception-classes)
8. [Exception Propagation](#exception-propagation)
9. [Debugging and Logging](#debugging-and-logging)
10. [Best Practices](#best-practices)
11. [Practice Exercises](#practice-exercises)

## Introduction to Exception Handling

Exception handling is a programming construct that allows you to gracefully handle runtime errors and unexpected situations in your code. Instead of letting your program crash, you can catch errors and respond appropriately.

### Why Exception Handling is Important:
- **Prevents program crashes** from unexpected errors
- **Provides graceful error recovery** mechanisms
- **Improves user experience** with meaningful error messages
- **Enables robust application development**
- **Facilitates debugging** by providing error information

### Basic Concept:
```python
# Without exception handling - program crashes
def divide_without_handling(a, b):
    return a / b

# This will crash the program
# result = divide_without_handling(10, 0)  # ZeroDivisionError

# With exception handling - graceful error handling
def divide_with_handling(a, b):
    try:
        result = a / b
        return result
    except ZeroDivisionError:
        print("Error: Cannot divide by zero!")
        return None

# This won't crash the program
result = divide_with_handling(10, 0)  # Prints error message
print(f"Result: {result}")  # Result: None
```

## Types of Errors

### 1. Syntax Errors
```python
# Syntax errors occur when Python can't parse the code
# These are caught before the program runs

# Examples of syntax errors:
# print("Hello World"  # Missing closing parenthesis
# if x = 5:            # Should be == or :
# def function()       # Missing colon

# These must be fixed before the program can run
```

### 2. Runtime Exceptions
```python
# Runtime exceptions occur during program execution

# Common built-in exceptions:

# ZeroDivisionError
try:
    result = 10 / 0
except ZeroDivisionError as e:
    print(f"Division by zero: {e}")

# ValueError
try:
    number = int("hello")
except ValueError as e:
    print(f"Value error: {e}")

# TypeError
try:
    result = "hello" + 5
except TypeError as e:
    print(f"Type error: {e}")

# IndexError
try:
    my_list = [1, 2, 3]
    print(my_list[10])
except IndexError as e:
    print(f"Index error: {e}")

# KeyError
try:
    my_dict = {"name": "Alice"}
    print(my_dict["age"])
except KeyError as e:
    print(f"Key error: {e}")

# FileNotFoundError
try:
    with open("nonexistent_file.txt", "r") as file:
        content = file.read()
except FileNotFoundError as e:
    print(f"File error: {e}")

# AttributeError
try:
    my_string = "hello"
    my_string.append("world")  # Strings don't have append method
except AttributeError as e:
    print(f"Attribute error: {e}")
```

## Try-Except Block

### Basic Syntax
```python
# Basic try-except structure
def safe_division(a, b):
    try:
        # Code that might raise an exception
        result = a / b
        print(f"{a} / {b} = {result}")
        return result
    except ZeroDivisionError:
        # Code to handle the specific exception
        print("Error: Cannot divide by zero!")
        return None

# Test the function
safe_division(10, 2)   # Normal operation
safe_division(10, 0)   # Exception handling

# Catching the exception object
def detailed_division(a, b):
    try:
        result = a / b
        return result
    except ZeroDivisionError as error:
        print(f"Division error occurred: {error}")
        print(f"Error type: {type(error).__name__}")
        return None

detailed_division(15, 0)
```

### Exception Information
```python
import sys
import traceback

def demonstrate_exception_info():
    try:
        # Simulate a complex operation that might fail
        numbers = [1, 2, 3]
        index = 5
        value = numbers[index]
        
    except Exception as e:
        # Get detailed exception information
        print("Exception Details:")
        print(f"Exception Type: {type(e).__name__}")
        print(f"Exception Message: {str(e)}")
        print(f"Exception Args: {e.args}")
        
        # Get traceback information
        exc_type, exc_value, exc_traceback = sys.exc_info()
        print(f"\nTraceback Information:")
        print(f"File: {exc_traceback.tb_frame.f_code.co_filename}")
        print(f"Line Number: {exc_traceback.tb_lineno}")
        print(f"Function: {exc_traceback.tb_frame.f_code.co_name}")
        
        # Print formatted traceback
        print(f"\nFormatted Traceback:")
        traceback.print_exc()

demonstrate_exception_info()
```

## Handling Multiple Exceptions

### Multiple Except Blocks
```python
def process_user_input():
    try:
        # Get user input
        user_input = input("Enter a number: ")
        
        # Convert to integer
        number = int(user_input)
        
        # Perform division
        result = 100 / number
        
        # Access list element
        my_list = [1, 2, 3]
        element = my_list[number]
        
        print(f"Success! Result: {result}, Element: {element}")
        
    except ValueError:
        print("Error: Please enter a valid number!")
    except ZeroDivisionError:
        print("Error: Cannot divide by zero!")
    except IndexError:
        print("Error: Number is too large for list access!")
    except KeyboardInterrupt:
        print("\nOperation cancelled by user.")
    except Exception as e:
        print(f"Unexpected error occurred: {e}")

# Test with different inputs
# process_user_input()  # Try: "abc", "0", "10", Ctrl+C
```

### Multiple Exceptions in One Block
```python
def file_operations(filename):
    try:
        # Multiple operations that might fail
        with open(filename, 'r') as file:
            content = file.read()
            
        lines = content.split('\n')
        first_line = lines[0]
        number = int(first_line)
        result = 100 / number
        
        return result
        
    except (FileNotFoundError, PermissionError) as file_error:
        print(f"File operation failed: {file_error}")
        return None
        
    except (ValueError, IndexError) as data_error:
        print(f"Data processing failed: {data_error}")
        return None
        
    except ZeroDivisionError:
        print("Mathematical error: Division by zero")
        return None

# Test the function
result = file_operations("test_file.txt")
print(f"Result: {result}")
```

### Exception Hierarchy
```python
def demonstrate_exception_hierarchy():
    """Demonstrate how exception hierarchy affects catching"""
    
    def test_exception_catching(exception_to_raise):
        try:
            if exception_to_raise == "value":
                int("not_a_number")
            elif exception_to_raise == "zero":
                1 / 0
            elif exception_to_raise == "index":
                [][0]
            elif exception_to_raise == "key":
                {}["nonexistent"]
                
        except ValueError:
            print("Caught ValueError")
        except ZeroDivisionError:
            print("Caught ZeroDivisionError")
        except LookupError:  # Parent class of IndexError and KeyError
            print("Caught LookupError (parent of IndexError and KeyError)")
        except ArithmeticError:  # Parent class of ZeroDivisionError
            print("Caught ArithmeticError")
        except Exception:  # Parent of all exceptions
            print("Caught generic Exception")
    
    # Test different exceptions
    print("Testing exception hierarchy:")
    test_exception_catching("value")  # ValueError
    test_exception_catching("zero")   # ZeroDivisionError
    test_exception_catching("index")  # IndexError -> LookupError
    test_exception_catching("key")    # KeyError -> LookupError

demonstrate_exception_hierarchy()
```

## Else and Finally Clauses

### Try-Except-Else-Finally
```python
def complete_exception_handling(filename):
    """Demonstrate all parts of exception handling"""
    file_handle = None
    
    try:
        print(f"Attempting to open file: {filename}")
        file_handle = open(filename, 'r')
        content = file_handle.read()
        print(f"File content length: {len(content)} characters")
        
        # Simulate processing
        lines = content.split('\n')
        if len(lines) > 0:
            first_number = int(lines[0])
            result = 100 / first_number
            return result
        
    except FileNotFoundError:
        print("Error: File not found!")
        return None
        
    except ValueError:
        print("Error: First line is not a valid number!")
        return None
        
    except ZeroDivisionError:
        print("Error: First line contains zero!")
        return None
        
    else:
        # Executes only if no exception occurred
        print("File processed successfully!")
        
    finally:
        # Always executes, regardless of exceptions
        if file_handle:
            print("Closing file handle")
            file_handle.close()
        print("Cleanup completed")

# Create test file
with open("test_numbers.txt", "w") as f:
    f.write("5\n10\n15\n")

# Test the function
print("=== Test 1: Valid file ===")
result = complete_exception_handling("test_numbers.txt")
print(f"Result: {result}\n")

print("=== Test 2: Nonexistent file ===")
result = complete_exception_handling("nonexistent.txt")
print(f"Result: {result}\n")

# Create file with invalid content
with open("invalid_numbers.txt", "w") as f:
    f.write("not_a_number\n10\n15\n")

print("=== Test 3: Invalid content ===")
result = complete_exception_handling("invalid_numbers.txt")
print(f"Result: {result}")
```

### Context Managers vs Finally
```python
# Using finally for cleanup
def file_processing_with_finally(filename):
    file_handle = None
    try:
        file_handle = open(filename, 'r')
        content = file_handle.read()
        # Process content
        return content.upper()
    except FileNotFoundError:
        print("File not found!")
        return None
    finally:
        if file_handle:
            file_handle.close()

# Better approach: Using context manager (with statement)
def file_processing_with_context_manager(filename):
    try:
        with open(filename, 'r') as file_handle:
            content = file_handle.read()
            # Process content
            return content.upper()
        # File is automatically closed here
    except FileNotFoundError:
        print("File not found!")
        return None

# The context manager approach is cleaner and more reliable
```

## Raising Custom Exceptions

### Using raise Statement
```python
def validate_age(age):
    """Validate age input and raise exceptions for invalid values"""
    
    if not isinstance(age, int):
        raise TypeError("Age must be an integer")
    
    if age < 0:
        raise ValueError("Age cannot be negative")
    
    if age > 150:
        raise ValueError("Age cannot be greater than 150")
    
    return True

def test_age_validation():
    """Test age validation with different inputs"""
    
    test_ages = [25, -5, 200, "thirty", 3.14]
    
    for age in test_ages:
        try:
            validate_age(age)
            print(f"Age {age} is valid")
        except TypeError as e:
            print(f"Type error for {age}: {e}")
        except ValueError as e:
            print(f"Value error for {age}: {e}")

test_age_validation()

# Re-raising exceptions
def process_data(data):
    """Process data and re-raise exceptions with additional context"""
    try:
        # Some processing that might fail
        result = int(data) / len(data)
        return result
    except Exception as e:
        print(f"Error processing data '{data}': {e}")
        # Re-raise the same exception
        raise

def handle_processing():
    """Handle data processing with re-raised exceptions"""
    try:
        result = process_data("abc")
    except TypeError as e:
        print(f"Caught re-raised exception: {e}")

handle_processing()
```

### Exception Chaining
```python
def demonstrate_exception_chaining():
    """Demonstrate exception chaining with 'from' keyword"""
    
    def convert_and_process(value):
        try:
            # First operation that might fail
            number = int(value)
        except ValueError as e:
            # Chain this exception to a more specific one
            raise ValueError(f"Cannot convert '{value}' to process") from e
        
        try:
            # Second operation that might fail
            result = 100 / number
        except ZeroDivisionError as e:
            # Chain this exception
            raise RuntimeError(f"Processing failed for value {number}") from e
        
        return result
    
    # Test exception chaining
    test_values = ["abc", "0", "5"]
    
    for value in test_values:
        try:
            result = convert_and_process(value)
            print(f"Successfully processed {value}: {result}")
        except Exception as e:
            print(f"Failed to process {value}:")
            print(f"  Exception: {e}")
            if e.__cause__:
                print(f"  Caused by: {e.__cause__}")
            print()

demonstrate_exception_chaining()
```

## Custom Exception Classes

### Basic Custom Exceptions
```python
# Define custom exception classes
class ValidationError(Exception):
    """Custom exception for validation errors"""
    pass

class EmailValidationError(ValidationError):
    """Specific exception for email validation"""
    pass

class PasswordValidationError(ValidationError):
    """Specific exception for password validation"""
    pass

def validate_email(email):
    """Validate email format"""
    if not isinstance(email, str):
        raise EmailValidationError("Email must be a string")
    
    if "@" not in email:
        raise EmailValidationError("Email must contain '@' symbol")
    
    if "." not in email.split("@")[1]:
        raise EmailValidationError("Email domain must contain a dot")
    
    return True

def validate_password(password):
    """Validate password strength"""
    if not isinstance(password, str):
        raise PasswordValidationError("Password must be a string")
    
    if len(password) < 8:
        raise PasswordValidationError("Password must be at least 8 characters long")
    
    if not any(c.isdigit() for c in password):
        raise PasswordValidationError("Password must contain at least one digit")
    
    if not any(c.isupper() for c in password):
        raise PasswordValidationError("Password must contain at least one uppercase letter")
    
    return True

def create_user_account(email, password):
    """Create user account with validation"""
    try:
        validate_email(email)
        validate_password(password)
        
        print(f"Account created successfully for {email}")
        return True
        
    except EmailValidationError as e:
        print(f"Email validation failed: {e}")
        return False
        
    except PasswordValidationError as e:
        print(f"Password validation failed: {e}")
        return False

# Test user account creation
test_accounts = [
    ("valid@example.com", "SecurePass123"),
    ("invalid-email", "SecurePass123"),
    ("valid@example.com", "weak"),
    ("valid@example.com", "nodigits"),
]

for email, password in test_accounts:
    print(f"\nTesting: {email}, {password}")
    create_user_account(email, password)
```

### Advanced Custom Exceptions
```python
class BankingError(Exception):
    """Base class for banking-related errors"""
    
    def __init__(self, message, account_number=None, transaction_id=None):
        super().__init__(message)
        self.account_number = account_number
        self.transaction_id = transaction_id
        self.timestamp = datetime.now()
    
    def __str__(self):
        base_message = super().__str__()
        details = []
        
        if self.account_number:
            details.append(f"Account: {self.account_number}")
        if self.transaction_id:
            details.append(f"Transaction: {self.transaction_id}")
        
        if details:
            return f"{base_message} ({', '.join(details)})"
        return base_message

class InsufficientFundsError(BankingError):
    """Exception raised when account has insufficient funds"""
    
    def __init__(self, message, account_number, requested_amount, available_balance):
        super().__init__(message, account_number)
        self.requested_amount = requested_amount
        self.available_balance = available_balance
    
    def __str__(self):
        base_message = super().__str__()
        return f"{base_message} - Requested: ${self.requested_amount}, Available: ${self.available_balance}"

class AccountNotFoundError(BankingError):
    """Exception raised when account is not found"""
    pass

class InvalidTransactionError(BankingError):
    """Exception raised for invalid transactions"""
    pass

class BankAccount:
    """Bank account class with exception handling"""
    
    def __init__(self, account_number, initial_balance=0):
        self.account_number = account_number
        self.balance = initial_balance
        self.transaction_count = 0
    
    def withdraw(self, amount):
        """Withdraw money with proper exception handling"""
        self.transaction_count += 1
        transaction_id = f"TXN{self.transaction_count:04d}"
        
        try:
            # Validate transaction
            if amount <= 0:
                raise InvalidTransactionError(
                    "Withdrawal amount must be positive",
                    self.account_number,
                    transaction_id
                )
            
            if amount > self.balance:
                raise InsufficientFundsError(
                    "Insufficient funds for withdrawal",
                    self.account_number,
                    amount,
                    self.balance
                )
            
            # Process withdrawal
            self.balance -= amount
            print(f"Withdrawal successful: ${amount}")
            print(f"New balance: ${self.balance}")
            return transaction_id
            
        except BankingError:
            # Re-raise banking errors
            raise
        except Exception as e:
            # Wrap unexpected errors
            raise BankingError(
                f"Unexpected error during withdrawal: {e}",
                self.account_number,
                transaction_id
            )

# Test the banking system
from datetime import datetime

def test_banking_system():
    """Test the banking system with various scenarios"""
    
    account = BankAccount("ACC123", 1000)
    
    test_scenarios = [
        ("Valid withdrawal", 200),
        ("Invalid amount", -50),
        ("Insufficient funds", 2000),
        ("Another valid withdrawal", 300),
    ]
    
    for description, amount in test_scenarios:
        print(f"\n=== {description} ===")
        try:
            transaction_id = account.withdraw(amount)
            print(f"Transaction ID: {transaction_id}")
        except InsufficientFundsError as e:
            print(f"Insufficient funds error: {e}")
        except InvalidTransactionError as e:
            print(f"Invalid transaction: {e}")
        except BankingError as e:
            print(f"Banking error: {e}")
        except Exception as e:
            print(f"Unexpected error: {e}")

test_banking_system()
```

## Exception Propagation

### Understanding Exception Flow
```python
def level_3_function():
    """Deepest level function that raises an exception"""
    print("Entering level 3 function")
    numbers = [1, 2, 3]
    return numbers[10]  # This will raise IndexError

def level_2_function():
    """Middle level function that calls level 3"""
    print("Entering level 2 function")
    try:
        result = level_3_function()
        return result
    except IndexError:
        print("Caught IndexError in level 2")
        # Re-raise the exception to propagate it up
        raise

def level_1_function():
    """Top level function that calls level 2"""
    print("Entering level 1 function")
    try:
        result = level_2_function()
        return result
    except Exception as e:
        print(f"Caught exception in level 1: {type(e).__name__}: {e}")
        return None
    finally:
        print("Level 1 cleanup")

def demonstrate_propagation():
    """Demonstrate exception propagation through call stack"""
    print("Starting exception propagation demo")
    result = level_1_function()
    print(f"Final result: {result}")
    print("Demo completed\n")

demonstrate_propagation()

# Exception propagation with different handling strategies
def function_a():
    """Function that catches and handles exception"""
    try:
        return 1 / 0
    except ZeroDivisionError:
        print("Function A: Handled division by zero")
        return 0

def function_b():
    """Function that catches, logs, and re-raises exception"""
    try:
        return 1 / 0
    except ZeroDivisionError as e:
        print(f"Function B: Logged exception: {e}")
        raise  # Re-raise the exception

def function_c():
    """Function that doesn't handle the exception"""
    return 1 / 0  # Exception propagates to caller

def test_propagation_strategies():
    """Test different exception propagation strategies"""
    
    print("=== Strategy 1: Handle and recover ===")
    result = function_a()
    print(f"Result: {result}\n")
    
    print("=== Strategy 2: Log and re-raise ===")
    try:
        result = function_b()
    except ZeroDivisionError:
        print("Caller handled re-raised exception")
        result = None
    print(f"Result: {result}\n")
    
    print("=== Strategy 3: Let it propagate ===")
    try:
        result = function_c()
    except ZeroDivisionError:
        print("Caller handled propagated exception")
        result = None
    print(f"Result: {result}")

test_propagation_strategies()
```

## Debugging and Logging

### Using Logging for Exception Tracking
```python
import logging
import traceback
from datetime import datetime

# Configure logging
logging.basicConfig(
    level=logging.DEBUG,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
    handlers=[
        logging.FileHandler('application.log'),
        logging.StreamHandler()
    ]
)

logger = logging.getLogger(__name__)

class DataProcessor:
    """Class demonstrating exception logging"""
    
    def __init__(self):
        self.processed_count = 0
        self.error_count = 0
    
    def process_item(self, item):
        """Process a single item with comprehensive logging"""
        try:
            logger.info(f"Processing item: {item}")
            
            # Validate input
            if item is None:
                raise ValueError("Item cannot be None")
            
            # Convert to number
            number = float(item)
            
            # Perform calculation
            result = 100 / number
            
            self.processed_count += 1
            logger.info(f"Successfully processed item {item}: result = {result}")
            return result
            
        except ValueError as e:
            self.error_count += 1
            logger.error(f"ValueError processing item {item}: {e}")
            raise
            
        except ZeroDivisionError as e:
            self.error_count += 1
            logger.error(f"ZeroDivisionError processing item {item}: {e}")
            raise
            
        except Exception as e:
            self.error_count += 1
            logger.critical(f"Unexpected error processing item {item}: {e}")
            # Log full traceback for debugging
            logger.critical(f"Full traceback:\n{traceback.format_exc()}")
            raise
    
    def process_batch(self, items):
        """Process a batch of items with error recovery"""
        results = []
        
        logger.info(f"Starting batch processing of {len(items)} items")
        
        for i, item in enumerate(items):
            try:
                result = self.process_item(item)
                results.append(result)
                
            except ValueError:
                logger.warning(f"Skipping invalid item at index {i}: {item}")
                results.append(None)
                
            except ZeroDivisionError:
                logger.warning(f"Skipping zero value at index {i}: {item}")
                results.append(None)
                
            except Exception:
                logger.error(f"Fatal error at index {i}: {item}")
                # For critical errors, we might want to stop processing
                break
        
        logger.info(f"Batch processing completed. Success: {self.processed_count}, Errors: {self.error_count}")
        return results
    
    def get_statistics(self):
        """Get processing statistics"""
        total = self.processed_count + self.error_count
        success_rate = (self.processed_count / total * 100) if total > 0 else 0
        
        return {
            'processed': self.processed_count,
            'errors': self.error_count,
            'total': total,
            'success_rate': success_rate
        }

# Test the data processor
def test_logging_demo():
    """Demonstrate exception logging"""
    
    processor = DataProcessor()
    
    # Test data with various scenarios
    test_data = [5, 10, 0, "invalid", None, 2.5, "abc", 7.5]
    
    print("Processing test data with logging...")
    results = processor.process_batch(test_data)
    
    print(f"\nResults: {results}")
    
    # Display statistics
    stats = processor.get_statistics()
    print(f"\nProcessing Statistics:")
    for key, value in stats.items():
        if key == 'success_rate':
            print(f"  {key}: {value:.1f}%")
        else:
            print(f"  {key}: {value}")

test_logging_demo()
```

### Exception Context Managers
```python
import contextlib
import sys

@contextlib.contextmanager
def error_handler(operation_name):
    """Context manager for consistent error handling"""
    try:
        print(f"Starting operation: {operation_name}")
        yield
        print(f"Operation completed successfully: {operation_name}")
    except Exception as e:
        print(f"Error in operation '{operation_name}': {type(e).__name__}: {e}")
        # Log the error (in real application)
        logger.error(f"Operation '{operation_name}' failed: {e}")
        # Decide whether to re-raise or handle
        raise

def risky_operation_1():
    """Operation that might fail"""
    return 10 / 0

def risky_operation_2():
    """Another operation that might fail"""
    return int("not_a_number")

# Use the error handler context manager
def test_error_context_manager():
    """Test the error handler context manager"""
    
    # Operation 1
    try:
        with error_handler("Division Operation"):
            result = risky_operation_1()
            print(f"Result: {result}")
    except ZeroDivisionError:
        print("Handled division by zero error\n")
    
    # Operation 2
    try:
        with error_handler("Conversion Operation"):
            result = risky_operation_2()
            print(f"Result: {result}")
    except ValueError:
        print("Handled value error\n")
    
    # Successful operation
    with error_handler("Successful Operation"):
        result = 10 + 5
        print(f"Result: {result}")

test_error_context_manager()
```

## Best Practices

### Exception Handling Guidelines
```python
class ExceptionBestPractices:
    """Demonstration of exception handling best practices"""
    
    def __init__(self):
        self.data = []
    
    # ✅ GOOD: Specific exception handling
    def good_exception_handling(self, value):
        """Example of good exception handling practices"""
        try:
            # Specific operation
            result = int(value) / 10
            return result
            
        except ValueError:
            # Handle specific exception with meaningful message
            print(f"Error: '{value}' is not a valid number")
            return None
            
        except ZeroDivisionError:
            # This won't occur in this example, but good to be specific
            print("Error: Division by zero occurred")
            return None
    
    # ❌ BAD: Catching all exceptions
    def bad_exception_handling(self, value):
        """Example of poor exception handling"""
        try:
            result = int(value) / 10
            return result
        except:  # Too broad - catches everything including system exceptions
            print("Something went wrong")  # Not helpful
            return None
    
    # ✅ GOOD: Validate input before processing
    def good_input_validation(self, age):
        """Good practice: Validate input and raise appropriate exceptions"""
        if not isinstance(age, (int, float)):
            raise TypeError(f"Age must be a number, got {type(age).__name__}")
        
        if age < 0:
            raise ValueError("Age cannot be negative")
        
        if age > 150:
            raise ValueError("Age cannot be greater than 150")
        
        return f"Age {age} is valid"
    
    # ✅ GOOD: Resource management with context managers
    def good_file_handling(self, filename):
        """Good practice: Use context managers for resource management"""
        try:
            with open(filename, 'r') as file:
                return file.read()
        except FileNotFoundError:
            print(f"File '{filename}' not found")
            return None
        except PermissionError:
            print(f"Permission denied accessing '{filename}'")
            return None
        except Exception as e:
            print(f"Unexpected error reading '{filename}': {e}")
            return None
    
    # ❌ BAD: Resource management without context managers
    def bad_file_handling(self, filename):
        """Poor practice: Manual resource management"""
        file = None
        try:
            file = open(filename, 'r')
            content = file.read()
            return content
        except Exception:
            print("Error occurred")
            return None
        finally:
            if file:
                file.close()  # Easy to forget or mess up
    
    # ✅ GOOD: Fail fast with clear error messages
    def good_data_processing(self, data_list):
        """Good practice: Validate early and provide clear feedback"""
        if not isinstance(data_list, list):
            raise TypeError("Expected a list of numbers")
        
        if not data_list:
            raise ValueError("Data list cannot be empty")
        
        results = []
        for i, item in enumerate(data_list):
            try:
                number = float(item)
                if number < 0:
                    raise ValueError(f"Negative number at index {i}: {number}")
                results.append(number ** 2)
            except (ValueError, TypeError) as e:
                raise ValueError(f"Invalid data at index {i}: {item} - {e}")
        
        return results
    
    # ✅ GOOD: Exception chaining for better debugging
    def good_exception_chaining(self, config_file):
        """Good practice: Chain exceptions to preserve context"""
        try:
            with open(config_file, 'r') as file:
                config_data = file.read()
        except FileNotFoundError as e:
            raise RuntimeError(f"Failed to load configuration from '{config_file}'") from e
        
        try:
            import json
            config = json.loads(config_data)
        except json.JSONDecodeError as e:
            raise RuntimeError(f"Invalid JSON in configuration file '{config_file}'") from e
        
        return config

# Demonstrate best practices
def demonstrate_best_practices():
    """Demonstrate exception handling best practices"""
    
    practices = ExceptionBestPractices()
    
    print("=== Exception Handling Best Practices Demo ===\n")
    
    # Test good exception handling
    print("1. Specific Exception Handling:")
    result = practices.good_exception_handling("25")
    print(f"Valid input result: {result}")
    
    result = practices.good_exception_handling("invalid")
    print(f"Invalid input result: {result}\n")
    
    # Test input validation
    print("2. Input Validation:")
    try:
        practices.good_input_validation(25)
        print("Valid age accepted")
    except (TypeError, ValueError) as e:
        print(f"Validation error: {e}")
    
    try:
        practices.good_input_validation(-5)
    except ValueError as e:
        print(f"Validation error: {e}\n")
    
    # Test data processing
    print("3. Data Processing with Early Validation:")
    try:
        result = practices.good_data_processing([1, 2, 3, 4])
        print(f"Processing successful: {result}")
    except (TypeError, ValueError) as e:
        print(f"Processing error: {e}")
    
    try:
        result = practices.good_data_processing([1, -2, 3])
    except ValueError as e:
        print(f"Processing error: {e}")

demonstrate_best_practices()
```

## Practice Exercises

### Exercise 1: Robust Calculator
```python
class RobustCalculator:
    """Calculator with comprehensive exception handling"""
    
    def __init__(self):
        self.history = []
    
    def add(self, a, b):
        """Addition with input validation"""
        try:
            # Validate inputs
            num_a = self._validate_number(a, "first operand")
            num_b = self._validate_number(b, "second operand")
            
            result = num_a + num_b
            self._record_operation("addition", num_a, num_b, result)
            return result
            
        except (TypeError, ValueError) as e:
            self._record_error("addition", a, b, str(e))
            raise
    
    def divide(self, a, b):
        """Division with zero-division handling"""
        try:
            num_a = self._validate_number(a, "dividend")
            num_b = self._validate_number(b, "divisor")
            
            if num_b == 0:
                raise ZeroDivisionError("Cannot divide by zero")
            
            result = num_a / num_b
            self._record_operation("division", num_a, num_b, result)
            return result
            
        except (TypeError, ValueError, ZeroDivisionError) as e:
            self._record_error("division", a, b, str(e))
            raise
    
    def power(self, base, exponent):
        """Exponentiation with overflow handling"""
        try:
            num_base = self._validate_number(base, "base")
            num_exp = self._validate_number(exponent, "exponent")
            
            # Check for potential overflow
            if abs(num_base) > 1000 and abs(num_exp) > 100:
                raise OverflowError("Result would be too large")
            
            result = num_base ** num_exp
            
            # Check if result is too large
            if abs(result) > 1e100:
                raise OverflowError("Result is too large to represent")
            
            self._record_operation("exponentiation", num_base, num_exp, result)
            return result
            
        except (TypeError, ValueError, OverflowError) as e:
            self._record_error("exponentiation", base, exponent, str(e))
            raise
    
    def square_root(self, number):
        """Square root with domain checking"""
        try:
            num = self._validate_number(number, "number")
            
            if num < 0:
                raise ValueError("Cannot calculate square root of negative number")
            
            import math
            result = math.sqrt(num)
            self._record_operation("square root", num, None, result)
            return result
            
        except (TypeError, ValueError) as e:
            self._record_error("square root", number, None, str(e))
            raise
    
    def _validate_number(self, value, param_name):
        """Validate that a value is a number"""
        if value is None:
            raise TypeError(f"{param_name} cannot be None")
        
        try:
            # Try to convert to float
            if isinstance(value, str):
                # Check for common invalid strings
                if value.strip() == "":
                    raise ValueError(f"{param_name} cannot be empty string")
                return float(value)
            elif isinstance(value, (int, float)):
                return float(value)
            else:
                raise TypeError(f"{param_name} must be a number, got {type(value).__name__}")
                
        except ValueError:
            raise ValueError(f"'{value}' is not a valid number for {param_name}")
    
    def _record_operation(self, operation, operand1, operand2, result):
        """Record successful operation in history"""
        entry = {
            'operation': operation,
            'operand1': operand1,
            'operand2': operand2,
            'result': result,
            'timestamp': datetime.now(),
            'status': 'success'
        }
        self.history.append(entry)
    
    def _record_error(self, operation, operand1, operand2, error):
        """Record failed operation in history"""
        entry = {
            'operation': operation,
            'operand1': operand1,
            'operand2': operand2,
            'result': None,
            'error': error,
            'timestamp': datetime.now(),
            'status': 'error'
        }
        self.history.append(entry)
    
    def get_history(self):
        """Get calculation history"""
        return self.history.copy()
    
    def clear_history(self):
        """Clear calculation history"""
        self.history.clear()

def test_robust_calculator():
    """Test the robust calculator with various inputs"""
    calc = RobustCalculator()
    
    test_cases = [
        # (operation, args, expected_success)
        ("add", (5, 3), True),
        ("add", ("10", "20"), True),
        ("add", (5, "invalid"), False),
        ("divide", (10, 2), True),
        ("divide", (10, 0), False),
        ("divide", ("15", "3"), True),
        ("power", (2, 10), True),
        ("power", (1000, 1000), False),  # Would overflow
        ("square_root", (16), True),
        ("square_root", (-4), False),
        ("square_root", "25", True),
    ]
    
    print("=== Robust Calculator Test ===\n")
    
    for operation, args, should_succeed in test_cases:
        try:
            method = getattr(calc, operation)
            if len(args) == 1:
                result = method(args)
            else:
                result = method(*args)
            
            if should_succeed:
                print(f"✅ {operation}{args} = {result}")
            else:
                print(f"❌ Expected error but got result: {operation}{args} = {result}")
                
        except Exception as e:
            if should_succeed:
                print(f"❌ Unexpected error: {operation}{args} - {e}")
            else:
                print(f"✅ Expected error: {operation}{args} - {type(e).__name__}: {e}")
    
    # Display history
    print(f"\n=== Operation History ===")
    history = calc.get_history()
    for i, entry in enumerate(history, 1):
        status_icon = "✅" if entry['status'] == 'success' else "❌"
        operand2_str = f", {entry['operand2']}" if entry['operand2'] is not None else ""
        
        if entry['status'] == 'success':
            print(f"{status_icon} {i}. {entry['operation']}({entry['operand1']}{operand2_str}) = {entry['result']}")
        else:
            print(f"{status_icon} {i}. {entry['operation']}({entry['operand1']}{operand2_str}) - Error: {entry['error']}")

test_robust_calculator()
```

### Exercise 2: File Processing System
```python
import os
import shutil
from pathlib import Path

class FileProcessingError(Exception):
    """Base exception for file processing errors"""
    pass

class InvalidFileFormatError(FileProcessingError):
    """Exception for invalid file formats"""
    pass

class ProcessingTimeoutError(FileProcessingError):
    """Exception for processing timeout"""
    pass

class FileProcessor:
    """File processor with comprehensive error handling"""
    
    def __init__(self, max_file_size_mb=10):
        self.max_file_size_bytes = max_file_size_mb * 1024 * 1024
        self.processed_files = []
        self.failed_files = []
        self.supported_formats = {'.txt', '.csv', '.json', '.log'}
    
    def process_file(self, file_path):
        """Process a single file with comprehensive error handling"""
        file_path = Path(file_path)
        
        try:
            # Validate file existence
            if not file_path.exists():
                raise FileNotFoundError(f"File not found: {file_path}")
            
            # Validate file is not a directory
            if file_path.is_dir():
                raise IsADirectoryError(f"Path is a directory, not a file: {file_path}")
            
            # Validate file format
            if file_path.suffix.lower() not in self.supported_formats:
                raise InvalidFileFormatError(
                    f"Unsupported file format: {file_path.suffix}. "
                    f"Supported formats: {', '.join(self.supported_formats)}"
                )
            
            # Check file size
            file_size = file_path.stat().st_size
            if file_size > self.max_file_size_bytes:
                raise FileProcessingError(
                    f"File too large: {file_size / (1024*1024):.2f}MB "
                    f"(max: {self.max_file_size_bytes / (1024*1024):.2f}MB)"
                )
            
            # Check file permissions
            if not os.access(file_path, os.R_OK):
                raise PermissionError(f"No read permission for file: {file_path}")
            
            # Process file based on type
            result = self._process_by_type(file_path)
            
            # Record success
            self.processed_files.append({
                'file': str(file_path),
                'size': file_size,
                'result': result,
                'timestamp': datetime.now()
            })
            
            return result
            
        except Exception as e:
            # Record failure
            self.failed_files.append({
                'file': str(file_path),
                'error': str(e),
                'error_type': type(e).__name__,
                'timestamp': datetime.now()
            })
            
            # Log the error
            logger.error(f"Failed to process {file_path}: {e}")
            raise
    
    def _process_by_type(self, file_path):
        """Process file based on its extension"""
        try:
            suffix = file_path.suffix.lower()
            
            if suffix == '.txt':
                return self._process_text_file(file_path)
            elif suffix == '.csv':
                return self._process_csv_file(file_path)
            elif suffix == '.json':
                return self._process_json_file(file_path)
            elif suffix == '.log':
                return self._process_log_file(file_path)
            else:
                raise InvalidFileFormatError(f"No processor for {suffix} files")
                
        except Exception as e:
            # Wrap processing errors with more context
            raise FileProcessingError(f"Error processing {suffix} file: {e}") from e
    
    def _process_text_file(self, file_path):
        """Process text file"""
        try:
            with open(file_path, 'r', encoding='utf-8') as file:
                content = file.read()
            
            # Basic text analysis
            lines = content.split('\n')
            words = content.split()
            
            return {
                'type': 'text',
                'lines': len(lines),
                'words': len(words),
                'characters': len(content)
            }
            
        except UnicodeDecodeError:
            # Try different encoding
            try:
                with open(file_path, 'r', encoding='latin-1') as file:
                    content = file.read()
                return {'type': 'text', 'encoding': 'latin-1', 'size': len(content)}
            except Exception as e:
                raise FileProcessingError(f"Cannot decode file with any encoding") from e
    
    def _process_csv_file(self, file_path):
        """Process CSV file"""
        try:
            import csv
            
            with open(file_path, 'r', newline='', encoding='utf-8') as file:
                # Detect CSV dialect
                sample = file.read(1024)
                file.seek(0)
                dialect = csv.Sniffer().sniff(sample)
                
                reader = csv.reader(file, dialect)
                rows = list(reader)
            
            if not rows:
                return {'type': 'csv', 'rows': 0, 'columns': 0}
            
            return {
                'type': 'csv',
                'rows': len(rows),
                'columns': len(rows[0]) if rows else 0,
                'has_header': csv.Sniffer().has_header(sample)
            }
            
        except csv.Error as e:
            raise FileProcessingError(f"Invalid CSV format: {e}") from e
    
    def _process_json_file(self, file_path):
        """Process JSON file"""
        try:
            import json
            
            with open(file_path, 'r', encoding='utf-8') as file:
                data = json.load(file)
            
            return {
                'type': 'json',
                'structure': type(data).__name__,
                'size': len(str(data)) if isinstance(data, (dict, list)) else 1
            }
            
        except json.JSONDecodeError as e:
            raise FileProcessingError(f"Invalid JSON format: {e}") from e
    
    def _process_log_file(self, file_path):
        """Process log file"""
        try:
            with open(file_path, 'r', encoding='utf-8') as file:
                lines = file.readlines()
            
            # Analyze log levels
            log_levels = {'error': 0, 'warning': 0, 'info': 0, 'debug': 0}
            
            for line in lines:
                line_lower = line.lower()
                for level in log_levels:
                    if level in line_lower:
                        log_levels[level] += 1
                        break
            
            return {
                'type': 'log',
                'total_lines': len(lines),
                'log_levels': log_levels
            }
            
        except Exception as e:
            raise FileProcessingError(f"Error analyzing log file: {e}") from e
    
    def process_directory(self, directory_path, recursive=True):
        """Process all supported files in a directory"""
        directory_path = Path(directory_path)
        
        if not directory_path.exists():
            raise FileNotFoundError(f"Directory not found: {directory_path}")
        
        if not directory_path.is_dir():
            raise NotADirectoryError(f"Path is not a directory: {directory_path}")
        
        # Find all supported files
        pattern = "**/*" if recursive else "*"
        all_files = directory_path.glob(pattern)
        
        supported_files = [
            f for f in all_files 
            if f.is_file() and f.suffix.lower() in self.supported_formats
        ]
        
        if not supported_files:
            print(f"No supported files found in {directory_path}")
            return
        
        print(f"Found {len(supported_files)} supported files to process")
        
        # Process each file
        for file_path in supported_files:
            try:
                result = self.process_file(file_path)
                print(f"✅ Processed: {file_path.name} - {result['type']}")
            except Exception as e:
                print(f"❌ Failed: {file_path.name} - {type(e).__name__}: {e}")
    
    def generate_report(self):
        """Generate processing report"""
        total_processed = len(self.processed_files)
        total_failed = len(self.failed_files)
        total_files = total_processed + total_failed
        
        if total_files == 0:
            print("No files processed yet.")
            return
        
        success_rate = (total_processed / total_files) * 100
        
        print(f"\n=== File Processing Report ===")
        print(f"Total Files: {total_files}")
        print(f"Successfully Processed: {total_processed}")
        print(f"Failed: {total_failed}")
        print(f"Success Rate: {success_rate:.1f}%")
        
        if self.processed_files:
            print(f"\n--- Successful Files ---")
            for file_info in self.processed_files:
                print(f"✅ {Path(file_info['file']).name}: {file_info['result']['type']}")
        
        if self.failed_files:
            print(f"\n--- Failed Files ---")
            for file_info in self.failed_files:
                print(f"❌ {Path(file_info['file']).name}: {file_info['error_type']}")

def test_file_processor():
    """Test the file processor with sample files"""
    
    # Create test directory and files
    test_dir = Path("test_files")
    test_dir.mkdir(exist_ok=True)
    
    # Create sample files
    sample_files = {
        "sample.txt": "Hello world!\nThis is a test file.\nWith multiple lines.",
        "data.csv": "name,age,city\nAlice,25,New York\nBob,30,London",
        "config.json": '{"app": "test", "version": "1.0", "debug": true}',
        "app.log": "INFO: Application started\nERROR: Connection failed\nWARNING: Low memory",
        "readme.md": "# Test File\nThis should be ignored (unsupported format)",
    }
    
    for filename, content in sample_files.items():
        file_path = test_dir / filename
        with open(file_path, 'w', encoding='utf-8') as f:
            f.write(content)
    
    # Test the processor
    processor = FileProcessor()
    
    print("=== File Processor Test ===\n")
    
    # Test individual file processing
    for filename in sample_files:
        file_path = test_dir / filename
        try:
            result = processor.process_file(file_path)
            print(f"✅ {filename}: {result}")
        except Exception as e:
            print(f"❌ {filename}: {type(e).__name__}: {e}")
    
    # Test directory processing
    print(f"\n=== Directory Processing ===")
    processor_2 = FileProcessor()
    processor_2.process_directory(test_dir)
    
    # Generate report
    processor_2.generate_report()
    
    # Cleanup
    shutil.rmtree(test_dir)
    print(f"\nTest completed and cleaned up.")

test_file_processor()
```

## Chapter Summary

In this chapter, you mastered **Exception Handling** - a crucial skill for writing robust, production-ready code:

### **Core Concepts:**

#### **Exception Types:**
- **Syntax Errors**: Code structure problems (caught before execution)
- **Runtime Exceptions**: Errors during execution (handled with try-except)
- **Built-in Exceptions**: ValueError, TypeError, FileNotFoundError, etc.
- **Custom Exceptions**: User-defined exception classes

#### **Exception Handling Structure:**
```python
try:
    # Risky code
    pass
except SpecificException as e:
    # Handle specific error
    pass
except AnotherException as e:
    # Handle different error
    pass
else:
    # Execute if no exception
    pass
finally:
    # Always execute (cleanup)
    pass
```

### **Key Techniques:**

1. **Specific Exception Handling:**
   - Catch specific exceptions rather than using bare `except`
   - Handle different errors appropriately
   - Provide meaningful error messages

2. **Exception Information:**
   - Access exception details with `as e`
   - Use `traceback` module for debugging
   - Log exceptions for monitoring

3. **Custom Exceptions:**
   - Create domain-specific exception classes
   - Add context and additional data
   - Use exception chaining with `from`

4. **Resource Management:**
   - Use `finally` for cleanup
   - Prefer context managers (`with` statement)
   - Ensure resources are properly released

### **Best Practices:**

✅ **Do:**
- Catch specific exceptions
- Provide helpful error messages
- Log exceptions appropriately
- Use context managers for resources
- Validate input early
- Chain exceptions to preserve context

❌ **Don't:**
- Use bare `except:` clauses
- Ignore exceptions silently
- Catch exceptions you can't handle
- Use exceptions for control flow
- Leak resources in exception scenarios

### **Exception Hierarchy Strategy:**
- **Catch specific exceptions** first
- **Use exception inheritance** for related errors
- **Catch parent classes** for grouped handling
- **Always catch most specific** exceptions first

### **Real-World Applications:**
- **File Processing**: Handle file not found, permission errors
- **Network Operations**: Handle connection timeouts, server errors
- **Data Validation**: Handle invalid input formats
- **Database Operations**: Handle connection issues, constraint violations
- **API Integration**: Handle service unavailability, rate limits

### **Production Considerations:**
- **Logging**: Record exceptions for debugging
- **Monitoring**: Track error rates and patterns
- **User Experience**: Provide friendly error messages
- **Recovery**: Implement fallback mechanisms
- **Testing**: Test error conditions thoroughly

### **Next Chapter Preview:**
In Chapter 8, we'll explore **Modules and Packages** - how to organize code into reusable components and work with Python's extensive library ecosystem.

---

**Exception handling is essential for building reliable applications. Practice with real scenarios to master these patterns!**
