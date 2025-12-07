# Chapter 7: Functions - Reusable Code

## What is a Function?

A function is a **saved piece of code** that you can use over and over.

Think of it like a recipe:
- You write down the steps once
- Every time you want to make cookies, you follow the same steps
- You don't rewrite the steps each time

In Python, you **define** a function once, then **call** it many times.

---

## Creating a Simple Function

```python
def say_hello():
    print("Hello, World!")

say_hello()
```

Output:
```
Hello, World!
```

Breaking it down:
- `def` means "define a new function"
- `say_hello()` is the name of the function
- `:` marks the beginning
- The indented code is what the function does
- `say_hello()` at the end **calls** (uses) the function

---

## Functions with Parameters

A **parameter** is like an input to the function.

```python
def greet(name):
    print(f"Hello, {name}!")

greet("Alice")
greet("Bob")
```

Output:
```
Hello, Alice!
Hello, Bob!
```

- `name` is the parameter
- `"Alice"` and `"Bob"` are the **arguments** (values we pass in)
- The function uses whatever `name` we give it

---

## Functions that Return Values

Functions can give back an answer!

```python
def add(a, b):
    result = a + b
    return result

answer = add(5, 3)
print(answer)      # Shows: 8
```

- `return` sends the answer back
- We store the answer in `answer`
- Then we print it

---

## Multiple Parameters

```python
def introduce(first_name, last_name, age):
    print(f"My name is {first_name} {last_name}")
    print(f"I am {age} years old")

introduce("Sarah", "Smith", 12)
```

Output:
```
My name is Sarah Smith
I am 12 years old
```

You can have as many parameters as you need!

---

## Real-World Example

```python
def calculate_average(score1, score2, score3):
    total = score1 + score2 + score3
    average = total / 3
    return average

my_average = calculate_average(85, 90, 78)
print(f"Your average is {my_average}")
```

Output:
```
Your average is 84.33333333333333
```

---

## Functions Without Return

Not all functions return something. Some just **do** something:

```python
def draw_line():
    print("-" * 10)

draw_line()
draw_line()
draw_line()
```

Output:
```
----------
----------
----------
```

---

## Default Parameters

You can set a default value for a parameter:

```python
def greet(name="Friend"):
    print(f"Hello, {name}!")

greet()           # Uses default
greet("Alice")    # Uses "Alice"
```

Output:
```
Hello, Friend!
Hello, Alice!
```

---

## Speaker Notes for Instructors

**Explaining to a 10-year-old:**

**Recipe analogy:**
- "A function is like a recipe card. You write it once, but you can use it many times."
- "Each recipe has ingredients (parameters) that you can change."
- "Some recipes give you a result (return) like cookies. Others just describe steps (no return)."

**Parameters:**
- "Parameters are like blanks in a Mad Libs game. The same story, but different words each time."
- "Function: 'Hello, ___.' Parameter: your name. You fill in the blank!"

**Returning values:**
- "Some functions are like a vending machine. You put something in (parameter), it gives you something back (return)."
- "Other functions are like a light switch. You flip it, it just turns on (no return)."

**Avoiding repetition:**
- "Without functions: Write the same code again, again, again. Boring!"
- "With functions: Write it once, use it 100 times. Smart!"

**Activity:**
- Create a function to say their name
- Create a function to add two numbers
- Create a function that says something with their input

---

## When to Use Functions

- **Repeating code:** If you write the same code twice, make it a function
- **Complex tasks:** Break big problems into small functions
- **Reusable code:** Code you'll use in different places
- **Organization:** Make code easier to understand

---

## Quick Practice

```python
# Practice 1: Simple function
def say_bye():
    print("Goodbye!")

say_bye()

# Practice 2: Function with parameter
def double(number):
    return number * 2

result = double(5)
print(result)      # Should show: 10

# Practice 3: Function with multiple parameters
def full_info(name, age, hobby):
    print(f"{name} is {age} years old")
    print(f"Their hobby is {hobby}")

full_info("Emma", 11, "drawing")
```

---

## Key Points to Remember

- Use `def` to create a function
- Parameters let you pass in data
- `return` sends back an answer
- Call functions with parentheses: `function_name()`
- Write functions once, use them many times
- Good function names describe what they do

---

## Ready for the Next Chapter?

You've learned:
- ✓ How to create functions
- ✓ Using parameters
- ✓ Returning values
- ✓ When to use functions

**Next:** We'll learn **Introduction to OOP** - a new way to organize code!
