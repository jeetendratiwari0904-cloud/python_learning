# Chapter 13: Project - Simple Todo App

## Project Overview

We'll build a complete **Todo App** that:
- Stores tasks
- Marks tasks as complete/incomplete
- Shows all tasks
- Shows only incomplete tasks
- Deletes tasks
- Saves tasks to a file

---

## What We'll Build

A program where:
1. You can create a todo list
2. Add tasks to do
3. Mark tasks as done
4. See what's left to do
5. Delete completed tasks
6. Save your list to a file

---

## Skills Used

- ✓ Classes and Objects
- ✓ Lists and collections
- ✓ File handling (saving/loading)
- ✓ Loops and conditions
- ✓ String formatting
- ✓ OOP design

---

## Project Structure

We'll create these classes:
1. **Task** - Represents a single task
2. **TodoList** - Manages multiple tasks

---

## The Task Class

```python
class Task:
    def __init__(self, name, priority="Normal"):
        self.name = name
        self.priority = priority   # Low, Normal, High
        self.completed = False
    
    def mark_complete(self):
        self.completed = True
    
    def mark_incomplete(self):
        self.completed = False
    
    def __str__(self):
        status = "✓" if self.completed else "○"
        return f"{status} {self.name} [{self.priority}]"
```

---

## The TodoList Class

```python
class TodoList:
    def __init__(self):
        self.tasks = []
    
    def add_task(self, task):
        self.tasks.append(task)
    
    def remove_task(self, name):
        self.tasks = [t for t in self.tasks if t.name != name]
    
    def get_task(self, name):
        for task in self.tasks:
            if task.name == name:
                return task
        return None
    
    def get_incomplete_tasks(self):
        return [t for t in self.tasks if not t.completed]
    
    def show_all_tasks(self):
        for i, task in enumerate(self.tasks, 1):
            print(f"{i}. {task}")
    
    def show_incomplete_tasks(self):
        incomplete = self.get_incomplete_tasks()
        for i, task in enumerate(incomplete, 1):
            print(f"{i}. {task}")
```

---

## How to Use It

```python
# Create a todo list
my_list = TodoList()

# Create tasks
task1 = Task("Do homework", "High")
task2 = Task("Play video games", "Low")
task3 = Task("Practice piano", "Normal")

# Add to list
my_list.add_task(task1)
my_list.add_task(task2)
my_list.add_task(task3)

# Show all
print("All tasks:")
my_list.show_all_tasks()

# Mark some as complete
task1.mark_complete()
task3.mark_complete()

# Show incomplete
print("\nStill to do:")
my_list.show_incomplete_tasks()

# Remove a task
my_list.remove_task("Play video games")
```

---

## Extension: File Saving

```python
def save_to_file(self, filename):
    with open(filename, 'w') as f:
        for task in self.tasks:
            status = "1" if task.completed else "0"
            f.write(f"{status},{task.name},{task.priority}\n")

def load_from_file(self, filename):
    with open(filename, 'r') as f:
        for line in f:
            parts = line.strip().split(',')
            task = Task(parts[1], parts[2])
            if parts[0] == "1":
                task.mark_complete()
            self.add_task(task)
```

---

## Speaker Notes for Instructors

**Explaining to a 10-year-old:**

**Why this project:**
- "Everyone uses todo apps - on phones, computers, in school!"
- "You probably use one to track homework and chores"
- "Let's build our own version!"

**Real-world features:**
- "Marking tasks as done is like checking off a checklist"
- "Priorities let you see what's most important"
- "Saving to a file means your list stays even if you close the program"

**How it works:**
1. "Each task has a name and whether it's done"
2. "The todo list holds many tasks"
3. "You can add, remove, and complete tasks"
4. "The program can show what you still need to do"

**File saving:**
- "When you save to a file, the information goes on your computer's hard drive"
- "When you load, you read that file back into memory"
- "It's like writing in a notebook vs reading a notebook"

**Common challenges:**
- "String formatting for displaying tasks looks complicated, but it's just organizing the text"
- "List comprehension like `[t for t in self.tasks if not t.completed]` is a shortcut for a loop"
- "Don't worry if you don't understand it all at first!"

---

## Key Learning Points

1. **Design:** Think before coding - what classes do we need?
2. **Encapsulation:** Each class handles its own data
3. **Methods:** Each method does one thing well
4. **File I/O:** Reading and writing files
5. **Real-world:** This is a real application pattern!

---

## Possible Extensions

Once you've built the basic app, try adding:
- **Due dates:** Add a date field to tasks
- **Categories:** Organize tasks by category (homework, chores, etc.)
- **Search:** Find tasks by name or category
- **Sort:** Sort tasks by priority or completion status
- **Edit task:** Change a task's name or priority
- **GUI:** Create a graphical interface (harder, but cool!)

---

## From Simple to Complex

**Basic version (you'll build this):**
- Add tasks
- Mark as complete
- Show tasks
- Remove tasks

**Intermediate:**
- Priorities
- Save/load files
- Show incomplete only

**Advanced:**
- Due dates
- Categories
- Search and filter
- Sort by priority/date

---

## Real-World Todo Apps

Popular todo apps use the same concepts:
- **Todoist, Microsoft To Do, Google Tasks:** All use this pattern
- **Mobile apps:** Same logic on phones
- **Web apps:** Same concepts, just on the internet

**You're learning real software development!**

---

## Project Completion Checklist

- ✓ Created Task class
- ✓ Created TodoList class
- ✓ Add tasks functionality
- ✓ Mark complete/incomplete
- ✓ Show all tasks
- ✓ Show incomplete tasks
- ✓ Remove tasks
- ✓ (Optional) Save to file
- ✓ (Optional) Load from file
- ✓ Tested everything works!

**Excellent!** You've built a real todo app!

---

## What You've Accomplished

### 12 Chapters Completed:
1. ✓ Introduction to Python
2. ✓ Variables and Data Types
3. ✓ Basic Operations
4. ✓ Control Flow
5. ✓ Loops
6. ✓ Lists and Collections
7. ✓ Functions
8. ✓ Introduction to OOP
9. ✓ Classes and Objects
10. ✓ Methods and Attributes
11. ✓ Inheritance
12. ✓ Project 1: Student Grade System
13. ✓ Project 2: Todo App

### Skills Mastered:
- Variables and data types
- Operators and expressions
- Control flow (if/else)
- Loops (for/while)
- Lists and collections
- Functions and reusable code
- Object-Oriented Programming
- Classes, objects, methods
- Inheritance and polymorphism
- File handling
- Building real applications

---

## Where to Go From Here?

You're ready for:
- **More complex projects:** Games, data analysis
- **Web development:** Build websites
- **Data science:** Work with large datasets
- **Automation:** Write scripts to automate tasks
- **Artificial Intelligence:** Build smart programs

**Keep coding and learning!** 🐍
