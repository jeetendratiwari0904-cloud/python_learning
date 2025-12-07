# Chapter 10: Methods and Attributes

## What are Attributes and Methods?

- **Attributes:** Data/properties of an object (what it is)
- **Methods:** Functions/actions of an object (what it can do)

Example with a Dog:
- Attributes: name, color, age
- Methods: bark(), sit(), fetch()

---

## Accessing Attributes

```python
class Car:
    def __init__(self, color, speed):
        self.color = color
        self.speed = speed

my_car = Car("red", 100)
print(my_car.color)        # Shows: red
print(my_car.speed)        # Shows: 100
```

Use a dot (`.`) to access attributes: `object.attribute`

---

## Modifying Attributes

```python
class Car:
    def __init__(self, color, speed):
        self.color = color
        self.speed = speed

my_car = Car("red", 100)
print(f"Color: {my_car.color}")

my_car.color = "blue"      # Change the color
print(f"Color: {my_car.color}")
```

---

## Methods that Return Values

```python
class Rectangle:
    def __init__(self, width, height):
        self.width = width
        self.height = height
    
    def get_area(self):
        return self.width * self.height
    
    def get_perimeter(self):
        return 2 * (self.width + self.height)

rect = Rectangle(5, 3)
print(f"Area: {rect.get_area()}")           # Shows: 15
print(f"Perimeter: {rect.get_perimeter()}")  # Shows: 16
```

---

## Methods that Modify Attributes

```python
class BankAccount:
    def __init__(self, owner, balance):
        self.owner = owner
        self.balance = balance
    
    def deposit(self, amount):
        self.balance = self.balance + amount
        print(f"Deposited ${amount}. New balance: ${self.balance}")
    
    def withdraw(self, amount):
        if self.balance >= amount:
            self.balance = self.balance - amount
            print(f"Withdrew ${amount}. New balance: ${self.balance}")
        else:
            print("Not enough money!")

account = BankAccount("Alice", 100)
account.deposit(50)        # New balance: $150
account.withdraw(30)       # New balance: $120
```

---

## The `str` Method (How to Print Objects)

```python
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age
    
    def __str__(self):
        return f"{self.name} is {self.age} years old"

person = Person("Bob", 12)
print(person)              # Shows: Bob is 12 years old
```

The `__str__` method defines how to print an object.

---

## Real-World Example: School Class

```python
class School:
    def __init__(self, name, students):
        self.name = name
        self.students = students  # List of student names
    
    def add_student(self, name):
        self.students.append(name)
        print(f"Added {name}")
    
    def remove_student(self, name):
        if name in self.students:
            self.students.remove(name)
            print(f"Removed {name}")
    
    def get_student_count(self):
        return len(self.students)
    
    def __str__(self):
        return f"{self.name} has {self.get_student_count()} students"

school = School("Pine Hill School", ["Alice", "Bob"])
school.add_student("Charlie")
print(school)              # Shows: Pine Hill School has 3 students
```

---

## Speaker Notes for Instructors

**Explaining to a 10-year-old:**

**Attributes vs Methods:**
- "Attributes are like describing someone: 'Alice is 10 years old, has brown hair.'"
- "Methods are like what someone can do: 'Alice can run, sing, solve math problems.'"

**Using attributes:**
- "To use an attribute, we say: 'Tell me Alice's age.' We write: `alice.age`"
- "To change an attribute: 'Alice just had a birthday, she's 11 now.' We write: `alice.age = 11`"

**Methods that return values:**
- "Some methods give you back an answer. Like 'What's the area of this rectangle?' The rectangle method calculates and tells you."
- "`return` means: 'Here's your answer!' Just like answering a question."

**Methods that change attributes:**
- "Other methods change the object. Like `deposit()` adds money to a bank account. The balance changes."
- "When a method changes attributes, it's like the object is doing something that affects itself."

**The `__str__` method:**
- "Normally, if you print an object, it shows something weird like `<__main__.Person object at 0x...>`"
- "`__str__` says: 'When someone tries to print me, show this nice message instead!'"

---

## Naming Conventions

Good method names:
- Start with a verb: `get_area()`, `add_student()`, `change_color()`
- Are descriptive: `get_average()` (not just `calc()`)
- Use lowercase with underscores: `get_student_count()` (not `GetStudentCount`)

---

## Quick Practice

```python
class Phone:
    def __init__(self, model, battery):
        self.model = model
        self.battery = battery
    
    def use(self):
        self.battery = self.battery - 10
        print(f"Using phone. Battery: {self.battery}%")
    
    def charge(self):
        self.battery = 100
        print("Phone charged!")

phone = Phone("iPhone", 50)
phone.use()
phone.charge()
```

---

## Key Points to Remember

- Attributes store data (properties)
- Methods perform actions
- Use `self` to access attributes inside methods
- Methods can return values or modify attributes
- `__str__` defines how an object prints
- Good names describe what methods do

---

## Ready for the Next Chapter?

You've learned:
- ✓ How to use attributes
- ✓ How to create methods
- ✓ Methods that return values
- ✓ Methods that modify attributes
- ✓ How to print objects nicely

**Next:** We'll learn about **Inheritance** - making new classes from existing ones!
