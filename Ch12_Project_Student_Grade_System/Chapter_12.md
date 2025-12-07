# Chapter 12: Project - Student Grade System

## Project Overview

We'll build a complete **Student Grade System** that:
- Stores student information
- Tracks grades for each student
- Calculates averages
- Provides student reports

---

## What We'll Build

A program where:
1. You can create student profiles
2. Add grades for subjects
3. Calculate grade averages
4. Display student information
5. Find the top student

---

## Skills Used

- ✓ Classes and Objects
- ✓ Methods and Attributes
- ✓ Lists to store data
- ✓ Loops to process data
- ✓ Functions for organization
- ✓ OOP principles

---

## Project Structure

We'll create these classes:
1. **Student** - Represents a single student
2. **GradeSystem** - Manages multiple students

---

## The Student Class

```python
class Student:
    def __init__(self, name, grade):
        self.name = name
        self.grade = grade        # Like "5th Grade"
        self.grades = {}          # Subject: score
    
    def add_grade(self, subject, score):
        self.grades[subject] = score
    
    def get_average(self):
        if len(self.grades) == 0:
            return 0
        total = sum(self.grades.values())
        return total / len(self.grades)
    
    def __str__(self):
        avg = self.get_average()
        return f"{self.name} ({self.grade}) - Average: {avg:.1f}"
```

---

## The GradeSystem Class

```python
class GradeSystem:
    def __init__(self):
        self.students = []
    
    def add_student(self, student):
        self.students.append(student)
    
    def get_student(self, name):
        for student in self.students:
            if student.name == name:
                return student
        return None
    
    def get_top_student(self):
        best = self.students[0]
        for student in self.students:
            if student.get_average() > best.get_average():
                best = student
        return best
    
    def show_all_students(self):
        for student in self.students:
            print(student)
```

---

## How to Use It

```python
# Create a system
system = GradeSystem()

# Create students
alice = Student("Alice", "5th")
bob = Student("Bob", "5th")

# Add grades
alice.add_grade("Math", 95)
alice.add_grade("English", 87)
alice.add_grade("Science", 92)

bob.add_grade("Math", 78)
bob.add_grade("English", 85)
bob.add_grade("Science", 88)

# Add to system
system.add_student(alice)
system.add_student(bob)

# Show results
system.show_all_students()
print(f"Top student: {system.get_top_student()}")
```

---

## Speaker Notes for Instructors

**Explaining to a 10-year-old:**

**Why this project:**
- "You use software like this in real schools! Teachers use programs to track your grades."
- "We're building a real-world application that actually works!"

**Project flow:**
1. "We create a Student class to represent one student - like a student's report card template"
2. "We create a GradeSystem class to manage many students - like a teacher's grade book"
3. "Then we use both together to track grades and find out who has the best average"

**Real-world connection:**
- "At the end of the semester, teachers need to find the top student"
- "They use software to calculate averages automatically"
- "Your program does exactly that!"

**Breaking it down:**
- "Don't try to write everything at once"
- "First, get the Student class working"
- "Test it with one student"
- "Then add the GradeSystem"
- "Build in pieces - it's easier!"

**Debugging tips:**
- "If something doesn't work, check:"
  - "Did you spell the class name right?"
  - "Did you use `self.` correctly?"
  - "Does your list have students in it?"
- "Print things out to see what's happening"

---

## Key Learning Points

1. **Encapsulation:** Student object encapsulates student data
2. **Methods:** Each class has methods for specific tasks
3. **Lists:** Store multiple students
4. **Loops:** Process all students
5. **Real-world:** This is actual software pattern!

---

## Possible Extensions

Once you've built the basic system, try adding:
- **Letter grades:** A, B, C, D, F based on average
- **File saving:** Save student data to a text file
- **Subject tracking:** See which subject each student is best at
- **Grade comparison:** Compare two students' performance
- **Remove student:** Method to delete a student from the system

---

## Ready to Code?

Open your Jupyter notebook and follow along!

The notebook will have:
1. Step-by-step code
2. Comments explaining each part
3. Interactive cells to test your code
4. Challenges to extend the project

---

## Project Completion Checklist

- ✓ Created Student class with properties
- ✓ Added add_grade() method
- ✓ Added get_average() method
- ✓ Created GradeSystem class
- ✓ Added methods to manage students
- ✓ Created test data
- ✓ Displayed results
- ✓ Tested everything works!

**Congratulations!** You've built a real application!

---

## Next Project

Chapter 13 will build a **Todo App** - another real-world application!
