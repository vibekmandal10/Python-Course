# Chapter 6: Object-Oriented Programming

## Table of Contents
1. [Introduction to OOP](#introduction-to-oop)
2. [Classes and Objects](#classes-and-objects)
3. [Attributes and Methods](#attributes-and-methods)
4. [Constructors and Destructors](#constructors-and-destructors)
5. [Inheritance](#inheritance)
6. [Polymorphism](#polymorphism)
7. [Encapsulation](#encapsulation)
8. [Abstraction](#abstraction)
9. [Special Methods (Magic Methods)](#special-methods-magic-methods)
10. [Class vs Instance Variables](#class-vs-instance-variables)
11. [Practice Exercises](#practice-exercises)

## Introduction to OOP

Object-Oriented Programming (OOP) is a programming paradigm that organizes code around objects and classes rather than functions and procedures. It helps create modular, reusable, and maintainable code.

### Key Concepts:
- **Class**: A blueprint or template for creating objects
- **Object**: An instance of a class
- **Encapsulation**: Bundling data and methods together
- **Inheritance**: Creating new classes based on existing ones
- **Polymorphism**: Same interface, different implementations
- **Abstraction**: Hiding complex implementation details

### Why Use OOP?
```python
# Without OOP - Procedural approach
def create_student(name, age, grade):
    return {"name": name, "age": age, "grade": grade}

def display_student(student):
    print(f"Name: {student['name']}, Age: {student['age']}, Grade: {student['grade']}")

def calculate_gpa(student, grades):
    # Function operates on data separately
    return sum(grades) / len(grades)

# With OOP - Object-oriented approach
class Student:
    def __init__(self, name, age, grade):
        self.name = name
        self.age = age
        self.grade = grade
        self.grades = []
    
    def display_info(self):
        print(f"Name: {self.name}, Age: {self.age}, Grade: {self.grade}")
    
    def calculate_gpa(self):
        if self.grades:
            return sum(self.grades) / len(self.grades)
        return 0.0

# OOP benefits: Data and methods are together, better organization, reusability
```

## Classes and Objects

### Basic Class Definition
```python
# Simple class definition
class Car:
    pass  # Empty class

# Creating objects (instances)
my_car = Car()
your_car = Car()

print(type(my_car))  # <class '__main__.Car'>
print(isinstance(my_car, Car))  # True

# Basic class with attributes and methods
class Dog:
    # Class attribute (shared by all instances)
    species = "Canis familiaris"
    
    def bark(self):
        return "Woof! Woof!"
    
    def sit(self):
        return f"The dog is sitting"

# Creating objects and using methods
buddy = Dog()
max_dog = Dog()

print(buddy.species)  # Canis familiaris
print(buddy.bark())   # Woof! Woof!
print(max_dog.sit())  # The dog is sitting

# Each object is independent
buddy.name = "Buddy"
max_dog.name = "Max"

print(buddy.name)     # Buddy
print(max_dog.name)   # Max
```

### More Complex Class Example
```python
class BankAccount:
    # Class variable (shared by all accounts)
    bank_name = "Python Bank"
    total_accounts = 0
    
    def __init__(self, account_holder, initial_balance=0):
        # Instance variables (unique to each object)
        self.account_holder = account_holder
        self.balance = initial_balance
        self.transaction_history = []
        
        # Increment class variable
        BankAccount.total_accounts += 1
        
        # Record initial deposit
        if initial_balance > 0:
            self.transaction_history.append(f"Initial deposit: ${initial_balance}")
    
    def deposit(self, amount):
        if amount > 0:
            self.balance += amount
            self.transaction_history.append(f"Deposited: ${amount}")
            return True
        else:
            print("Deposit amount must be positive!")
            return False
    
    def withdraw(self, amount):
        if amount > 0:
            if amount <= self.balance:
                self.balance -= amount
                self.transaction_history.append(f"Withdrew: ${amount}")
                return True
            else:
                print("Insufficient funds!")
                return False
        else:
            print("Withdrawal amount must be positive!")
            return False
    
    def get_balance(self):
        return self.balance
    
    def display_statement(self):
        print(f"\n--- Account Statement ---")
        print(f"Bank: {self.bank_name}")
        print(f"Account Holder: {self.account_holder}")
        print(f"Current Balance: ${self.balance:.2f}")
        print(f"Transaction History:")
        for transaction in self.transaction_history:
            print(f"  - {transaction}")
        print("-" * 30)

# Using the BankAccount class
account1 = BankAccount("Alice Johnson", 1000)
account2 = BankAccount("Bob Smith", 500)

print(f"Total accounts created: {BankAccount.total_accounts}")

# Perform transactions
account1.deposit(250)
account1.withdraw(100)
account2.deposit(75)

# Display statements
account1.display_statement()
account2.display_statement()
```

## Attributes and Methods

### Instance vs Class Attributes
```python
class Employee:
    # Class attributes (shared by all instances)
    company_name = "TechCorp Inc"
    employee_count = 0
    
    def __init__(self, name, position, salary):
        # Instance attributes (unique to each instance)
        self.name = name
        self.position = position
        self.salary = salary
        self.employee_id = Employee.employee_count + 1
        
        # Modify class attribute
        Employee.employee_count += 1
    
    # Instance method (operates on instance)
    def introduce(self):
        return f"Hi, I'm {self.name}, working as {self.position} at {self.company_name}"
    
    def give_raise(self, amount):
        self.salary += amount
        print(f"{self.name} received a raise of ${amount}!")
    
    # Class method (operates on class, not instance)
    @classmethod
    def get_employee_count(cls):
        return cls.employee_count
    
    @classmethod
    def create_intern(cls, name):
        # Alternative constructor
        return cls(name, "Intern", 30000)
    
    # Static method (doesn't need class or instance)
    @staticmethod
    def is_workday(day):
        weekdays = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday']
        return day in weekdays

# Create employees
emp1 = Employee("Alice", "Developer", 80000)
emp2 = Employee("Bob", "Designer", 70000)
emp3 = Employee.create_intern("Charlie")  # Using class method

print(f"Company: {Employee.company_name}")
print(f"Total employees: {Employee.get_employee_count()}")

print(emp1.introduce())
print(emp3.introduce())

# Check if it's a workday
print(f"Is Monday a workday? {Employee.is_workday('Monday')}")
print(f"Is Sunday a workday? {Employee.is_workday('Sunday')}")

# Instance attributes are independent
emp1.give_raise(5000)
print(f"Alice's new salary: ${emp1.salary}")
print(f"Bob's salary unchanged: ${emp2.salary}")
```

### Property Decorators
```python
class Temperature:
    def __init__(self, celsius=0):
        self._celsius = celsius
    
    @property
    def celsius(self):
        """Getter for celsius"""
        return self._celsius
    
    @celsius.setter
    def celsius(self, value):
        """Setter for celsius with validation"""
        if value < -273.15:
            raise ValueError("Temperature cannot be below absolute zero!")
        self._celsius = value
    
    @property
    def fahrenheit(self):
        """Calculated property"""
        return (self._celsius * 9/5) + 32
    
    @fahrenheit.setter
    def fahrenheit(self, value):
        """Set temperature in Fahrenheit"""
        self.celsius = (value - 32) * 5/9
    
    @property
    def kelvin(self):
        """Calculated property"""
        return self._celsius + 273.15
    
    def __str__(self):
        return f"{self._celsius:.1f}°C ({self.fahrenheit:.1f}°F, {self.kelvin:.1f}K)"

# Using the Temperature class
temp = Temperature(25)
print(f"Initial: {temp}")

# Using property setters
temp.celsius = 30
print(f"After setting celsius: {temp}")

temp.fahrenheit = 100
print(f"After setting fahrenheit: {temp}")

# Property validation
try:
    temp.celsius = -300  # This will raise an error
except ValueError as e:
    print(f"Error: {e}")
```

## Constructors and Destructors

### Constructor (__init__)
```python
class Smartphone:
    def __init__(self, brand, model, storage=64, price=None):
        # Required parameters
        self.brand = brand
        self.model = model
        
        # Default parameters
        self.storage = storage
        self.price = price
        
        # Calculated attributes
        self.full_name = f"{brand} {model}"
        
        # Private attributes (convention: start with _)
        self._serial_number = self._generate_serial()
        
        # Initialize state
        self.is_on = False
        self.battery_level = 100
        self.installed_apps = ["Settings", "Phone", "Messages"]
        
        print(f"New smartphone created: {self.full_name}")
    
    def _generate_serial(self):
        """Private method to generate serial number"""
        import random
        return f"{self.brand[:2].upper()}{random.randint(100000, 999999)}"
    
    def power_on(self):
        if not self.is_on:
            self.is_on = True
            print(f"{self.full_name} is now ON")
        else:
            print(f"{self.full_name} is already ON")
    
    def install_app(self, app_name):
        if app_name not in self.installed_apps:
            self.installed_apps.append(app_name)
            print(f"Installed {app_name}")
        else:
            print(f"{app_name} is already installed")
    
    def get_info(self):
        return {
            "Brand": self.brand,
            "Model": self.model,
            "Storage": f"{self.storage}GB",
            "Serial": self._serial_number,
            "Battery": f"{self.battery_level}%",
            "Apps": len(self.installed_apps)
        }

# Different ways to create objects
phone1 = Smartphone("Apple", "iPhone 14")
phone2 = Smartphone("Samsung", "Galaxy S23", storage=128, price=999)
phone3 = Smartphone(brand="Google", model="Pixel 7", price=699)

# Use the objects
phone1.power_on()
phone1.install_app("Instagram")
phone1.install_app("WhatsApp")

print(f"\nPhone 1 Info: {phone1.get_info()}")
```

### Destructor (__del__)
```python
class FileHandler:
    def __init__(self, filename):
        self.filename = filename
        self.file = None
        print(f"FileHandler created for {filename}")
    
    def open_file(self, mode='r'):
        try:
            self.file = open(self.filename, mode)
            print(f"File {self.filename} opened in {mode} mode")
        except FileNotFoundError:
            print(f"File {self.filename} not found!")
    
    def write_content(self, content):
        if self.file and 'w' in self.file.mode:
            self.file.write(content)
            print(f"Content written to {self.filename}")
        else:
            print("File not open for writing!")
    
    def close_file(self):
        if self.file:
            self.file.close()
            print(f"File {self.filename} closed")
            self.file = None
    
    def __del__(self):
        """Destructor - called when object is garbage collected"""
        if self.file:
            self.file.close()
            print(f"Destructor: File {self.filename} automatically closed")
        print(f"FileHandler for {self.filename} destroyed")

# Demonstrate destructor
def file_operation_example():
    handler = FileHandler("test.txt")
    handler.open_file('w')
    handler.write_content("Hello, World!")
    # File will be automatically closed when handler goes out of scope

file_operation_example()
print("Function completed - destructor should have been called")
```

## Inheritance

### Basic Inheritance
```python
# Base class (Parent class)
class Animal:
    def __init__(self, name, species):
        self.name = name
        self.species = species
        self.is_alive = True
    
    def eat(self):
        print(f"{self.name} is eating")
    
    def sleep(self):
        print(f"{self.name} is sleeping")
    
    def make_sound(self):
        print(f"{self.name} makes a sound")
    
    def __str__(self):
        return f"{self.name} ({self.species})"

# Derived class (Child class)
class Dog(Animal):
    def __init__(self, name, breed):
        # Call parent constructor
        super().__init__(name, "Canis familiaris")
        self.breed = breed
        self.tricks = []
    
    def make_sound(self):  # Override parent method
        print(f"{self.name} barks: Woof! Woof!")
    
    def learn_trick(self, trick):
        self.tricks.append(trick)
        print(f"{self.name} learned to {trick}")
    
    def perform_trick(self):
        if self.tricks:
            import random
            trick = random.choice(self.tricks)
            print(f"{self.name} performs: {trick}")
        else:
            print(f"{self.name} doesn't know any tricks yet")

class Cat(Animal):
    def __init__(self, name, breed):
        super().__init__(name, "Felis catus")
        self.breed = breed
        self.lives_remaining = 9
    
    def make_sound(self):  # Override parent method
        print(f"{self.name} meows: Meow! Meow!")
    
    def climb_tree(self):
        print(f"{self.name} climbs up the tree gracefully")
    
    def use_life(self):
        if self.lives_remaining > 0:
            self.lives_remaining -= 1
            print(f"{self.name} used a life. Lives remaining: {self.lives_remaining}")
        else:
            print(f"{self.name} has no lives left!")

# Using inheritance
animals = [
    Dog("Buddy", "Golden Retriever"),
    Cat("Whiskers", "Persian"),
    Dog("Max", "German Shepherd")
]

# Polymorphism in action
print("All animals making sounds:")
for animal in animals:
    print(f"{animal}")
    animal.make_sound()  # Each calls their own version
    animal.eat()         # Inherited from Animal
    print()

# Using specific methods
buddy = animals[0]
buddy.learn_trick("sit")
buddy.learn_trick("roll over")
buddy.perform_trick()

whiskers = animals[1]
whiskers.climb_tree()
whiskers.use_life()
```

### Multiple Inheritance
```python
class Flyer:
    def __init__(self):
        self.altitude = 0
    
    def take_off(self):
        self.altitude = 100
        print("Taking off...")
    
    def land(self):
        self.altitude = 0
        print("Landing...")
    
    def fly(self):
        if self.altitude > 0:
            print("Flying through the sky")
        else:
            print("Need to take off first!")

class Swimmer:
    def __init__(self):
        self.depth = 0
    
    def dive(self):
        self.depth = 10
        print("Diving underwater...")
    
    def surface(self):
        self.depth = 0
        print("Surfacing...")
    
    def swim(self):
        print("Swimming gracefully")

class Duck(Animal, Flyer, Swimmer):
    def __init__(self, name):
        # Call all parent constructors
        Animal.__init__(self, name, "Duck")
        Flyer.__init__(self)
        Swimmer.__init__(self)
        self.can_quack = True
    
    def make_sound(self):
        if self.can_quack:
            print(f"{self.name} quacks: Quack! Quack!")
    
    def show_abilities(self):
        print(f"\n{self.name}'s abilities:")
        self.make_sound()
        self.swim()
        self.take_off()
        self.fly()
        self.land()
        self.dive()
        self.surface()

# Create a duck with multiple abilities
donald = Duck("Donald")
donald.show_abilities()

# Check method resolution order
print(f"\nMethod Resolution Order for Duck: {Duck.__mro__}")
```

### Abstract Base Classes
```python
from abc import ABC, abstractmethod

class Shape(ABC):
    """Abstract base class for shapes"""
    
    def __init__(self, name):
        self.name = name
    
    @abstractmethod
    def area(self):
        """Calculate area - must be implemented by subclasses"""
        pass
    
    @abstractmethod
    def perimeter(self):
        """Calculate perimeter - must be implemented by subclasses"""
        pass
    
    def display_info(self):
        """Concrete method available to all subclasses"""
        print(f"Shape: {self.name}")
        print(f"Area: {self.area():.2f}")
        print(f"Perimeter: {self.perimeter():.2f}")

class Rectangle(Shape):
    def __init__(self, width, height):
        super().__init__("Rectangle")
        self.width = width
        self.height = height
    
    def area(self):
        return self.width * self.height
    
    def perimeter(self):
        return 2 * (self.width + self.height)

class Circle(Shape):
    def __init__(self, radius):
        super().__init__("Circle")
        self.radius = radius
    
    def area(self):
        import math
        return math.pi * self.radius ** 2
    
    def perimeter(self):
        import math
        return 2 * math.pi * self.radius

class Triangle(Shape):
    def __init__(self, side1, side2, side3):
        super().__init__("Triangle")
        self.side1 = side1
        self.side2 = side2
        self.side3 = side3
    
    def area(self):
        # Using Heron's formula
        s = self.perimeter() / 2
        import math
        return math.sqrt(s * (s - self.side1) * (s - self.side2) * (s - self.side3))
    
    def perimeter(self):
        return self.side1 + self.side2 + self.side3

# Using abstract classes
shapes = [
    Rectangle(5, 3),
    Circle(4),
    Triangle(3, 4, 5)
]

print("Shape Information:")
print("=" * 30)
for shape in shapes:
    shape.display_info()
    print()

# This would cause an error - cannot instantiate abstract class
# shape = Shape("Generic")  # TypeError: Can't instantiate abstract class
```

## Polymorphism

### Method Overriding and Polymorphism
```python
class Vehicle:
    def __init__(self, make, model, year):
        self.make = make
        self.model = model
        self.year = year
        self.speed = 0
    
    def start_engine(self):
        print(f"{self.make} {self.model} engine started")
    
    def accelerate(self):
        self.speed += 10
        print(f"Accelerating... Speed: {self.speed} mph")
    
    def brake(self):
        self.speed = max(0, self.speed - 10)
        print(f"Braking... Speed: {self.speed} mph")
    
    def get_info(self):
        return f"{self.year} {self.make} {self.model}"

class Car(Vehicle):
    def __init__(self, make, model, year, doors):
        super().__init__(make, model, year)
        self.doors = doors
    
    def start_engine(self):
        print(f"Car engine started with a gentle purr")
    
    def honk(self):
        print("Beep beep!")

class Motorcycle(Vehicle):
    def __init__(self, make, model, year, engine_size):
        super().__init__(make, model, year)
        self.engine_size = engine_size
    
    def start_engine(self):
        print(f"Motorcycle engine roars to life! VROOM!")
    
    def wheelie(self):
        if self.speed > 20:
            print("Performing a wheelie!")
        else:
            print("Need more speed for a wheelie!")

class Truck(Vehicle):
    def __init__(self, make, model, year, payload_capacity):
        super().__init__(make, model, year)
        self.payload_capacity = payload_capacity
        self.cargo_weight = 0
    
    def start_engine(self):
        print(f"Truck engine starts with a powerful rumble")
    
    def load_cargo(self, weight):
        if self.cargo_weight + weight <= self.payload_capacity:
            self.cargo_weight += weight
            print(f"Loaded {weight} lbs. Total cargo: {self.cargo_weight} lbs")
        else:
            print("Cannot load - exceeds capacity!")

# Polymorphism demonstration
vehicles = [
    Car("Toyota", "Camry", 2023, 4),
    Motorcycle("Harley-Davidson", "Sportster", 2023, 883),
    Truck("Ford", "F-150", 2023, 2000)
]

print("Polymorphism in Action:")
print("=" * 30)

# Same method call, different behaviors
for vehicle in vehicles:
    print(f"\n{vehicle.get_info()}")
    vehicle.start_engine()  # Different implementation for each
    vehicle.accelerate()
    vehicle.accelerate()
    vehicle.brake()

# Type-specific methods
print(f"\nSpecific Vehicle Behaviors:")
vehicles[0].honk()  # Car method
vehicles[1].wheelie()  # Motorcycle method
vehicles[2].load_cargo(500)  # Truck method
```

### Duck Typing
```python
class Bird:
    def fly(self):
        print("Bird flies through the air")
    
    def make_sound(self):
        print("Bird makes a sound")

class Airplane:
    def fly(self):
        print("Airplane soars through the sky")
    
    def make_sound(self):
        print("Airplane makes engine noise")

class Superman:
    def fly(self):
        print("Superman flies faster than a speeding bullet")
    
    def make_sound(self):
        print("Superman whooshes through the air")

def make_it_fly(flying_object):
    """Duck typing - if it has fly() method, it can fly"""
    flying_object.fly()
    flying_object.make_sound()

# Duck typing in action
flying_things = [Bird(), Airplane(), Superman()]

print("Duck Typing Demonstration:")
for thing in flying_things:
    make_it_fly(thing)
    print()

# Another duck typing example
class EmailService:
    def send_message(self, recipient, message):
        print(f"Sending email to {recipient}: {message}")

class SMSService:
    def send_message(self, recipient, message):
        print(f"Sending SMS to {recipient}: {message}")

class SlackService:
    def send_message(self, recipient, message):
        print(f"Sending Slack message to {recipient}: {message}")

def notify_user(service, user, notification):
    """Works with any object that has send_message method"""
    service.send_message(user, notification)

# Using different services polymorphically
services = [EmailService(), SMSService(), SlackService()]
for service in services:
    notify_user(service, "john@example.com", "Your order is ready!")
```

## Encapsulation

### Private and Protected Members
```python
class BankAccount:
    def __init__(self, account_number, initial_balance=0):
        self.account_number = account_number  # Public
        self._balance = initial_balance       # Protected (convention)
        self.__pin = None                     # Private (name mangled)
        self.__transaction_count = 0          # Private
    
    def set_pin(self, new_pin):
        """Public method to set PIN with validation"""
        if len(str(new_pin)) == 4 and str(new_pin).isdigit():
            self.__pin = new_pin
            print("PIN set successfully")
        else:
            print("PIN must be a 4-digit number")
    
    def verify_pin(self, entered_pin):
        """Private method for PIN verification"""
        return self.__pin == entered_pin
    
    def deposit(self, amount, pin):
        """Public method with PIN protection"""
        if not self.verify_pin(pin):
            print("Invalid PIN!")
            return False
        
        if amount > 0:
            self._balance += amount
            self.__transaction_count += 1
            print(f"Deposited ${amount}. New balance: ${self._balance}")
            return True
        else:
            print("Deposit amount must be positive")
            return False
    
    def withdraw(self, amount, pin):
        """Public method with PIN protection"""
        if not self.verify_pin(pin):
            print("Invalid PIN!")
            return False
        
        if amount > 0:
            if amount <= self._balance:
                self._balance -= amount
                self.__transaction_count += 1
                print(f"Withdrew ${amount}. New balance: ${self._balance}")
                return True
            else:
                print("Insufficient funds!")
                return False
        else:
            print("Withdrawal amount must be positive")
            return False
    
    def get_balance(self, pin):
        """Public method to check balance"""
        if self.verify_pin(pin):
            return self._balance
        else:
            print("Invalid PIN!")
            return None
    
    def _get_transaction_count(self):
        """Protected method (internal use)"""
        return self.__transaction_count
    
    def __str__(self):
        return f"Account {self.account_number} (Balance: ${self._balance})"

# Using encapsulation
account = BankAccount("12345", 1000)
account.set_pin(1234)

# Public interface
account.deposit(500, 1234)
account.withdraw(200, 1234)
balance = account.get_balance(1234)
print(f"Current balance: ${balance}")

# Try to access private members
print(f"Account info: {account}")
# print(account.__pin)  # This would cause AttributeError
# print(account.__transaction_count)  # This would cause AttributeError

# Name mangling allows access (but shouldn't be used)
print(f"Transaction count (via name mangling): {account._BankAccount__transaction_count}")

# Wrong PIN
account.withdraw(100, 9999)  # Will fail
```

### Property-based Encapsulation
```python
class Person:
    def __init__(self, name, age):
        self._name = name
        self._age = age
        self._email = ""
    
    @property
    def name(self):
        return self._name
    
    @name.setter
    def name(self, value):
        if isinstance(value, str) and len(value.strip()) > 0:
            self._name = value.strip().title()
        else:
            raise ValueError("Name must be a non-empty string")
    
    @property
    def age(self):
        return self._age
    
    @age.setter
    def age(self, value):
        if isinstance(value, int) and 0 <= value <= 150:
            self._age = value
        else:
            raise ValueError("Age must be an integer between 0 and 150")
    
    @property
    def email(self):
        return self._email
    
    @email.setter
    def email(self, value):
        if "@" in value and "." in value:
            self._email = value.lower()
        else:
            raise ValueError("Invalid email format")
    
    @property
    def is_adult(self):
        """Read-only computed property"""
        return self._age >= 18
    
    def __str__(self):
        return f"Person(name='{self.name}', age={self.age}, email='{self.email}')"

# Using property-based encapsulation
person = Person("john doe", 25)
print(person)

# Valid operations
person.name = "  jane smith  "  # Will be cleaned and title-cased
person.age = 30
person.email = "JANE@EXAMPLE.COM"  # Will be lowercased
print(person)
print(f"Is adult: {person.is_adult}")

# Invalid operations (will raise exceptions)
try:
    person.age = 200  # Invalid age
except ValueError as e:
    print(f"Error: {e}")

try:
    person.email = "invalid-email"  # Invalid email
except ValueError as e:
    print(f"Error: {e}")
```

## Abstraction

### Interface-like Classes
```python
from abc import ABC, abstractmethod

class PaymentProcessor(ABC):
    """Abstract base class defining payment interface"""
    
    @abstractmethod
    def validate_payment_info(self, payment_info):
        """Validate payment information"""
        pass
    
    @abstractmethod
    def process_payment(self, amount, payment_info):
        """Process the payment"""
        pass
    
    @abstractmethod
    def refund_payment(self, transaction_id, amount):
        """Process refund"""
        pass
    
    def log_transaction(self, transaction_type, amount, status):
        """Common method for logging (concrete implementation)"""
        from datetime import datetime
        timestamp = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
        print(f"[{timestamp}] {transaction_type}: ${amount} - {status}")

class CreditCardProcessor(PaymentProcessor):
    def __init__(self):
        self.transactions = {}
        self.transaction_id = 1000
    
    def validate_payment_info(self, payment_info):
        card_number = payment_info.get('card_number', '')
        cvv = payment_info.get('cvv', '')
        expiry = payment_info.get('expiry', '')
        
        # Simple validation
        if len(card_number) == 16 and card_number.isdigit():
            if len(cvv) == 3 and cvv.isdigit():
                if len(expiry) == 5 and expiry[2] == '/':
                    return True
        return False
    
    def process_payment(self, amount, payment_info):
        if not self.validate_payment_info(payment_info):
            self.log_transaction("PAYMENT", amount, "FAILED - Invalid card info")
            return False
        
        # Simulate payment processing
        transaction_id = f"CC{self.transaction_id}"
        self.transaction_id += 1
        
        self.transactions[transaction_id] = {
            'amount': amount,
            'type': 'payment',
            'status': 'completed'
        }
        
        self.log_transaction("PAYMENT", amount, f"SUCCESS - {transaction_id}")
        return transaction_id
    
    def refund_payment(self, transaction_id, amount):
        if transaction_id in self.transactions:
            refund_id = f"RF{self.transaction_id}"
            self.transaction_id += 1
            
            self.transactions[refund_id] = {
                'amount': amount,
                'type': 'refund',
                'original_transaction': transaction_id,
                'status': 'completed'
            }
            
            self.log_transaction("REFUND", amount, f"SUCCESS - {refund_id}")
            return refund_id
        else:
            self.log_transaction("REFUND", amount, "FAILED - Transaction not found")
            return False

class PayPalProcessor(PaymentProcessor):
    def __init__(self):
        self.transactions = {}
        self.transaction_id = 2000
    
    def validate_payment_info(self, payment_info):
        email = payment_info.get('email', '')
        password = payment_info.get('password', '')
        
        # Simple validation
        return "@" in email and len(password) >= 6
    
    def process_payment(self, amount, payment_info):
        if not self.validate_payment_info(payment_info):
            self.log_transaction("PAYMENT", amount, "FAILED - Invalid PayPal credentials")
            return False
        
        # Simulate PayPal processing
        transaction_id = f"PP{self.transaction_id}"
        self.transaction_id += 1
        
        self.transactions[transaction_id] = {
            'amount': amount,
            'type': 'payment',
            'email': payment_info['email'],
            'status': 'completed'
        }
        
        self.log_transaction("PAYMENT", amount, f"SUCCESS - {transaction_id}")
        return transaction_id
    
    def refund_payment(self, transaction_id, amount):
        if transaction_id in self.transactions:
            refund_id = f"RF{self.transaction_id}"
            self.transaction_id += 1
            
            self.transactions[refund_id] = {
                'amount': amount,
                'type': 'refund',
                'original_transaction': transaction_id,
                'status': 'completed'
            }
            
            self.log_transaction("REFUND", amount, f"SUCCESS - {refund_id}")
            return refund_id
        else:
            self.log_transaction("REFUND", amount, "FAILED - Transaction not found")
            return False

# Abstraction in action
def process_order_payment(processor, amount, payment_info):
    """Function that works with any payment processor"""
    print(f"Processing ${amount} payment...")
    transaction_id = processor.process_payment(amount, payment_info)
    
    if transaction_id:
        print(f"Payment successful! Transaction ID: {transaction_id}")
        return transaction_id
    else:
        print("Payment failed!")
        return None

# Using different payment processors
cc_processor = CreditCardProcessor()
paypal_processor = PayPalProcessor()

# Credit card payment
cc_info = {
    'card_number': '1234567890123456',
    'cvv': '123',
    'expiry': '12/25'
}

transaction1 = process_order_payment(cc_processor, 99.99, cc_info)

# PayPal payment
paypal_info = {
    'email': 'user@example.com',
    'password': 'mypassword123'
}

transaction2 = process_order_payment(paypal_processor, 149.99, paypal_info)

# Refund processing
if transaction1:
    cc_processor.refund_payment(transaction1, 99.99)

if transaction2:
    paypal_processor.refund_payment(transaction2, 50.00)
```

## Special Methods (Magic Methods)

### Common Magic Methods
```python
class Book:
    def __init__(self, title, author, pages, price):
        self.title = title
        self.author = author
        self.pages = pages
        self.price = price
        self.is_borrowed = False
    
    def __str__(self):
        """String representation for users"""
        return f"'{self.title}' by {self.author}"
    
    def __repr__(self):
        """String representation for developers"""
        return f"Book('{self.title}', '{self.author}', {self.pages}, {self.price})"
    
    def __len__(self):
        """Return number of pages when len() is called"""
        return self.pages
    
    def __eq__(self, other):
        """Define equality comparison"""
        if isinstance(other, Book):
            return (self.title == other.title and 
                   self.author == other.author)
        return False
    
    def __lt__(self, other):
        """Define less than comparison (for sorting)"""
        if isinstance(other, Book):
            return self.pages < other.pages
        return NotImplemented
    
    def __add__(self, other):
        """Define addition (combine pages)"""
        if isinstance(other, Book):
            combined_title = f"{self.title} & {other.title}"
            combined_author = f"{self.author}, {other.author}"
            total_pages = self.pages + other.pages
            total_price = self.price + other.price
            return Book(combined_title, combined_author, total_pages, total_price)
        return NotImplemented
    
    def __mul__(self, number):
        """Define multiplication (multiple copies)"""
        if isinstance(number, int):
            new_title = f"{self.title} (x{number})"
            return Book(new_title, self.author, self.pages * number, self.price * number)
        return NotImplemented
    
    def __getitem__(self, key):
        """Make object subscriptable"""
        attributes = [self.title, self.author, self.pages, self.price]
        return attributes[key]
    
    def __contains__(self, item):
        """Define 'in' operator"""
        return item.lower() in self.title.lower() or item.lower() in self.author.lower()
    
    def __bool__(self):
        """Define truth value"""
        return not self.is_borrowed
    
    def __call__(self, action="info"):
        """Make object callable"""
        if action == "info":
            return f"{self.title} - {self.pages} pages, ${self.price}"
        elif action == "borrow":
            if not self.is_borrowed:
                self.is_borrowed = True
                return f"You borrowed '{self.title}'"
            else:
                return f"'{self.title}' is already borrowed"
        elif action == "return":
            if self.is_borrowed:
                self.is_borrowed = False
                return f"You returned '{self.title}'"
            else:
                return f"'{self.title}' wasn't borrowed"

# Using magic methods
book1 = Book("Python Crash Course", "Eric Matthes", 544, 39.95)
book2 = Book("Automate the Boring Stuff", "Al Sweigart", 592, 29.95)
book3 = Book("Python Crash Course", "Eric Matthes", 544, 39.95)  # Same as book1

print("Magic Methods Demonstration:")
print("=" * 40)

# __str__ and __repr__
print(f"str(book1): {str(book1)}")
print(f"repr(book1): {repr(book1)}")

# __len__
print(f"len(book1): {len(book1)} pages")

# __eq__
print(f"book1 == book2: {book1 == book2}")
print(f"book1 == book3: {book1 == book3}")

# __lt__ (enables sorting)
books = [book1, book2]
books.sort()
print(f"Sorted by pages: {[str(book) for book in books]}")

# __add__
combined_book = book1 + book2
print(f"Combined book: {combined_book}")

# __mul__
multiple_copies = book1 * 3
print(f"Multiple copies: {multiple_copies}")

# __getitem__
print(f"book1[0] (title): {book1[0]}")
print(f"book1[1] (author): {book1[1]}")

# __contains__
print(f"'Python' in book1: {'Python' in book1}")
print(f"'Java' in book1: {'Java' in book1}")

# __bool__
print(f"bool(book1) (available): {bool(book1)}")
book1.is_borrowed = True
print(f"bool(book1) (borrowed): {bool(book1)}")

# __call__
print(f"book2(): {book2()}")
print(f"book2('borrow'): {book2('borrow')}")
print(f"book2('return'): {book2('return')}")
```

### Context Manager Magic Methods
```python
class DatabaseConnection:
    def __init__(self, database_name):
        self.database_name = database_name
        self.connection = None
        self.is_connected = False
    
    def __enter__(self):
        """Called when entering 'with' statement"""
        print(f"Connecting to database: {self.database_name}")
        # Simulate database connection
        self.connection = f"Connection to {self.database_name}"
        self.is_connected = True
        print("Database connection established")
        return self  # Return self to be used in 'as' clause
    
    def __exit__(self, exc_type, exc_value, traceback):
        """Called when exiting 'with' statement"""
        print("Closing database connection")
        self.connection = None
        self.is_connected = False
        
        # Handle exceptions
        if exc_type:
            print(f"Exception occurred: {exc_type.__name__}: {exc_value}")
            # Return False to propagate the exception
            return False
        
        print("Database connection closed successfully")
        return True
    
    def execute_query(self, query):
        if self.is_connected:
            print(f"Executing query: {query}")
            return f"Result of '{query}'"
        else:
            raise ConnectionError("Not connected to database")

# Using context manager
print("Context Manager Example:")
try:
    with DatabaseConnection("user_database") as db:
        result1 = db.execute_query("SELECT * FROM users")
        result2 = db.execute_query("SELECT * FROM orders")
        print(f"Query results: {result1}, {result2}")
        # Connection will be automatically closed
except Exception as e:
    print(f"Error: {e}")

print("\nContext Manager with Exception:")
try:
    with DatabaseConnection("inventory_database") as db:
        db.execute_query("SELECT * FROM products")
        # Simulate an error
        raise ValueError("Simulated error")
        db.execute_query("This won't execute")
except ValueError as e:
    print(f"Caught exception: {e}")
```

## Class vs Instance Variables

### Understanding the Difference
```python
class Student:
    # Class variables (shared by all instances)
    school_name = "Python University"
    total_students = 0
    grade_scale = {
        'A': 90, 'B': 80, 'C': 70, 'D': 60, 'F': 0
    }
    
    def __init__(self, name, student_id):
        # Instance variables (unique to each instance)
        self.name = name
        self.student_id = student_id
        self.grades = []
        self.gpa = 0.0
        
        # Modify class variable
        Student.total_students += 1
    
    def add_grade(self, grade):
        self.grades.append(grade)
        self.calculate_gpa()
    
    def calculate_gpa(self):
        if self.grades:
            self.gpa = sum(self.grades) / len(self.grades)
    
    @classmethod
    def get_total_students(cls):
        return cls.total_students
    
    @classmethod
    def change_school_name(cls, new_name):
        cls.school_name = new_name
    
    @staticmethod
    def convert_grade_to_points(letter_grade):
        grade_points = {'A': 4.0, 'B': 3.0, 'C': 2.0, 'D': 1.0, 'F': 0.0}
        return grade_points.get(letter_grade, 0.0)
    
    def __str__(self):
        return f"{self.name} (ID: {self.student_id}, GPA: {self.gpa:.2f})"

# Creating instances
student1 = Student("Alice Johnson", "S001")
student2 = Student("Bob Smith", "S002")
student3 = Student("Charlie Brown", "S003")

print(f"School: {Student.school_name}")
print(f"Total students: {Student.get_total_students()}")

# Instance variables are independent
student1.add_grade(92)
student1.add_grade(88)
student1.add_grade(95)

student2.add_grade(78)
student2.add_grade(82)
student2.add_grade(85)

print(f"\nStudent 1: {student1}")
print(f"Student 2: {student2}")
print(f"Student 3: {student3}")

# Class variables are shared
print(f"\nAll students attend: {Student.school_name}")
print(f"Grade scale: {Student.grade_scale}")

# Modifying class variable affects all instances
Student.change_school_name("Advanced Python Institute")
print(f"New school name for all: {Student.school_name}")

# But instance variables remain independent
print(f"Student 1 grades: {student1.grades}")
print(f"Student 2 grades: {student2.grades}")

# Static method usage
points = Student.convert_grade_to_points('A')
print(f"Grade 'A' is worth {points} points")
```

### Mutable Class Variables (Pitfall)
```python
class TeamProject:
    # DANGEROUS: Mutable class variable
    shared_tasks = []  # This is shared across ALL instances!
    
    def __init__(self, team_name):
        self.team_name = team_name
        # Better: Instance variable for each team
        self.team_tasks = []
    
    def add_shared_task(self, task):
        # This modifies the class variable
        TeamProject.shared_tasks.append(f"{self.team_name}: {task}")
    
    def add_team_task(self, task):
        # This modifies the instance variable
        self.team_tasks.append(task)

# Demonstrate the pitfall
team_alpha = TeamProject("Alpha")
team_beta = TeamProject("Beta")

# Adding to shared tasks
team_alpha.add_shared_task("Design UI")
team_beta.add_shared_task("Setup database")

# Adding to individual team tasks
team_alpha.add_team_task("Write frontend code")
team_beta.add_team_task("Write backend code")

print("Shared tasks (class variable):")
print(TeamProject.shared_tasks)  # Contains tasks from both teams!

print(f"\nTeam Alpha tasks (instance variable): {team_alpha.team_tasks}")
print(f"Team Beta tasks (instance variable): {team_beta.team_tasks}")

# The problem: shared_tasks is the SAME list for all instances
print(f"team_alpha.shared_tasks: {team_alpha.shared_tasks}")
print(f"team_beta.shared_tasks: {team_beta.shared_tasks}")
print(f"Are they the same object? {team_alpha.shared_tasks is team_beta.shared_tasks}")

# Correct approach for class-wide data
class ImprovedTeamProject:
    all_teams = []  # List to track all team names
    
    def __init__(self, team_name):
        self.team_name = team_name
        self.team_tasks = []  # Each team has its own task list
        
        # Add team name to class list
        ImprovedTeamProject.all_teams.append(team_name)
    
    @classmethod
    def get_all_teams(cls):
        return cls.all_teams.copy()  # Return a copy to prevent modification
    
    def add_task(self, task):
        self.team_tasks.append(task)
    
    def get_tasks(self):
        return self.team_tasks.copy()

# Better approach
team_x = ImprovedTeamProject("Team X")
team_y = ImprovedTeamProject("Team Y")

team_x.add_task("Task 1 for X")
team_y.add_task("Task 1 for Y")

print(f"\nAll teams: {ImprovedTeamProject.get_all_teams()}")
print(f"Team X tasks: {team_x.get_tasks()}")
print(f"Team Y tasks: {team_y.get_tasks()}")
```

## Practice Exercises

### Exercise 1: Library Management System (OOP Version)
```python
class Book:
    def __init__(self, isbn, title, author, publication_year, genre):
        self.isbn = isbn
        self.title = title
        self.author = author
        self.publication_year = publication_year
        self.genre = genre
        self.is_available = True
        self.borrower = None
        self.due_date = None
    
    def __str__(self):
        status = "Available" if self.is_available else f"Borrowed by {self.borrower}"
        return f"'{self.title}' by {self.author} ({self.publication_year}) - {status}"
    
    def __eq__(self, other):
        return isinstance(other, Book) and self.isbn == other.isbn

class Member:
    def __init__(self, member_id, name, email, phone):
        self.member_id = member_id
        self.name = name
        self.email = email
        self.phone = phone
        self.borrowed_books = []
        self.membership_date = None
    
    def __str__(self):
        return f"Member: {self.name} (ID: {self.member_id})"
    
    def can_borrow(self, max_books=3):
        return len(self.borrowed_books) < max_books

class Library:
    def __init__(self, name):
        self.name = name
        self.books = {}  # isbn -> Book object
        self.members = {}  # member_id -> Member object
        self.borrowed_books = {}  # isbn -> member_id
    
    def add_book(self, book):
        if book.isbn in self.books:
            print(f"Book with ISBN {book.isbn} already exists!")
            return False
        
        self.books[book.isbn] = book
        print(f"Added book: {book.title}")
        return True
    
    def add_member(self, member):
        if member.member_id in self.members:
            print(f"Member with ID {member.member_id} already exists!")
            return False
        
        self.members[member.member_id] = member
        from datetime import date
        member.membership_date = date.today()
        print(f"Added member: {member.name}")
        return True
    
    def borrow_book(self, member_id, isbn):
        # Check if member exists
        if member_id not in self.members:
            print("Member not found!")
            return False
        
        # Check if book exists
        if isbn not in self.books:
            print("Book not found!")
            return False
        
        member = self.members[member_id]
        book = self.books[isbn]
        
        # Check if member can borrow more books
        if not member.can_borrow():
            print(f"{member.name} has reached the borrowing limit!")
            return False
        
        # Check if book is available
        if not book.is_available:
            print(f"'{book.title}' is already borrowed!")
            return False
        
        # Process borrowing
        book.is_available = False
        book.borrower = member.name
        
        # Set due date (2 weeks from now)
        from datetime import date, timedelta
        book.due_date = date.today() + timedelta(days=14)
        
        # Update member's borrowed books
        member.borrowed_books.append(isbn)
        
        # Update library's borrowed books tracking
        self.borrowed_books[isbn] = member_id
        
        print(f"{member.name} borrowed '{book.title}' (Due: {book.due_date})")
        return True
    
    def return_book(self, member_id, isbn):
        # Check if the book is actually borrowed by this member
        if isbn not in self.borrowed_books or self.borrowed_books[isbn] != member_id:
            print("This book is not borrowed by this member!")
            return False
        
        member = self.members[member_id]
        book = self.books[isbn]
        
        # Process return
        book.is_available = True
        book.borrower = None
        book.due_date = None
        
        # Update member's borrowed books
        member.borrowed_books.remove(isbn)
        
        # Remove from library's borrowed books tracking
        del self.borrowed_books[isbn]
        
        print(f"{member.name} returned '{book.title}'")
        return True
    
    def search_books(self, search_term):
        """Search books by title, author, or genre"""
        results = []
        search_term = search_term.lower()
        
        for book in self.books.values():
            if (search_term in book.title.lower() or 
                search_term in book.author.lower() or 
                search_term in book.genre.lower()):
                results.append(book)
        
        return results
    
    def get_member_books(self, member_id):
        """Get all books borrowed by a member"""
        if member_id not in self.members:
            return []
        
        member = self.members[member_id]
        borrowed_books = []
        
        for isbn in member.borrowed_books:
            if isbn in self.books:
                borrowed_books.append(self.books[isbn])
        
        return borrowed_books
    
    def get_overdue_books(self):
        """Get all overdue books"""
        from datetime import date
        today = date.today()
        overdue = []
        
        for isbn, member_id in self.borrowed_books.items():
            book = self.books[isbn]
            if book.due_date and book.due_date < today:
                member = self.members[member_id]
                overdue.append({
                    'book': book,
                    'member': member,
                    'days_overdue': (today - book.due_date).days
                })
        
        return overdue
    
    def display_library_stats(self):
        total_books = len(self.books)
        available_books = len([b for b in self.books.values() if b.is_available])
        borrowed_books = total_books - available_books
        total_members = len(self.members)
        
        print(f"\n--- {self.name} Statistics ---")
        print(f"Total Books: {total_books}")
        print(f"Available Books: {available_books}")
        print(f"Borrowed Books: {borrowed_books}")
        print(f"Total Members: {total_members}")
        print(f"Active Borrowers: {len(self.borrowed_books)}")

# Using the Library Management System
def library_demo():
    # Create library
    library = Library("Central City Library")
    
    # Add books
    books = [
        Book("978-0-123456-78-9", "Python Crash Course", "Eric Matthes", 2019, "Programming"),
        Book("978-0-987654-32-1", "Clean Code", "Robert Martin", 2008, "Programming"),
        Book("978-0-111111-11-1", "The Great Gatsby", "F. Scott Fitzgerald", 1925, "Fiction"),
        Book("978-0-222222-22-2", "To Kill a Mockingbird", "Harper Lee", 1960, "Fiction"),
        Book("978-0-333333-33-3", "1984", "George Orwell", 1949, "Dystopian Fiction")
    ]
    
    for book in books:
        library.add_book(book)
    
    # Add members
    members = [
        Member("M001", "Alice Johnson", "alice@email.com", "123-456-7890"),
        Member("M002", "Bob Smith", "bob@email.com", "234-567-8901"),
        Member("M003", "Charlie Brown", "charlie@email.com", "345-678-9012")
    ]
    
    for member in members:
        library.add_member(member)
    
    # Demonstrate functionality
    print("\n=== Library Operations Demo ===")
    
    # Borrow books
    library.borrow_book("M001", "978-0-123456-78-9")
    library.borrow_book("M001", "978-0-987654-32-1")
    library.borrow_book("M002", "978-0-111111-11-1")
    
    # Try to borrow unavailable book
    library.borrow_book("M003", "978-0-123456-78-9")
    
    # Search books
    print(f"\nSearching for 'Python':")
    python_books = library.search_books("Python")
    for book in python_books:
        print(f"  {book}")
    
    # Check member's borrowed books
    print(f"\nAlice's borrowed books:")
    alice_books = library.get_member_books("M001")
    for book in alice_books:
        print(f"  {book}")
    
    # Return a book
    library.return_book("M001", "978-0-123456-78-9")
    
    # Display library statistics
    library.display_library_stats()
    
    # Check for overdue books (in a real system, some books would be overdue)
    overdue = library.get_overdue_books()
    if overdue:
        print(f"\nOverdue Books:")
        for item in overdue:
            print(f"  '{item['book'].title}' borrowed by {item['member'].name} "
                  f"({item['days_overdue']} days overdue)")
    else:
        print(f"\nNo overdue books!")

# Run the demo
library_demo()
```

### Exercise 2: E-commerce System with Multiple Classes
```python
from datetime import datetime, date
from enum import Enum

class OrderStatus(Enum):
    PENDING = "pending"
    CONFIRMED = "confirmed"
    SHIPPED = "shipped"
    DELIVERED = "delivered"
    CANCELLED = "cancelled"

class Product:
    def __init__(self, product_id, name, category, price, stock_quantity, description=""):
        self.product_id = product_id
        self.name = name
        self.category = category
        self.price = price
        self.stock_quantity = stock_quantity
        self.description = description
        self.rating = 0.0
        self.reviews = []
    
    def update_stock(self, quantity):
        """Update stock quantity"""
        if self.stock_quantity + quantity >= 0:
            self.stock_quantity += quantity
            return True
        return False
    
    def is_available(self, quantity=1):
        """Check if product is available in required quantity"""
        return self.stock_quantity >= quantity
    
    def add_review(self, rating, comment):
        """Add a review for the product"""
        if 1 <= rating <= 5:
            self.reviews.append({"rating": rating, "comment": comment, "date": date.today()})
            self._calculate_average_rating()
    
    def _calculate_average_rating(self):
        """Calculate average rating from all reviews"""
        if self.reviews:
            total_rating = sum(review["rating"] for review in self.reviews)
            self.rating = total_rating / len(self.reviews)
    
    def __str__(self):
        return f"{self.name} - ${self.price:.2f} (Stock: {self.stock_quantity})"

class Customer:
    def __init__(self, customer_id, name, email, phone, address=""):
        self.customer_id = customer_id
        self.name = name
        self.email = email
        self.phone = phone
        self.address = address
        self.registration_date = date.today()
        self.order_history = []
    
    def update_profile(self, **kwargs):
        """Update customer profile information"""
        for key, value in kwargs.items():
            if hasattr(self, key) and key != 'customer_id':
                setattr(self, key, value)
    
    def add_order(self, order):
        """Add order to customer's history"""
        self.order_history.append(order.order_id)
    
    def __str__(self):
        return f"Customer: {self.name} ({self.email})"

class CartItem:
    def __init__(self, product, quantity):
        self.product = product
        self.quantity = quantity
    
    @property
    def total_price(self):
        return self.product.price * self.quantity
    
    def __str__(self):
        return f"{self.quantity}x {self.product.name} = ${self.total_price:.2f}"

class ShoppingCart:
    def __init__(self, customer):
        self.customer = customer
        self.items = []
        self.created_date = datetime.now()
    
    def add_item(self, product, quantity):
        """Add item to cart"""
        if not product.is_available(quantity):
            print(f"Only {product.stock_quantity} units available for {product.name}")
            return False
        
        # Check if product already in cart
        for item in self.items:
            if item.product.product_id == product.product_id:
                item.quantity += quantity
                print(f"Updated {product.name} quantity to {item.quantity}")
                return True
        
        # Add new item
        self.items.append(CartItem(product, quantity))
        print(f"Added {quantity}x {product.name} to cart")
        return True
    
    def remove_item(self, product_id):
        """Remove item from cart"""
        self.items = [item for item in self.items if item.product.product_id != product_id]
    
    def update_quantity(self, product_id, new_quantity):
        """Update quantity of item in cart"""
        for item in self.items:
            if item.product.product_id == product_id:
                if new_quantity <= 0:
                    self.remove_item(product_id)
                else:
                    item.quantity = new_quantity
                return True
        return False
    
    @property
    def total_amount(self):
        """Calculate total amount of all items in cart"""
        return sum(item.total_price for item in self.items)
    
    @property
    def total_items(self):
        """Calculate total number of items in cart"""
        return sum(item.quantity for item in self.items)
    
    def clear(self):
        """Clear all items from cart"""
        self.items = []
    
    def display_cart(self):
        """Display cart contents"""
        if not self.items:
            print("Cart is empty")
            return
        
        print(f"\n--- Shopping Cart for {self.customer.name} ---")
        for item in self.items:
            print(f"  {item}")
        print(f"Total Items: {self.total_items}")
        print(f"Total Amount: ${self.total_amount:.2f}")
        print("-" * 40)

class Order:
    order_counter = 1000
    
    def __init__(self, customer, cart):
        Order.order_counter += 1
        self.order_id = f"ORD{Order.order_counter}"
        self.customer = customer
        self.items = cart.items.copy()  # Copy cart items
        self.order_date = datetime.now()
        self.status = OrderStatus.PENDING
        self.total_amount = cart.total_amount
        self.shipping_address = customer.address
        
    def confirm_order(self):
        """Confirm the order and update product stock"""
        if self.status != OrderStatus.PENDING:
            print("Order cannot be confirmed")
            return False
        
        # Check stock availability
        for item in self.items:
            if not item.product.is_available(item.quantity):
                print(f"Insufficient stock for {item.product.name}")
                return False
        
        # Update stock quantities
        for item in self.items:
            item.product.update_stock(-item.quantity)
        
        self.status = OrderStatus.CONFIRMED
        self.customer.add_order(self)
        print(f"Order {self.order_id} confirmed")
        return True
    
    def ship_order(self):
        """Mark order as shipped"""
        if self.status == OrderStatus.CONFIRMED:
            self.status = OrderStatus.SHIPPED
            print(f"Order {self.order_id} shipped")
            return True
        return False
    
    def deliver_order(self):
        """Mark order as delivered"""
        if self.status == OrderStatus.SHIPPED:
            self.status = OrderStatus.DELIVERED
            print(f"Order {self.order_id} delivered")
            return True
        return False
    
    def cancel_order(self):
        """Cancel the order and restore stock"""
        if self.status in [OrderStatus.PENDING, OrderStatus.CONFIRMED]:
            # Restore stock if order was confirmed
            if self.status == OrderStatus.CONFIRMED:
                for item in self.items:
                    item.product.update_stock(item.quantity)
            
            self.status = OrderStatus.CANCELLED
            print(f"Order {self.order_id} cancelled")
            return True
        return False
    
    def display_order(self):
        """Display order details"""
        print(f"\n--- Order {self.order_id} ---")
        print(f"Customer: {self.customer.name}")
        print(f"Date: {self.order_date.strftime('%Y-%m-%d %H:%M')}")
        print(f"Status: {self.status.value.title()}")
        print(f"Items:")
        for item in self.items:
            print(f"  {item}")
        print(f"Total: ${self.total_amount:.2f}")
        print(f"Shipping Address: {self.shipping_address}")
        print("-" * 30)

class ECommerceStore:
    def __init__(self, name):
        self.name = name
        self.products = {}
        self.customers = {}
        self.orders = {}
        self.active_carts = {}
    
    def add_product(self, product):
        """Add product to store"""
        self.products[product.product_id] = product
        print(f"Added product: {product.name}")
    
    def register_customer(self, customer):
        """Register new customer"""
        if customer.customer_id in self.customers:
            print("Customer already registered")
            return False
        
        self.customers[customer.customer_id] = customer
        print(f"Registered customer: {customer.name}")
        return True
    
    def get_customer_cart(self, customer_id):
        """Get or create shopping cart for customer"""
        if customer_id not in self.customers:
            print("Customer not found")
            return None
        
        customer = self.customers[customer_id]
        
        if customer_id not in self.active_carts:
            self.active_carts[customer_id] = ShoppingCart(customer)
        
        return self.active_carts[customer_id]
    
    def search_products(self, search_term="", category=""):
        """Search products by name or category"""
        results = []
        search_term = search_term.lower()
        category = category.lower()
        
        for product in self.products.values():
            name_match = search_term in product.name.lower() if search_term else True
            category_match = category in product.category.lower() if category else True
            
            if name_match and category_match:
                results.append(product)
        
        return results
    
    def place_order(self, customer_id):
        """Place order from customer's cart"""
        cart = self.get_customer_cart(customer_id)
        if not cart or not cart.items:
            print("Cart is empty")
            return None
        
        order = Order(cart.customer, cart)
        
        if order.confirm_order():
            self.orders[order.order_id] = order
            cart.clear()  # Clear cart after successful order
            return order
        
        return None
    
    def get_customer_orders(self, customer_id):
        """Get all orders for a customer"""
        customer_orders = []
        for order in self.orders.values():
            if order.customer.customer_id == customer_id:
                customer_orders.append(order)
        
        return sorted(customer_orders, key=lambda x: x.order_date, reverse=True)
    
    def display_store_stats(self):
        """Display store statistics"""
        total_products = len(self.products)
        total_customers = len(self.customers)
        total_orders = len(self.orders)
        
        # Calculate revenue
        total_revenue = sum(order.total_amount for order in self.orders.values() 
                          if order.status == OrderStatus.DELIVERED)
        
        print(f"\n--- {self.name} Statistics ---")
        print(f"Total Products: {total_products}")
        print(f"Total Customers: {total_customers}")
        print(f"Total Orders: {total_orders}")
        print(f"Total Revenue: ${total_revenue:.2f}")

# Demo the E-commerce System
def ecommerce_demo():
    # Create store
    store = ECommerceStore("TechShop Online")
    
    # Add products
    products = [
        Product("P001", "Gaming Laptop", "Electronics", 1299.99, 10, "High-performance gaming laptop"),
        Product("P002", "Wireless Mouse", "Electronics", 29.99, 50, "Ergonomic wireless mouse"),
        Product("P003", "Mechanical Keyboard", "Electronics", 149.99, 25, "RGB mechanical keyboard"),
        Product("P004", "Monitor 27inch", "Electronics", 299.99, 15, "4K Ultra HD monitor"),
        Product("P005", "USB Cable", "Accessories", 12.99, 100, "High-speed USB-C cable")
    ]
    
    for product in products:
        store.add_product(product)
    
    # Register customers
    customers = [
        Customer("C001", "Alice Johnson", "alice@email.com", "123-456-7890", "123 Main St"),
        Customer("C002", "Bob Smith", "bob@email.com", "234-567-8901", "456 Oak Ave"),
        Customer("C003", "Charlie Brown", "charlie@email.com", "345-678-9012", "789 Pine Rd")
    ]
    
    for customer in customers:
        store.register_customer(customer)
    
    # Simulate shopping
    print(f"\n=== E-commerce Operations Demo ===")
    
    # Alice shops
    alice_cart = store.get_customer_cart("C001")
    alice_cart.add_item(store.products["P001"], 1)  # Gaming Laptop
    alice_cart.add_item(store.products["P002"], 2)  # 2x Wireless Mouse
    alice_cart.add_item(store.products["P003"], 1)  # Mechanical Keyboard
    
    alice_cart.display_cart()
    
    # Place Alice's order
    alice_order = store.place_order("C001")
    if alice_order:
        alice_order.display_order()
    
    # Bob shops
    bob_cart = store.get_customer_cart("C002")
    bob_cart.add_item(store.products["P004"], 1)  # Monitor
    bob_cart.add_item(store.products["P005"], 3)  # 3x USB Cable
    
    bob_order = store.place_order("C002")
    if bob_order:
        bob_order.ship_order()
        bob_order.deliver_order()
    
    # Search products
    print(f"\nSearching for 'mouse':")
    mouse_products = store.search_products("mouse")
    for product in mouse_products:
        print(f"  {product}")
    
    # Display customer order history
    print(f"\nAlice's Order History:")
    alice_orders = store.get_customer_orders("C001")
    for order in alice_orders:
        print(f"  Order {order.order_id}: ${order.total_amount:.2f} ({order.status.value})")
    
    # Add product review
    store.products["P001"].add_review(5, "Excellent gaming laptop!")
    store.products["P001"].add_review(4, "Great performance, a bit expensive")
    
    print(f"\nGaming Laptop Rating: {store.products['P001'].rating:.1f}/5.0")
    
    # Display store statistics
    store.display_store_stats()

# Run the demo
ecommerce_demo()
```

## Chapter Summary

In this chapter, you mastered **Object-Oriented Programming** - the foundation of modern software design:

### **Key OOP Concepts:**

#### **Classes and Objects:**
- **Class**: Blueprint for creating objects
- **Object**: Instance of a class with its own data
- **Attributes**: Data stored in objects (instance variables)
- **Methods**: Functions that operate on objects

#### **Four Pillars of OOP:**

1. **Encapsulation**: 
   - Bundle data and methods together
   - Control access with private/protected members
   - Use properties for controlled access

2. **Inheritance**:
   - Create new classes based on existing ones
   - Reuse and extend functionality
   - Method overriding for specialized behavior

3. **Polymorphism**:
   - Same interface, different implementations
   - Duck typing in Python
   - Method overriding and overloading

4. **Abstraction**:
   - Hide complex implementation details
   - Abstract base classes and interfaces
   - Focus on what objects do, not how

### **Advanced Features:**

#### **Special Methods (Magic Methods):**
- `__init__`: Constructor
- `__str__`, `__repr__`: String representations
- `__eq__`, `__lt__`: Comparison operators
- `__add__`, `__mul__`: Arithmetic operations
- `__len__`, `__getitem__`: Built-in function support

#### **Class vs Instance Variables:**
- **Class variables**: Shared by all instances
- **Instance variables**: Unique to each object
- **Class methods**: Operate on class, not instance
- **Static methods**: Don't need class or instance

#### **Property Decorators:**
- `@property`: Create getter methods
- `@property.setter`: Create setter methods
- Validation and computed properties

### **Best Practices:**

1. **Design Principles:**
   - Single Responsibility Principle
   - Use meaningful class and method names
   - Keep methods focused and small
   - Prefer composition over inheritance

2. **Code Organization:**
   - Group related functionality in classes
   - Use inheritance for "is-a" relationships
   - Use composition for "has-a" relationships
   - Document classes and methods with docstrings

3. **Encapsulation Guidelines:**
   - Make attributes private when appropriate
   - Use properties for controlled access
   - Validate input in setters
   - Don't expose internal implementation details

### **When to Use OOP:**

✅ **Good for:**
- Complex applications with multiple entities
- Code that needs to be reusable and maintainable
- Modeling real-world objects and relationships
- Large projects with multiple developers

❌ **Overkill for:**
- Simple scripts and utilities
- Mathematical calculations
- Data processing pipelines
- Small, single-purpose programs

### **Real-World Applications:**
- **Library Management**: Books, Members, Transactions
- **E-commerce**: Products, Customers, Orders, Shopping Carts
- **Banking Systems**: Accounts, Transactions, Customers
- **Game Development**: Players, Characters, Items, Levels
- **Web Applications**: Users, Posts, Comments, Sessions

### **Next Chapter Preview:**
In Chapter 7, we'll explore **Exception Handling** - how to gracefully handle errors and unexpected situations in your programs.

---

**OOP is essential for building robust, scalable applications. Practice with real-world examples to master these concepts!**
