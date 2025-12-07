# Chapter 5: Loops - Repeating Code

## What is a Loop?

A loop is when Python **repeats code** automatically.

Imagine:
- Your teacher says "Write your name 10 times on the board"
- You don't write the instruction 10 times
- You write your name, repeat, repeat, repeat...

That's a loop!

---

## The `for` Loop

The `for` loop repeats code a **certain number of times**.

```python
for i in range(3):
    print("Hello!")
```

Output:
```
Hello!
Hello!
Hello!
```

What's happening:
- `for i in range(3):` means "repeat 3 times"
- `i` is a variable that changes each time (0, 1, 2)
- The indented code runs each time

---

## Using the Loop Variable

```python
for i in range(5):
    print(i)
```

Output:
```
0
1
2
3
4
```

`i` starts at 0 and goes up to 4 (5 total numbers).

---

## Looping a Different Number of Times

```python
for i in range(1, 6):
    print(i)
```

Output:
```
1
2
3
4
5
```

`range(1, 6)` means start at 1, end at 5 (6 is not included).

---

## Real-World Example

```python
for number in range(1, 11):
    print(f"Times table of 5: {number} x 5 = {number * 5}")
```

Output:
```
Times table of 5: 1 x 5 = 5
Times table of 5: 2 x 5 = 10
Times table of 5: 3 x 5 = 15
...
Times table of 5: 10 x 5 = 50
```

---

## The `while` Loop

A `while` loop repeats as long as a condition is True.

```python
count = 1

while count <= 3:
    print(f"Count: {count}")
    count = count + 1
```

Output:
```
Count: 1
Count: 2
Count: 3
```

What's happening:
1. Check if `count <= 3` (is it True?)
2. If yes, run the code
3. Increase `count` by 1
4. Go back to step 1
5. When `count` reaches 4, the condition is False, so stop

---

## `for` vs `while`

- **Use `for` when** you know exactly how many times to repeat
- **Use `while` when** you repeat until something changes

```python
# For: I know it's 3 times
for i in range(3):
    print("Repeat!")

# While: Keep going until count reaches 3
count = 1
while count <= 3:
    print("Repeat!")
    count = count + 1
```

---

## Breaking Out of a Loop

Use `break` to stop a loop early:

```python
for i in range(10):
    if i == 3:
        break
    print(i)
```

Output:
```
0
1
2
```

The loop stops when `i` equals 3, even though it could go to 9.

---

## Speaker Notes for Instructors

**Explaining to a 10-year-old:**

**Real-world analogy:**
- "Imagine jumping rope. You jump, jump, jump, 10 times. That's a loop! The action (jump) repeats 10 times."
- "Or like a record player playing the same song over and over."
- "Or practicing piano: play the scale, play it again, play it again until you get it right."

**The `for` loop:**
- "You know exactly how many times. 'Do this 5 times.' That's a `for` loop."
- "`range(5)` means 0, 1, 2, 3, 4 - that's 5 numbers!"

**The `while` loop:**
- "You keep doing something until a condition changes. Like: 'Keep reading until the book ends.'"
- "Or: 'Keep eating cookies while there are cookies left.'"

**Loop variable (i):**
- "The `i` is like a counter. First time: i = 0. Second time: i = 1. Third time: i = 2."
- "You can use `i` inside the loop to know which repeat you're on!"

**Activity:**
- Count on your fingers while explaining: "Start at 0, now 1, now 2..." to show how `range(5)` gives 0, 1, 2, 3, 4.

**Common mistake:** Infinite loops
- "If you forget to change `count` in a `while` loop, it will never stop! It's like the record player is broken."
- Show: `while True: print("Help!")` - but don't run it! Explain why it would never stop.

---

## Quick Practice

```python
# Practice 1: Count from 1 to 3
for i in range(1, 4):
    print(i)

# Practice 2: Print "I love Python!" 5 times
for i in range(5):
    print("I love Python!")

# Practice 3: Count down from 5 to 1
count = 5
while count >= 1:
    print(count)
    count = count - 1
```

---

## Key Points to Remember

- Loops repeat code
- `for` loops repeat a certain number of times
- `while` loops repeat while a condition is true
- Don't forget indentation!
- Use `break` to stop early
- Remember to change the variable in `while` loops!

---

## Ready for the Next Chapter?

You've learned:
- ✓ What loops are
- ✓ How `for` loops work
- ✓ How `while` loops work
- ✓ When to use each one

**Next:** We'll learn **Lists** - how to store many items!
