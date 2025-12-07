# Chapter 6: Lists and Collections

## What is a List?

A list is a **container that holds many items**.

Think of it like:
- A shopping list (apple, banana, orange)
- A to-do list (homework, practice piano, clean room)
- A team roster (Sarah, John, Mike, Emma)

In Python, we use **square brackets** `[]` to create a list.

---

## Creating a List

```python
fruits = ["apple", "banana", "orange"]
print(fruits)
```

Output:
```
['apple', 'banana', 'orange']
```

---

## Accessing Items in a List

Each item in a list has a **position** (called an *index*).

```python
fruits = ["apple", "banana", "orange"]

print(fruits[0])    # Shows: apple
print(fruits[1])    # Shows: banana
print(fruits[2])    # Shows: orange
```

**Important:** Counting starts at 0!
- First item: index 0
- Second item: index 1
- Third item: index 2

---

## Adding Items to a List

```python
fruits = ["apple", "banana"]

fruits.append("orange")     # Add to the end
print(fruits)               # ['apple', 'banana', 'orange']
```

---

## Removing Items from a List

```python
fruits = ["apple", "banana", "orange"]

fruits.remove("banana")     # Remove by name
print(fruits)               # ['apple', 'orange']
```

---

## Length of a List

How many items are in a list?

```python
fruits = ["apple", "banana", "orange"]

print(len(fruits))          # Shows: 3
```

---

## Looping Through a List

```python
fruits = ["apple", "banana", "orange"]

for fruit in fruits:
    print(fruit)
```

Output:
```
apple
banana
orange
```

This is perfect! We loop through each item in the list.

---

## List with Different Types

```python
mix = ["Alice", 10, 3.5, True]

print(mix[0])    # Shows: Alice
print(mix[1])    # Shows: 10
print(mix[2])    # Shows: 3.5
print(mix[3])    # Shows: True
```

A list can hold text, numbers, decimals, and booleans all together!

---

## Modifying Items

```python
numbers = [1, 2, 3]

numbers[1] = 20    # Change the second item
print(numbers)     # [1, 20, 3]
```

---

## Real-World Example

```python
grades = [85, 90, 78, 92, 88]

print(f"You have {len(grades)} grades")

total = 0
for grade in grades:
    total = total + grade

average = total / len(grades)
print(f"Your average is {average}")
```

---

## Speaker Notes for Instructors

**Explaining to a 10-year-old:**

**Real-world examples:**
- "A list is like your toy box. Instead of one toy, you have many toys stored together."
- "Or like a train with cars. Each car holds something. The first car is at position 0, the second car is at position 1."
- "Your class has 20 students. That's a list of 20 people!"

**Indexing (starting at 0):**
- "Why does it start at 0? That's just how programmers decided. Get used to it!"
- Use fingers: "Count 0 on your thumb, 1 on your index finger, 2 on your middle finger..."
- "First position is 0, second position is 1, third position is 2."

**Adding and removing:**
- "The list is like a line at a store. People join the line (append), and people leave (remove)."
- "The list grows and shrinks!"

**Looping through:**
- "Instead of saying `fruits[0], fruits[1], fruits[2]`, we can say: 'For each fruit in the list, do this.' Much easier!"

**Practical activity:**
- Have them create a list of their favorite things
- Ask: "What's your first favorite? That's position 0!"
- "What's your second favorite? That's position 1!"

---

## Other Useful List Operations

```python
numbers = [3, 1, 4, 1, 5]

numbers.sort()              # Sort in order: [1, 1, 3, 4, 5]
numbers.reverse()           # Reverse: [5, 4, 3, 1, 1]
print(numbers.count(1))     # How many 1's? 2
```

---

## Quick Practice

```python
# Create a list of colors
colors = ["red", "blue", "green"]

# Print the first color
print(colors[0])

# Add a new color
colors.append("yellow")

# Loop through and print each
for color in colors:
    print(color)

# How many colors?
print(len(colors))
```

---

## Key Points to Remember

- Lists hold many items together
- Use `[]` to create a list
- Items are numbered starting at 0
- Use `append()` to add items
- Use `remove()` to delete items
- Use `len()` to count items
- Loop through with `for item in list:`

---

## Ready for the Next Chapter?

You've learned:
- ✓ What lists are
- ✓ How to access items
- ✓ How to add and remove items
- ✓ How to loop through lists

**Next:** We'll learn **Functions** - how to write reusable code!
