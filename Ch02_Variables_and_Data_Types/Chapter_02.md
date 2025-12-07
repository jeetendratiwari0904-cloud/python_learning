# Chapter 2: Variables and Data Types

## What is a Variable?

A variable is like a **box that holds something**.

Think of it this way:
- You have a toy box at home
- You can put toys inside it
- You label it so you know what's inside
- Later, you can open the box and take the toy out

In Python, a variable is the **labeled box**, and the toy is the **value** (data).

---

## Creating a Variable

```python
name = "Alice"
```

Let's break this down:
- `name` = the **label** on the box
- `=` = "put something in the box"
- `"Alice"` = the **value** (what goes in the box)

Now whenever we say `name`, Python knows we mean `"Alice"`.

---

## Using Variables

```python
name = "Alice"
print(name)
```

Output: `Alice`

We created a box labeled `name` with `"Alice"` inside, then asked Python to show us what's in that box.

---

## Different Types of Data

### 1. **Text** (called a *String*)
```python
favorite_color = "blue"
best_friend = "Bob"
```

Text always goes in quotation marks.

### 2. **Whole Numbers** (called *Integer*)
```python
age = 10
lucky_number = 7
```

No quotation marks needed for numbers.

### 3. **Decimal Numbers** (called *Float*)
```python
height = 4.5
pi = 3.14
```

Numbers with a decimal point.

### 4. **True or False** (called *Boolean*)
```python
is_raining = True
can_fly = False
```

These are special words in Python. Only `True` or `False`.

---

## Changing a Variable

Variables can change! That's why they're called "variables."

```python
score = 10
print(score)      # Shows: 10

score = 15
print(score)      # Shows: 15
```

We changed what's in the box.

---

## Naming Rules

Good variable names:
- Use lowercase letters: `my_name`
- Use underscores for spaces: `favorite_color`
- Be descriptive: `student_age` (not just `a`)

Bad variable names:
- ❌ `MyName` (uppercase is for special stuff)
- ❌ `my-name` (use underscore, not dash)
- ❌ `x` (not descriptive)

---

## Speaker Notes for Instructors

**Explaining to a 10-year-old:**

**Activity:** Use real boxes!
1. Get a shoebox
2. Write a label: "favorite_toy"
3. Put a toy inside
4. Ask them: "What's in the box labeled 'favorite_toy'?" → They remember it's their toy!

**Make it tangible:**
- "A variable is like your locker at school. You put your books in it, you label it with your name, and whenever someone needs to find your books, they know to look in YOUR locker."

**Explain data types:**
- String (text): "Your name is text. Text goes in quotes."
- Integer (whole numbers): "How many friends? 5. Numbers don't need quotes."
- Float (decimals): "How tall are you? 4 feet 3 inches. Sometimes we need decimals."
- Boolean (True/False): "Are you in school? Yes (True) or No (False). Only these two answers."

**Changing variables:**
- "You can change what's in your locker. Monday you have math books. Tuesday you have science books. The variable (your locker) stays the same, but what's inside changes."

---

## Quick Practice

Try this:
```python
name = "Your name here"
age = 10
favorite_food = "pizza"

print(name)
print(age)
print(favorite_food)
```

---

## Ready for the Next Chapter?

You've learned:
- ✓ What variables are (labeled boxes)
- ✓ How to create variables
- ✓ Different data types (text, numbers, True/False)
- ✓ How to change variables

**Next:** We'll learn **Basic Operations** - how to do math with Python!
