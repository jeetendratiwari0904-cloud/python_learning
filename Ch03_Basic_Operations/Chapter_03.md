# Chapter 3: Basic Operations

## What are Operations?

Operations are **actions** we do with numbers and data.

Think of it like math class:
- **Addition** (adding numbers)
- **Subtraction** (taking away numbers)
- **Multiplication** (repeated addition)
- **Division** (splitting into parts)

Python can do all of these!

---

## Math Operations

### Addition (+)
```python
result = 5 + 3
print(result)      # Shows: 8
```

### Subtraction (-)
```python
result = 10 - 4
print(result)      # Shows: 6
```

### Multiplication (*)
```python
result = 4 * 5
print(result)      # Shows: 20
```

### Division (/)
```python
result = 15 / 3
print(result)      # Shows: 5.0
```

### Power (**)
```python
result = 2 ** 3
print(result)      # Shows: 8  (2 × 2 × 2)
```

### Remainder (%)
```python
result = 17 % 5
print(result)      # Shows: 2  (17 ÷ 5 = 3 with 2 left over)
```

---

## Using Variables with Operations

```python
apples = 7
oranges = 3
total_fruit = apples + oranges

print(total_fruit)    # Shows: 10
```

We stored numbers in boxes, then did math with them!

---

## Combining Operations

```python
score = 10
bonus = 5
multiplier = 2

final_score = (score + bonus) * multiplier
print(final_score)    # Shows: 30
```

Use parentheses `()` to show which operation happens first.

---

## Text Operations

You can combine text too!

```python
first_name = "John"
last_name = "Smith"
full_name = first_name + " " + last_name

print(full_name)      # Shows: John Smith
```

The `+` with text means **join them together** (not add numbers).

---

## Comparison Operations

These compare two things and answer True or False:

```python
5 > 3      # Is 5 greater than 3? True
5 < 3      # Is 5 less than 3? False
5 == 5     # Are they equal? True
5 != 3     # Are they different? True
```

**Symbols:**
- `>` greater than
- `<` less than
- `==` equal to
- `!=` not equal to
- `>=` greater than or equal
- `<=` less than or equal

---

## Speaker Notes for Instructors

**Explaining to a 10-year-old:**

**Real-world examples:**
- "You have 7 apples and your friend gives you 3 more. How many do you have? Python can do this: `7 + 3`"
- "Your mom bought 20 cookies for the class. 8 kids each got 1. How many are left? `20 - 8`"

**Text joining:**
- "If you have two boxes: one says 'Hello' and one says 'World', you can join them to make 'Hello World'. That's text addition!"

**Comparison operations:**
- "Is 5 bigger than 3? Yes, that's True."
- "Are you taller than your friend? That's a True or False question."
- Use these comparisons - they'll be important when we learn "if statements"!

**Practice with real scenarios:**
- "Your allowance is $10. You buy a toy for $7. How much money is left? `10 - 7`"
- "A pizza has 8 slices. There are 3 friends. How many slices each? `8 / 3 = 2.67`"

---

## Quick Practice

Calculate these:
```python
print(10 + 5)          # Addition
print(20 - 7)          # Subtraction
print(4 * 6)           # Multiplication
print(20 / 4)          # Division
print(3 ** 2)          # Power

name1 = "Python"
name2 = "Fun"
print(name1 + " is " + name2)  # Text joining
```

---

## Order of Operations

Python follows the same rules as math class!
1. **Parentheses** first `()`
2. **Power** second `**`
3. **Multiply and Divide** third `* /`
4. **Add and Subtract** last `+ -`

```python
result = 2 + 3 * 4
print(result)      # Shows: 14 (not 20!)
# Because: 3 * 4 = 12, then 2 + 12 = 14
```

---

## Ready for the Next Chapter?

You've learned:
- ✓ Addition, subtraction, multiplication, division
- ✓ Using operations with variables
- ✓ Combining text
- ✓ Comparing numbers (True/False)

**Next:** We'll learn **Control Flow** - how to make Python make decisions with "if" statements!
