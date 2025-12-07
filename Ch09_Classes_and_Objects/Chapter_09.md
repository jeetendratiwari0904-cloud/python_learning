# Chapter 9: Classes and Objects

## Creating Your First Class

A class is like a blueprint for creating objects.

```python
class Dog:
    pass

# Create an object from the class
my_dog = Dog()
```

We created an empty class and then made one object from it.

---

## Adding Properties

Properties are the characteristics of an object.

```python
class Dog:
    def __init__(self):
        self.name = "Buddy"
        self.color = "brown"
        self.age = 3

# Create a dog
my_dog = Dog()
print(my_dog.name)      # Shows: Buddy
print(my_dog.color)     # Shows: brown
```

`__init__` is a special method that runs when you create an object.
`self` means "this object" - we use it to set properties.

---

## Objects with Different Values

Right now every dog has the same name. Let's fix that!

```python
class Dog:
    def __init__(self, name, color):
        self.name = name
        self.color = color
        self.age = 0

# Create different dogs
dog1 = Dog("Buddy", "brown")
dog2 = Dog("Max", "black")

print(f"{dog1.name} is {dog1.color}")   # Buddy is brown
print(f"{dog2.name} is {dog2.color}")   # Max is black
```

Now we can create dogs with different properties!

---

## Adding Methods (Actions)

Methods are things the object can do.

```python
class Dog:
    def __init__(self, name, color):
        self.name = name
        self.color = color
    
    def bark(self):
        print(f"{self.name} says: Woof!")
    
    def change_color(self, new_color):
        self.color = new_color

# Use it
my_dog = Dog("Buddy", "brown")
my_dog.bark()                      # Shows: Buddy says: Woof!
my_dog.change_color("black")
print(my_dog.color)                # Shows: black
```

---

## A Complete Dog Class

```python
class Dog:
    def __init__(self, name, color):
        self.name = name
        self.color = color
        self.tricks = 0
    
    def teach_trick(self):
        self.tricks = self.tricks + 1
        print(f"{self.name} learned a new trick!")
    
    def show_tricks(self):
        print(f"{self.name} knows {self.tricks} tricks")

# Create and use
buddy = Dog("Buddy", "brown")
buddy.teach_trick()
buddy.teach_trick()
buddy.show_tricks()                # Shows: Buddy knows 2 tricks
```

---

## Real-World Example: Student Class

```python
class Student:
    def __init__(self, name, grade):
        self.name = name
        self.grade = grade
        self.scores = []
    
    def add_score(self, score):
        self.scores.append(score)
    
    def get_average(self):
        if len(self.scores) == 0:
            return 0
        total = sum(self.scores)
        return total / len(self.scores)

# Use it
student1 = Student("Alice", "5th")
student1.add_score(85)
student1.add_score(90)
student1.add_score(78)
print(f"{student1.name}'s average: {student1.get_average():.1f}")
```

---

## Speaker Notes for Instructors

**Explaining to a 10-year-old:**

**The `__init__` method:**
- "When you create a new object, `__init__` runs first. It's like: 'I just created a new dog. What do I need to set up?'"
- "Every new dog needs a name, so we ask for the name: `def __init__(self, name):`"

**The `self` keyword:**
- "`self` means 'this object' or 'this specific dog.'"
- "When we say `self.name = name`, we mean: 'For THIS dog, set its name to the name we were given.'"
- "It's like: 'Each dog has its own name. This dog's name is...' (self.name)"

**Methods:**
- "Methods are like the things a dog can do. bark(), sit(), fetch()"
- "When we write `self.name` inside a method, we're using the dog's own name. So each dog barks its own identity: 'Buddy says Woof!' vs 'Max says Woof!'"

**Creating objects:**
- "Creating an object is like using a cookie cutter. The class is the cutter. Each cookie you cut (each object you create) is separate and can have different properties."
- "`buddy = Dog("Buddy", "brown")` is like: 'Make a new dog from the Dog template, and name it Buddy. Its color is brown.'"

**Activity:**
- Have them create a simple class (like `Cat` or `Toy`)
- Create multiple objects from that class
- Show that each object is independent

---

## Key Points to Remember

- Use `class ClassName:` to create a class
- Use `__init__` to set up properties
- Use `self` to refer to the current object
- Methods are functions inside a class
- Create objects with `object_name = ClassName()`
- Access properties with `object.property`
- Call methods with `object.method()`

---

## Quick Practice

```python
class Book:
    def __init__(self, title, author):
        self.title = title
        self.author = author
        self.read = False
    
    def read_book(self):
        self.read = True
        print(f"Reading {self.title}")

book1 = Book("Python Fun", "Jane Doe")
book1.read_book()
```

---

## Ready for the Next Chapter?

You've learned:
- ✓ How to create classes
- ✓ How to add properties with `__init__`
- ✓ How to create objects from classes
- ✓ How to add methods (actions)

**Next:** We'll learn more about **Methods and Attributes**!
