# Practical Exercises and Mini-Projects

## Table of Contents
1. [Beginner Projects](#beginner-projects)
2. [Intermediate Projects](#intermediate-projects)
3. [Advanced Projects](#advanced-projects)
4. [Data Analysis Projects](#data-analysis-projects)
5. [Web Scraping Projects](#web-scraping-projects)
6. [File Processing Projects](#file-processing-projects)
7. [Algorithm Implementation](#algorithm-implementation)
8. [System Administration Tools](#system-administration-tools)

## Beginner Projects

### Project 1: Personal Finance Calculator
```python
"""
Personal Finance Calculator
Features: Income/expense tracking, budget analysis, savings goals
"""

import json
from datetime import datetime, date
from pathlib import Path

class PersonalFinanceCalculator:
    def __init__(self):
        self.data_file = "finance_data.json"
        self.data = self.load_data()
    
    def load_data(self):
        """Load financial data from file."""
        if Path(self.data_file).exists():
            try:
                with open(self.data_file, 'r') as file:
                    return json.load(file)
            except json.JSONDecodeError:
                pass
        
        return {
            "income": [],
            "expenses": [],
            "savings_goals": [],
            "categories": {
                "income": ["Salary", "Freelance", "Investment", "Other"],
                "expense": ["Food", "Transportation", "Housing", "Entertainment", "Bills", "Other"]
            }
        }
    
    def save_data(self):
        """Save financial data to file."""
        with open(self.data_file, 'w') as file:
            json.dump(self.data, file, indent=2)
    
    def add_income(self):
        """Add income entry."""
        print("\n--- Add Income ---")
        amount = float(input("Enter amount: $"))
        
        print("Categories:")
        for i, category in enumerate(self.data["categories"]["income"], 1):
            print(f"{i}. {category}")
        
        choice = int(input("Select category (number): ")) - 1
        category = self.data["categories"]["income"][choice]
        
        description = input("Enter description: ")
        date_str = input("Enter date (YYYY-MM-DD) or press Enter for today: ")
        
        if not date_str:
            date_str = date.today().isoformat()
        
        entry = {
            "amount": amount,
            "category": category,
            "description": description,
            "date": date_str
        }
        
        self.data["income"].append(entry)
        self.save_data()
        print(f"Income of ${amount:.2f} added successfully!")
    
    def add_expense(self):
        """Add expense entry."""
        print("\n--- Add Expense ---")
        amount = float(input("Enter amount: $"))
        
        print("Categories:")
        for i, category in enumerate(self.data["categories"]["expense"], 1):
            print(f"{i}. {category}")
        
        choice = int(input("Select category (number): ")) - 1
        category = self.data["categories"]["expense"][choice]
        
        description = input("Enter description: ")
        date_str = input("Enter date (YYYY-MM-DD) or press Enter for today: ")
        
        if not date_str:
            date_str = date.today().isoformat()
        
        entry = {
            "amount": amount,
            "category": category,
            "description": description,
            "date": date_str
        }
        
        self.data["expenses"].append(entry)
        self.save_data()
        print(f"Expense of ${amount:.2f} added successfully!")
    
    def view_summary(self):
        """Display financial summary."""
        print("\n--- Financial Summary ---")
        
        # Calculate totals
        total_income = sum(item["amount"] for item in self.data["income"])
        total_expenses = sum(item["amount"] for item in self.data["expenses"])
        net_balance = total_income - total_expenses
        
        print(f"Total Income: ${total_income:.2f}")
        print(f"Total Expenses: ${total_expenses:.2f}")
        print(f"Net Balance: ${net_balance:.2f}")
        
        if net_balance > 0:
            print("✅ You're saving money!")
        else:
            print("⚠️  You're spending more than you earn!")
        
        # Category breakdown
        print(f"\n--- Income by Category ---")
        income_by_category = {}
        for item in self.data["income"]:
            category = item["category"]
            income_by_category[category] = income_by_category.get(category, 0) + item["amount"]
        
        for category, amount in income_by_category.items():
            percentage = (amount / total_income * 100) if total_income > 0 else 0
            print(f"{category}: ${amount:.2f} ({percentage:.1f}%)")
        
        print(f"\n--- Expenses by Category ---")
        expenses_by_category = {}
        for item in self.data["expenses"]:
            category = item["category"]
            expenses_by_category[category] = expenses_by_category.get(category, 0) + item["amount"]
        
        for category, amount in expenses_by_category.items():
            percentage = (amount / total_expenses * 100) if total_expenses > 0 else 0
            print(f"{category}: ${amount:.2f} ({percentage:.1f}%)")
    
    def set_savings_goal(self):
        """Set a savings goal."""
        print("\n--- Set Savings Goal ---")
        goal_name = input("Enter goal name: ")
        target_amount = float(input("Enter target amount: $"))
        target_date = input("Enter target date (YYYY-MM-DD): ")
        
        goal = {
            "name": goal_name,
            "target_amount": target_amount,
            "target_date": target_date,
            "created_date": date.today().isoformat()
        }
        
        self.data["savings_goals"].append(goal)
        self.save_data()
        print(f"Savings goal '{goal_name}' set for ${target_amount:.2f}!")
    
    def view_goals_progress(self):
        """View progress on savings goals."""
        if not self.data["savings_goals"]:
            print("No savings goals set yet.")
            return
        
        print("\n--- Savings Goals Progress ---")
        current_balance = sum(item["amount"] for item in self.data["income"]) - \
                         sum(item["amount"] for item in self.data["expenses"])
        
        for goal in self.data["savings_goals"]:
            progress_percentage = (current_balance / goal["target_amount"] * 100) if goal["target_amount"] > 0 else 0
            
            print(f"\nGoal: {goal['name']}")
            print(f"Target: ${goal['target_amount']:.2f}")
            print(f"Current Balance: ${current_balance:.2f}")
            print(f"Progress: {progress_percentage:.1f}%")
            print(f"Target Date: {goal['target_date']}")
            
            if current_balance >= goal["target_amount"]:
                print("🎉 Goal achieved!")
            else:
                remaining = goal["target_amount"] - current_balance
                print(f"Remaining: ${remaining:.2f}")
    
    def run(self):
        """Main application loop."""
        while True:
            print("\n" + "="*40)
            print("   PERSONAL FINANCE CALCULATOR")
            print("="*40)
            print("1. Add Income")
            print("2. Add Expense")
            print("3. View Summary")
            print("4. Set Savings Goal")
            print("5. View Goals Progress")
            print("6. Exit")
            
            choice = input("\nEnter choice (1-6): ").strip()
            
            try:
                if choice == "1":
                    self.add_income()
                elif choice == "2":
                    self.add_expense()
                elif choice == "3":
                    self.view_summary()
                elif choice == "4":
                    self.set_savings_goal()
                elif choice == "5":
                    self.view_goals_progress()
                elif choice == "6":
                    print("Goodbye!")
                    break
                else:
                    print("Invalid choice!")
            except (ValueError, IndexError):
                print("Invalid input! Please try again.")
            except Exception as e:
                print(f"Error: {e}")

# Run the application
if __name__ == "__main__":
    calculator = PersonalFinanceCalculator()
    calculator.run()
```

### Project 2: Password Generator and Manager
```python
"""
Password Generator and Manager
Features: Generate secure passwords, store passwords safely, check password strength
"""

import random
import string
import json
import hashlib
from pathlib import Path

class PasswordManager:
    def __init__(self):
        self.data_file = "passwords.json"
        self.master_password_hash = None
        self.passwords = {}
        self.load_data()
    
    def hash_password(self, password):
        """Hash a password using SHA-256."""
        return hashlib.sha256(password.encode()).hexdigest()
    
    def load_data(self):
        """Load encrypted password data."""
        if Path(self.data_file).exists():
            try:
                with open(self.data_file, 'r') as file:
                    data = json.load(file)
                    self.master_password_hash = data.get("master_hash")
                    self.passwords = data.get("passwords", {})
            except json.JSONDecodeError:
                pass
    
    def save_data(self):
        """Save encrypted password data."""
        data = {
            "master_hash": self.master_password_hash,
            "passwords": self.passwords
        }
        with open(self.data_file, 'w') as file:
            json.dump(data, file, indent=2)
    
    def setup_master_password(self):
        """Set up master password for first-time users."""
        print("\n--- Master Password Setup ---")
        print("This password will protect all your stored passwords.")
        
        while True:
            master_password = input("Enter master password: ")
            confirm_password = input("Confirm master password: ")
            
            if master_password == confirm_password:
                if len(master_password) < 8:
                    print("Master password must be at least 8 characters long!")
                    continue
                
                self.master_password_hash = self.hash_password(master_password)
                self.save_data()
                print("Master password set successfully!")
                return True
            else:
                print("Passwords don't match! Please try again.")
    
    def authenticate(self):
        """Authenticate user with master password."""
        if not self.master_password_hash:
            return self.setup_master_password()
        
        attempts = 3
        while attempts > 0:
            password = input("Enter master password: ")
            if self.hash_password(password) == self.master_password_hash:
                return True
            else:
                attempts -= 1
                print(f"Incorrect password! {attempts} attempts remaining.")
        
        print("Authentication failed!")
        return False
    
    def generate_password(self, length=12, include_uppercase=True, 
                         include_lowercase=True, include_numbers=True, 
                         include_symbols=True):
        """Generate a secure password."""
        characters = ""
        
        if include_lowercase:
            characters += string.ascii_lowercase
        if include_uppercase:
            characters += string.ascii_uppercase
        if include_numbers:
            characters += string.digits
        if include_symbols:
            characters += "!@#$%^&*()_+-=[]{}|;:,.<>?"
        
        if not characters:
            return "Error: No character types selected!"
        
        # Ensure at least one character from each selected type
        password = []
        if include_lowercase:
            password.append(random.choice(string.ascii_lowercase))
        if include_uppercase:
            password.append(random.choice(string.ascii_uppercase))
        if include_numbers:
            password.append(random.choice(string.digits))
        if include_symbols:
            password.append(random.choice("!@#$%^&*()_+-=[]{}|;:,.<>?"))
        
        # Fill remaining length with random characters
        for _ in range(length - len(password)):
            password.append(random.choice(characters))
        
        # Shuffle the password
        random.shuffle(password)
        return ''.join(password)
    
    def check_password_strength(self, password):
        """Check password strength and provide feedback."""
        score = 0
        feedback = []
        
        # Length check
        if len(password) >= 12:
            score += 2
        elif len(password) >= 8:
            score += 1
        else:
            feedback.append("Use at least 8 characters (12+ recommended)")
        
        # Character variety checks
        if any(c.islower() for c in password):
            score += 1
        else:
            feedback.append("Include lowercase letters")
        
        if any(c.isupper() for c in password):
            score += 1
        else:
            feedback.append("Include uppercase letters")
        
        if any(c.isdigit() for c in password):
            score += 1
        else:
            feedback.append("Include numbers")
        
        if any(c in "!@#$%^&*()_+-=[]{}|;:,.<>?" for c in password):
            score += 1
        else:
            feedback.append("Include symbols (!@#$%^&* etc.)")
        
        # Common patterns check
        common_patterns = ['123', 'abc', 'password', 'admin', '000', '111']
        if any(pattern in password.lower() for pattern in common_patterns):
            score -= 1
            feedback.append("Avoid common patterns and words")
        
        # Determine strength
        if score >= 6:
            strength = "Very Strong"
        elif score >= 4:
            strength = "Strong"
        elif score >= 3:
            strength = "Medium"
        elif score >= 2:
            strength = "Weak"
        else:
            strength = "Very Weak"
        
        return {
            "strength": strength,
            "score": max(0, score),
            "feedback": feedback
        }
    
    def interactive_password_generator(self):
        """Interactive password generator with customization."""
        print("\n--- Password Generator ---")
        
        try:
            length = int(input("Password length (default 12): ") or "12")
            length = max(4, min(128, length))  # Limit between 4-128 chars
        except ValueError:
            length = 12
        
        print("\nCharacter types to include:")
        include_upper = input("Include uppercase letters? (y/n, default y): ").lower() != 'n'
        include_lower = input("Include lowercase letters? (y/n, default y): ").lower() != 'n'
        include_numbers = input("Include numbers? (y/n, default y): ").lower() != 'n'
        include_symbols = input("Include symbols? (y/n, default y): ").lower() != 'n'
        
        # Generate multiple options
        print(f"\nGenerated passwords ({length} characters):")
        for i in range(5):
            password = self.generate_password(
                length, include_upper, include_lower, 
                include_numbers, include_symbols
            )
            strength = self.check_password_strength(password)
            print(f"{i+1}. {password} ({strength['strength']})")
        
        # Option to use generated password
        choice = input("\nUse one of these passwords? Enter number (1-5) or 'n' to skip: ")
        if choice in ['1', '2', '3', '4', '5']:
            password = self.generate_password(
                length, include_upper, include_lower, 
                include_numbers, include_symbols
            )
            website = input("Enter website/service name: ")
            username = input("Enter username/email: ")
            self.store_password(website, username, password)
    
    def store_password(self, website, username, password):
        """Store a password for a website."""
        if website in self.passwords:
            overwrite = input(f"Password for {website} exists. Overwrite? (y/n): ")
            if overwrite.lower() != 'y':
                return
        
        self.passwords[website] = {
            "username": username,
            "password": password,
            "created": str(datetime.now().date())
        }
        
        self.save_data()
        print(f"Password for {website} stored successfully!")
    
    def retrieve_password(self):
        """Retrieve a stored password."""
        if not self.passwords:
            print("No passwords stored yet!")
            return
        
        print("\n--- Stored Passwords ---")
        websites = list(self.passwords.keys())
        
        for i, website in enumerate(websites, 1):
            print(f"{i}. {website}")
        
        try:
            choice = int(input("\nSelect website (number): ")) - 1
            if 0 <= choice < len(websites):
                website = websites[choice]
                data = self.passwords[website]
                print(f"\nWebsite: {website}")
                print(f"Username: {data['username']}")
                print(f"Password: {data['password']}")
                print(f"Created: {data['created']}")
            else:
                print("Invalid selection!")
        except ValueError:
            print("Invalid input!")
    
    def list_passwords(self):
        """List all stored passwords (without revealing actual passwords)."""
        if not self.passwords:
            print("No passwords stored yet!")
            return
        
        print("\n--- Password List ---")
        for website, data in self.passwords.items():
            print(f"Website: {website}")
            print(f"Username: {data['username']}")
            print(f"Password: {'*' * len(data['password'])}")
            print(f"Created: {data['created']}")
            print("-" * 30)
    
    def check_password_interactive(self):
        """Interactive password strength checker."""
        print("\n--- Password Strength Checker ---")
        password = input("Enter password to check: ")
        
        result = self.check_password_strength(password)
        
        print(f"\nPassword Strength: {result['strength']}")
        print(f"Score: {result['score']}/6")
        
        if result['feedback']:
            print("\nSuggestions for improvement:")
            for suggestion in result['feedback']:
                print(f"• {suggestion}")
        else:
            print("\n✅ Excellent password!")
    
    def run(self):
        """Main application loop."""
        print("Welcome to Password Manager!")
        
        if not self.authenticate():
            return
        
        while True:
            print("\n" + "="*40)
            print("      PASSWORD MANAGER")
            print("="*40)
            print("1. Generate Password")
            print("2. Store Password")
            print("3. Retrieve Password")
            print("4. List All Passwords")
            print("5. Check Password Strength")
            print("6. Exit")
            
            choice = input("\nEnter choice (1-6): ").strip()
            
            try:
                if choice == "1":
                    self.interactive_password_generator()
                elif choice == "2":
                    website = input("Enter website/service name: ")
                    username = input("Enter username/email: ")
                    password = input("Enter password: ")
                    self.store_password(website, username, password)
                elif choice == "3":
                    self.retrieve_password()
                elif choice == "4":
                    self.list_passwords()
                elif choice == "5":
                    self.check_password_interactive()
                elif choice == "6":
                    print("Goodbye!")
                    break
                else:
                    print("Invalid choice!")
            except Exception as e:
                print(f"Error: {e}")

# Run the application
if __name__ == "__main__":
    from datetime import datetime
    manager = PasswordManager()
    manager.run()
```

## Intermediate Projects

### Project 3: Inventory Management System
```python
"""
Inventory Management System
Features: Product tracking, stock management, low stock alerts, sales reporting
"""

import json
from datetime import datetime, date
from pathlib import Path

class InventorySystem:
    def __init__(self):
        self.data_file = "inventory.json"
        self.sales_file = "sales_history.json"
        self.inventory = {}
        self.sales_history = []
        self.load_data()
    
    def load_data(self):
        """Load inventory and sales data."""
        # Load inventory
        if Path(self.data_file).exists():
            try:
                with open(self.data_file, 'r') as file:
                    self.inventory = json.load(file)
            except json.JSONDecodeError:
                pass
        
        # Load sales history
        if Path(self.sales_file).exists():
            try:
                with open(self.sales_file, 'r') as file:
                    self.sales_history = json.load(file)
            except json.JSONDecodeError:
                pass
    
    def save_data(self):
        """Save inventory and sales data."""
        with open(self.data_file, 'w') as file:
            json.dump(self.inventory, file, indent=2)
        
        with open(self.sales_file, 'w') as file:
            json.dump(self.sales_history, file, indent=2)
    
    def add_product(self):
        """Add a new product to inventory."""
        print("\n--- Add Product ---")
        
        product_id = input("Enter product ID: ").upper().strip()
        if product_id in self.inventory:
            print("Product ID already exists!")
            return
        
        name = input("Enter product name: ").strip()
        category = input("Enter category: ").strip()
        price = float(input("Enter price per unit: $"))
        initial_stock = int(input("Enter initial stock quantity: "))
        min_stock = int(input("Enter minimum stock level (for alerts): "))
        supplier = input("Enter supplier name: ").strip()
        
        product = {
            "name": name,
            "category": category,
            "price": price,
            "stock": initial_stock,
            "min_stock": min_stock,
            "supplier": supplier,
            "date_added": date.today().isoformat(),
            "last_updated": date.today().isoformat()
        }
        
        self.inventory[product_id] = product
        self.save_data()
        print(f"Product '{name}' added successfully with ID: {product_id}")
    
    def update_stock(self):
        """Update stock levels for a product."""
        if not self.inventory:
            print("No products in inventory!")
            return
        
        print("\n--- Update Stock ---")
        self.display_products_summary()
        
        product_id = input("\nEnter product ID: ").upper().strip()
        if product_id not in self.inventory:
            print("Product not found!")
            return
        
        product = self.inventory[product_id]
        current_stock = product["stock"]
        
        print(f"Current stock for {product['name']}: {current_stock}")
        print("1. Add stock (received shipment)")
        print("2. Remove stock (damage/loss)")
        print("3. Set exact stock level")
        
        choice = input("Enter choice (1-3): ").strip()
        
        try:
            if choice == "1":
                quantity = int(input("Enter quantity to add: "))
                product["stock"] += quantity
                print(f"Added {quantity} units. New stock: {product['stock']}")
            elif choice == "2":
                quantity = int(input("Enter quantity to remove: "))
                if quantity > current_stock:
                    print("Cannot remove more than current stock!")
                    return
                product["stock"] -= quantity
                print(f"Removed {quantity} units. New stock: {product['stock']}")
            elif choice == "3":
                new_stock = int(input("Enter new stock level: "))
                if new_stock < 0:
                    print("Stock cannot be negative!")
                    return
                product["stock"] = new_stock
                print(f"Stock set to: {new_stock}")
            else:
                print("Invalid choice!")
                return
            
            product["last_updated"] = date.today().isoformat()
            self.save_data()
            
            # Check for low stock alert
            if product["stock"] <= product["min_stock"]:
                print(f"⚠️  LOW STOCK ALERT for {product['name']}!")
        
        except ValueError:
            print("Invalid quantity entered!")
    
    def process_sale(self):
        """Process a product sale."""
        if not self.inventory:
            print("No products in inventory!")
            return
        
        print("\n--- Process Sale ---")
        self.display_products_summary()
        
        sale_items = []
        total_amount = 0
        
        while True:
            product_id = input("\nEnter product ID (or 'done' to finish): ").upper().strip()
            if product_id.lower() == 'done':
                break
            
            if product_id not in self.inventory:
                print("Product not found!")
                continue
            
            product = self.inventory[product_id]
            
            try:
                quantity = int(input(f"Enter quantity to sell (available: {product['stock']}): "))
                
                if quantity > product['stock']:
                    print("Insufficient stock!")
                    continue
                
                if quantity <= 0:
                    print("Quantity must be positive!")
                    continue
                
                # Calculate item total
                item_total = quantity * product['price']
                
                sale_items.append({
                    "product_id": product_id,
                    "name": product['name'],
                    "quantity": quantity,
                    "unit_price": product['price'],
                    "total": item_total
                })
                
                total_amount += item_total
                print(f"Added: {quantity}x {product['name']} = ${item_total:.2f}")
            
            except ValueError:
                print("Invalid quantity!")
        
        if not sale_items:
            print("No items to sell!")
            return
        
        # Display sale summary
        print(f"\n--- Sale Summary ---")
        for item in sale_items:
            print(f"{item['quantity']}x {item['name']} @ ${item['unit_price']:.2f} = ${item['total']:.2f}")
        print(f"Total: ${total_amount:.2f}")
        
        confirm = input("\nConfirm sale? (y/n): ").lower()
        if confirm != 'y':
            print("Sale cancelled.")
            return
        
        # Process the sale
        for item in sale_items:
            product_id = item['product_id']
            quantity = item['quantity']
            self.inventory[product_id]['stock'] -= quantity
            self.inventory[product_id]['last_updated'] = date.today().isoformat()
        
        # Record sale in history
        sale_record = {
            "sale_id": f"SALE_{len(self.sales_history) + 1:04d}",
            "date": datetime.now().isoformat(),
            "items": sale_items,
            "total": total_amount
        }
        
        self.sales_history.append(sale_record)
        self.save_data()
        
        print(f"✅ Sale processed successfully! Sale ID: {sale_record['sale_id']}")
        
        # Check for low stock alerts
        for item in sale_items:
            product = self.inventory[item['product_id']]
            if product['stock'] <= product['min_stock']:
                print(f"⚠️  LOW STOCK ALERT for {product['name']}! Current: {product['stock']}")
    
    def display_products_summary(self):
        """Display a summary of all products."""
        if not self.inventory:
            print("No products in inventory!")
            return
        
        print(f"\n{'ID':<8} {'Name':<20} {'Stock':<8} {'Price':<10} {'Status':<12}")
        print("-" * 65)
        
        for product_id, product in self.inventory.items():
            status = "LOW STOCK" if product['stock'] <= product['min_stock'] else "OK"
            print(f"{product_id:<8} {product['name'][:19]:<20} {product['stock']:<8} "
                  f"${product['price']:<9.2f} {status:<12}")
    
    def view_product_details(self):
        """View detailed information about a specific product."""
        if not self.inventory:
            print("No products in inventory!")
            return
        
        product_id = input("Enter product ID: ").upper().strip()
        if product_id not in self.inventory:
            print("Product not found!")
            return
        
        product = self.inventory[product_id]
        print(f"\n--- Product Details ---")
        print(f"ID: {product_id}")
        print(f"Name: {product['name']}")
        print(f"Category: {product['category']}")
        print(f"Price: ${product['price']:.2f}")
        print(f"Current Stock: {product['stock']}")
        print(f"Minimum Stock Level: {product['min_stock']}")
        print(f"Supplier: {product['supplier']}")
        print(f"Date Added: {product['date_added']}")
        print(f"Last Updated: {product['last_updated']}")
        
        # Calculate total value
        total_value = product['stock'] * product['price']
        print(f"Total Stock Value: ${total_value:.2f}")
        
        if product['stock'] <= product['min_stock']:
            print("⚠️  LOW STOCK ALERT!")
    
    def low_stock_report(self):
        """Generate low stock report."""
        low_stock_items = []
        
        for product_id, product in self.inventory.items():
            if product['stock'] <= product['min_stock']:
                low_stock_items.append((product_id, product))
        
        if not low_stock_items:
            print("✅ All products are adequately stocked!")
            return
        
        print(f"\n--- Low Stock Report ---")
        print(f"Found {len(low_stock_items)} items needing attention:")
        print(f"\n{'ID':<8} {'Name':<20} {'Current':<8} {'Min':<6} {'Suggested Order':<15}")
        print("-" * 65)
        
        for product_id, product in low_stock_items:
            suggested_order = (product['min_stock'] * 3) - product['stock']  # Order enough for 3x min level
            print(f"{product_id:<8} {product['name'][:19]:<20} {product['stock']:<8} "
                  f"{product['min_stock']:<6} {suggested_order:<15}")
    
    def sales_report(self):
        """Generate sales report."""
        if not self.sales_history:
            print("No sales recorded yet!")
            return
        
        print(f"\n--- Sales Report ---")
        
        # Basic stats
        total_sales = len(self.sales_history)
        total_revenue = sum(sale['total'] for sale in self.sales_history)
        
        print(f"Total Sales: {total_sales}")
        print(f"Total Revenue: ${total_revenue:.2f}")
        print(f"Average Sale: ${total_revenue/total_sales:.2f}")
        
        # Top selling products
        product_sales = {}
        for sale in self.sales_history:
            for item in sale['items']:
                product_id = item['product_id']
                if product_id not in product_sales:
                    product_sales[product_id] = {
                        'name': item['name'],
                        'quantity': 0,
                        'revenue': 0
                    }
                product_sales[product_id]['quantity'] += item['quantity']
                product_sales[product_id]['revenue'] += item['total']
        
        print(f"\n--- Top Selling Products ---")
        sorted_products = sorted(product_sales.items(), 
                               key=lambda x: x[1]['quantity'], 
                               reverse=True)
        
        print(f"{'Product':<20} {'Qty Sold':<10} {'Revenue':<12}")
        print("-" * 45)
        for product_id, data in sorted_products[:5]:
            print(f"{data['name'][:19]:<20} {data['quantity']:<10} ${data['revenue']:<11.2f}")
        
        # Recent sales
        print(f"\n--- Recent Sales (Last 5) ---")
        for sale in self.sales_history[-5:]:
            sale_date = datetime.fromisoformat(sale['date']).strftime("%Y-%m-%d %H:%M")
            print(f"{sale['sale_id']}: {sale_date} - ${sale['total']:.2f}")
    
    def inventory_value_report(self):
        """Calculate total inventory value."""
        if not self.inventory:
            print("No products in inventory!")
            return
        
        total_value = 0
        category_values = {}
        
        print(f"\n--- Inventory Value Report ---")
        print(f"{'Product':<20} {'Stock':<8} {'Unit Price':<12} {'Total Value':<12}")
        print("-" * 60)
        
        for product_id, product in self.inventory.items():
            product_value = product['stock'] * product['price']
            total_value += product_value
            
            category = product['category']
            category_values[category] = category_values.get(category, 0) + product_value
            
            print(f"{product['name'][:19]:<20} {product['stock']:<8} "
                  f"${product['price']:<11.2f} ${product_value:<11.2f}")
        
        print("-" * 60)
        print(f"{'TOTAL INVENTORY VALUE':<40} ${total_value:<11.2f}")
        
        print(f"\n--- Value by Category ---")
        for category, value in sorted(category_values.items()):
            percentage = (value / total_value * 100) if total_value > 0 else 0
            print(f"{category:<20}: ${value:<11.2f} ({percentage:.1f}%)")
    
    def run(self):
        """Main application loop."""
        while True:
            print("\n" + "="*50)
            print("        INVENTORY MANAGEMENT SYSTEM")
            print("="*50)
            print("1. Add Product")
            print("2. Update Stock")
            print("3. Process Sale")
            print("4. View Products Summary")
            print("5. View Product Details")
            print("6. Low Stock Report")
            print("7. Sales Report")
            print("8. Inventory Value Report")
            print("9. Exit")
            
            choice = input("\nEnter choice (1-9): ").strip()
            
            try:
                if choice == "1":
                    self.add_product()
                elif choice == "2":
                    self.update_stock()
                elif choice == "3":
                    self.process_sale()
                elif choice == "4":
                    self.display_products_summary()
                elif choice == "5":
                    self.view_product_details()
                elif choice == "6":
                    self.low_stock_report()
                elif choice == "7":
                    self.sales_report()
                elif choice == "8":
                    self.inventory_value_report()
                elif choice == "9":
                    print("Goodbye!")
                    break
                else:
                    print("Invalid choice!")
            except ValueError as e:
                print(f"Invalid input: {e}")
            except Exception as e:
                print(f"Error: {e}")

# Run the application
if __name__ == "__main__":
    system = InventorySystem()
    system.run()
```

## Advanced Projects

### Project 4: Web Scraper for Job Listings
```python
"""
Web Scraper for Job Listings
Features: Scrape job sites, filter by keywords, save to CSV, email alerts
Note: This is a template - you'll need to install requests and beautifulsoup4
pip install requests beautifulsoup4 lxml
"""

import requests
from bs4 import BeautifulSoup
import csv
from datetime import datetime, date
import json
import time
import re
from pathlib import Path

class JobScraper:
    def __init__(self):
        self.headers = {
            'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/91.0.4472.124 Safari/537.36'
        }
        self.job_listings = []
        self.config_file = "scraper_config.json"
        self.config = self.load_config()
    
    def load_config(self):
        """Load scraper configuration."""
        default_config = {
            "keywords": ["python", "data scientist", "software engineer"],
            "locations": ["remote", "new york", "san francisco"],
            "min_delay": 1,
            "max_results_per_site": 50,
            "save_to_csv": True,
            "csv_filename": "job_listings.csv"
        }
        
        if Path(self.config_file).exists():
            try:
                with open(self.config_file, 'r') as file:
                    config = json.load(file)
                    # Merge with defaults for missing keys
                    for key, value in default_config.items():
                        if key not in config:
                            config[key] = value
                    return config
            except json.JSONDecodeError:
                pass
        
        return default_config
    
    def save_config(self):
        """Save scraper configuration."""
        with open(self.config_file, 'w') as file:
            json.dump(self.config, file, indent=2)
    
    def clean_text(self, text):
        """Clean and normalize text data."""
        if not text:
            return ""
        
        # Remove extra whitespace and newlines
        text = re.sub(r'\s+', ' ', text.strip())
        # Remove special characters that might cause CSV issues
        text = re.sub(r'[^\w\s\-.,()$]', '', text)
        return text
    
    def scrape_indeed_jobs(self, keyword, location, max_results=50):
        """
        Scrape jobs from Indeed (Example implementation)
        Note: This is a simplified example. Real scraping may need to handle
        pagination, captchas, and rate limiting more carefully.
        """
        jobs = []
        
        # Construct search URL
        base_url = "https://www.indeed.com/jobs"
        params = {
            'q': keyword,
            'l': location,
            'start': 0
        }
        
        try:
            print(f"Searching Indeed for '{keyword}' in '{location}'...")
            
            # Make request
            response = requests.get(base_url, params=params, headers=self.headers, timeout=10)
            response.raise_for_status()
            
            soup = BeautifulSoup(response.content, 'html.parser')
            
            # Find job listings (Note: selectors may change)
            job_cards = soup.find_all('div', class_='job_seen_beacon')
            
            for card in job_cards[:max_results]:
                try:
                    # Extract job information
                    title_elem = card.find('h2', class_='jobTitle')
                    company_elem = card.find('span', class_='companyName')
                    location_elem = card.find('div', class_='companyLocation')
                    summary_elem = card.find('div', class_='job-snippet')
                    salary_elem = card.find('span', class_='salaryText')
                    
                    # Get job URL
                    link_elem = title_elem.find('a') if title_elem else None
                    job_url = f"https://www.indeed.com{link_elem.get('href')}" if link_elem else "N/A"
                    
                    job = {
                        'title': self.clean_text(title_elem.get_text()) if title_elem else "N/A",
                        'company': self.clean_text(company_elem.get_text()) if company_elem else "N/A",
                        'location': self.clean_text(location_elem.get_text()) if location_elem else "N/A",
                        'summary': self.clean_text(summary_elem.get_text()) if summary_elem else "N/A",
                        'salary': self.clean_text(salary_elem.get_text()) if salary_elem else "N/A",
                        'url': job_url,
                        'source': 'Indeed',
                        'search_keyword': keyword,
                        'scraped_date': datetime.now().isoformat()
                    }
                    
                    jobs.append(job)
                
                except Exception as e:
                    print(f"Error parsing job card: {e}")
                    continue
            
            print(f"Found {len(jobs)} jobs on Indeed")
            time.sleep(self.config['min_delay'])  # Rate limiting
            
        except requests.RequestException as e:
            print(f"Error scraping Indeed: {e}")
        except Exception as e:
            print(f"Unexpected error: {e}")
        
        return jobs
    
    def scrape_sample_jobs(self, keyword, location, max_results=10):
        """
        Generate sample job data for demonstration purposes.
        Use this when you can't access real job sites.
        """
        import random
        
        sample_companies = [
            "TechCorp Inc", "DataSoft LLC", "InnovateNow", "CloudFirst",
            "AI Solutions", "WebDev Pro", "StartupXYZ", "Enterprise Systems"
        ]
        
        sample_titles = [
            f"{keyword.title()} Developer",
            f"Senior {keyword.title()} Engineer", 
            f"{keyword.title()} Specialist",
            f"Lead {keyword.title()} Architect",
            f"Junior {keyword.title()} Developer"
        ]
        
        jobs = []
        
        for i in range(max_results):
            job = {
                'title': random.choice(sample_titles),
                'company': random.choice(sample_companies),
                'location': location.title(),
                'summary': f"We are looking for a skilled {keyword} professional to join our team. "
                          f"Must have 3+ years experience with {keyword} and related technologies.",
                'salary': f"${random.randint(60, 150)}K - ${random.randint(80, 200)}K",
                'url': f"https://example.com/job/{i+1}",
                'source': 'Sample Data',
                'search_keyword': keyword,
                'scraped_date': datetime.now().isoformat()
            }
            jobs.append(job)
        
        print(f"Generated {len(jobs)} sample jobs for '{keyword}' in '{location}'")
        return jobs
    
    def filter_jobs(self, jobs, filters):
        """Filter jobs based on criteria."""
        filtered_jobs = []
        
        for job in jobs:
            # Check if job matches filters
            matches = True
            
            # Filter by required keywords in title or summary
            if 'required_keywords' in filters:
                job_text = f"{job['title']} {job['summary']}".lower()
                for keyword in filters['required_keywords']:
                    if keyword.lower() not in job_text:
                        matches = False
                        break
            
            # Filter by excluded keywords
            if 'excluded_keywords' in filters:
                job_text = f"{job['title']} {job['summary']}".lower()
                for keyword in filters['excluded_keywords']:
                    if keyword.lower() in job_text:
                        matches = False
                        break
            
            # Filter by minimum salary (if available)
            if 'min_salary' in filters and job['salary'] != "N/A":
                try:
                    # Extract salary number from string like "$80K - $120K"
                    salary_numbers = re.findall(r'\$(\d+)', job['salary'])
                    if salary_numbers:
                        min_job_salary = int(salary_numbers[0]) * 1000
                        if min_job_salary < filters['min_salary']:
                            matches = False
                except:
                    pass  # Skip if salary parsing fails
            
            if matches:
                filtered_jobs.append(job)
        
        return filtered_jobs
    
    def scrape_all_jobs(self):
        """Scrape jobs from all configured keywords and locations."""
        all_jobs = []
        
        for keyword in self.config['keywords']:
            for location in self.config['locations']:
                # Try real scraping first, fall back to sample data
                try:
                    # Uncomment this line when you have proper web scraping setup
                    # jobs = self.scrape_indeed_jobs(keyword, location, self.config['max_results_per_site'])
                    
                    # For now, use sample data
                    jobs = self.scrape_sample_jobs(keyword, location, 
                                                 self.config['max_results_per_site']//5)
                    all_jobs.extend(jobs)
                    
                except Exception as e:
                    print(f"Error scraping {keyword} in {location}: {e}")
        
        self.job_listings = all_jobs
        print(f"\nTotal jobs scraped: {len(all_jobs)}")
        return all_jobs
    
    def save_to_csv(self, jobs, filename=None):
        """Save job listings to CSV file."""
        if not jobs:
            print("No jobs to save!")
            return
        
        if not filename:
            filename = self.config['csv_filename']
        
        # Add timestamp to filename
        timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
        name, ext = filename.rsplit('.', 1)
        filename = f"{name}_{timestamp}.{ext}"
        
        with open(filename, 'w', newline='', encoding='utf-8') as file:
            fieldnames = ['title', 'company', 'location', 'salary', 'summary', 
                         'url', 'source', 'search_keyword', 'scraped_date']
            writer = csv.DictWriter(file, fieldnames=fieldnames)
            
            writer.writeheader()
            for job in jobs:
                writer.writerow(job)
        
        print(f"Jobs saved to: {filename}")
        return filename
    
    def generate_report(self, jobs):
        """Generate a summary report of scraped jobs."""
        if not jobs:
            print("No jobs to report!")
            return
        
        report = {
            'total_jobs': len(jobs),
            'by_keyword': {},
            'by_location': {},
            'by_company': {},
            'by_source': {},
            'with_salary': 0,
            'unique_companies': set()
        }
        
        for job in jobs:
            # Count by keyword
            keyword = job['search_keyword']
            report['by_keyword'][keyword] = report['by_keyword'].get(keyword, 0) + 1
            
            # Count by location
            location = job['location']
            report['by_location'][location] = report['by_location'].get(location, 0) + 1
            
            # Count by company
            company = job['company']
            report['by_company'][company] = report['by_company'].get(company, 0) + 1
            report['unique_companies'].add(company)
            
            # Count by source
            source = job['source']
            report['by_source'][source] = report['by_source'].get(source, 0) + 1
            
            # Count jobs with salary info
            if job['salary'] != "N/A":
                report['with_salary'] += 1
        
        # Display report
        print(f"\n--- JOB SCRAPING REPORT ---")
        print(f"Total Jobs Found: {report['total_jobs']}")
        print(f"Unique Companies: {len(report['unique_companies'])}")
        print(f"Jobs with Salary Info: {report['with_salary']}")
        
        print(f"\nJobs by Keyword:")
        for keyword, count in sorted(report['by_keyword'].items(), key=lambda x: x[1], reverse=True):
            print(f"  {keyword}: {count}")
        
        print(f"\nJobs by Location:")
        for location, count in sorted(report['by_location'].items(), key=lambda x: x[1], reverse=True):
            print(f"  {location}: {count}")
        
        print(f"\nTop Companies:")
        top_companies = sorted(report['by_company'].items(), key=lambda x: x[1], reverse=True)[:10]
        for company, count in top_companies:
            print(f"  {company}: {count}")
        
        return report
    
    def search_jobs_interactive(self):
        """Interactive job search with filtering."""
        print("\n--- Interactive Job Search ---")
        
        # Get search parameters
        keywords = input("Enter keywords (comma-separated): ").split(',')
        keywords = [k.strip() for k in keywords if k.strip()]
        
        locations = input("Enter locations (comma-separated): ").split(',')
        locations = [l.strip() for l in locations if l.strip()]
        
        # Update config
        self.config['keywords'] = keywords
        self.config['locations'] = locations
        
        # Get filtering options
        print("\n--- Filtering Options ---")
        required_keywords = input("Required keywords in job description (comma-separated, or Enter to skip): ")
        excluded_keywords = input("Excluded keywords (comma-separated, or Enter to skip): ")
        min_salary = input("Minimum salary in thousands (e.g., 80 for $80K, or Enter to skip): ")
        
        # Scrape jobs
        jobs = self.scrape_all_jobs()
        
        # Apply filters
        filters = {}
        if required_keywords.strip():
            filters['required_keywords'] = [k.strip() for k in required_keywords.split(',')]
        if excluded_keywords.strip():
            filters['excluded_keywords'] = [k.strip() for k in excluded_keywords.split(',')]
        if min_salary.strip():
            try:
                filters['min_salary'] = int(min_salary) * 1000
            except ValueError:
                pass
        
        if filters:
            original_count = len(jobs)
            jobs = self.filter_jobs(jobs, filters)
            print(f"Filtered from {original_count} to {len(jobs)} jobs")
        
        # Display results
        if jobs:
            self.display_jobs(jobs[:10])  # Show first 10 jobs
            
            # Save option
            save = input(f"\nSave all {len(jobs)} jobs to CSV? (y/n): ").lower()
            if save == 'y':
                self.save_to_csv(jobs)
            
            # Generate report
            self.generate_report(jobs)
        else:
            print("No jobs found matching your criteria.")
    
    def display_jobs(self, jobs, limit=10):
        """Display job listings in a formatted way."""
        if not jobs:
            print("No jobs to display!")
            return
        
        print(f"\n--- Job Listings (showing {min(len(jobs), limit)} of {len(jobs)}) ---")
        
        for i, job in enumerate(jobs[:limit], 1):
            print(f"\n{i}. {job['title']}")
            print(f"   Company: {job['company']}")
            print(f"   Location: {job['location']}")
            print(f"   Salary: {job['salary']}")
            print(f"   Source: {job['source']}")
            print(f"   Summary: {job['summary'][:100]}...")
            print(f"   URL: {job['url']}")
    
    def configure_scraper(self):
        """Configure scraper settings."""
        print("\n--- Configure Scraper ---")
        print("Current configuration:")
        for key, value in self.config.items():
            print(f"  {key}: {value}")
        
        print("\nWhat would you like to change?")
        print("1. Keywords")
        print("2. Locations")
        print("3. Max results per site")
        print("4. Minimum delay between requests")
        print("5. Back to main menu")
        
        choice = input("Enter choice: ").strip()
        
        if choice == "1":
            keywords = input("Enter new keywords (comma-separated): ")
            self.config['keywords'] = [k.strip() for k in keywords.split(',') if k.strip()]
        elif choice == "2":
            locations = input("Enter new locations (comma-separated): ")
            self.config['locations'] = [l.strip() for l in locations.split(',') if l.strip()]
        elif choice == "3":
            try:
                max_results = int(input("Enter max results per site: "))
                self.config['max_results_per_site'] = max_results
            except ValueError:
                print("Invalid number!")
        elif choice == "4":
            try:
                delay = float(input("Enter minimum delay (seconds): "))
                self.config['min_delay'] = delay
            except ValueError:
                print("Invalid number!")
        elif choice == "5":
            return
        else:
            print("Invalid choice!")
            return
        
        self.save_config()
        print("Configuration updated!")
    
    def run(self):
        """Main application loop."""
        print("Welcome to Job Scraper!")
        print("Note: This demo uses sample data. For real scraping, you'll need to implement proper web scraping.")
        
        while True:
            print("\n" + "="*50)
            print("           JOB SCRAPER")
            print("="*50)
            print("1. Quick Search (use current config)")
            print("2. Interactive Search")
            print("3. View Recent Results")
            print("4. Configure Scraper")
            print("5. Generate Report")
            print("6. Exit")
            
            choice = input("\nEnter choice (1-6): ").strip()
            
            try:
                if choice == "1":
                    jobs = self.scrape_all_jobs()
                    if jobs:
                        self.display_jobs(jobs)
                        if self.config['save_to_csv']:
                            self.save_to_csv(jobs)
                elif choice == "2":
                    self.search_jobs_interactive()
                elif choice == "3":
                    if self.job_listings:
                        self.display_jobs(self.job_listings)
                    else:
                        print("No recent results. Run a search first.")
                elif choice == "4":
                    self.configure_scraper()
                elif choice == "5":
                    if self.job_listings:
                        self.generate_report(self.job_listings)
                    else:
                        print("No results to report. Run a search first.")
                elif choice == "6":
                    print("Goodbye!")
                    break
                else:
                    print("Invalid choice!")
            except Exception as e:
                print(f"Error: {e}")

# Run the application
if __name__ == "__main__":
    scraper = JobScraper()
    scraper.run()
```

## Data Analysis Projects

### Project 5: Sales Data Analyzer
```python
"""
Sales Data Analyzer
Features: Import sales data, statistical analysis, trend analysis, visualization preparation
"""

import csv
import json
from datetime import datetime, timedelta
from collections import defaultdict, Counter
import statistics
from pathlib import Path

class SalesAnalyzer:
    def __init__(self):
        self.sales_data = []
        self.products = {}
        self.customers = {}
        self.analysis_results = {}
    
    def generate_sample_data(self):
        """Generate sample sales data for demonstration."""
        import random
        
        # Sample products
        products = [
            {"id": "P001", "name": "Laptop Pro", "category": "Electronics", "price": 1299.99},
            {"id": "P002", "name": "Wireless Mouse", "category": "Electronics", "price": 29.99},
            {"id": "P003", "name": "Coffee Mug", "category": "Home", "price": 12.99},
            {"id": "P004", "name": "Notebook", "category": "Office", "price": 8.99},
            {"id": "P005", "name": "Phone Case", "category": "Electronics", "price": 19.99},
            {"id": "P006", "name": "Desk Lamp", "category": "Home", "price": 45.99},
            {"id": "P007", "name": "Pen Set", "category": "Office", "price": 15.99},
            {"id": "P008", "name": "Tablet", "category": "Electronics", "price": 399.99}
        ]
        
        # Sample customers
        customers = [
            {"id": "C001", "name": "Alice Johnson", "segment": "Premium"},
            {"id": "C002", "name": "Bob Smith", "segment": "Regular"},
            {"id": "C003", "name": "Charlie Brown", "segment": "Premium"},
            {"id": "C004", "name": "Diana Wilson", "segment": "Regular"},
            {"id": "C005", "name": "Eve Davis", "segment": "Premium"},
            {"id": "C006", "name": "Frank Miller", "segment": "Regular"}
        ]
        
        # Generate sales data for last 12 months
        sales_data = []
        start_date = datetime.now() - timedelta(days=365)
        
        for i in range(1000):  # Generate 1000 transactions
            sale_date = start_date + timedelta(days=random.randint(0, 365))
            product = random.choice(products)
            customer = random.choice(customers)
            quantity = random.randint(1, 5)
            
            # Apply seasonal variations
            month = sale_date.month
            seasonal_factor = 1.0
            if month in [11, 12]:  # Holiday season
                seasonal_factor = 1.5
            elif month in [6, 7, 8]:  # Summer
                seasonal_factor = 0.8
            
            # Apply customer segment discounts
            unit_price = product["price"]
            if customer["segment"] == "Premium":
                unit_price *= 0.9  # 10% discount
            
            total_amount = unit_price * quantity * seasonal_factor
            
            sale = {
                "transaction_id": f"T{i+1:04d}",
                "date": sale_date.strftime("%Y-%m-%d"),
                "customer_id": customer["id"],
                "customer_name": customer["name"],
                "customer_segment": customer["segment"],
                "product_id": product["id"],
                "product_name": product["name"],
                "product_category": product["category"],
                "quantity": quantity,
                "unit_price": round(unit_price, 2),
                "total_amount": round(total_amount, 2)
            }
            
            sales_data.append(sale)
        
        # Save to CSV
        with open("sample_sales_data.csv", "w", newline="") as file:
            fieldnames = sales_data[0].keys()
            writer = csv.DictWriter(file, fieldnames=fieldnames)
            writer.writeheader()
            writer.writerows(sales_data)
        
        print(f"Generated {len(sales_data)} sample sales records")
        return "sample_sales_data.csv"
    
    def load_sales_data(self, filename):
        """Load sales data from CSV file."""
        if not Path(filename).exists():
            print(f"File {filename} not found!")
            return False
        
        self.sales_data = []
        
        try:
            with open(filename, 'r') as file:
                reader = csv.DictReader(file)
                for row in reader:
                    # Convert numeric fields
                    row['quantity'] = int(row['quantity'])
                    row['unit_price'] = float(row['unit_price'])
                    row['total_amount'] = float(row['total_amount'])
                    
                    # Parse date
                    row['date'] = datetime.strptime(row['date'], "%Y-%m-%d").date()
                    
                    self.sales_data.append(row)
            
            print(f"Loaded {len(self.sales_data)} sales records from {filename}")
            return True
        
        except Exception as e:
            print(f"Error loading data: {e}")
            return False
    
    def basic_statistics(self):
        """Calculate basic statistics."""
        if not self.sales_data:
            print("No sales data available!")
            return
        
        # Total metrics
        total_revenue = sum(sale['total_amount'] for sale in self.sales_data)
        total_transactions = len(self.sales_data)
        total_items_sold = sum(sale['quantity'] for sale in self.sales_data)
        
        # Revenue statistics
        revenues = [sale['total_amount'] for sale in self.sales_data]
        avg_transaction_value = statistics.mean(revenues)
        median_transaction_value = statistics.median(revenues)
        
        # Date range
        dates = [sale['date'] for sale in self.sales_data]
        date_range = f"{min(dates)} to {max(dates)}"
        
        # Unique counts
        unique_customers = len(set(sale['customer_id'] for sale in self.sales_data))
        unique_products = len(set(sale['product_id'] for sale in self.sales_data))
        
        stats = {
            'total_revenue': total_revenue,
            'total_transactions': total_transactions,
            'total_items_sold': total_items_sold,
            'avg_transaction_value': avg_transaction_value,
            'median_transaction_value': median_transaction_value,
            'date_range': date_range,
            'unique_customers': unique_customers,
            'unique_products': unique_products
        }
        
        self.analysis_results['basic_stats'] = stats
        
        print(f"\n--- Basic Statistics ---")
        print(f"Date Range: {date_range}")
        print(f"Total Revenue: ${total_revenue:,.2f}")
        print(f"Total Transactions: {total_transactions:,}")
        print(f"Total Items Sold: {total_items_sold:,}")
        print(f"Average Transaction Value: ${avg_transaction_value:.2f}")
        print(f"Median Transaction Value: ${median_transaction_value:.2f}")
        print(f"Unique Customers: {unique_customers}")
        print(f"Unique Products: {unique_products}")
        
        return stats
    
    def product_analysis(self):
        """Analyze product performance."""
        if not self.sales_data:
            print("No sales data available!")
            return
        
        # Product metrics
        product_metrics = defaultdict(lambda: {
            'quantity_sold': 0,
            'revenue': 0,
            'transactions': 0,
            'avg_price': 0
        })
        
        for sale in self.sales_data:
            product_id = sale['product_id']
            product_metrics[product_id]['quantity_sold'] += sale['quantity']
            product_metrics[product_id]['revenue'] += sale['total_amount']
            product_metrics[product_id]['transactions'] += 1
            product_metrics[product_id]['avg_price'] = sale['unit_price']
            product_metrics[product_id]['name'] = sale['product_name']
            product_metrics[product_id]['category'] = sale['product_category']
        
        # Sort products by revenue
        sorted_products = sorted(
            product_metrics.items(),
            key=lambda x: x[1]['revenue'],
            reverse=True
        )
        
        print(f"\n--- Product Performance Analysis ---")
        print(f"{'Rank':<4} {'Product':<20} {'Category':<12} {'Qty Sold':<8} {'Revenue':<12} {'Avg Price':<10}")
        print("-" * 80)
        
        for i, (product_id, metrics) in enumerate(sorted_products[:10], 1):
            print(f"{i:<4} {metrics['name'][:19]:<20} {metrics['category']:<12} "
                  f"{metrics['quantity_sold']:<8} ${metrics['revenue']:<11.2f} "
                  f"${metrics['avg_price']:<9.2f}")
        
        # Category analysis
        category_metrics = defaultdict(lambda: {'revenue': 0, 'quantity': 0})
        for sale in self.sales_data:
            category = sale['product_category']
            category_metrics[category]['revenue'] += sale['total_amount']
            category_metrics[category]['quantity'] += sale['quantity']
        
        print(f"\n--- Category Performance ---")
        print(f"{'Category':<15} {'Revenue':<12} {'Quantity':<10} {'Avg per Item':<12}")
        print("-" * 55)
        
        for category, metrics in sorted(category_metrics.items(), 
                                      key=lambda x: x[1]['revenue'], reverse=True):
            avg_per_item = metrics['revenue'] / metrics['quantity'] if metrics['quantity'] > 0 else 0
            print(f"{category:<15} ${metrics['revenue']:<11.2f} {metrics['quantity']:<10} "
                  f"${avg_per_item:<11.2f}")
        
        self.analysis_results['product_analysis'] = {
            'top_products': sorted_products[:10],
            'category_metrics': dict(category_metrics)
        }
        
        return product_metrics
    
    def customer_analysis(self):
        """Analyze customer behavior and segments."""
        if not self.sales_data:
            print("No sales data available!")
            return
        
        # Customer metrics
        customer_metrics = defaultdict(lambda: {
            'total_spent': 0,
            'transactions': 0,
            'items_purchased': 0,
            'avg_order_value': 0,
            'first_purchase': None,
            'last_purchase': None
        })
        
        for sale in self.sales_data:
            customer_id = sale['customer_id']
            customer_metrics[customer_id]['total_spent'] += sale['total_amount']
            customer_metrics[customer_id]['transactions'] += 1
            customer_metrics[customer_id]['items_purchased'] += sale['quantity']
            customer_metrics[customer_id]['name'] = sale['customer_name']
            customer_metrics[customer_id]['segment'] = sale['customer_segment']
            
            # Track first and last purchase dates
            sale_date = sale['date']
            if (customer_metrics[customer_id]['first_purchase'] is None or 
                sale_date < customer_metrics[customer_id]['first_purchase']):
                customer_metrics[customer_id]['first_purchase'] = sale_date
            
            if (customer_metrics[customer_id]['last_purchase'] is None or 
                sale_date > customer_metrics[customer_id]['last_purchase']):
                customer_metrics[customer_id]['last_purchase'] = sale_date
        
        # Calculate average order value
        for customer_id, metrics in customer_metrics.items():
            if metrics['transactions'] > 0:
                metrics['avg_order_value'] = metrics['total_spent'] / metrics['transactions']
        
        # Sort customers by total spent
        sorted_customers = sorted(
            customer_metrics.items(),
            key=lambda x: x[1]['total_spent'],
            reverse=True
        )
        
        print(f"\n--- Top Customers by Revenue ---")
        print(f"{'Rank':<4} {'Customer':<20} {'Segment':<8} {'Total Spent':<12} {'Orders':<6} {'AOV':<10}")
        print("-" * 75)
        
        for i, (customer_id, metrics) in enumerate(sorted_customers[:10], 1):
            print(f"{i:<4} {metrics['name'][:19]:<20} {metrics['segment']:<8} "
                  f"${metrics['total_spent']:<11.2f} {metrics['transactions']:<6} "
                  f"${metrics['avg_order_value']:<9.2f}")
        
        # Segment analysis
        segment_metrics = defaultdict(lambda: {
            'customers': 0, 'revenue': 0, 'transactions': 0, 'avg_customer_value': 0
        })
        
        for customer_id, metrics in customer_metrics.items():
            segment = metrics['segment']
            segment_metrics[segment]['customers'] += 1
            segment_metrics[segment]['revenue'] += metrics['total_spent']
            segment_metrics[segment]['transactions'] += metrics['transactions']
        
        for segment, metrics in segment_metrics.items():
            if metrics['customers'] > 0:
                metrics['avg_customer_value'] = metrics['revenue'] / metrics['customers']
                metrics['avg_transactions_per_customer'] = metrics['transactions'] / metrics['customers']
        
        print(f"\n--- Customer Segment Analysis ---")
        print(f"{'Segment':<10} {'Customers':<10} {'Revenue':<12} {'Avg Value':<12} {'Avg Orders':<10}")
        print("-" * 65)
        
        for segment, metrics in segment_metrics.items():
            print(f"{segment:<10} {metrics['customers']:<10} ${metrics['revenue']:<11.2f} "
                  f"${metrics['avg_customer_value']:<11.2f} {metrics['avg_transactions_per_customer']:<9.1f}")
        
        self.analysis_results['customer_analysis'] = {
            'top_customers': sorted_customers[:20],
            'segment_metrics': dict(segment_metrics)
        }
        
        return customer_metrics
    
    def time_series_analysis(self):
        """Analyze sales trends over time."""
        if not self.sales_data:
            print("No sales data available!")
            return
        
        # Monthly analysis
        monthly_metrics = defaultdict(lambda: {'revenue': 0, 'transactions': 0, 'items': 0})
        
        for sale in self.sales_data:
            month_key = sale['date'].strftime("%Y-%m")
            monthly_metrics[month_key]['revenue'] += sale['total_amount']
            monthly_metrics[month_key]['transactions'] += 1
            monthly_metrics[month_key]['items'] += sale['quantity']
        
        sorted_months = sorted(monthly_metrics.items())
        
        print(f"\n--- Monthly Sales Trends ---")
        print(f"{'Month':<8} {'Revenue':<12} {'Transactions':<12} {'Items':<8} {'AOV':<10}")
        print("-" * 60)
        
        for month, metrics in sorted_months:
            aov = metrics['revenue'] / metrics['transactions'] if metrics['transactions'] > 0 else 0
            print(f"{month:<8} ${metrics['revenue']:<11.2f} {metrics['transactions']:<12} "
                  f"{metrics['items']:<8} ${aov:<9.2f}")
        
        # Calculate growth rates
        if len(sorted_months) > 1:
            print(f"\n--- Growth Analysis ---")
            for i in range(1, len(sorted_months)):
                prev_month, prev_metrics = sorted_months[i-1]
                curr_month, curr_metrics = sorted_months[i]
                
                revenue_growth = ((curr_metrics['revenue'] - prev_metrics['revenue']) / 
                                prev_metrics['revenue'] * 100) if prev_metrics['revenue'] > 0 else 0
                
                transaction_growth = ((curr_metrics['transactions'] - prev_metrics['transactions']) / 
                                    prev_metrics['transactions'] * 100) if prev_metrics['transactions'] > 0 else 0
                
                print(f"{curr_month}: Revenue {revenue_growth:+.1f}%, "
                      f"Transactions {transaction_growth:+.1f}%")
        
        # Weekly analysis (last 12 weeks)
        weekly_metrics = defaultdict(lambda: {'revenue': 0, 'transactions': 0})
        
        for sale in self.sales_data:
            # Get week start (Monday)
            sale_date = sale['date']
            week_start = sale_date - timedelta(days=sale_date.weekday())
            week_key = week_start.strftime("%Y-W%U")
            
            weekly_metrics[week_key]['revenue'] += sale['total_amount']
            weekly_metrics[week_key]['transactions'] += 1
        
        recent_weeks = sorted(weekly_metrics.items())[-12:]  # Last 12 weeks
        
        print(f"\n--- Weekly Trends (Last 12 Weeks) ---")
        print(f"{'Week':<8} {'Revenue':<12} {'Transactions':<12} {'AOV':<10}")
        print("-" * 50)
        
        for week, metrics in recent_weeks:
            aov = metrics['revenue'] / metrics['transactions'] if metrics['transactions'] > 0 else 0
            print(f"{week:<8} ${metrics['revenue']:<11.2f} {metrics['transactions']:<12} ${aov:<9.2f}")
        
        self.analysis_results['time_series'] = {
            'monthly_metrics': dict(monthly_metrics),
            'weekly_metrics': dict(weekly_metrics)
        }
        
        return monthly_metrics
    
    def cohort_analysis(self):
        """Perform customer cohort analysis."""
        if not self.sales_data:
            print("No sales data available!")
            return
        
        # Group customers by first purchase month
        customer_cohorts = {}
        customer_first_purchase = {}
        
        # Find first purchase date for each customer
        for sale in self.sales_data:
            customer_id = sale['customer_id']
            sale_date = sale['date']
            
            if (customer_id not in customer_first_purchase or 
                sale_date < customer_first_purchase[customer_id]):
                customer_first_purchase[customer_id] = sale_date
        
        # Group customers into cohorts
        for customer_id, first_purchase in customer_first_purchase.items():
            cohort_month = first_purchase.strftime("%Y-%m")
            if cohort_month not in customer_cohorts:
                customer_cohorts[cohort_month] = set()
            customer_cohorts[cohort_month].add(customer_id)
        
        # Analyze cohort retention and revenue
        cohort_analysis = {}
        
        for cohort_month, customers in customer_cohorts.items():
            cohort_data = {
                'total_customers': len(customers),
                'monthly_retention': {},
                'monthly_revenue': {}
            }
            
            cohort_start = datetime.strptime(cohort_month, "%Y-%m").date()
            
            # Track activity for each month
            for i in range(12):  # Track for 12 months
                month_date = cohort_start.replace(day=1) + timedelta(days=32*i)
                month_date = month_date.replace(day=1)  # First day of month
                month_key = month_date.strftime("%Y-%m")
                
                active_customers = set()
                monthly_revenue = 0
                
                for sale in self.sales_data:
                    if (sale['customer_id'] in customers and 
                        sale['date'].strftime("%Y-%m") == month_key):
                        active_customers.add(sale['customer_id'])
                        monthly_revenue += sale['total_amount']
                
                retention_rate = len(active_customers) / len(customers) * 100
                cohort_data['monthly_retention'][i] = retention_rate
                cohort_data['monthly_revenue'][i] = monthly_revenue
            
            cohort_analysis[cohort_month] = cohort_data
        
        # Display cohort analysis
        print(f"\n--- Cohort Analysis ---")
        print("Customer Retention Rates by Cohort Month:")
        
        cohort_months = sorted(cohort_analysis.keys())[-6:]  # Last 6 cohorts
        
        print(f"{'Cohort':<8} {'Size':<6} {'Month 0':<8} {'Month 1':<8} {'Month 2':<8} {'Month 3':<8}")
        print("-" * 50)
        
        for cohort_month in cohort_months:
            data = cohort_analysis[cohort_month]
            retention_str = ""
            for i in range(4):  # Show first 4 months
                if i in data['monthly_retention']:
                    retention_str += f"{data['monthly_retention'][i]:<7.1f}%"
                else:
                    retention_str += f"{'N/A':<8}"
            
            print(f"{cohort_month:<8} {data['total_customers']:<6} {retention_str}")
        
        self.analysis_results['cohort_analysis'] = cohort_analysis
        return cohort_analysis
    
    def generate_comprehensive_report(self):
        """Generate a comprehensive analysis report."""
        if not self.sales_data:
            print("No sales data to analyze!")
            return
        
        print("Generating comprehensive analysis report...")
        
        # Run all analyses
        basic_stats = self.basic_statistics()
        product_metrics = self.product_analysis()
        customer_metrics = self.customer_analysis()
        time_metrics = self.time_series_analysis()
        cohort_data = self.cohort_analysis()
        
        # Save report to file
        report_filename = f"sales_analysis_report_{datetime.now().strftime('%Y%m%d_%H%M%S')}.json"
        
        with open(report_filename, 'w') as file:
            json.dump(self.analysis_results, file, indent=2, default=str)
        
        print(f"\nComprehensive report saved to: {report_filename}")
        
        # Generate summary insights
        print(f"\n--- KEY INSIGHTS ---")
        
        if 'basic_stats' in self.analysis_results:
            stats = self.analysis_results['basic_stats']
            print(f"• Total revenue of ${stats['total_revenue']:,.2f} from {stats['total_transactions']:,} transactions")
            print(f"• Average transaction value: ${stats['avg_transaction_value']:.2f}")
        
        if 'product_analysis' in self.analysis_results:
            top_product = self.analysis_results['product_analysis']['top_products'][0]
            print(f"• Top product: {top_product[1]['name']} (${top_product[1]['revenue']:,.2f} revenue)")
        
        if 'customer_analysis' in self.analysis_results:
            segments = self.analysis_results['customer_analysis']['segment_metrics']
            premium_customers = segments.get('Premium', {})
            regular_customers = segments.get('Regular', {})
            
            if premium_customers and regular_customers:
                premium_avg = premium_customers.get('avg_customer_value', 0)
                regular_avg = regular_customers.get('avg_customer_value', 0)
                print(f"• Premium customers spend {premium_avg/regular_avg:.1f}x more than regular customers")
        
        return report_filename
    
    def run(self):
        """Main application loop."""
        print("Welcome to Sales Data Analyzer!")
        
        while True:
            print("\n" + "="*50)
            print("        SALES DATA ANALYZER")
            print("="*50)
            print("1. Generate Sample Data")
            print("2. Load Sales Data from CSV")
            print("3. Basic Statistics")
            print("4. Product Analysis")
            print("5. Customer Analysis")
            print("6. Time Series Analysis")
            print("7. Cohort Analysis")
            print("8. Comprehensive Report")
            print("9. Exit")
            
            choice = input("\nEnter choice (1-9): ").strip()
            
            try:
                if choice == "1":
                    filename = self.generate_sample_data()
                    self.load_sales_data(filename)
                elif choice == "2":
                    filename = input("Enter CSV filename: ").strip()
                    self.load_sales_data(filename)
                elif choice == "3":
                    self.basic_statistics()
                elif choice == "4":
                    self.product_analysis()
                elif choice == "5":
                    self.customer_analysis()
                elif choice == "6":
                    self.time_series_analysis()
                elif choice == "7":
                    self.cohort_analysis()
                elif choice == "8":
                    self.generate_comprehensive_report()
                elif choice == "9":
                    print("Goodbye!")
                    break
                else:
                    print("Invalid choice!")
            except Exception as e:
                print(f"Error: {e}")

# Run the application
if __name__ == "__main__":
    analyzer = SalesAnalyzer()
    analyzer.run()
```

## Chapter Summary

This exercise collection provides comprehensive hands-on practice with Python programming concepts:

### **Project Categories:**

#### **Beginner Projects:**
- **Personal Finance Calculator**: File I/O, data structures, user interaction
- **Password Manager**: Security concepts, hashing, data validation

#### **Intermediate Projects:**
- **Inventory Management**: Complex data relationships, business logic
- **Web Scraper**: HTTP requests, HTML parsing, data extraction

#### **Advanced Projects:**
- **Sales Data Analyzer**: Statistical analysis, data processing, reporting

### **Skills Practiced:**

1. **Data Structures**: Lists, dictionaries, sets for data organization
2. **File Handling**: JSON, CSV, configuration files
3. **Object-Oriented Programming**: Classes, methods, encapsulation
4. **Error Handling**: Try-except blocks, input validation
5. **Data Analysis**: Statistical calculations, trend analysis
6. **User Interface**: Menu systems, interactive input
7. **Data Visualization Preparation**: Data formatting for charts
8. **Algorithm Implementation**: Sorting, filtering, searching

### **Real-World Applications:**
- Business data analysis
- Inventory tracking
- Financial management
- Web data extraction
- Customer analytics
- Security tools

### **Learning Progression:**
1. Start with beginner projects to master basics
2. Move to intermediate projects for business logic
3. Tackle advanced projects for data analysis skills
4. Combine concepts from multiple projects
5. Extend projects with additional features

### **Extension Ideas:**
- Add GUI interfaces using tkinter
- Implement database connectivity
- Create web APIs using Flask/Django
- Add data visualization with matplotlib
- Implement machine learning features
- Create mobile apps with Kivy

### **Best Practices Demonstrated:**
- Code organization and modularity
- Error handling and validation
- Configuration management
- Data persistence
- User experience design
- Performance optimization
- Security considerations

---

**These projects bridge the gap between learning Python syntax and building real applications. Start with projects matching your skill level and gradually increase complexity!**
