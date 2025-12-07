# Chapter 4: Control Flow - Making Decisions

## What is Control Flow?

Control flow is when Python **makes a decision** based on something.

Think of it like:
- "**If** it's raining, take an umbrella. **Else** (if it's not), don't take an umbrella."
- "**If** you get an A on the test, you can go to the movies. **Else**, you have to study more."

Python does this with `if` and `else` statements!

---

## The `if` Statement

```python
age = 12

if age >= 10:
    print("You can watch this movie!")
```

How it works:
1. Python checks: "Is age 10 or more?"
2. If YES (True), it runs the code below
3. If NO (False), it skips that code

**Important:** Notice the **indentation** (spaces at the start). Python uses indentation to show which code belongs to the `if`.

---

## The `else` Statement

```python
age = 8

if age >= 10:
    print("You can watch this movie!")
else:
    print("You're too young. Try again in a few years!")
```

- If `age >= 10` is True: run the first block
- If it's False: run the `else` block

---

## Multiple Decisions: `elif`

```python
score = 75

if score >= 90:
    print("Grade: A - Excellent!")
elif score >= 80:
    print("Grade: B - Good!")
elif score >= 70:
    print("Grade: C - Okay")
else:
    print("Grade: F - Need to study more")
```

Python checks each condition from top to bottom:
- First `if`: Is score 90 or more?
- First `elif`: Is score 80 or more?
- Second `elif`: Is score 70 or more?
- `else`: If none of the above, do this

(Note: `elif` means "else if")

---

## Combining Conditions with `and` / `or`

### Using `and`
Both conditions must be True:

```python
age = 15
has_license = True

if age >= 16 and has_license:
    print("You can drive!")
else:
    print("Not yet!")
```

### Using `or`
At least one condition must be True:

```python
is_weekend = True
is_holiday = False

if is_weekend or is_holiday:
    print("No school today!")
else:
    print("Time for school!")
```

---

## Real-World Example

```python
temperature = 85

if temperature > 90:
    print("It's very hot! Stay inside.")
elif temperature > 75:
    print("It's warm. Perfect for playing outside!")
else:
    print("It's cool. Bring a jacket!")
```

---

## Speaker Notes for Instructors

**Explaining to a 10-year-old:**

**Use real-life scenarios:**
- "Imagine you're making a choice: If it's sunny, wear sunscreen. Otherwise, you don't need it."
- "In a video game: If you have 0 health, you die. Otherwise, you keep playing."

**Explain indentation:**
- "The spaces show Python what happens IF the condition is true. It's like saying: 'If X is true, THEN do these things (the indented part).'"
- "No indentation = that code always runs"
- "Indentation = that code only runs if the condition is true"

**Activity:** Use a flowchart
```
    Is it raining?
    /          \
  YES          NO
  |            |
 Take         Don't
umbrella      take
```

**Practice with their interests:**
- "If you got 100 on the math test, you can choose the next game. Otherwise, we play what I choose."
- "If you have more than 3 friends in the class, you're not sitting alone at lunch."

**Common mistake:** Students forget the colon `:`
- Remind them: "`if` always needs a colon at the end!"

---

## Quick Practice

```python
# Practice 1
age = 13
if age < 13:
    print("You're young!")
else:
    print("You're growing up!")

# Practice 2
grade = "A"
if grade == "A":
    print("Great job!")
else:
    print("Keep trying!")

# Practice 3
coins = 50
if coins >= 100:
    print("Buy a toy!")
elif coins >= 50:
    print("Buy candy!")
else:
    print("Save up!")
```

---

## Key Points to Remember

- Use `if` to make decisions
- Use `else` for the alternative
- Use `elif` for multiple options
- Don't forget the colon `:` after the condition
- **Indentation matters!**
- Use `and` when both must be true
- Use `or` when at least one must be true

---

## Ready for the Next Chapter?

You've learned:
- ✓ How `if` statements work
- ✓ Using `else` for alternatives
- ✓ Multiple choices with `elif`
- ✓ Combining conditions with `and`/`or`

**Next:** We'll learn **Loops** - how to repeat code many times!
