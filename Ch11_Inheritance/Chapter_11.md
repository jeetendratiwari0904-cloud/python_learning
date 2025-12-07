# Chapter 11: Inheritance

## What is Inheritance?

Inheritance is when a class gets properties and methods from another class.

Think of it like real life:
- You inherit traits from your parents (height, eye color, etc.)
- A dog inherits from being an animal (can move, eat, sleep)
- A car inherits from being a vehicle (has wheels, can drive)

---

## Parent Class and Child Class

**Parent Class (Base Class):** The general class
**Child Class (Derived Class):** The specific class that inherits from the parent

```python
class Animal:                    # Parent class
    def __init__(self, name):
        self.name = name
    
    def eat(self):
        print(f"{self.name} is eating")

class Dog(Animal):              # Child class inherits from Animal
    def bark(self):
        print(f"{self.name} says: Woof!")

# Use it
my_dog = Dog("Buddy")
my_dog.eat()                    # Inherited from Animal: "Buddy is eating"
my_dog.bark()                   # Own method: "Buddy says: Woof!"
```

---

## The Child Gets Everything from the Parent

```python
class Vehicle:
    def __init__(self, color):
        self.color = color
    
    def describe(self):
        print(f"Vehicle color: {self.color}")

class Car(Vehicle):
    pass

car = Car("blue")
car.describe()                  # Works! "Vehicle color: blue"
```

The Car class got the `describe()` method from Vehicle!

---

## Child Class Can Override Methods

The child can change how a method works.

```python
class Animal:
    def speak(self):
        print("Some sound")

class Dog(Animal):
    def speak(self):            # Override the parent's method
        print("Woof!")

class Cat(Animal):
    def speak(self):            # Different override
        print("Meow!")

dog = Dog()
cat = Cat()
dog.speak()                     # Shows: Woof!
cat.speak()                     # Shows: Meow!
```

---

## Adding New Methods in Child Class

```python
class Animal:
    def __init__(self, name):
        self.name = name
    
    def eat(self):
        print(f"{self.name} is eating")

class Dog(Animal):
    def fetch(self):            # New method just for Dog
        print(f"{self.name} is fetching!")

dog = Dog("Buddy")
dog.eat()                       # From Animal
dog.fetch()                     # Only for Dog
```

---

## Real-World Example: School System

```python
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age

class Student(Person):
    def __init__(self, name, age, student_id):
        super().__init__(name, age)         # Call parent's __init__
        self.student_id = student_id
    
    def study(self):
        print(f"{self.name} is studying")

class Teacher(Person):
    def __init__(self, name, age, subject):
        super().__init__(name, age)
        self.subject = subject
    
    def teach(self):
        print(f"{self.name} is teaching {self.subject}")

# Use it
student = Student("Alice", 12, "S001")
student.study()                # Alice is studying

teacher = Teacher("Mr. Smith", 35, "Math")
teacher.teach()                # Mr. Smith is teaching Math
```

`super()` calls the parent's method. We use it to avoid rewriting code.

---

## Why Use Inheritance?

1. **Code Reuse:** Write code once, use it in many child classes
2. **Organization:** Group related classes together
3. **Simplicity:** Child classes only need to define what's different
4. **Real-world:** Matches how we think about the world (animal → dog)

---

## Speaker Notes for Instructors

**Explaining to a 10-year-old:**

**Real-world analogy:**
- "You're a human. Humans are a type of animal. You inherit the ability to eat, sleep, and breathe."
- "A dog is an animal too. It inherits eating and sleeping, but it also has its own special thing: barking!"
- "In programming: Animal is the parent. Dog is the child. Dog inherits from Animal."

**Why inheritance matters:**
- "Imagine you're building a game with many creatures: dragon, zombie, goblin."
- "They all need: name, health, strength (properties)"
- "They all need: move, attack, take damage (methods)"
- "WITHOUT inheritance: Write all of this 3 times. Annoying!"
- "WITH inheritance: Write it once in a 'Monster' parent class. Dragon, zombie, goblin inherit it."

**Overriding methods:**
- "A parent class says: 'Every animal makes a sound.'"
- "Dog says: 'I override that. I make a WOOF sound.'"
- "Cat says: 'I override that too. I make a MEOW sound.'"
- "Each child can do their own version of the parent's method."

**`super()` keyword:**
- "Sometimes a child needs to use the parent's method PLUS add more."
- "`super()` says: 'Do what the parent does, then I'll do my own thing.'"
- "It's like: 'Follow Dad's recipe, but then I'll add frosting on top.'"

---

## Visual Example

```
Animal (Parent)
├── Dog
│   └── Can bark (special)
├── Cat
│   └── Can meow (special)
└── Bird
    └── Can fly (special)

All inherit: eat, sleep, move
Each has its own special ability
```

---

## Key Points to Remember

- Inheritance lets classes inherit from other classes
- Parent class: General class with common features
- Child class: Specific class that inherits
- Child can override parent methods
- Child can add new methods
- Use `super()` to call parent's methods
- Inheritance avoids code repetition

---

## Quick Practice

```python
class Shape:
    def __init__(self, color):
        self.color = color
    
    def describe(self):
        print(f"This shape is {self.color}")

class Circle(Shape):
    def __init__(self, color, radius):
        super().__init__(color)
        self.radius = radius
    
    def get_area(self):
        return 3.14 * self.radius * self.radius

circle = Circle("red", 5)
circle.describe()              # From Shape
print(circle.get_area())       # From Circle
```

---

## Ready for the Next Chapter?

You've learned:
- ✓ What inheritance is
- ✓ How to create parent and child classes
- ✓ How to override methods
- ✓ How to add new methods
- ✓ Why inheritance is useful

**Next:** We'll create a **Working Project** that combines everything!
