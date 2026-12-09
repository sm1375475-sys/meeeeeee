# 🎓 Student Grade Management System

A Python application that helps teachers **manage student records**, **enter and process grades**, **calculate academic results**, and **store and retrieve data** from a text file. It is built using *object-oriented programming* and includes unit tests, version control with Git, and deployment on a Raspberry Pi.

> Module: **KH4001ENG – Engineering Programming and Applications**
> Lecturer: **Dr. Nardine Bebawi**

---

## 📑 Table of Contents

1. [Project Description](#-project-description)
2. [Objectives](#-objectives)
3. [Features](#-features)
4. [Project Structure](#-project-structure)
5. [Code Breakdown](#-code-breakdown)
6. [Installation](#-installation)
7. [How to Run the Program](#-how-to-run-the-program)
8. [Usage Examples](#-usage-examples)
9. [Testing](#-testing)
10. [Deployment on Raspberry Pi](#-deployment-on-raspberry-pi)

---

## 📝 Project Description

The **Student Grade Management System** is a console program written in Python. It stores students and their grades, works out each student's **average** and **letter grade**, sorts students from the lowest average to the highest, and saves the records to a text file so they can be loaded again later.

There are two types of students:

- **Undergraduate students**, who have a *major* (for example, Business)
- **Graduate students**, who have a *program title* (for example, Master of Data Science)

Both types share the same basic data and behaviour through **inheritance** from a base `Student` class.

---

## 🎯 Objectives

- Apply **object-oriented programming**: classes, encapsulation (private attributes), inheritance, and method overriding.
- Implement a **sorting algorithm** (Bubble Sort) to order students by their average grade.
- Use **file handling** to save and load records, and handle a missing file safely.
- Verify the system with **unit tests**.
- Use **Git and GitHub** for version control, with a commit after each milestone.
- **Deploy** the application on a Raspberry Pi.

---

## ✨ Features

- ✅ Create **undergraduate** and **graduate** student records
- ✅ **Private grades list** (`__grades`) that can only be accessed with `get_grades()` and changed with `add_grades()`
- ✅ **Grade validation**: only grades between **0 and 100** are accepted
- ✅ Calculate the **average grade**
- ✅ Convert the average to a **letter grade** (A, B, C, D, F)
- ✅ Handle a student with **no grades** (average `0`, grade `N/A`)
- ✅ **Sort students in ascending order** of average grade (Bubble Sort)
- ✅ **Save** records to a text file and **load** them back
- ✅ Prints `File not found` instead of crashing when a file is missing
- ✅ **5 unit tests** using Python's built-in `unittest`

### Letter Grade Scale

| Average   | Letter Grade |
|-----------|:------------:|
| 90 – 100  | **A** |
| 80 – 89   | **B** |
| 70 – 79   | **C** |
| 60 – 69   | **D** |
| Below 60  | **F** |
| No grades | **N/A** |

---

## 📁 Project Structure

```
student-grade-management-system/
├── main.py                # All classes, functions, demo code and unit tests
├── students.txt           # Data file created when the program saves records
├── test_students.txt      # Temporary file created by the file-reading test
└── README.md              # Project documentation (this file)
```

---

## 🧩 Code Breakdown

### 1. `Student` (base class)

| Member | Description |
|--------|-------------|
| `__init__(name, student_id)` | Stores the student's `name` and `student_id` and creates an empty **private** list `__grades`. |
| `get_grades()` | Returns the list of grades. This is the only way to read the private list from outside the class. |
| `add_grades(grade)` | Adds a grade **only if** `0 <= grade <= 100`. Otherwise prints `Grade must be between 0 and 100.` |
| `calculate_average()` | Returns `sum(grades) / len(grades)`, or `0` if there are no grades. This avoids dividing by zero. |
| `calculate_grade()` | Converts the average to a letter grade using the scale above. Returns `"N/A"` if there are no grades. |
| `display_info()` | Prints the name, ID, grades, average and letter grade. |

**Encapsulation:** the two underscores in `__grades` make the attribute private, so other code has to go through `get_grades()` and `add_grades()`. This keeps invalid grades out of the list.

### 2. `UndergraduateStudent(Student)`

- Inherits everything from `Student` and adds a `major` attribute.
- **Overrides** `display_info()` to print `undergraduate student` first, then calls `super().display_info()`, then prints the major.

### 3. `GraduateStudent(Student)`

- Inherits everything from `Student` and adds a `program_title` attribute.
- **Overrides** `display_info()` to print `graduate student` first, then the shared information, then the program title.

### 4. `grades_sort(students)` – sorting algorithm

Sorts a list of students in **ascending order of average grade** using **Bubble Sort**:

```python
for i in range(n - 1):
    for j in range(n - 1 - i):
        if students[j].calculate_average() > students[j + 1].calculate_average():
            students[j], students[j + 1] = students[j + 1], students[j]
```

- Neighbouring students are compared and swapped if they are in the wrong order. After each pass, the highest remaining average moves to the end.
- **Time complexity:** O(n²) in the worst case. This is fine for a class-sized list.
- **Stable:** students with equal averages keep their original order, because `>` is used and not `>=`.
- **Edge cases handled:** an empty list returns `[]`, and a list with one student is returned unchanged.

### 5. `save_students(students, filename)` – writing to a file

Writes one student per line in comma-separated format, with the grades separated by `;`:

```
Undergraduate,Bob,2001,Business,70;85;90
Graduate,Dave,1002,Master of Data Science,80;85;80
```

`isinstance()` checks whether each student is a `GraduateStudent` or an `UndergraduateStudent`, so the correct type and extra field (program title or major) are saved. The file is opened in write mode (`"w"`) and closed with `file.close()`.

### 6. `read_students(filename)` – reading from a file

- Opens the file, splits each line by `,` into the type, name, ID, extra field and grades, and creates the matching student object.
- Splits the grades by `;` and adds each one with `add_grades()`, so loaded grades are **validated again**.
- Uses `try / except FileNotFoundError`, so a missing file prints `File not found` and returns an **empty list** instead of crashing.

### 7. Demo code

When the program runs, it:

1. Creates 4 students (2 graduate, 2 undergraduate) and adds 3 grades to each.
2. Sorts them with `grades_sort()` and displays each student's information.
3. Tests the sort with an empty list, one student, and two students with equal averages.
4. Saves the students to `students.txt`, loads them back and displays them.
5. Tries to load `missing.txt` to show that a missing file is handled safely.

### 8. `testClass(unittest.TestCase)` – unit tests

See the [Testing](#-testing) section.

---

## ⚙️ Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/student-grade-management-system.git
   ```
2. **Go into the project folder**
   ```bash
   cd student-grade-management-system
   ```
3. **Check that Python 3 is installed**
   ```bash
   python3 --version
   ```
   On Windows, use `python --version`.

There are no packages to install, because the project uses only Python's standard library.

---

## ▶️ How to Run the Program

From inside the project folder, run:

```bash
python3 main.py
```

On Windows, use `python main.py`.

The program runs the demo first and then runs the unit tests automatically, because the file ends with `unittest.main()`.

---

## 💡 Usage Examples

### Example 1 – Program output (sorted by average, lowest first)

```
undergraduate student
Name: Bob
Student ID: 2001
Grades: [70, 85, 90]
Average: 81.66666666666667
Letter Grade: B
major: Business

graduate student
Name: Dave
Student ID: 1002
Grades: [80, 85, 80]
Average: 81.66666666666667
Letter Grade: B
program title: Master of Data Science

graduate student
Name: Alice
...
undergraduate student
Name: Carol
...
Average: 94.66666666666667
Letter Grade: A
major: Biology
```

### Example 2 – Sorting edge cases

```
Empty list: []
One student:
Alice 86.33
Equal averages:
Bob 81.67
Dave 81.67
```

### Example 3 – Using the classes in your own code

```python
from main import UndergraduateStudent, GraduateStudent, grades_sort, save_students, read_students

s = UndergraduateStudent("Sara", 3001, "Engineering")
s.add_grades(95)
s.add_grades(88)
s.add_grades(120)        # rejected -> "Grade must be between 0 and 100."

print(s.get_grades())          # [95, 88]
print(s.calculate_average())   # 91.5
print(s.calculate_grade())     # A

save_students([s], "my_class.txt")
for student in read_students("my_class.txt"):
    student.display_info()
```

> **Note:** importing `main` also runs the demo code at the top level of the file.

### Example 4 – Missing file

```python
read_students("missing.txt")   # prints "File not found" and returns []
```

---

## 🧪 Testing

The tests are written with Python's built-in **`unittest`** framework and are in the `testClass` class inside `main.py`.

### Test cases

| # | Test | What it checks | Expected result |
|---|------|----------------|-----------------|
| 1 | `test_average` | A student with valid grades 80, 90 and 100 gets the correct average | Average = `90` |
| 2 | `test_invalid_grades` | Invalid grades `150` and `-5` are rejected | Grades list stays `[]` |
| 3 | `test_no_grades` | A student with no grades is handled correctly | Average = `0`, grade = `"N/A"` |
| 4 | `test_read_file` | A saved file is read back correctly | Name = `"alice"`, grades = `[88, 67]` |
| 5 | `test_missing_file` | A missing file does not crash the program | Returns `[]` |

### How to run the tests

**Option 1 – run the whole program** (demo and then tests):
```bash
python3 main.py
```

**Option 2 – run only the test runner, with details for each test:**
```bash
python3 -m unittest main -v
```

### Expected result

```
test_average (main.testClass.test_average) ... ok
test_invalid_grades (main.testClass.test_invalid_grades) ... Grade must be between 0 and 100.
Grade must be between 0 and 100.
ok
test_missing_file (main.testClass.test_missing_file) ... File not found
ok
test_no_grades (main.testClass.test_no_grades) ... ok
test_read_file (main.testClass.test_read_file) ... ok

----------------------------------------------------------------------
Ran 5 tests in 0.001s

OK
```

---

## 🍓 Deployment on Raspberry Pi

Follow these steps to run the application on a Raspberry Pi.

### Step 1 – Prepare the Raspberry Pi

1. Install **Raspberry Pi OS** on the microSD card using **Raspberry Pi Imager**.
2. Insert the card, connect the power, and either:
   - connect a monitor, keyboard and mouse, **or**
   - connect over the network with SSH from your computer:
     ```bash
     ssh <username>@<raspberry-pi-ip-address>
     ```
3. Open a **Terminal** on the Raspberry Pi.

### Step 2 – Update the system and install Python 3 and Git

```bash
sudo apt update
sudo apt install -y python3 git
```

Python 3 is usually already installed on Raspberry Pi OS. If it is, this command just confirms it.

### Step 3 – Check the installation

```bash
python3 --version
git --version
```

### Step 4 – Get the project onto the Raspberry Pi

**Option A – clone from GitHub (recommended):**
```bash
cd ~
git clone https://github.com/<your-username>/student-grade-management-system.git
cd student-grade-management-system
```

**Option B – copy the files from your computer with `scp`:**
```bash
scp -r student-grade-management-system <username>@<raspberry-pi-ip-address>:~/
```

### Step 5 – Run the application

```bash
python3 main.py
```

You can also open `main.py` in **Thonny** (included with Raspberry Pi OS with desktop) and press **Run ▶**.

### Step 6 – Verify that it works correctly on the Pi

- [ ] The four students are displayed **sorted from the lowest to the highest average**
- [ ] Averages and letter grades match the [Usage Examples](#-usage-examples)
- [ ] `students.txt` is created in the project folder (check with `ls` and `cat students.txt`)
- [ ] `File not found` is printed for `missing.txt` and the program **does not crash**
- [ ] The test run ends with **`OK`** (`Ran 5 tests`)

### Step 7 – Update the project later

```bash
cd ~/student-grade-management-system
git pull
python3 main.py
```
