Below is a **very detailed, clear, and beginner-friendly explanation of Day 1** as you requested. I am writing it assuming **you know nothing about programming**, so don’t worry if it feels long — that is intentional for strong foundation. 🚀

---

# 🚀 **Day 1 – Python Introduction & Setup (From Scratch to Pro – 30 Days Plan)**

---

# ### **🔹 WEEK 1: Python Basics & Core Foundations**

---

## ### ✅ **Day 1 – Python Introduction & Setup (Full Detailed Guide)**

Today, we will cover:

1. What is Python?
2. Python use cases (Web, DevOps, AI, Automation)
3. Python vs other languages
4. Installing Python (Windows/Linux/Mac)
5. Python IDLE vs VS Code vs PyCharm
6. Running your first program (`Hello World`)
7. Understanding `.py` files

Let’s start step by step.

---

# 🔹 **1. What is Python?**

### 📌 Simple Definition:

👉 **Python is a high-level, interpreted, general-purpose programming language.**

Now let me break this down in very simple terms:

### ✅ High-level language:

It means Python is **easy to read and understand by humans**.

Example in Python:

```python
print("Hello")
```

Same thing in C language looks like:

```c
#include <stdio.h>
int main() {
   printf("Hello");
   return 0;
}
```

👉 You can see Python is much simpler.

---

### ✅ Interpreted language:

This means:

* Python does **NOT need compilation like C, C++, or Java**
* It runs line by line
* Errors are shown immediately

Example:

```python
print("Hello")
print("World")
```

Python will run:

1. First print Hello
2. Then print World

If there is an error, it stops at that line.

---

### ✅ General-purpose language:

You can use Python for:

* Websites
* Apps
* AI
* Automation
* DevOps
* Data Science
* Games
* Hacking / Cybersecurity
* Cloud
* Scripting

So Python is NOT limited to one domain.

---

### ✅ Why is Python so popular?

Because:
✔ Easy to learn
✔ Simple syntax
✔ Huge community
✔ Tons of libraries
✔ Used by big companies

**Companies using Python:**

* Google
* Facebook
* Netflix
* Amazon
* NASA
* Spotify

---

# 🔹 **2. Python Use Cases (Real-World Examples)**

Now let’s see where Python is used.

## 🔹 (A) Web Development

You can build websites using Python.

Popular Python frameworks:

* Django
* Flask
* FastAPI

Example:
Websites like:

* Instagram
* YouTube
* Pinterest

are built using Python backend.

---

## 🔹 (B) DevOps & Cloud

Since you are already a DevOps person (from your profile), this is important for you.

In DevOps, Python is used for:

✔ Writing automation scripts
✔ CI/CD pipelines
✔ Cloud automation
✔ Monitoring scripts
✔ Log processing

Example:

* Automating AWS using Boto3 (Python AWS SDK)
* Writing scripts to restart servers
* Automating Jenkins jobs
* Parsing logs

Example Python DevOps script:

```python
print("Starting server...")
```

Later in this 30-day plan, I will teach you Python for DevOps too.

---

## 🔹 (C) AI & Machine Learning

Python is the #1 language for AI.

Libraries:

* TensorFlow
* PyTorch
* Scikit-learn
* OpenCV

Example use cases:

* Face recognition
* Chatbots
* Self-driving cars
* Recommendation systems (Netflix, Amazon)

---

## 🔹 (D) Automation

Python is best for automation.

Examples:

* Automate Excel files
* Automate emails
* Web scraping
* File management

Example:
Automatically rename 1000 files in a folder.

---

# 🔹 **3. Python vs Other Languages**

Let’s compare Python with some popular languages.

| Feature       | Python | Java    | C         | JavaScript |
| ------------- | ------ | ------- | --------- | ---------- |
| Easy to learn | ✅ Yes  | ❌ No    | ❌ No      | Medium     |
| Speed         | Medium | Fast    | Very Fast | Fast       |
| Syntax        | Simple | Complex | Complex   | Medium     |
| Use in AI     | ✅ Best | ❌ No    | ❌ No      | Limited    |
| DevOps        | ✅ Good | Medium  | ❌ No      | Medium     |
| Web           | Good   | Good    | ❌ No      | Best       |

### Why choose Python?

Because:

* You write less code
* You think more about logic
* You waste less time on syntax

---

# 🔹 **4. Installing Python (Step by Step)**

Now let’s install Python.

## ✅ **For Windows**

### Step 1:

Go to:
[https://www.python.org/downloads/](https://www.python.org/downloads/)

### Step 2:

Click:
👉 **Download Python (Latest Version)**

### Step 3:

Run the installer

IMPORTANT:
✔ Tick this option:
👉 **Add Python to PATH**

Then click Install.

---

### Step 4: Verify Installation

Open **Command Prompt** and type:

```bash
python --version
```

If you see something like:

```
Python 3.11.x
```

Then Python is successfully installed.

---

## ✅ **For Linux (Ubuntu)**

Open terminal and run:

```bash
sudo apt update
sudo apt install python3
```

Check version:

```bash
python3 --version
```

---

## ✅ **For Mac**

Download from:
[https://www.python.org/downloads/](https://www.python.org/downloads/)

Then install normally.

Check in terminal:

```bash
python3 --version
```

---

# 🔹 **5. Python IDLE vs VS Code vs PyCharm**

Now let’s talk about where you will write Python code.

## 🔹 (A) Python IDLE (Default Editor)

When you install Python, it comes with IDLE.

Pros:

* Simple
* Good for beginners

Cons:

* Not professional
* No advanced features

---

## 🔹 (B) VS Code (Recommended for You ✅)

I strongly recommend:
👉 **VS Code (Visual Studio Code)**

Download from:
[https://code.visualstudio.com/](https://code.visualstudio.com/)

Why VS Code?
✔ Lightweight
✔ Professional
✔ Used in industry
✔ Good for Python + DevOps

After installing:

* Install Python extension in VS Code

---

## 🔹 (C) PyCharm

PyCharm is another popular Python editor.

Pros:

* Very powerful
* Best for big projects

Cons:

* Heavy
* Can be slow on low RAM laptops

For now, use **VS Code**.

---

# 🔹 **6. Running Your First Python Program – Hello World**

Now the most important part: your first program.

Open VS Code.

Create a new file:
👉 `day1.py`

Inside the file, type:

```python
print("Hello, World!")
```

Now run it:

Option 1 (Inside VS Code):
Right click → Run Python file

Option 2 (Command Prompt):
Go to folder where file is saved and run:

```bash
python day1.py
```

Output:

```
Hello, World!
```

🎉 Congratulations! You just wrote your first Python program.

---

# 🔹 **7. Understanding `.py` Files**

A file with extension:

```
.py
```

is called a **Python file**.

Examples:

* `app.py`
* `script.py`
* `main.py`
* `automation.py`

Inside this file, you write Python code.

Every time you run:

```bash
python filename.py
```

Python reads and executes your code.

---

# ✅ **End of Day 1 – Summary**

Today you learned:
✔ What Python is
✔ Why Python is popular
✔ Where Python is used
✔ How to install Python
✔ Difference between IDLE, VS Code, PyCharm
✔ How to run Hello World
✔ What is a `.py` file

---

# 🔹 **Your Homework for Day 1 (Very Important)**

Do this today:

1️⃣ Install Python
2️⃣ Install VS Code
3️⃣ Create a file `day1.py`
4️⃣ Print:

```python
print("I am starting Python today")
```

5️⃣ Run it and check output.

---

# 🔹 **Next Day (Day 2 Preview)**

Tomorrow we will learn:

* Variables
* Data Types
* Comments
* Input & Output
* Basic Operations

---

If you want, I can:

* make this into a **PDF**
* or a **30-day full structured roadmap**
* or a **daily timetable (10 hours per day plan)**

Tell me how you want to proceed. 😊
========================================================
Day-2
=============================
Below is a **very detailed, step-by-step, beginner-friendly explanation of Day 2**, written in the same style as Day 1 — slow, clear, and with many examples so that you really understand the concepts. 🚀

---

# 🚀 **Day 2 – Variables & Data Types (From Scratch to Pro – 30 Days Plan)**

---

## ### 🔹 WEEK 1: Python Basics & Core Foundations

---

## ✅ **Day 2 – Variables & Data Types (Full Detailed Guide)**

Today we will learn:

1. What are Variables?
2. Variable naming rules
3. Data types:

   * int
   * float
   * string
   * boolean
4. Type checking using `type()`
5. Type casting
6. Multiple assignment

Take your time while reading this. Do not rush. Try the examples in VS Code.

---

# 🔹 **1. What is a Variable? (Very Important Concept)**

### 📌 Simple Definition:

👉 A **variable is a container that stores data in memory.**

Think of a variable like a **box with a name** that holds a value.

### Example in real life:

You have a box labeled:

```
age = 25
```

Here:

* `age` → is the variable (box name)
* `25` → is the value inside the box

In Python:

```python
age = 25
print(age)
```

Output:

```
25
```

---

### 🔹 More examples:

```python
name = "Jasim"
print(name)
```

Output:

```
Jasim
```

```python
salary = 50000.50
print(salary)
```

Output:

```
50000.5
```

👉 So variables help us **store and reuse data**.

---

# 🔹 **2. Variable Naming Rules (Very Important for Interviews & Coding)**

You must follow these rules while naming variables in Python.

## ✅ Rule 1: Variable name must start with a letter or underscore (_)

Valid:

```python
name = "John"
_age = 30
```

Invalid:

```python
1name = "John"   # ❌ Cannot start with a number
```

---

## ✅ Rule 2: Variable name can contain letters, numbers, and underscore

Valid:

```python
name1 = "John"
user_age = 25
total_marks_2023 = 450
```

Invalid:

```python
user-age = 25   # ❌ Cannot use hyphen (-)
user age = 25   # ❌ Cannot have space
```

---

## ✅ Rule 3: Variable names are case-sensitive

This means:

```python
age = 25
Age = 30
AGE = 35
```

These are **three different variables** in Python.

---

## ✅ Rule 4: Cannot use Python keywords as variable names

These are reserved words in Python:

```
if, else, while, for, class, def, print, return, True, False, None, etc.
```

Invalid:

```python
print = 100   # ❌ Not allowed
```

---

## ✅ Good Naming Practice (Very Important)

Use meaningful names:

Bad:

```python
a = 25
b = "Jasim"
```

Good:

```python
age = 25
name = "Jasim"
```

---

# 🔹 **3. Python Data Types**

Now let’s learn the main data types in Python.

---

## 🔹 (A) Integer (`int`)

Whole numbers (no decimal point).

Examples:

```python
a = 10
b = -5
c = 0

print(a, b, c)
```

Output:

```
10 -5 0
```

Check type:

```python
print(type(a))
```

Output:

```
<class 'int'>
```

---

## 🔹 (B) Float (`float`)

Numbers with decimal point.

Examples:

```python
x = 10.5
y = -3.14
z = 0.0

print(x, y, z)
```

Check type:

```python
print(type(x))
```

Output:

```
<class 'float'>
```

---

## 🔹 (C) String (`str`)

A string is **text enclosed in quotes**.

You can use:

* Single quotes `' '`
* Double quotes `" "`

Examples:

```python
name = "Jasim"
city = 'Hyderabad'

print(name)
print(city)
```

You can also store numbers as string:

```python
num = "123"
print(type(num))
```

Output:

```
<class 'str'>
```

Even though it looks like a number, `"123"` is still a string.

---

## 🔹 (D) Boolean (`bool`)

Boolean has only two values:

```
True
False
```

Examples:

```python
is_active = True
is_admin = False

print(type(is_active))
```

Output:

```
<class 'bool'>
```

Booleans are used a lot in conditions (we will see later).

---

# 🔹 **4. Type Checking using `type()`**

You can check the type of any variable using:

```python
type(variable_name)
```

Examples:

```python
a = 10
b = 10.5
c = "Hello"
d = True

print(type(a))
print(type(b))
print(type(c))
print(type(d))
```

Output:

```
<class 'int'>
<class 'float'>
<class 'str'>
<class 'bool'>
```

---

# 🔹 **5. Type Casting (Very Important)**

Type casting means **converting one data type to another**.

---

## 🔹 Convert String to Integer

```python
x = "100"
y = int(x)

print(y)
print(type(y))
```

Output:

```
100
<class 'int'>
```

---

## 🔹 Convert Integer to String

```python
a = 50
b = str(a)

print(b)
print(type(b))
```

Output:

```
50
<class 'str'>
```

---

## 🔹 Convert Float to Integer

```python
x = 10.9
y = int(x)

print(y)
```

Output:

```
10
```

👉 Note: It removes the decimal part.

---

## 🔹 Convert Integer to Float

```python
a = 20
b = float(a)

print(b)
```

Output:

```
20.0
```

---

# 🔹 **6. Multiple Assignment**

Python allows assigning values to multiple variables in one line.

### Example 1:

```python
a, b, c = 10, 20, 30

print(a)
print(b)
print(c)
```

Output:

```
10
20
30
```

---

### Example 2: Same value to multiple variables

```python
x = y = z = 100

print(x, y, z)
```

Output:

```
100 100 100
```

---

# ✅ **End of Day 2 – Summary**

Today you learned:

✔ What are variables
✔ Variable naming rules
✔ Data types: int, float, string, boolean
✔ How to check type using `type()`
✔ How to convert data types (type casting)
✔ Multiple assignment

---

# 🔹 **Your Homework for Day 2 (Very Important)**

Create a file `day2.py` and write this code:

```python
name = "Jasim"
age = 25
height = 5.9
is_student = True

print(name)
print(type(name))

print(age)
print(type(age))

print(height)
print(type(height))

print(is_student)
print(type(is_student))

# Type casting examples
age_str = str(age)
print(age_str, type(age_str))

height_int = int(height)
print(height_int, type(height_int))

# Multiple assignment
a, b, c = 1, 2, 3
print(a, b, c)
```

Run it and check the output.

---

# 🔹 **Next Day (Day 3 Preview)**

Tomorrow we will learn:

* Comments in Python
* Input from user (`input()`)
* Basic arithmetic operators
* Simple calculator program

---

If you want, I can:

* continue Day 3 in the same detailed format
* convert this into a **PDF**
* or make a **10-hour study breakdown for each day**

Tell me how you want to proceed. 😊
=========================================================
**Day 3 – Operators** (10-hour deep dive plan)

Today is a very important foundational day.  
Operators are the "verbs" of programming — they tell Python what action to perform on data (numbers, strings, booleans, lists, etc.).

You will spend **~10 hours** today:
- 2–2.5 hours → understanding + typing every example  
- 3–4 hours → writing 50–80 small experiments yourself (change numbers, types, combine operators)  
- 2 hours → predicting results before running (very important habit)  
- 1–1.5 hours → solving 20–30 small problems combining operators  
- Rest of time → reading explanations again + making your own cheat-sheet

Let's go category by category — slowly, clearly, with many examples.

### 1. Arithmetic Operators

These are used for mathematical calculations.

| Operator | Name                  | Example             | Result    | Notes / Behavior |
|--------|-----------------------|---------------------|-----------|------------------|
| +      | Addition              | 7 + 4               | 11        | Also works on strings (concatenation) |
| -      | Subtraction           | 15 - 6              | 9         | — |
| *      | Multiplication        | 8 * 3               | 24        | Also string repetition: "hi" * 3 → "hihihi" |
| /      | True Division (float) | 10 / 4              | 2.5       | Always returns float in Python 3 |
| //     | Floor Division        | 10 // 4             | 2         | Integer part (towards -∞) |
| %      | Modulo (remainder)    | 10 % 4              | 2         | Very useful in loops, divisibility checks |
| **     | Exponentiation        | 2 ** 5              | 32        | Right-associative: 2 ** 3 ** 2 = 2^(3²) = 512 |

**Very important examples to type yourself (change values):**

```python
print(10 / 3)     # 3.3333333333333335
print(10 // 3)    # 3
print(10 % 3)     # 1

print(-10 // 3)   # -4   ← floor means towards -∞, not towards zero!
print(-10 % 3)    # 2    ← sign of result follows divisor

print(5 ** 3)     # 125
print(2 ** 10)    # 1024

print("python" * 4)     # pythonpythonpythonpython
print("-" * 30)         # ------------------------------
```

**Mini-exercise (do all):**
1. Calculate (without calculator):  17 // 5 , 17 % 5
2. What is 100 // 7 ?  100 % 7 ?
3. Print a line of 50 stars using *
4. What happens with 0 ** 0 ?  (try it — Python says 1)

### 2. Comparison Operators

Return **True** or **False** (boolean values).  
Used heavily in if conditions, while loops, sorting, etc.

| Operator | Meaning                  | Example            | Result |
|--------|--------------------------|--------------------|--------|
| ==     | Equal to                 | 5 == 5             | True   |
| !=     | Not equal to             | 5 != 7             | True   |
| >      | Greater than             | 10 > 4             | True   |
| <      | Less than                | 3 < 3              | False  |
| >=     | Greater than or equal    | 8 >= 8             | True   |
| <=     | Less than or equal       | 2 <= 9             | True   |

**Chaining comparisons (very powerful & Python-specific):**

```python
print(1 < 5 < 10)          # True  →  1<5 and 5<10
print(1 < 5 > 10)          # False
print(10 > 7 == True)      # False  (7 == True is False)
print(5 == 5 == 5 == 5)    # True
```

**Important warnings – type matters!**

```python
print(5 == "5")          # False
print(5 != "5")          # True
print("apple" < "banana")   # True   (lexicographical / dictionary order)
print("Z" < "a")            # True   (uppercase before lowercase in ASCII)
print(10 == 10.0)           # True   (int vs float comparison is smart)
```

**Practice (predict first, then run):**
- "cat" < "dog"
- "Cat" < "dog"
- "100" < "20"     # string comparison!
- 99 <= 100 <= 101

### 3. Logical Operators

Used to combine boolean expressions.

| Operator | Meaning     | Example                        | Result |
|--------|-------------|--------------------------------|--------|
| and    | Both true   | (5 > 3) and (2 < 4)            | True   |
| or     | At least one| (5 < 1) or (10 > 2)            | True   |
| not    | Invert      | not (5 > 10)                   | True   |

**Truth values in Python (very important – everything has truth value):**

- False: False, 0, 0.0, "", [], {}, None, range(0), etc.
- True: everything else

```python
print(bool(0))        # False
print(bool(42))       # True
print(bool(""))       # False
print(bool("hi"))     # True
print(bool([]))       # False
print(bool([1,2]))    # True
```

**Short-circuit evaluation (saves time & prevents errors):**

```python
print(5 > 10 and 1/0)       # False (never evaluates 1/0 → no error!)
print(5 < 10 or 1/0)        # True  (never evaluates 1/0)

name = ""
print(name and name.upper())   # "" (short-circuits, safe)
```

### 4. Assignment Operators

Used to assign **and** update variables in one step.

| Operator | Example     | Equivalent to     |
|--------|-------------|-------------------|
| =      | x = 10      | x = 10            |
| +=     | x += 5      | x = x + 5         |
| -=     | x -= 3      | x = x - 3         |
| *=     | x *= 2      | x = x * 2         |
| /=     | x /= 4      | x = x / 4         |
| //=    | x //= 2     | x = x // 2        |
| %=     | x %= 7      | x = x % 7         |
| **=    | x **= 3     | x = x ** 3        |

**Also work with strings:**

```python
s = "hello"
s += " world"     # "hello world"
s *= 2            # "hello worldhello world"
```

### 5. Membership Operators

Check if something is inside a container (string, list, tuple, set, dict, etc.)

| Operator | Meaning                  | Example                     |
|--------|--------------------------|-----------------------------|
| in     | is member                | "p" in "python" → True      |
| not in | is not member            | 100 not in [1,2,3] → True   |

```python
print("to" in "python is too funny")     # True
print("java" not in "I love python")      # True

nums = [10, 20, 30, 40]
print(25 in nums)                         # False
print(20 in nums)                         # True
```

### 6. Identity Operators

Check if two variables refer to **the exact same object** in memory (not just same value).

| Operator | Meaning                  | Example                     |
|--------|--------------------------|-----------------------------|
| is     | same object              | a is b                      |
| is not | not same object          | a is not b                  |

**Very common mistake area – value vs identity**

```python
a = 256
b = 256
print(a == b)      # True
print(a is b)      # True  (small integers are cached)

x = 257
y = 257
print(x == y)      # True
print(x is y)      # Usually False (big integers not always cached)

p = [1,2,3]
q = [1,2,3]
print(p == q)      # True  (same content)
print(p is q)      # False (different objects)

r = p
print(p is r)      # True  (same object)
```

**Rule of thumb (for beginners):**
- Use `==` almost always when comparing **values**
- Use `is` mainly to check against `None`, `True`, `False`, or when you really care about identity

```python
user_input = None
if user_input is None:
    print("No input given")
```

### 7. Operator Precedence (Order of Operations)

Python does **not** evaluate left-to-right blindly — it follows strict rules.

**From highest to lowest precedence** (top = done first):

| Precedence | Operator                          | Description / Associativity       |
|------------|-----------------------------------|------------------------------------|
| 1          | **                                | Exponent (right → left)            |
| 2          | +x  -x  ~x                        | Unary plus, minus, bitwise NOT     |
| 3          | *  /  //  %                       | Left → right                       |
| 4          | +  -                              | Addition & subtraction             |
| 5          | in  not in  is  is not  <  <=  >  >=  !=  == | Comparisons       | Left → right (chaining) |
| 6          | not x                             | Logical NOT                        |
| 7          | and                               | Logical AND                        |
| 8          | or                                | Logical OR                         |
| 9          | =  +=  -=  *=  ...                | Assignment                         |

**Most dangerous examples (predict before run!):**

```python
print(2 + 3 * 4)          # 14   (not 20)
print(5 + 3 ** 2)         # 14
print(10 / 2 * 5)         # 25.0   (left to right)
print(2 ** 3 ** 2)        # 512    (right to left: 2^(3^2))

print(5 > 3 == True)               # False   (5>3 is True, True==True is True? Wait no — chaining!)
# Actually: 5 > 3 and 3 == True → True and False → False

print(not 5 > 3 and 10 > 2)        # False  (not has higher precedence)
print(not (5 > 3 and 10 > 2))      # False
print(not 5 > 3 or 1 > 10)         # True
```

**Strong advice for 30-day challenge:**
- When in doubt → use **parentheses ()** — they have highest precedence and make code clearer
- Bad:  a + b * c > d and e
- Good:  (a + b * c) > d and e

**Day 3 Homework / Practice (spend 2–3 hours):**

1. Create 20 expressions mixing arithmetic + comparison + logical
2. Predict result → run → write why it happened
3. Write a small program: ask user for two numbers → show +, -, *, /, //, %, **, comparisons
4. Experiment: what happens with `True + 5` ?  `False * 10` ?  `"hi" + True` ?
5. Make 10 examples using `is` vs `==` with lists, None, small/big integers
6. Solve: print numbers 1–50 that are divisible by 3 or 5 (use % and logical or)

Tomorrow (Day 4) we usually go to strings + basic input/output + f-strings — operators will be used heavily there.

Keep your notebook / cheat-sheet updated with the tables above.  
All the best — Day 3 is tough but very powerful once understood!  
Keep typing, predicting, breaking, fixing — that's how you become pro. 🚀
=====================================
**Day 4 – Strings in Depth**  
(10-hour focused session – aim for depth + muscle memory)

Strings are one of the most frequently used types in Python.  
Today we go **much deeper** than most 1-week courses do — because good string handling saves hundreds of hours later.

**Recommended 10-hour split**  
- 1.5–2 h   → theory + typing all small examples  
- 3–4 h     → heavy experimentation (change values, break things, combine methods)  
- 2–2.5 h   → writing small real-world mini-programs  
- 1.5–2 h   → solving 20–30 targeted practice problems  
- Rest       → review, make your personal string cheat-sheet, document surprises

Let's go topic by topic — very detailed.

### 1. String Creation

```python
# Most common ways
s1 = "Hello"               # double quotes
s2 = 'World'               # single quotes
s3 = """Multi-line
string with
many lines"""              # triple double-quotes
s4 = '''Also multi-line
very convenient'''         # triple single-quotes

# Empty string
empty = ""
also_empty = ''

# From other types
from_int = str(2025)       # '2025'
from_list = str([1,2,3])   # '[1, 2, 3]'
from_bool = str(True)      # 'True'
```

**Quick experiments to type right now:**

```python
print(str(3.14159))          # '3.14159'
print(str(10**100))          # very long number as string
print(type(""), type(''))    # both <class 'str'>
```

### 2. Indexing & Slicing

Strings are **sequences** → zero-based indexing + powerful slicing.

```python
s = "Pythonista"

# Indexing               0  1  2  3  4  5  6  7  8  9
print(s[0])         # 'P'
print(s[4])         # 'o'
print(s[-1])        # 'a'  (last character)
print(s[-3])        # 'i'

# Slicing [start:end:step]
print(s[2:7])       # 'thoni'     end is exclusive
print(s[0:10:2])    # 'Ptoit'     every 2nd character
print(s[::2])       # 'Ptoit'     same as above
print(s[::-1])      # 'atsinoh tyP'   reverse string (very common idiom)
print(s[5:])        # 'nista'     from index 5 to end
print(s[:4])        # 'Pyth'      from start to index 4 (exclusive)
print(s[-4:])       # 'ista'
```

**Important slicing traps (predict before run):**

```python
print(s[10])          # IndexError: string index out of range
print(s[3:1])         # ''   (empty – start > end)
print(s[::0])         # ValueError: slice step cannot be zero
print(s[1:1])         # ''   (empty)
```

**Mini-challenge (do all):**
- Get last 3 characters without using negative index
- Get every 3rd character starting from index 1
- Reverse only first 6 characters: "Python" → "nohtyP"

### 3. String Methods (most frequently used)

Strings have ~45 methods. These 18–20 cover ~95% of real-world usage.

| Method                  | Purpose                                      | Example                              | Result                  |
|-------------------------|----------------------------------------------|--------------------------------------|--------------------------|
| `.upper()`              | All uppercase                                | "python".upper()                     | "PYTHON"                |
| `.lower()`              | All lowercase                                | "PyThOn".lower()                     | "python"                |
| `.title()`              | Title case                                   | "hello world".title()                | "Hello World"           |
| `.capitalize()`         | First letter capital, rest lower             | "python is fun".capitalize()         | "Python is fun"         |
| `.strip()`              | Remove whitespace from both ends             | "  hi  ".strip()                     | "hi"                    |
| `.lstrip()` / `.rstrip()` | Left / right only                          | "   left ".lstrip()                  | "left "                 |
| `.replace(old, new)`    | Replace all occurrences                      | "cat cat dog".replace("cat", "cow")  | "cow cow dog"           |
| `.split()`              | Split on whitespace → list                   | "a b c".split()                      | ['a', 'b', 'c']         |
| `.split(sep)`           | Split on specific separator                  | "one,two,three".split(",")           | ['one','two','three']   |
| `.join(iterable)`       | Join elements with string as separator       | "-".join(["a","b","c"])              | "a-b-c"                 |
| `.startswith(prefix)`   | Check prefix                                 | "python.exe".startswith("py")        | True                    |
| `.endswith(suffix)`     | Check suffix                                 | "report.pdf".endswith(".pdf")        | True                    |
| `.find(sub)`            | First index of substring (-1 if not found)   | "banana".find("na")                  | 2                       |
| `.index(sub)`           | Like find but raises ValueError if missing   | "banana".index("z")                  | ValueError              |
| `.count(sub)`           | Count occurrences                            | "banana".count("a")                  | 3                       |
| `.isalpha()`            | All alphabetic characters?                   | "python".isalpha()                   | True                    |
| `.isdigit()`            | All digits?                                  | "2025".isdigit()                     | True                    |
| `.isalnum()`            | Letters + digits?                            | "py3".isalnum()                      | True                    |
| `.isspace()`            | Only whitespace?                             | "   ".isspace()                      | True                    |

**Danger zone – common mistakes:**

```python
s = "hello"
print(s.upper)       # <built-in method ...>   ← forgot ()
print(s.upper())     # correct

print("  hello  ".strip("h"))   # "  ello  "   ← strip removes characters, not string!
```

### 4. f-strings (Python 3.6+) – modern & recommended way

```python
name = "Jaswanth"
age = 22
height = 175.5
is_student = True

# Classic f-string
print(f"My name is {name}, I am {age} years old.")
print(f"In 5 years I will be {age + 5}.")
print(f"Height: {height:.1f} cm")          # 175.5 cm
print(f"Student: {is_student}")            # Student: True

# Expressions inside {}
print(f"2 + 2 = {2 + 2}")
print(f"Name length: {len(name)} letters")

# Padding & alignment (very useful for tables)
print(f"{name:>20}")     # right align
print(f"{name:^20}")     # center
print(f"{age:03d}")      # 022  (zero padded 3 digits)
print(f"{height:8.2f}")  #  175.50
```

**Also still good to know (older styles):**

```python
# .format() method
print("Hello {}, you are {} years old.".format(name, age))

# % operator (very old style – avoid in new code)
print("Score: %d / %d" % (95, 100))
```

### 5. Escape Characters

```python
print("He said \"Hello\"")      # He said "Hello"
print('It\'s raining')          # It's raining
print("Line1\nLine2")           # new line
print("Tab\tTabbed")            # Tab     Tabbed
print("Backslash \\")           # Backslash \
print(r"Raw string \n \t \\")   # Raw string \n \t \\   ← ignores escapes
```

**Triple quotes + escapes**

```python
print("""Line 1
Line 2\tTabbed
Line 3""")
```

### 6. String Immutability (very important concept)

```python
s = "hello"
# s[0] = "H"           # TypeError: 'str' object does not support item assignment

# Correct ways
s = "H" + s[1:]         # create new string
s = s.replace("h", "H", 1)   # also creates new string
s = s.upper()           # new string

print(id("hello"))      # some memory address
t = "hello"
print(id(t))            # usually same (string interning)

u = "hello" + "world"
print(id(u))            # different object
```

**Rule:**  
Every string method that seems to "change" the string actually **returns a new string**.  
The original is unchanged.

### 7. Practice Problems (spend 2–3 hours – solve at least 20)

**Level 1 (warm-up)**

1. Reverse a string without using [::-1]
2. Check if string is palindrome (ignore case & spaces)
3. Count vowels in a sentence
4. Remove all digits from a string
5. Replace "python" with "PYTHON" only first 2 occurrences

**Level 2 (realistic)**

6. Split full name → first name, last name
7. Format phone number: "9876543210" → "(987) 654-3210"
8. Check if string is valid variable name (starts with letter or _, then letter/digit/_)
9. Capitalize first letter of every word but keep "and", "or", "the" lowercase (like title but smarter)
10. Create a simple password strength checker (length ≥8, has digit, has uppercase, has special char)

**Level 3 (combine with day 3 operators)**

11. Print all substrings of length 3 that contain "on"
12. Find positions of all "a" characters
13. Create string with numbers 1 to 20 separated by " | "
14. Check if two strings are anagrams (ignore case & spaces)
15. Remove duplicate characters keeping first occurrence order

**Bonus harder ones (if time left)**

- Parse "name=jasim&age=22&city=tanuku" into dictionary
- Convert snake_case to camelCase
- Simple text justification (add spaces so each line has same length)

**Cheat-sheet summary you should write by hand tonight:**

- Indexing: s[0], s[-1], s[start:end:step]
- Reverse: s[::-1]
- f-string syntax + formatting codes :.2f  :03d  :>20  :^15
- Top 10 methods: upper, lower, strip, replace, split, join, startswith, endswith, find/count, isalpha/isdigit
- Immutability → always new object
- Escapes: \n \t \" \' \\

Tomorrow (Day 5) we usually go → Lists + Tuples + basic mutability vs immutability comparison.

Keep a separate notebook section only for strings — you'll refer to it for months.

Happy coding today — strings are everywhere!  
Type a lot, break a lot, fix a lot. See you tomorrow. 🚀
===================================
**Day 5 – Lists**  
(10-hour deep immersion – lists are **extremely** important – used everywhere in real Python code)

Lists are the **workhorse** data structure in Python.  
Today we treat lists very seriously — far more depth than most beginner courses give in a whole month.

**Today’s 10-hour suggested rhythm**  
- 2 h     → theory + typing every single example below  
- 4–5 h   → experiments: change values, break things, combine methods, mix with strings/operators from Day 3–4  
- 2 h     → write 15–25 small realistic mini-programs  
- 1–1.5 h → solve 25–35 targeted practice problems  
- Rest     → review surprises, update your cheat-sheet, write your own “List Gotchas” list

Let’s go topic by topic — detailed and lengthy.

### 1. Creating Lists

```python
# Different ways to create lists

empty = []                      # most common
also_empty = list()

numbers = [10, 20, 30, 40]
mixed = [1, "python", 3.14, True, None, [5,6]]   # heterogeneous – very common

from_string = list("hello")              # ['h','e','l','l','o']
from_range = list(range(10))             # [0,1,2,...,9]
from_split = "apple,banana,cherry".split(",")   # ['apple','banana','cherry']

# Repeated elements (very useful)
zeros = [0] * 10          # [0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
stars = ["*"] * 15
same_ref_trap = [[0]*3] * 4     # DANGEROUS – see mutability section later
```

**Quick experiments to type now:**

```python
print(list())               # []
print([[]])                 # [ [] ]  ← list containing one empty list
print([1,2] == [2,1])       # False
print([1,2] == [1,2.0])     # True   (values compared)
```

### 2. Indexing & Slicing (same rules as strings – but lists are mutable)

```python
fruits = ["apple", "banana", "cherry", "date", "elderberry"]

# Positive & negative indexing
print(fruits[0])       # 'apple'
print(fruits[-1])      # 'elderberry'
print(fruits[2])       # 'cherry'

# Slicing [start:end:step]
print(fruits[1:4])     # ['banana', 'cherry', 'date']
print(fruits[:3])      # ['apple', 'banana', 'cherry']
print(fruits[::2])     # ['apple', 'cherry', 'elderberry']
print(fruits[::-1])    # ['elderberry', 'date', 'cherry', 'banana', 'apple']

# Important: slicing creates **shallow copy**
a = [1,2,3]
b = a[:]
print(b == a)          # True
print(b is a)          # False  ← different objects
```

**IndexError & empty slices**

```python
# fruits[10]          → IndexError
print(fruits[3:1])     # []   (empty slice when start > end)
print(fruits[::0])     # ValueError: slice step cannot be zero
```

### 3. List Methods (the most frequently used ones)

| Method              | Description                                      | Example                                    | Result / Effect                           | In-place? |
|---------------------|--------------------------------------------------|--------------------------------------------|-------------------------------------------|-----------|
| `.append(x)`        | Add one item at the end                          | `lst.append(99)`                           | modifies lst                              | Yes       |
| `.extend(iterable)` | Add all items from iterable                      | `lst.extend([7,8])`                        | modifies lst                              | Yes       |
| `.insert(i, x)`     | Insert x at position i                           | `lst.insert(1, "new")`                     | modifies lst                              | Yes       |
| `.remove(x)`        | Remove **first** occurrence of x                 | `lst.remove("banana")`                     | modifies lst, ValueError if not found     | Yes       |
| `.pop(i)`           | Remove & return item at i (default = -1)         | `last = lst.pop()`                         | modifies lst, returns removed item        | Yes       |
| `.clear()`          | Remove all elements                              | `lst.clear()`                              | lst becomes []                            | Yes       |
| `.index(x)`         | First index of x                                 | `lst.index("cherry")`                      | int, ValueError if missing                | No        |
| `.count(x)`         | Number of occurrences                            | `lst.count(7)`                             | int                                       | No        |
| `.sort()`           | Sort in place (default ascending)                | `lst.sort()`                               | modifies lst                              | Yes       |
| `.sort(reverse=True)`| Sort descending                                 | `lst.sort(reverse=True)`                   | modifies lst                              | Yes       |
| `.reverse()`        | Reverse order in place                           | `lst.reverse()`                            | modifies lst                              | Yes       |
| `sorted(lst)`       | Return new sorted list                           | `new = sorted(lst)`                        | new list, original unchanged              | No        |
| `reversed(lst)`     | Return reverse iterator                          | `for x in reversed(lst): ...`              | iterator                                  | No        |
| `len(lst)`          | Number of elements                               | `len(lst)`                                 | int                                       | —         |

**Common dangerous patterns (type & observe):**

```python
a = [10, 20, 30]
a.append([40, 50])          # [10,20,30,[40,50]]   ← nested list
a.extend([40, 50])          # [10,20,30,40,50]     ← flat

names = ["raj", "ani", "sam"]
names.sort()                # ['ani', 'raj', 'sam']
print(names)

nums = [5, 22, 1, 100, 8]
sorted_nums = sorted(nums)  # new list [1,5,8,22,100]
print(nums)                 # original unchanged
```

### 4. Nested Lists (very common in real programs)

```python
# 2D structure (matrix-like)
matrix = [
    [1, 0, 0],
    [0, 1, 0],
    [0, 0, 1]
]

print(matrix[1][2])         # 0
print(matrix[0])            # [1, 0, 0]

# List of student records
students = [
    ["Jaswanth", 22, "Tanuku", 85.5],
    ["Sai", 21, "Eluru", 92.0],
    ["Ravi", 23, "Bhimavaram", 78.5]
]

for student in students:
    print(f"{student[0]:<10} {student[3]:>5}")
```

**Danger – shared references when creating nested lists**

```python
# WRONG way – all rows point to SAME inner list
bad = [[0]*3] * 4
bad[0][0] = 99
print(bad)   # [[99, 0, 0], [99, 0, 0], [99, 0, 0], [99, 0, 0]]  ← all changed!

# Correct ways
good1 = [[0]*3 for _ in range(4)]           # list comprehension
good2 = []
for _ in range(4):
    good2.append([0]*3)                     # new list each time

good1[0][0] = 99
print(good1)   # only first row changed
```

### 5. List Operations (operators you already know + some new)

```python
a = [1, 2, 3]
b = [4, 5]

print(a + b)          # [1,2,3,4,5]         concatenation
print(a * 3)          # [1,2,3,1,2,3,1,2,3] repetition

print(2 in a)         # True     membership
print([2,3] in a)     # False    (looks for exact element, not sublist)

# Comparison (lexicographical – like dictionary order)
print([1,2,3] < [1,2,4])      # True
print([1,10] < [1,2])         # False   (10 > 2)
print([1,2] == [1,2.0])       # True
```

### 6. List Comprehension (intro – very powerful)

Basic syntax:  
`[expression for item in iterable if condition]`

```python
# Examples – type all of them

squares     = [x**2 for x in range(10)]               # [0,1,4,9,16,...,81]
evens       = [x for x in range(20) if x % 2 == 0]    # [0,2,4,...,18]
upper       = [s.upper() for s in ["hi","python","ok"]]
positive    = [x for x in [-5,0,3,-2,7] if x > 0]     # [3,7]

# Nested comprehension (matrix transpose example)
matrix = [[1,2,3],[4,5,6],[7,8,9]]
transpose = [[row[i] for row in matrix] for i in range(3)]
print(transpose)   # [[1,4,7], [2,5,8], [3,6,9]]

# With if-else (conditional expression)
labels = ["even" if x%2==0 else "odd" for x in range(10)]
```

### 7. Real-world Examples (mini programs to type & modify)

**Example 1 – Shopping cart total**

```python
cart = [
    {"item": "rice",   "qty": 2, "price": 65.5},
    {"item": "dal",    "qty": 1, "price": 120},
    {"item": "oil",    "qty": 1, "price": 180}
]

total = sum(item["qty"] * item["price"] for item in cart)
print(f"Total: ₹{total:.2f}")
```

**Example 2 – Filter & transform names**

```python
names = ["ramu", "SITA", "krishna", "A", "venkata ramana", ""]
clean_names = [
    name.strip().title()
    for name in names
    if name.strip() and len(name.strip()) > 1
]
print(clean_names)
```

**Example 3 – Find duplicates**

```python
values = [5, 2, 8, 5, 9, 2, 7, 5]
seen = set()
duplicates = [x for x in values if x in seen or seen.add(x)]
print("Duplicates:", set(duplicates))  # {5, 2}
```

### Day 5 Practice / Challenges (spend 2–3+ hours – aim 25+ solved)

**Level 1**

1. Create list of first 20 even numbers using list comprehension
2. Reverse list without using `.reverse()` or slicing
3. Remove all occurrences of 7 from list
4. Find second largest number (without sorting whole list if possible)
5. Merge two lists without duplicates

**Level 2**

6. Flatten nested list: `[[1,2],[3,[4,5]],[6]]` → `[1,2,3,4,5,6]`
7. Rotate list left by k positions
8. Create multiplication table 1–10 as 2D list
9. Group words by length: input list → dict like `{3:["cat","dog"], 4:["lion"], ...}`
10. Remove empty strings and None from list

**Level 3**

11. Implement your own `.index()` that returns all positions
12. Create list of prime numbers up to 100 (simple way)
13. Sort list of strings by length (shortest to longest)
14. Find all pairs that sum to target (e.g. [2,7,11,15], target=9 → [[2,7]])
15. Implement simple to-do list: add, remove, show, clear

**Harder / bonus**

- Transpose any rectangular matrix using comprehension
- Find longest word in sentence (split → list → max with key=len)
- Simulate dice roll statistics: roll 10000 times → count frequency of sums

**Your Day 5 Cheat-sheet checklist**

- `append` vs `extend` vs `+` vs `insert`
- `pop()` vs `remove()` vs `del lst[i]`
- `.sort()` vs `sorted()`
- List comprehension basic + with if + nested
- Nested list trap: `[[0]*n]*m` is dangerous
- Slicing makes shallow copy
- `in` checks for exact element (not sublist)

Tomorrow (Day 6) we usually move to **Tuples + Sets + Basic Mutability** comparison — very important conceptual jump.

Keep typing, keep breaking lists, keep fixing them.  
Lists are used in almost every non-trivial Python program — master them now!

Happy Day 5 – see you tomorrow! 🚀
============================================
**Day 6 – Tuples & Sets**  
(10-hour session – conceptual clarity + many small experiments)

Today we look at two very different but extremely important collection types:  
**Tuples** → immutable sequences  
**Sets** → unordered, unique, hash-based collections

These two types, together with lists (Day 5) and dictionaries (Day 7), form the core of Python’s built-in data structures.

**Suggested 10-hour breakdown**  
- 2–2.5 h   theory + typing & breaking all examples  
- 3.5–4.5 h heavy experimentation (especially mutability traps, set operations, hashability)  
- 2 h       writing small realistic pieces of code  
- 1.5 h     solving targeted comparison & conversion problems  
- Rest       cheat-sheet, “gotchas” list, review differences list ↔ tuple ↔ set

### 1. Tuples

#### 1.1 Creation

```python
# Most common styles
t1 = (1, 2, 3)              # preferred
t2 = 10, 20, 30             # tuple packing (comma creates tuple)
t3 = (42,)                  # single-element tuple – comma is mandatory!
t4 = ()                     # empty tuple
t5 = tuple()                # same as above
t6 = tuple("python")        # ('p','y','t','h','o','n')
t7 = tuple([1,2,3])         # (1,2,3)
t8 = 5,                     # (5,)   ← trailing comma still creates tuple
```

**Important single-element trap – type these:**

```python
a = (5)          # int !!!!
b = (5,)         # tuple
c = 5,           # tuple

print(type(a), type(b), type(c))   # <class 'int'> <class 'tuple'> <class 'tuple'>
```

#### 1.2 Indexing & Slicing

Exactly same rules as strings and lists.

```python
coords = (28.5, 81.7, "Tanuku")

print(coords[0])      # 28.5
print(coords[-1])     # 'Tanuku'
print(coords[1:])     # (81.7, 'Tanuku')
print(coords[::-1])   # ('Tanuku', 81.7, 28.5)
```

But: **cannot assign / cannot delete / cannot append**

```python
# coords[0] = 29          → TypeError: 'tuple' object does not support item assignment
# del coords[1]           → TypeError
# coords.append(99)       → AttributeError: 'tuple' has no attribute 'append'
```

#### 1.3 Immutability – what it really means

- The **tuple object itself** cannot be changed (no item assignment, no append/pop/insert/remove/clear/sort/reverse)
- But if it contains **mutable objects**, those inner objects **can** still be mutated!

```python
# Classic gotcha
t = (1, 2, [3, 4], 5)
# t[2] = [9,9]           → TypeError

t[2].append(99)          # allowed!
print(t)                 # (1, 2, [3, 4, 99], 5)

t[2][0] = 777
print(t)                 # (1, 2, [777, 4, 99], 5)
```

**Rule of thumb (very important for interviews & real code):**

> A tuple protects its **structure** (length + positions),  
> but **does not protect** the mutability of the objects it points to.

#### 1.4 Very common real uses of tuples

- Returning multiple values from function
- Unpacking / multiple assignment
- Dictionary keys (because immutable & hashable)
- As elements in sets (because hashable)
- Fixed records / data rows (lighter than list)
- Namedtuple alternative when you want very simple struct

```python
def get_person():
    return "Jaswanth", 22, "Tanuku", 85.5

name, age, city, score = get_person()          # tuple unpacking

point = (3, 7)
x, y = point                                   # common pattern

locations = {(10,20), (30,40), (10,20)}       # set automatically removes duplicate
print(len(locations))                          # 2
```

### 2. Sets

#### 2.1 Creating sets

```python
s1 = {1, 2, 3, 2, 1}          # {1,2,3} – duplicates removed automatically
s2 = set()                    # empty set   ← important!
s3 = set([1,2,2,3,3])         # {1,2,3}
s4 = set("aabbcc")            # {'a','b','c'}
s5 = {x**2 for x in range(10) if x % 2 == 0}   # set comprehension
```

**Danger – do NOT do this:**

```python
wrong_empty = {}          # this is EMPTY DICTIONARY, not set!
print(type(wrong_empty))  # <class 'dict'>
```

#### 2.2 Most important set methods & operations

| Operation / Method       | Syntax                          | Result type | In-place? | Example                              |
|---------------------------|----------------------------------|-------------|-----------|--------------------------------------|
| union                    | s1 \| s2    or   s1.union(s2)    | new set     | No        | {1,2} \| {2,3} → {1,2,3}            |
| intersection             | s1 & s2    or   s1.intersection(s2) | new set  | No        | {1,2,3} & {2,3,4} → {2,3}           |
| difference               | s1 - s2    or   s1.difference(s2) | new set   | No        | {1,2,3} - {2,3} → {1}               |
| symmetric difference     | s1 ^ s2    or   s1.symmetric_difference(s2) | new set | No | {1,2,3} ^ {2,3,4} → {1,4}           |
| union update             | s1 \|= s2   or  s1.update(s2)    | —           | Yes       | s1 becomes union                     |
| intersection update      | s1 &= s2                         | —           | Yes       | s1 becomes intersection              |
| difference update        | s1 -= s2                         | —           | Yes       | s1 becomes difference                |
| symmetric diff update    | s1 ^= s2                         | —           | Yes       | s1 becomes symmetric difference      |
| add                      | s.add(x)                         | —           | Yes       | adds one element                     |
| remove / discard         | s.remove(x) / s.discard(x)       | —           | Yes       | remove raises KeyError, discard doesn't |
| pop                      | s.pop()                          | removed elem| Yes       | removes & returns arbitrary element  |
| clear                    | s.clear()                        | —           | Yes       | becomes empty set                    |
| issubset / issuperset    | s1.issubset(s2)                  | bool        | —         | s1 ≤ s2 (subset)                     |
| isdisjoint               | s1.isdisjoint(s2)                | bool        | —         | no common elements                   |

**Quick experiments – very educational:**

```python
a = {1,2,3,4}
b = {3,4,5,6}

print(a | b)          # {1,2,3,4,5,6}
print(a & b)          # {3,4}
print(a - b)          # {1,2}
print(a ^ b)          # {1,2,5,6}

a.update({7,8})
print(a)              # {1,2,3,4,7,8}

a.discard(99)         # no error
# a.remove(99)        # KeyError
```

#### 2.3 Set comprehension

```python
words = ["python", "java", "ruby", "python", "go"]
unique_lengths = {len(w) for w in words}          # {2, 3, 4, 6}
vowels = {c for c in "facetiously" if c in "aeiou"}  # {'a','e','i','o','u'}
```

### 3. When to use list vs tuple vs set – decision table (memorize this!)

| Feature / Need                        | List               | Tuple              | Set                  | Best choice example                              |
|---------------------------------------|--------------------|--------------------|----------------------|--------------------------------------------------|
| Ordered?                              | Yes                | Yes                | No                   | —                                                |
| Indexed / slicing?                    | Yes                | Yes                | No                   | —                                                |
| Duplicates allowed?                   | Yes                | Yes                | No                   | shopping cart → list                             |
| Mutable (can change content)?         | Yes                | No                 | Yes                  | —                                                |
| Can be key in dict / element in set?  | No                 | Yes (if elements hashable) | Yes (if elements hashable) | coordinates as keys → tuple              |
| Fast membership test (`in`)?          | O(n)               | O(n)               | O(1) average         | checking if user_id already processed → set      |
| Need to remove duplicates quickly?    | Manual / slow      | Manual / slow      | Automatic            | unique visitors → set                            |
| Need mathematical set operations?     | No native          | No native          | Yes (union, intersect…) | tags, permissions, followers overlap → set |
| Fixed size data record?               | Possible           | Preferred          | No                   | (name, age, city) → tuple                        |
| Function returns multiple values?     | Possible           | Preferred          | Rarely               | return name, score → tuple                       |
| Memory lighter for small fixed data?  | —                  | Slightly lighter   | —                    | small constant data → tuple                      |

**Quick rule of thumb (30-second version):**

- Need **order + possible duplicates + mutation** → **list**
- Need **immutable sequence / hashable / return multiple values** → **tuple**
- Need **uniqueness + fast lookup + set operations** → **set**

### Day 6 Practice / Challenges (try to solve at least 20–25)

**Level 1**

1. Create tuple with one element containing a list, mutate the inner list
2. Convert list → tuple → set → list (observe what happens to order/duplicates)
3. Check if two tuples are equal (==) vs identical (is)
4. Create set from sentence – unique words (ignore case & punctuation)

**Level 2**

5. Find common elements between two lists using set (fastest way)
6. Find elements in list A but not in list B
7. Remove duplicates from list while preserving order
8. Check if one set is subset of another
9. Create set of all prime factors of numbers 2..50

**Level 3**

10. Use sets to find words that appear in both documents (two long strings)
11. Find symmetric difference – elements in exactly one of two groups
12. Use tuple unpacking in for loop with enumerate + index
13. Create dictionary where keys are tuples (student_id, subject) → marks
14. Implement simple contact list deduplication using set of tuples

**Harder / bonus**

- Find intersection of multiple sets (reduce or loop)
- Use sets to efficiently check for anagram groups in list of words
- Simulate lottery – generate 5 random unique numbers (set + random.sample)

**Your Day 6 Cheat-sheet must-have points**

- `(5)` vs `(5,)`
- Tuple immutability protects structure, not contents
- `set()` vs `{}`
- `discard` vs `remove`
- `update` / `|=` vs `union` / `|`
- `in` operator speed: set ≈ O(1), list/tuple ≈ O(n)
- When to choose: order+mutation → list, hashable+fixed → tuple, unique+fast lookup → set

Tomorrow (Day 7) → **Dictionaries** (the most used data structure after lists)

Keep comparing list/tuple/set in every small program you write today — it will become second nature very quickly.

Happy Day 6!  
Type a lot. Break immutability assumptions. See duplicates disappear magically with sets. 🚀
=======================
**Day 7 – Dictionaries**  
(10-hour deep session – probably the single most important data structure after lists)

Dictionaries are **the** most used non-sequence collection in real Python programs.  
Almost every non-trivial script uses `dict` heavily: configuration, JSON data, counters, lookups, grouping, caching, API responses, database rows, etc.

**Today’s realistic 10-hour plan**  
- 2–2.5 h   theory + typing every example + observing behavior  
- 4–5 h     massive experimentation (especially mutation during iteration, key errors, defaultdict, Counter)  
- 2 h       building realistic mini-applications  
- 1–1.5 h   week-1 revision + mixed practice problems  
- Rest       create your personal “Dictionary Cheat Sheet & Gotchas” document

### 1. Dictionary Basics

```python
# Creation styles
empty = {}
also_empty = dict()

person = {
    "name": "Jaswanth",
    "age": 22,
    "city": "Tanuku",
    "is_student": True,
    "skills": ["Python", "SQL", "Excel"],
    101: "roll number"          # keys can be int, str, tuple, etc.
}

# From other structures
from_pairs = dict([("x", 10), ("y", 20)])
from_zip = dict(zip(["a","b","c"], [1,2,3]))   # {'a':1, 'b':2, 'c':3}
```

**Important rules about keys (memorize):**

- Keys must be **immutable** and **hashable** → str, int, float, tuple (of hashables), frozenset, bool, None, etc.
- **Not allowed**: list, set, dict, or any mutable type

```python
# These will raise TypeError: unhashable type
# d = {[1,2]: "list"}          → no
# d = {{1,2}: "set"}           → no
# d = {{"a":1}: "dict"}        → no

# But this is fine
d = {(1,2): "tuple is ok"}
```

### 2. Accessing & Modifying Key-Value Pairs

```python
student = {"name": "Sai", "marks": 89, "city": "Eluru"}

# Three ways to get value
print(student["name"])              # 'Sai'
print(student.get("marks"))         # 89
print(student.get("phone", "N/A"))  # 'N/A'   ← safe way, default value

# Adding / updating
student["grade"] = "A"
student["marks"] = 92               # overwrite
student.update({"city": "Rajahmundry", "active": True})

# Removing
del student["grade"]
removed = student.pop("marks")      # returns 92
student.pop("xyz", None)            # safe – no error

student.clear()                     # becomes {}
```

**Very common pattern – safe increment**

```python
counts = {}
for char in "banana":
    counts[char] = counts.get(char, 0) + 1
print(counts)   # {'b':1, 'a':3, 'n':2}
```

### 3. Dictionary Methods (frequently used)

| Method                  | Purpose                                          | Example                                   | Returns / Effect                     |
|-------------------------|--------------------------------------------------|-------------------------------------------|--------------------------------------|
| `.get(key, default)`    | Safe access                                      | `d.get("age", 0)`                         | value or default                     |
| `.setdefault(key, val)` | Get or set if missing                            | `d.setdefault("count", 0)`                | value (existing or newly set)        |
| `.update(other)`        | Merge another dict / iterable of pairs           | `d.update({"x":1})`                       | modifies d                           |
| `.keys()`               | View of all keys                                 | `for k in d.keys():`                      | dict_keys view                       |
| `.values()`             | View of all values                               | `sum(d.values())`                         | dict_values view                     |
| `.items()`              | View of (key, value) pairs                       | `for k,v in d.items():`                   | dict_items view                      |
| `.pop(key, default)`    | Remove & return value                            | `age = d.pop("age", None)`                | value or default                     |
| `.popitem()`            | Remove & return last inserted (LIFO) pair        | `k,v = d.popitem()`                       | (key, value) tuple                   |
| `.clear()`              | Remove all items                                 | `d.clear()`                               | d becomes {}                         |
| `len(d)`                | Number of key-value pairs                        | `len(d)`                                  | int                                  |
| `key in d`              | Key existence check                              | `"name" in student`                       | bool (very fast – O(1) avg)          |

### 4. Nested Dictionaries (very common in real data)

```python
# Student database example
school = {
    "class_10a": {
        "students": [
            {"name": "Jaswanth", "roll": 15, "marks": {"math": 92, "sci": 88}},
            {"name": "Sai",      "roll": 22, "marks": {"math": 78, "sci": 95}}
        ],
        "teacher": "Mr. Rao"
    },
    "class_10b": {
        "students": [...],
        "teacher": "Mrs. Lakshmi"
    }
}

# Accessing deeply nested
print(school["class_10a"]["students"][0]["marks"]["math"])  # 92

# Safely with get chaining (common pattern)
math_score = school.get("class_10a", {}).get("students", [{}])[0].get("marks", {}).get("math", 0)
```

### 5. Iterating Dictionaries

```python
scores = {"math": 92, "sci": 88, "eng": 85}

# Most common & recommended
for subject, mark in scores.items():
    print(f"{subject:>6} → {mark}")

# Only keys (default behavior of for)
for sub in scores:                  # same as scores.keys()
    print(sub)

# Only values
total = sum(scores.values())

# Sorted by value descending
sorted_subjects = sorted(scores, key=scores.get, reverse=True)
# ['math', 'sci', 'eng']
```

**Danger – never modify dict while iterating over it**

```python
# BAD – RuntimeError: dictionary changed size during iteration
# for k in d:
#     if some_condition:
#         del d[k]

# Safe patterns
keys_to_delete = [k for k,v in d.items() if v < 60]
for k in keys_to_delete:
    del d[k]

# Or
d = {k:v for k,v in d.items() if v >= 60}
```

### 6. Real-life Data Examples

**Example 1 – Word frequency counter (classic)**

```python
from collections import Counter   # we'll learn this soon – very useful

text = """Python is great. Python is easy. Python is powerful."""
words = text.lower().split()
freq = {}
for w in words:
    freq[w] = freq.get(w, 0) + 1

print(freq)
# or better:
print(Counter(words))
```

**Example 2 – Group by city**

```python
people = [
    {"name": "Jaswanth", "city": "Tanuku"},
    {"name": "Sai",      "city": "Eluru"},
    {"name": "Ravi",     "city": "Tanuku"},
    {"name": "Anu",      "city": "Bhimavaram"}
]

from collections import defaultdict

groups = defaultdict(list)
for p in people:
    groups[p["city"]].append(p["name"])

print(groups)
# defaultdict(<class 'list'>, {'Tanuku': ['Jaswanth', 'Ravi'], ...})
```

**Example 3 – Simple inventory system**

```python
inventory = {
    "rice": {"qty": 150, "price": 65.5},
    "dal":  {"qty": 80,  "price": 120},
    "oil":  {"qty": 45,  "price": 185}
}

def add_stock(item, qty):
    if item in inventory:
        inventory[item]["qty"] += qty
    else:
        inventory[item] = {"qty": qty, "price": 0}  # placeholder

add_stock("rice", 50)
print(inventory["rice"]["qty"])   # 200
```

### 7. Week-1 Revision + Mixed Practice (very important – spend good time here)

**Quick recall checklist – test yourself**

- Day 1–2: variables, types, print/input, if/else/elif, while, for-range
- Day 3: all operators + precedence + chaining + short-circuit
- Day 4: strings → indexing/slicing, f-strings, methods (strip,split,join,replace), immutability
- Day 5: lists → append/extend/insert/pop/remove, sort vs sorted, comprehension, nested lists trap
- Day 6: tuples (immutable + packing/unpacking), sets (unique, fast lookup, | & - ^), list vs tuple vs set
- Day 7: dict → get/setdefault/update/items, nested dict, safe iteration patterns

**Mixed Week-1 Practice Problems (aim 25–35 solved)**

**Easy–Medium**

1. Create dict from two lists (names & marks) using zip + dict
2. Count frequency of each character in your full name
3. Invert a dictionary (values → list of keys)
4. Merge two dictionaries (later keys win on conflict)
5. Find student with highest marks from list of dicts
6. Remove all entries where value < 50
7. Sort dictionary by value descending and print top 3

**Medium–Hard**

8. Group words by first letter (use defaultdict(list))
9. Create phonebook – add, search, delete, list all
10. Flatten nested dictionary (keys become "parent.child")
11. Find common keys between two dictionaries
12. Implement simple shopping cart (dict item→quantity)
13. Convert list of tuples → dict (first element key, rest value list)
14. Find duplicate values in dictionary (values that appear >1 time)

**Combine everything (mini-projects)**

15. Text analyzer: input paragraph → dict of word freq + sentence count + avg word length
16. Student report card generator: dict of subjects → marks → calculate percentage, grade
17. Simple contact manager: list of dicts → search by name/city, add, remove
18. Find anagram groups from list of words (use sorted tuple as key)

**Bonus – stretch goals**

- Use Counter to find most common words in long text
- Simulate JSON-like data processing (nested dict + lists)
- Build small leaderboard: name → score, show top 5 sorted

**Your Day 7 Cheat-sheet must contain at least:**

- `d[key]` vs `d.get(key, default)`
- `.setdefault()` use-case
- `.items()` → for k,v in ...
- Never modify dict during `for k in d` or `for k in d.keys()`
- Keys must be hashable/immutable
- `defaultdict` and `Counter` teaser (from collections)
- Nested access with .get() chaining

Tomorrow (Day 8) we usually start **Control Flow Deep Dive** → for/while else, break/continue, comprehensions advanced, enumerate/zip, etc.

You have completed **Week 1** – foundational types & operators.  
Be proud — most people never reach this depth in 7 days.

Now revise hard today. Tomorrow we build speed & elegance on top of this base.

Keep the momentum!  
Type. Predict. Break. Fix. Repeat. 🚀
===============================
**Day 8 – Conditional Statements**  
(10-hour focused deep dive – conditions are the heart of decision-making in code)

Conditional statements let your program **make decisions** and execute different code blocks depending on whether something is true or false.

Today we go much deeper than most beginner tutorials — including tricky edge cases, readability patterns, common anti-patterns, and realistic decision logic that appears in almost every real program.

**Suggested 10-hour structure**  
- 1.5–2 h   → theory + typing & predicting every small example  
- 3.5–4.5 h → massive experimentation (flip values, add edge cases, combine with previous days)  
- 2–2.5 h   → writing small but realistic decision-making mini-programs  
- 1.5–2 h   → solving 25–40 targeted practice problems (many combining strings/lists/dicts)  
- Rest       → review, cheat-sheet, collect your personal “condition smells” list

### 1. `if`, `else`, `elif` – Core Syntax & Semantics

```python
# Basic structure
age = 19

if age >= 18:
    print("Adult")
    print("Can vote")
elif age >= 13:
    print("Teenager")
    print("School/college going")
else:
    print("Child")
    print("Play & study")

# No else is also fine
if age >= 60:
    print("Senior citizen discount applicable")
```

**Important style & readability rules (follow from day 1)**

- **Indentation must be consistent** (4 spaces is standard – never mix tabs & spaces)
- Colon `:` after every condition line
- No parentheses needed around condition (unlike many other languages)
- One-liner if (discouraged for anything serious):

```python
status = "Allowed" if age >= 18 else "Not allowed"
print(status)
```

### 2. Logical Conditions – Combining with `and`, `or`, `not`

```python
temperature = 28
raining = False
has_umbrella = True

if temperature > 30 or raining:
    print("Stay indoors or carry umbrella")
    
if temperature <= 30 and not raining:
    print("Perfect weather for walk")
    
if (temperature >= 20 and temperature <= 28) and not raining and has_umbrella:
    print("Ideal outing conditions")
```

**Short-circuit evaluation (very powerful & saves bugs)**

```python
username = ""
password = "secret123"

# Safe: doesn't evaluate second part if first is False
if username and password and len(password) >= 8:
    print("Valid credentials")
    
# Dangerous version – can crash
# if len(password) >= 8 and password:   # ← crashes if password is None
```

**Truthiness recap (from Day 3 – very important)**

- **False** in conditions: `False`, `0`, `0.0`, `""`, `[]`, `{}`, `None`, `set()`, etc.
- Everything else → **True**

```python
if []:
    print("This will NOT print")
if " ":
    print("This WILL print")     # non-empty string = True
if 0.0:
    print("No")
if -0.0001:
    print("Yes")                 # non-zero = True
```

### 3. Nested Conditions

Real code often has multiple levels of decisions.

```python
is_member = True
purchase_amount = 850
coupon_code = "SAVE50"

if is_member:
    if purchase_amount >= 1000:
        discount = 0.20
    elif purchase_amount >= 500:
        discount = 0.10
    else:
        discount = 0.05
    
    if coupon_code == "SAVE50" and purchase_amount >= 300:
        discount += 0.05
else:
    discount = 0.0

final_price = purchase_amount * (1 - discount)
print(f"Final price after {discount*100:.0f}% discount: ₹{final_price:.2f}")
```

**Readability tip – avoid deep nesting**

```python
# Better style – early return / guard clauses
def calculate_discount(is_member, amount, coupon):
    if not is_member:
        return 0.0
        
    if amount < 500:
        base = 0.05
    elif amount < 1000:
        base = 0.10
    else:
        base = 0.20
        
    extra = 0.05 if coupon == "SAVE50" and amount >= 300 else 0.0
    
    return base + extra
```

### 4. Comparison Chaining (Python special feature)

```python
score = 78

if 90 <= score <= 100:
    grade = "A"
elif 80 <= score < 90:
    grade = "B"
elif 70 <= score < 80:
    grade = "C"
elif 60 <= score < 70:
    grade = "D"
else:
    grade = "F"

print(grade)  # C
```

**Very common chaining mistake**

```python
age = 25
# Wrong: this is age > 18 and 18 <= 60 and 60 < 65
#        → True and True and False → False
if age > 18 <= 60 < 65:   
    print("Wrong logic!")

# Correct
if 18 < age <= 60:
    print("Young adult to middle age")
```

### 5. Real-world Examples (type & modify these)

**Example 1 – Login system skeleton**

```python
def login(username, password):
    if not username:
        return "Username cannot be empty"
    
    if not password:
        return "Password required"
        
    if username == "admin" and password == "secret123":
        return "Login successful – Admin"
        
    elif username.startswith("user") and len(password) >= 8:
        return "Login successful – Regular user"
        
    else:
        return "Invalid credentials"

print(login("admin", "secret123"))
print(login("", "pass"))
print(login("user45", "short"))
```

**Example 2 – Traffic light simulator**

```python
light = "yellow"
car_coming = True
pedestrian_waiting = False

if light == "green":
    action = "Go"
elif light == "yellow":
    if car_coming:
        action = "Prepare to stop"
    else:
        action = "Can proceed with caution"
elif light == "red":
    if pedestrian_waiting:
        action = "Stop – pedestrians crossing"
    else:
        action = "Stop"
else:
    action = "Invalid light color"

print(action)
```

**Example 3 – Simple eligibility checker**

```python
age = 17
has_license = False
has_parent = True
is_holiday = False

if age >= 18:
    if has_license:
        print("Can drive alone")
    else:
        print("Can drive with licensed adult")
elif age >= 16:
    if has_license and has_parent:
        print("Learner – with parent")
    else:
        print("Too young to drive")
else:
    print("Way too young")
```

### 6. Practice Problems (aim 30–40 solved – mix with previous days)

**Level 1 – Warm-up**

1. Check if number is positive, negative, or zero
2. Determine if year is leap year (div by 4, but not 100 unless 400)
3. Grade calculator: 90–100 A, 80–89 B, 70–79 C, 60–69 D, below F
4. Check if character is vowel (a,e,i,o,u – case insensitive)
5. Traffic fine calculator: speed > 60 → ₹500, >80 → ₹1000 + license suspension warning

**Level 2 – Realistic**

6. Password strength checker (length≥8, has digit, has uppercase, has special char)
7. Triangle type detector (equilateral, isosceles, scalene, or invalid)
8. ATM withdrawal logic (check balance, min 500, multiples of 100/500)
9. Movie ticket pricing: child <12 → ₹150, teen 12–17 → ₹250, adult → ₹350, senior >60 → ₹200
10. Rock-Paper-Scissors game logic (user vs computer – show who wins)

**Level 3 – Combine with Days 3–7**

11. Count words longer than 5 letters in sentence (split → list → conditions)
12. Filter & categorize products: price < 500 → budget, 500–2000 → mid, >2000 → premium
13. Student result analysis: pass if all subjects ≥40, distinction if avg ≥75
14. Validate Indian mobile number (10 digits, starts with 6–9)
15. Simple restaurant bill: veg/non-veg items, add GST 5%/18%, service charge if >₹1000

**Level 4 – Harder / Mini-projects**

16. FizzBuzz but with twist: 3→Fizz, 5→Buzz, 7→Bang, combinations
17. BMI calculator + category (underweight, normal, overweight, obese)
18. Day of week → activity suggester (Mon–Fri work, Sat fun, Sun rest)
19. Simple chatbot starter: greet, ask name, respond based on age group
20. Inventory low-stock alert: qty < 10 → urgent, < 50 → warning, else ok

**Your Day 8 Cheat-sheet essentials**

- `if … elif … else` flow – only one block executes
- `and` / `or` / `not` + short-circuit behavior
- Truthy/Falsy values (empty containers, zero, None → False)
- Chaining: `18 < age <= 60` (clean & readable)
- Avoid deep nesting → use early returns / guard clauses
- Never compare strings with `==` without `.lower()` if case-insensitive needed
- `if x:` vs `if x is not None:` vs `if x != ""` – know the difference

Tomorrow (Day 9) we usually go deeper into **Loops** → `for` & `while`, `break`/`continue`/`else`, `enumerate`/`zip`, loop patterns, avoiding common loop bugs.

Conditions are everywhere — login, validation, business rules, game logic, filtering, routing…  
Master them now.

Type a lot. Predict outcomes before running. Flip booleans & numbers to see branches.  
See you tomorrow — keep the streak alive! 🚀
=========================
**Day 9 – Loops**  
(10-hour intensive session – loops are the engine of repetition in programming)

Loops allow you to execute a block of code repeatedly — essential for processing lists, reading files, games, simulations, data analysis, automation, almost everything non-trivial.

Today we cover **both** major loop types deeply, with many patterns, traps, best practices, and realistic use cases.

**Recommended 10-hour schedule**  
- 2–2.5 h   theory + typing & predicting every example  
- 4–5 h     massive experimentation (change conditions, add breaks, nest loops, combine with previous days)  
- 2 h       writing small but meaningful looping programs  
- 1.5–2 h   solving 30–45 targeted challenges (many integrating strings/lists/dicts/conditions)  
- Rest       review, update cheat-sheet, write your personal “loop anti-patterns” list

### 1. `for` loop – Most common & usually preferred

Iterates over any **iterable** (list, tuple, string, set, dict keys/values/items, range, file lines, etc.)

```python
# Basic patterns

# 1. Over list / tuple / set
fruits = ["apple", "banana", "cherry", "date"]
for fruit in fruits:
    print(fruit.upper())

# 2. Over string characters
for char in "python":
    print(char, end="-")           # p-y-t-h-o-n-

# 3. Over dictionary
person = {"name": "Jaswanth", "age": 22, "city": "Tanuku"}
for key in person:                  # default = keys
    print(key)

for value in person.values():
    print(value)

for k, v in person.items():
    print(f"{k:>6} → {v}")
```

### 2. `range()` – The classic number sequence generator

```python
# Most frequent uses

for i in range(5):          # 0 1 2 3 4
    print(i)

for i in range(3, 10):      # 3 4 5 6 7 8 9
    print(i, end=" ")

for i in range(1, 21, 2):   # odd numbers 1 to 19
    print(i, end=" ")

for i in range(10, 0, -1):  # countdown 10 9 8 ... 1
    print(i, end=" ")

for i in range(0):          # empty – does nothing
    print("never runs")

print(list(range(5)))       # [0,1,2,3,4] – memory efficient, doesn't create full list in loop
```

**Very common pattern – index + value together**

```python
names = ["ram", "sita", "laxman", "bharat"]

# Old/bad style
for i in range(len(names)):
    print(i, names[i])

# Better & pythonic
for idx, name in enumerate(names, start=1):
    print(f"{idx}. {name.title()}")
```

### 3. `while` loop – Condition-based repetition

```python
# Classic examples

count = 1
while count <= 5:
    print(count)
    count += 1

# Input validation loop
password = ""
while len(password) < 8:
    password = input("Enter password (min 8 chars): ")
    if len(password) < 8:
        print("Too short! Try again.")

print("Password accepted.")

# Game loop skeleton
lives = 3
while lives > 0:
    # play one round...
    print(f"Lives left: {lives}")
    # if lose round:
    lives -= 1
print("Game Over")
```

**Danger – infinite loop trap (very common bug)**

```python
# Infinite – don't run!
# x = 5
# while x > 0:
#     print(x)
#     # forgot x -= 1

# Safe guard pattern (good habit)
attempts = 0
while attempts < 10:
    attempts += 1
    # your code
```

### 4. Nested Loops

```python
# Classic multiplication table
for i in range(1, 11):
    for j in range(1, 11):
        print(f"{i:2d} × {j:2d} = {i*j:3d}", end="  ")
    print()   # new line after each row

# Search in 2D list
matrix = [
    [1, 0, 2],
    [0, 5, 0],
    [3, 0, 4]
]

found = False
for row_idx, row in enumerate(matrix):
    for col_idx, val in enumerate(row):
        if val == 5:
            print(f"Found 5 at row {row_idx}, col {col_idx}")
            found = True
            break                   # only inner loop
    if found:
        break                       # outer loop too
```

### 5. `break`, `continue`, `pass` + `for/while else`

| Statement   | Meaning                                                                 | Typical Use Case                              |
|-------------|-------------------------------------------------------------------------|-----------------------------------------------|
| `break`     | Immediately exit the **nearest** loop                                   | Found what we wanted → stop searching         |
| `continue`  | Skip rest of current iteration → go to next iteration                   | Invalid data → skip processing                |
| `pass`      | Do nothing (placeholder)                                                | Define empty function/class/loop for later    |
| `else`      | Executes if loop **finished normally** (no `break` happened)           | Search loop – item not found                  |

```python
# Search example with else
numbers = [7, 2, 9, 4, 11, 6]
target = 10

for num in numbers:
    if num == target:
        print(f"Found {target}!")
        break
else:
    print(f"{target} not found in list.")

# continue example
for i in range(1, 11):
    if i % 3 == 0:
        continue
    print(i, end=" ")     # 1 2 4 5 7 8 10

# pass example (placeholder)
for i in range(1000000):
    pass   # do nothing – useful when writing structure first
```

### 6. Loop Practice Challenges (aim 30–45 solved – mix days 1–8)

**Level 1 – Basics**

1. Print numbers 1 to 50 using `for` and `while`
2. Print even numbers 2–100 (three ways: range step, % check, continue)
3. Sum of first 20 natural numbers (use loop + formula comparison)
4. Count digits in a number (while + % // or str conversion)
5. Reverse a number (while loop method)

**Level 2 – Patterns & Processing**

6. Print right-angled triangle of stars (nested loops)
7. Print multiplication table 1–12 neatly formatted
8. FizzBuzz 1–100 (3→Fizz, 5→Buzz, 15→FizzBuzz)
9. Count vowels & consonants in sentence (ignore case & spaces)
10. Find largest & smallest in list without min()/max()

**Level 3 – Search, Filter, Transform**

11. Find all prime numbers between 2–100 (nested loop or while)
12. Remove duplicates from list while preserving order (loop + seen set)
13. Sum only positive numbers in mixed list
14. Find first duplicate in list (use set + loop)
15. Simple linear search – return index or -1

**Level 4 – Realistic / Combined**

16. Password retry system: 3 attempts, show remaining
17. Simple number guessing game (1–100, hints high/low)
18. Generate Fibonacci sequence up to n terms
19. Calculate factorial (for & while versions)
20. Sum of digits until single digit (digital root)
21. Pattern: diamond of stars / numbers
22. Group names by length using dict + loop
23. Find words longer than average length in sentence

**Level 5 – Harder / Mini-projects**

24. Simulate dice rolls: 10000 times → frequency of each sum 2–12
25. Simple bubble sort implementation (nested loops)
26. Find all pairs in list that sum to target
27. Generate Pascal’s triangle up to 10 rows
28. Simulate bank account: deposit/withdraw menu (while True + break)

**Your Day 9 Cheat-sheet must-have points**

- `for item in iterable` vs `for i in range(len(...))` – prefer first
- `enumerate(iterable, start=1)` – index + value
- `range(start, stop, step)` – stop exclusive, can be negative
- `while condition:` – make sure condition eventually becomes False
- `break` exits loop, `continue` skips to next iteration
- `for/while ... else:` – runs only if no `break` occurred
- Never modify list size while iterating over it with `for item in lst`
- Prefer `for` over `while` when you know number of iterations

Tomorrow (Day 10) we usually go → **Functions** (defining, arguments, return, scope, lambda basics, recursion intro)

Loops are everywhere — data processing, games, simulations, file reading, API pagination, animations…  
Master the patterns today.

Type every example.  
Predict how many times each loop runs.  
Add `print("→ entering loop")` to trace execution.  
Break things. Fix them.  

See you tomorrow — keep going strong! 🚀
==============================
**Day 10 – Functions**  
(10-hour deep session – functions are one of the most powerful and frequently used concepts in programming)

Functions let you **organize code**, **reuse logic**, **reduce duplication**, **make debugging easier**, and **build readable, maintainable programs**.  
Almost every serious Python program beyond 50–100 lines uses functions heavily.

Today we go deep into the fundamentals — many examples, patterns, common mistakes, style guidelines, and realistic use cases.

**Suggested 10-hour rhythm**  
- 2–2.5 h   → theory + typing every single example + predicting outputs  
- 4–5 h     → heavy experimentation (change names, order, defaults, return types, break things)  
- 2 h       → writing small but meaningful functions (5–15 lines each)  
- 1.5–2 h   → solving 30–45 targeted practice problems (combine with days 1–9)  
- Rest       → review, build your personal “function cheat-sheet”, list your “bad habits to avoid”

### 1. What are functions?

A function is a **named block of reusable code** that performs a specific task.  
You define it once → call it many times with different inputs.

Benefits (memorize these reasons):

- Avoid copy-paste code (DRY principle: Don't Repeat Yourself)
- Easier to read & understand (small functions with good names)
- Easier to test & debug (test one small piece)
- Easier to change (fix bug in one place)
- Better organization (logical grouping of code)

Real-world analogy:  
A function is like a kitchen appliance (microwave, blender). You give it inputs (food + settings) → it does work → gives output.

### 2. Defining Functions – Basic Syntax

```python
# Simplest function
def greet():
    print("Hello, welcome!")
    print("Have a great day!")

# Call / invoke the function
greet()          # prints two lines
greet()          # can call many times
```

**Naming rules & conventions (very important)**

- Use lowercase letters + underscores (snake_case)
- Be descriptive: `calculate_total_price` > `calc` or `f`
- Use verbs: `get_user_age`, `validate_password`, `format_phone_number`
- Avoid built-in names: don’t name function `print`, `list`, `str`, `max`, etc.

### 3. Parameters & Arguments

**Parameters** = variables listed in function definition (placeholders)  
**Arguments** = actual values passed when calling the function

```python
# One parameter
def greet(name):                # 'name' is parameter
    print(f"Hello, {name}!")

greet("Jaswanth")               # "Jaswanth" is argument
greet("Sai")                    # different argument → different output
```

**Multiple parameters**

```python
def add(a, b):
    result = a + b
    print(f"{a} + {b} = {result}")

add(7, 4)          # positional arguments
add(10, 20)
```

**Order matters in positional arguments**

```python
def introduce(name, age, city):
    print(f"I am {name}, {age} years old, from {city}.")

introduce("Jaswanth", 22, "Tanuku")     # correct order
# introduce(22, "Jaswanth", "Tanuku")   # wrong meaning – logical bug!
```

### 4. Return Statement – Most important part

Functions that only print are limited.  
`return` sends a value back to the caller.

```python
def square(number):
    return number * number           # returns value

result = square(8)                   # caller receives 64
print(result)                        # 64

print(square(5) + square(3))         # 25 + 9 = 34
```

**Multiple return values (via tuple packing)**

```python
def min_max(numbers):
    return min(numbers), max(numbers)

small, big = min_max([4, 19, 2, 87, 5])   # tuple unpacking
print(small, big)                         # 2 87
```

**Early return pattern (very clean)**

```python
def is_adult(age):
    if age < 0:
        return False           # early exit
    if age < 18:
        return False
    return True                # default case
```

**None is implicit return**

```python
def say_hello():
    print("Hi!")
    # no return → implicitly returns None

result = say_hello()
print(result)          # None
```

### 5. Default Arguments (very powerful & common)

```python
def greet(name="Guest"):
    print(f"Hello, {name}!")

greet("Jaswanth")     # Hello, Jaswanth!
greet()               # Hello, Guest!
```

**Multiple defaults**

```python
def create_profile(name, age=18, city="Unknown", is_student=True):
    print(f"Name: {name}, Age: {age}, City: {city}, Student: {is_student}")

create_profile("Sai")                          # uses defaults
create_profile("Ravi", 25, "Eluru")            # overrides some
create_profile("Anu", city="Bhimavaram")       # skips age, overrides city
```

**Important rule: defaults must come AFTER non-default parameters**

```python
# Wrong – SyntaxError
# def wrong(a=10, b):

# Correct
def correct(a, b=10):
    pass
```

**Danger – mutable default arguments (very famous gotcha)**

```python
def add_item(item, cart=[]):      # DANGEROUS
    cart.append(item)
    print(cart)

add_item("rice")     # ['rice']
add_item("dal")      # ['rice', 'dal']   ← shared list!
add_item("oil")      # ['rice', 'dal', 'oil']
```

**Correct way – use None as sentinel**

```python
def add_item_safe(item, cart=None):
    if cart is None:
        cart = []               # new list each call
    cart.append(item)
    print(cart)

add_item_safe("rice")    # ['rice']
add_item_safe("dal")     # ['dal']        ← fresh list
```

### 6. Keyword Arguments (named arguments)

```python
def display_info(name, age, city):
    print(f"{name} is {age} from {city}")

# Positional
display_info("Jaswanth", 22, "Tanuku")

# Keyword (order doesn't matter)
display_info(age=22, city="Tanuku", name="Jaswanth")

# Mix (positional first, then keyword)
display_info("Sai", city="Eluru", age=21)
```

**Very useful with defaults**

```python
create_profile("Ravi", is_student=False, city="Bhimavaram")
```

### 7. Quick Style & Best Practices Summary

- One function ≈ one responsibility (single responsibility principle)
- Keep functions small (ideally < 20–30 lines)
- Use descriptive names (verb + what)
- Always `return` meaningful value when possible
- Use defaults sensibly (immutable types preferred)
- Prefer keyword arguments when calling with many parameters
- Document with docstrings (we’ll cover properly later)

```python
def calculate_gst(amount, rate=18):
    """Calculate GST amount.
    
    Args:
        amount: Base price (float)
        rate: GST percentage (default 18)
    
    Returns:
        GST amount (float)
    """
    return amount * rate / 100
```

### Day 10 Practice / Challenges (aim 30–45 solved)

**Level 1 – Warm-up**

1. Function that returns square of a number
2. Function `is_even(n)` → True/False
3. Function `greet(name, greeting="Hello")`
4. Function that returns sum of two numbers
5. Function `max_of_three(a,b,c)`

**Level 2 – Return & Logic**

6. `get_grade(marks)` → "A","B","C","D","F"
7. `is_prime(n)` → True if prime
8. `count_vowels(text)` → integer
9. `reverse_string(s)` → reversed string
10. `factorial(n)` → n! (handle n=0)

**Level 3 – Realistic**

11. `calculate_total(cart)` where cart is list of {"item":str, "price":float, "qty":int}
12. `format_phone(number)` → "9876543210" → "(987) 654-3210"
13. `password_strength(pw)` → score 0–4 based on length, digits, upper, special
14. `celsius_to_fahrenheit(c)` and reverse
15. `get_initials(full_name)` → "Jaswanth Kumar" → "JK"

**Level 4 – Combined & Harder**

16. `find_longest_word(sentence)` → returns word + length
17. `remove_duplicates(lst)` → new list without duplicates (order preserved)
18. `group_by_length(words)` → dict: length → list of words
19. `simple_calculator(a, b, operation="+")` → supports + - * /
20. `generate_fibonacci(n)` → list of first n Fibonacci numbers

**Mini-projects / Stretch**

21. Simple banking: balance, deposit(amount), withdraw(amount, pin)
22. Temperature history: add_reading(temp), get_average(), get_max()
23. Word counter: count_words(text) → dict word→frequency
24. Validate email (very basic: has @ and . after @)
25. Rock-paper-scissors function that takes player & computer choice

**Your Day 10 Cheat-sheet must contain at least:**

- `def name(param1, param2=default):`
- `return value` – can return multiple via comma (tuple)
- Positional vs keyword arguments
- Mutable defaults are dangerous → use `None` + check inside
- Early return for guard clauses
- Functions should be small, focused, well-named
- `return` ends function execution immediately

Tomorrow (Day 11) we usually continue with **Advanced Function Features** → `*args`, `**kwargs`, scope & LEGB, lambda functions, recursion basics, higher-order functions intro.

Functions are the building blocks of clean code.  
Master them now — everything from here (OOP, modules, file handling, APIs, web apps…) builds on functions.

Type every example.  
Change arguments.  
Forget `return` on purpose and see what happens.  
Rename badly and feel the pain.  
Then fix it.

See you tomorrow — great progress! Keep the streak alive! 🚀
==========================
**Day 11 – Advanced Functions**  
(10-hour deep dive – today we unlock very powerful patterns used in real professional Python code)

Today’s topics are the ones that separate “I can write Python” from “I write clean, idiomatic, expressive Python”.  
Many real-world libraries, frameworks, and scripts heavily use `*args`, `**kwargs`, `lambda`, `map`/`filter`, and careful scope management.

**Suggested 10-hour breakdown**  
- 2–2.5 h   theory + typing every small & medium example  
- 4–5 h     heavy experimentation (break defaults, shadow variables, abuse globals, refactor ugly lambdas)  
- 2 h       rewriting previous days’ code using these new tools  
- 1.5–2 h   solving 30–45 targeted problems (many combining days 1–10)  
- Rest       update cheat-sheet, collect “when NOT to use lambda / globals / *args” rules

### 1. `*args` – Variable number of positional arguments

```python
def add_numbers(*numbers):
    # numbers is a tuple
    return sum(numbers)

print(add_numbers(5, 7))              # 12
print(add_numbers(1, 2, 3, 4, 5))     # 15
print(add_numbers())                  # 0
```

**Very common real patterns**

```python
def print_team(captain, *players):
    print(f"Captain: {captain}")
    print("Players:", ", ".join(players))

print_team("Dhoni", "Kohli", "Rohit", "Jadeja", "Bumrah")
```

**Combining with normal parameters (order matters)**

```python
def order_food(customer, address, *items, delivery_type="standard"):
    print(f"Order for {customer} at {address}")
    print("Items:", items)
    print("Delivery:", delivery_type)

order_food("Jaswanth", "Tanuku", "biryani", "raita", "coke")
order_food("Sai", "Eluru", "pizza", delivery_type="express")
```

**Unpacking with * (very powerful idiom)**

```python
numbers = [10, 20, 30, 40]
print(add_numbers(*numbers))          # 100

def multiply(a, b, c):
    return a * b * c

vals = (2, 3, 5)
print(multiply(*vals))                # 30
```

### 2. `**kwargs` – Variable number of keyword arguments

```python
def print_profile(**info):
    # info is a dictionary
    for key, value in info.items():
        print(f"{key:>12} : {value}")

print_profile(name="Jaswanth", age=22, city="Tanuku", skills="Python,SQL")
```

**Realistic example – configuration style**

```python
def send_email(to, subject, body, **options):
    print(f"Sending to: {to}")
    print(f"Subject: {subject}")
    print(f"Body: {body[:50]}...")
    
    if options.get("cc"):
        print("CC:", ", ".join(options["cc"]))
    if options.get("priority", "normal") == "high":
        print("High priority flag set")

send_email(
    "manager@company.com",
    "Project Update",
    "Please find attached report...",
    cc=["teamlead@company.com", "hr@company.com"],
    priority="high",
    attachment="report.pdf"
)
```

**Order rule (Python 3.8+ relaxed but still good to remember)**

```python
# Allowed: positional, *args, keyword-only, **kwargs
def complex_func(a, b, *args, x=10, y=20, **kwargs):
    pass
```

### 3. Lambda Functions – Anonymous / inline functions

```python
# Syntax: lambda parameters: expression

square = lambda x: x*x
print(square(7))           # 49

# Most common use: sorting key
names = ["sita", "ram", "laxman", "bharat"]
sorted_names = sorted(names, key=lambda s: len(s))
print(sorted_names)        # ['ram', 'sita', 'laxman', 'bharat']

# With sort by multiple criteria
students = [
    {"name": "Jaswanth", "marks": 92, "age": 22},
    {"name": "Sai",      "marks": 88, "age": 21},
    {"name": "Ravi",     "marks": 95, "age": 23}
]

sorted_students = sorted(students, key=lambda s: (-s["marks"], s["age"]))
# highest marks first, then youngest if tie
```

**When NOT to over-use lambda**

```python
# Bad – hard to read & debug
result = list(map(lambda x: x**2 + 3*x - 7 if x % 2 == 0 else x*2, range(20)))

# Better
def transform(x):
    if x % 2 == 0:
        return x**2 + 3*x - 7
    return x*2

result = list(map(transform, range(20)))
```

### 4. `map`, `filter`, `reduce` – Functional style tools

```python
# map(function, iterable, ...)
numbers = [1, 2, 3, 4, 5]
squares = list(map(lambda x: x**2, numbers))          # [1,4,9,16,25]
strings = list(map(str.upper, ["hi", "python", "ok"])) # ['HI','PYTHON','OK']

# filter(function, iterable)
evens = list(filter(lambda x: x % 2 == 0, range(15))) # [0,2,4,6,8,10,12,14]

# reduce(function, iterable, initial=None)  ← from functools
from functools import reduce

total = reduce(lambda acc, x: acc + x, [1,2,3,4,5], 0)          # 15
product = reduce(lambda acc, x: acc * x, [2,3,4,5], 1)          # 120
max_val = reduce(lambda a,b: a if a > b else b, [7,2,9,1,5])    # 9
```

**Modern preference (Python community trend)**

Many people prefer list/set/dict comprehensions over `map`/`filter` because they are usually more readable.

```python
# Comprehension style (often preferred)
squares = [x**2 for x in numbers]
evens   = [x for x in range(15) if x % 2 == 0]
```

### 5. Function Docstrings (professional habit – start now)

```python
def calculate_gst(amount, rate=18):
    """
    Calculate GST amount for given base price.
    
    Parameters:
        amount (float/int): Base price before tax
        rate (float/int): GST percentage (default 18)
        
    Returns:
        float: GST amount to be added
        
    Examples:
        >>> calculate_gst(1000)
        180.0
        >>> calculate_gst(500, 5)
        25.0
    """
    return amount * rate / 100
```

Use triple quotes, follow Google / NumPy style (both popular).

### 6. Scope – Local vs Global (very important – source of many bugs)

```python
# Global scope
total = 100

def add_bonus():
    bonus = 50              # local variable
    total = total + bonus   # UnboundLocalError!
    # Python thinks total is local because of assignment

# Correct ways

# 1. Use global keyword (usually avoid)
def add_bonus_global():
    global total
    total += 50

# 2. Better – pass as parameter & return
def add_bonus_pure(total, bonus=50):
    return total + bonus

total = add_bonus_pure(total)
```

**LEGB rule (how Python looks up names)**

- **L**ocal – inside function
- **E**nclosing – in nested functions
- **G**lobal – module level
- **B**uilt-in – len, print, str, etc.

```python
x = "global"

def outer():
    x = "enclosing"
    
    def inner():
        x = "local"
        print(x)           # local
        
    inner()
    print(x)               # enclosing

outer()
print(x)                   # global
```

**nonlocal keyword (nested functions)**

```python
def outer():
    count = 0
    
    def increment():
        nonlocal count     # refers to enclosing scope
        count += 1
        return count
        
    return increment

counter = outer()
print(counter())   # 1
print(counter())   # 2
```

### Day 11 Practice / Challenges (aim 30–45 solved)

**Level 1**

1. `product(*numbers)` → multiply all arguments
2. `print_info(**details)` → print key-value neatly
3. `average(*grades)` → return average of any number of grades
4. Lambda that returns "even" or "odd"
5. `map` → convert list of temperatures °C to °F

**Level 2**

6. `filter` → keep only names longer than 4 letters
7. `reduce` → concatenate all strings with " - "
8. Sort list of tuples by second element using lambda
9. `greet_many(*names, greeting="Hello")`
10. Function that accepts any arguments and prints their types

**Level 3 – Realistic**

11. `calculate_total(**prices)` → sum item:price pairs
12. `merge_dicts(*dicts)` → merge multiple dicts (later wins)
13. `filter_positive(numbers)` using filter + lambda
14. `word_lengths(words)` → list of lengths using map
15. Custom `max()` using reduce + lambda

**Level 4 – Combined**

16. `group_words(*words, min_length=3)` → dict length → list
17. `run_multiple(*functions, value)` → apply each function to value
18. Recursive factorial using lambda (stretch)
19. `safe_div(a, b, **options)` → handle zero, return default
20. Counter using reduce + dict + lambda

**Mini-projects / Stretch**

21. Simple decorator skeleton (prints before & after)
22. Function that logs every call (using *args **kwargs)
23. `pipeline(value, *functions)` → apply functions in sequence
24. Rewrite previous shopping cart total using reduce
25. Dynamic report generator using **kwargs for sections

**Your Day 11 Cheat-sheet essentials**

- `*args` → tuple of positional extras
- `**kwargs` → dict of keyword extras
- Order: normal params → *args → keyword-only → **kwargs
- `lambda param: expr` – one expression only
- Prefer list comp over map/filter in most cases
- Mutable defaults → NEVER use [] or {} as default
- `global` and `nonlocal` – use sparingly
- LEGB lookup order
- Write docstrings for every non-trivial function

Tomorrow (Day 12) we usually move to **File Handling** → reading/writing text/csv/json, with, context managers, exceptions intro.

You are now entering intermediate Python territory — `*args`/`**kwargs` and functional patterns appear in almost every serious codebase.

Keep typing.  
Try weird combinations.  
Shadow global variables on purpose → feel the pain.  
Then fix it properly.

See you tomorrow — fantastic progress! 🚀
=============================
**Day 12 – Modules & Packages**  
(10-hour deep session – understanding modules & packages is what finally lets you stop rewriting everything from scratch and start building real, reusable, professional-grade Python code)

Today we move from writing isolated scripts to building **modular, organized, shareable code** — the foundation of almost every serious Python project (web apps, data pipelines, automation tools, libraries, etc.).

**Suggested 10-hour structure**  
- 2 h      theory + typing every import style, every built-in example  
- 3.5–4.5 h heavy experimentation (wrong imports, circular imports, name clashes, virtual env creation)  
- 2–2.5 h  creating your own small modules & packages + using them  
- 1.5–2 h  solving realistic problems + mini-project  
- Rest      cheat-sheet, folder structure diagrams, “common import mistakes” list

### 1. Importing Modules – All the Important Ways

```python
# Most common & recommended
import math
print(math.sqrt(16))          # 4.0
print(math.pi)                # 3.141592653589793

# Import specific names (cleaner)
from math import sqrt, pi
print(sqrt(25))               # 5.0
print(pi)

# Import with alias (very common)
import random as rnd
print(rnd.randint(1, 100))

# Import everything (usually discouraged – pollutes namespace)
from math import *            # sqrt, cos, sin, pi, e, etc. all directly available
# Avoid in larger files – name clashes are common
```

**Style guide quick rules (PEP 8 & community practice)**

- `import module` – preferred when using many functions
- `from module import name1, name2` – when using only a few
- `import module as short_alias` – for long/frequent modules (np, pd, plt, dt)
- Avoid `from module import *` except in interactive sessions / very small scripts

**Relative vs absolute imports (you’ll see later in packages)**

### 2. Most Useful Built-in Modules (focus on these today)

#### 2.1 `math` – Mathematical functions & constants

```python
import math

print(math.ceil(3.2))         # 4
print(math.floor(3.9))        # 3
print(math.fabs(-7.8))        # 7.8
print(math.pow(2, 10))        # 1024.0
print(math.factorial(6))      # 720
print(math.gcd(48, 18))       # 6    (greatest common divisor)
print(math.radians(180))      # π    (degrees to radians)
print(math.sin(math.pi/2))    # 1.0
```

#### 2.2 `random` – Randomness & sampling

```python
import random

print(random.random())          # float 0.0 ≤ x < 1.0
print(random.randint(1, 100))   # integer 1 to 100 inclusive
print(random.uniform(1.5, 5.5)) # float in range
print(random.choice(["rock", "paper", "scissors"]))
print(random.sample(range(1, 50), 6))   # 6 unique numbers (lottery style)

# Shuffle in place
cards = ["A♠", "K♥", "Q♦", "J♣"]
random.shuffle(cards)
print(cards)
```

**Important – random is not cryptographically secure**  
→ use `secrets` module for passwords, tokens, etc.

#### 2.3 `datetime` – Dates, times, time intervals

```python
from datetime import datetime, date, time, timedelta

# Current moment
now = datetime.now()
print(now)                      # 2025-10-15 14:37:22.145789

today = date.today()
print(today)                    # 2025-10-15

# Formatting
print(now.strftime("%d %b %Y, %I:%M %p"))   # 15 Oct 2025, 02:37 PM

# Parsing string to datetime
birthday = datetime.strptime("1995-08-12", "%Y-%m-%d")
print(birthday)

# Time differences
age = now - birthday
print(age.days, "days old")

# Add/subtract time
one_week_later = now + timedelta(days=7, hours=3)
print(one_week_later)
```

### 3. Creating Your Own Custom Module

**Step-by-step – create file `utils.py` in same folder**

```python
# utils.py

PI = 3.14159

def square(n):
    """Return square of number."""
    return n * n

def cube(n):
    return n ** 3

def is_prime(n):
    if n < 2:
        return False
    for i in range(2, int(n**0.5) + 1):
        if n % i == 0:
            return False
    return True

# This runs only when file is run directly (not when imported)
if __name__ == "__main__":
    print("This is utils module speaking")
    print("Testing is_prime(17):", is_prime(17))
```

**Using it from another file (main.py or notebook)**

```python
# main.py
import utils

print(utils.square(7))        # 49
print(utils.is_prime(13))     # True
print(utils.PI)               # 3.14159
```

**Alternative import styles**

```python
from utils import square, is_prime
print(square(8))

import utils as u
print(u.cube(4))
```

### 4. Python Packages – Organizing Multiple Modules

**Folder structure example – small project**

```
my_project/
│
├── main.py
├── utils/
│   ├── __init__.py          ← can be empty or contain imports
│   ├── math_utils.py
│   ├── string_utils.py
│   └── date_utils.py
└── requirements.txt
```

**Inside `__init__.py` (make package import-friendly)**

```python
# utils/__init__.py
from .math_utils import square, cube
from .string_utils import reverse_string
```

**Then you can do**

```python
from utils import square
from utils.math_utils import cube
```

**Absolute vs relative imports (inside package)**

```python
# Inside math_utils.py
from ..string_utils import reverse_string     # relative (parent)
from utils.string_utils import reverse_string # absolute
```

### 5. `pip` & Virtual Environments – Modern Best Practice

**Never install packages globally anymore** – use virtual environments

**Create & activate (Windows / macOS / Linux)**

```bash
# 1. Create virtual environment
python -m venv venv

# 2. Activate it
# Windows:
venv\Scripts\activate

# macOS / Linux:
source venv/bin/activate

# You’ll see (venv) in prompt

# 3. Install packages only for this project
pip install requests pandas numpy matplotlib

# 4. Save dependencies
pip freeze > requirements.txt

# Later – someone else can recreate environment
pip install -r requirements.txt

# 5. Deactivate when done
deactivate
```

**Quick checklist – when you see someone’s code**

- Look for `requirements.txt` → `pip install -r requirements.txt`
- Look for `venv`, `.venv`, `env` folder → activate it
- Look for `pyproject.toml` / `poetry.lock` → modern tools (poetry, pdm, hatch)

### Day 12 Practice / Challenges (aim 25–40 solved)

**Level 1**

1. Import `math` and print sin(90°), cos(0°), tan(45°)
2. Generate 10 random integers between 1–100
3. Print current date in “DD-MM-YYYY” format
4. Calculate days between your birthdate and today
5. Create module `greeting.py` with `say_hello(name)` function

**Level 2**

6. Module `stats.py` with `mean`, `median`, `mode` functions
7. Random password generator (8–16 chars, letters + digits + special)
8. Function that returns tomorrow’s date
9. Shuffle list of student names
10. Package with two modules: one for string utils, one for number utils

**Level 3 – Realistic**

11. Simple dice game: roll 5 dice → show sum & frequency
12. Countdown timer (use datetime + loop + sleep)
13. Weather report skeleton: fetch date, temp (hardcode), format nicely
14. Create `validators.py`: is_email, is_phone, is_strong_password
15. Simulate coin toss 1000 times → count heads/tails %

**Level 4 – Mini-projects**

16. Rock-paper-scissors tournament (best of 5) using random
17. Simple contact book: save/load from text file (later we’ll use json)
18. Age calculator: input DOB → show years, months, days
19. Random quote generator (hardcode 10 quotes in module)
20. Create small package `mytools` with 3–4 utility functions

**Your Day 12 Cheat-sheet must contain at least:**

- `import module`, `from module import name`, `import module as alias`
- Never `from module import *` in serious code
- `__name__ == "__main__"` guard
- `__init__.py` makes folder a package
- `venv` creation & activation commands
- `pip install`, `pip freeze > requirements.txt`
- Popular built-ins: `math`, `random`, `datetime`, `os`, `sys`, `json`, `csv`

Tomorrow (Day 13) we usually go to **File Handling & Exceptions**  
→ reading/writing text, csv, json files  
→ `with` statement, context managers  
→ `try`/`except`/`else`/`finally`, common exceptions

You are now officially in the “I can build real tools” zone.  
Modules & packages are how almost every library you love (pandas, requests, flask, django) is structured.

Create folders.  
Move functions into modules.  
Import them.  
Break imports.  
Fix imports.  
Create virtual environments.  
Install something useless just to see `requirements.txt` grow.

See you tomorrow — keep building momentum! 🚀
======================================
**Day 13 – Exception Handling**  
(10-hour focused session – one of the most important differences between amateur and production-ready code)

Exception handling is **not optional** in real software.  
It is the mechanism that prevents your program from crashing when something unexpected happens — and something unexpected **always** happens.

Today we go deep: understanding what exceptions really are, how to catch them properly, when to let them propagate, how to create your own, and most importantly — **when and how to avoid turning your code into exception soup**.

**Suggested 10-hour rhythm**  
- 2 h      theory + typing every variant of try-except-else-finally  
- 4–5 h    deliberate breaking: cause dozens of different exceptions, catch some, let some crash, observe stack traces  
- 2 h      refactoring previous days’ code to add proper error handling  
- 1.5–2 h  solving 30–40 realistic problems + mini-project  
- Rest      cheat-sheet, “exception smells” list, collect your personal rules

### 1. What are exceptions? (mental model)

An **exception** is Python’s way of saying:  
“Normal execution cannot continue here — something abnormal happened.”

When an exception occurs (is **raised**):

1. Normal flow is interrupted
2. Python looks for nearest `except` block that can handle this type
3. If found → jumps there
4. If not found → goes up the call stack
5. If nobody handles it → program crashes + prints traceback

Common built-in exceptions you will meet very soon:

| Exception              | Typical cause                                      | Example code that raises it                     |
|-----------------------|----------------------------------------------------|-------------------------------------------------|
| `TypeError`           | Wrong type / operation                             | `"5" + 3`, `len(5)`                             |
| `ValueError`          | Correct type, wrong value                          | `int("hello")`, `int("3.14")`                   |
| `ZeroDivisionError`   | Division by zero                                   | `100 / 0`                                       |
| `IndexError`          | List/tuple/string index out of range               | `lst[10]` when len(lst)=5                       |
| `KeyError`            | Dictionary key not found                           | `d["missing"]`                                  |
| `FileNotFoundError`   | Trying to open non-existing file                   | `open("ghost.txt")`                             |
| `AttributeError`      | Object has no such attribute/method                | `"hi".upercase()` (typo)                        |
| `ImportError`         | Cannot import module / name                        | `from math import sqrtt`                        |
| `NameError`           | Using variable/function before assignment          | `print(x)` when x not defined                   |

### 2. The full try-except-else-finally structure

```python
try:
    # Code that might raise an exception
    number = int(input("Enter a number: "))
    result = 100 / number
    print(f"100 / {number} = {result}")

except ValueError:
    print("That's not a valid number!")

except ZeroDivisionError:
    print("Cannot divide by zero!")

except Exception as e:           # broad catch – usually last
    print(f"Something unexpected happened: {e}")

else:
    # Runs only if NO exception occurred in try block
    print("Calculation successful!")

finally:
    # Runs ALWAYS – even if exception, even if return/break
    print("This runs no matter what (cleanup)")
```

**Execution paths – very important to understand**

| Scenario                              | try | except | else | finally |
|---------------------------------------|-----|--------|------|---------|
| No exception                          | yes | no     | yes  | yes     |
| Exception caught by specific except   | yes | yes    | no   | yes     |
| Exception caught by general except    | yes | yes    | no   | yes     |
| Unhandled exception                   | yes | no     | no   | yes     |
| return / break / continue in try      | yes | —      | —    | yes     |

### 3. Multiple exceptions – patterns seen in real code

```python
# Style 1 – separate except blocks (most readable)
try:
    f = open("data.txt")
    content = f.read()
except FileNotFoundError:
    print("File not found – creating empty one")
    content = ""
except PermissionError:
    print("Permission denied!")
    raise               # re-raise original exception
except Exception as e:
    print(f"Unexpected error: {type(e).__name__} - {e}")
    content = ""

# Style 2 – tuple of exceptions (when handling same way)
try:
    value = int(user_input)
except (ValueError, TypeError):
    value = 0

# Style 3 – capture exception object & info
try:
    result = 100 / number
except ZeroDivisionError as err:
    print(f"Error: {err}")
    result = float('inf')   # or some sentinel value
```

### 4. Raising & Custom Exceptions

**Raising built-in exceptions**

```python
def withdraw(balance, amount):
    if amount > balance:
        raise ValueError("Insufficient funds")
    if amount <= 0:
        raise ValueError("Amount must be positive")
    return balance - amount
```

**Creating your own exception classes (very common in libraries & large projects)**

```python
class InsufficientFundsError(Exception):
    """Raised when withdrawal amount exceeds balance."""
    def __init__(self, balance, amount):
        self.balance = balance
        self.amount = amount
        self.message = f"Insufficient funds: need {amount}, have {balance}"
        super().__init__(self.message)

class NegativeAmountError(ValueError):
    """Raised when amount is negative or zero."""
    pass

# Usage
def withdraw(balance, amount):
    if amount <= 0:
        raise NegativeAmountError()
    if amount > balance:
        raise InsufficientFundsError(balance, amount)
    return balance - amount

try:
    new_balance = withdraw(500, 700)
except InsufficientFundsError as e:
    print(e)
    # maybe log, notify user, etc.
except NegativeAmountError:
    print("Amount must be positive!")
```

### 5. Best Practices & Anti-patterns (very important – interview & real code)

**Good practices**

- Catch **specific** exceptions first, broad `Exception` last
- Only catch what you can **handle** meaningfully
- Let exceptions propagate when you cannot handle them
- Use `else` for code that should run only on success
- Use `finally` for cleanup (close files, release locks, disconnect)
- Prefer **EAFP** (Easier to Ask Forgiveness than Permission)

```python
# EAFP style (pythonic)
try:
    value = d["key"]
except KeyError:
    value = default_value

# LBYL style (not pythonic here)
if "key" in d:
    value = d["key"]
else:
    value = default_value
```

**Anti-patterns to avoid**

```python
# BAD – bare except swallows everything silently
try:
    risky_code()
except:
    pass               # silent death – hardest to debug

# BAD – too broad too early
try:
    everything()
except Exception:
    print("Something broke")   # loses all information

# BAD – empty except + print
except Exception as e:
    print(e)               # better to log properly
```

**Recommended pattern for production-like code**

```python
def safe_divide(a, b):
    try:
        result = a / b
    except ZeroDivisionError:
        return None, "Division by zero"
    except TypeError as e:
        return None, f"Type error: {e}"
    else:
        return result, None
    finally:
        print("Division attempt finished")
```

### Day 13 Practice / Challenges (aim 30–40 solved)

**Level 1**

1. Safe integer input function (keep asking until valid)
2. Safe dictionary get with default (try-except version)
3. Safe list index access (return None if out of range)
4. Safe file reader – return content or empty string
5. Function that raises ValueError if age < 0

**Level 2**

6. Custom `InvalidPhoneNumberError` – check 10 digits & starts 6–9
7. Safe division function returning tuple (result, error_message)
8. Try to open file – if not found create it with “Created on [date]”
9. Safe JSON parse function (later we learn json module)
10. Function that retries 3 times if network-like error (simulate with random)

**Level 3 – Realistic**

11. Safe withdraw from bank balance dict
12. Safe calculator supporting + - * / with proper errors
13. Function to read config file – fallback to defaults if missing/corrupt
14. Validate user registration data (name, email, password, age)
15. Safe CSV reader skeleton (handle missing file, bad rows)

**Level 4 – Combined & Mini-projects**

16. Robust number guessing game (handle invalid inputs gracefully)
17. Simple ATM menu (balance check, deposit, withdraw – all error-safe)
18. File processor: read, transform, write – handle all I/O errors
19. Safe API call simulator (randomly raise connection/time-out errors)
20. Custom exception hierarchy for a small inventory system

**Your Day 13 Cheat-sheet essentials**

- `try` → `except` → `else` → `finally` order
- Specific exceptions before general
- `as e` to capture exception object
- `raise` to throw, `raise ... from e` to chain
- `else` = success path, `finally` = cleanup
- EAFP vs LBYL – prefer EAFP in Python
- Never bare `except:` or silent failures
- Custom exceptions inherit from `Exception` (or more specific)
- Use `finally` for resource cleanup (files, connections)

Tomorrow (Day 14) we usually move to **File Handling** in depth  
→ text files, `with` statement, reading lines, writing, csv module, json module, pathlib intro

Exceptions are **not** errors in your logic — they are **expected abnormal situations**.  
Learn to anticipate them, handle them gracefully, and let them crash loudly when they represent real bugs.

Go break your previous days’ code on purpose.  
Input strings where numbers expected.  
Delete files before opening.  
Pass None to functions expecting lists.  
Then add proper handling.

See you tomorrow — you're getting very close to writing real, robust Python programs! 🚀
===========================
**Day 14 – File Handling**  
(10-hour deep session – file handling is a core skill for real-world Python: reading data, saving results, logging, configuration, reports, CSVs, JSON, etc.)

Today we learn to **read from** and **write to** files safely and efficiently.  
We’ll focus on **text files** (`.txt`, `.csv`, `.json`) because they are most common for beginners.  
We also cover the **with** statement (context manager), file modes, and best practices.

**Suggested 10-hour plan**  
- 2 h      theory + typing every example (create & modify real files)  
- 4–5 h    experimentation: read/write wrong modes, forget to close, append vs write, large files, line-by-line vs whole  
- 2 h      building small file-based programs  
- 1.5–2 h  Week-2 revision + solving 25–40 problems + mini-project  
- Rest      cheat-sheet, folder structure, common file handling bugs list

### 1. File Modes – The Most Important Table (memorize this!)

| Mode | Description                                      | File Exists?          | File Created? | Cursor Position | Use Case                                  |
|------|--------------------------------------------------|-----------------------|---------------|-----------------|-------------------------------------------|
| `r`  | Read only                                        | Yes → ok              | No            | Beginning       | Reading existing files                    |
| `w`  | Write only (truncates file if exists)            | Yes → overwrites      | Yes           | Beginning       | Creating/overwriting files                |
| `a`  | Append (write at end)                            | Yes → appends         | Yes           | End             | Adding logs, appending data               |
| `r+` | Read & write                                     | Yes → ok              | No            | Beginning       | Reading & modifying existing file         |
| `w+` | Read & write (truncates if exists)               | Yes → overwrites      | Yes           | Beginning       | Rare – usually prefer `r+` or `a+`        |
| `a+` | Append & read (creates if not exists)            | Yes → appends         | Yes           | End             | Reading logs + appending                  |

**Important notes**  
- `+` enables both reading & writing  
- `b` (binary) suffix: `rb`, `wb`, `ab` → for images, videos, pickled data  
- Default is text mode (`r`, `w`, `a`)

### 2. Reading Files – Safest Way: `with` statement

```python
# Read entire file as string
with open("notes.txt", "r", encoding="utf-8") as file:
    content = file.read()
    print(content)

# Read line by line (memory efficient for large files)
with open("data.txt", "r", encoding="utf-8") as f:
    for line in f:
        print(line.strip())          # strip removes \n

# Read all lines into list
with open("names.txt", "r") as f:
    lines = f.readlines()           # ['Alice\n', 'Bob\n', ...]
    print(lines)
```

**Best practice: always use `with` + `encoding="utf-8"`**

```python
# Old dangerous style – don't do this!
# f = open("file.txt")
# content = f.read()
# f.close()   # easy to forget
```

### 3. Writing Files

```python
# Write – overwrites if file exists
with open("output.txt", "w", encoding="utf-8") as f:
    f.write("Hello, world!\n")
    f.write("This is line 2.\n")

# Write multiple lines at once
lines = ["Line 1\n", "Line 2\n", "Line 3\n"]
with open("multi.txt", "w") as f:
    f.writelines(lines)
```

### 4. Append Mode – For logs, adding data

```python
# Append – adds to end without deleting existing content
with open("log.txt", "a", encoding="utf-8") as log:
    log.write(f"User logged in at {datetime.now()}\n")
```

**Common pattern – append with timestamp**

```python
from datetime import datetime

def log_message(msg):
    with open("app.log", "a", encoding="utf-8") as f:
        timestamp = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
        f.write(f"[{timestamp}] {msg}\n")
```

### 5. Working with Text Files – Realistic Examples

**Example 1 – Simple note taker**

```python
def add_note(note):
    with open("notes.txt", "a", encoding="utf-8") as f:
        f.write(note + "\n")
    print("Note added!")

add_note("Buy groceries")
add_note("Call mom")
```

**Example 2 – Read & count words**

```python
def count_words(filename):
    try:
        with open(filename, "r", encoding="utf-8") as f:
            text = f.read()
        words = text.split()
        return len(words)
    except FileNotFoundError:
        return 0

print(count_words("story.txt"))   # 0 if file missing
```

**Example 3 – Copy file**

```python
def copy_file(source, destination):
    with open(source, "r", encoding="utf-8") as src:
        content = src.read()
    with open(destination, "w", encoding="utf-8") as dest:
        dest.write(content)
```

### 6. Week-2 Revision + Mini Project (very important – spend good time)

**Quick Week-2 Recap Checklist**

- **Day 8**: if/elif/else, logical chaining, truthy/falsy
- **Day 9**: for/while, range, enumerate, break/continue/else
- **Day 10**: functions, parameters, defaults, return, mutable defaults trap
- **Day 11**: *args/**kwargs, lambda, map/filter/reduce, scope (LEGB)
- **Day 12**: modules/packages, built-ins (math/random/datetime), venv/pip
- **Day 13**: try/except/else/finally, custom exceptions, EAFP
- **Day 14**: file modes, with statement, read/write/append, encoding

**Mini Project – File-based Contact Book**  
Build a simple console-based contact manager that saves/loads data to a text file.

**Features to implement (start simple, add one by one)**

1. Add contact (name, phone, email, city)
2. View all contacts
3. Search by name (partial match)
4. Delete contact by name
5. Save contacts to `contacts.txt` on exit
6. Load contacts when program starts

**Bonus enhancements**  
- Use dict: name → {"phone": ..., "email": ..., "city": ...}
- Handle duplicates / invalid phone
- Add menu loop (while True + input choices)
- Error handling: file not found, invalid input
- Sort contacts alphabetically when displaying

**Starter skeleton**

```python
contacts = {}

def load_contacts():
    try:
        with open("contacts.txt", "r", encoding="utf-8") as f:
            for line in f:
                if line.strip():
                    name, phone, email, city = line.strip().split("|")
                    contacts[name] = {"phone": phone, "email": email, "city": city}
    except FileNotFoundError:
        pass

def save_contacts():
    with open("contacts.txt", "w", encoding="utf-8") as f:
        for name, info in contacts.items():
            f.write(f"{name}|{info['phone']}|{info['email']}|{info['city']}\n")

# Menu loop
load_contacts()
while True:
    print("\n1. Add  2. View  3. Search  4. Delete  5. Exit")
    choice = input("Choose: ")
    # implement each option...
```

### Day 14 Practice / Challenges (aim 25–40 solved)

**Level 1**

1. Write “Hello, Tanuku!” to `greeting.txt`
2. Read & print contents of any `.txt` file
3. Count lines in a file
4. Count words in a file (split())
5. Append current time to `log.txt` every run

**Level 2**

6. Copy one file to another
7. Read file & write reversed lines
8. Find & replace word in file → save to new file
9. Count frequency of each word (dict + file)
10. Merge two text files into one

**Level 3 – Realistic**

11. Simple todo list: add task, view, mark done (save to file)
12. Expense tracker: add amount+category, view total
13. Password manager skeleton (store site:password)
14. Read CSV-like file (name,age,city) → show average age
15. Backup file: copy with timestamp in name

**Level 4 – Mini-projects**

16. Build the contact book project above
17. Simple diary: write entry with date, view all
18. Word counter: input file → output most common words
19. File cleaner: remove empty lines from file
20. Log analyzer: count ERROR lines in log file

**Your Day 14 Cheat-sheet essentials**

- `with open(path, mode, encoding="utf-8") as f:`
- Modes: `r` (read), `w` (write/overwrite), `a` (append)
- `read()` → whole string, `readlines()` → list, `for line in f:`
- `write(str)`, `writelines(list_of_str)`
- Always use `encoding="utf-8"` for text files
- `with` auto-closes file (even on exception)
- Handle `FileNotFoundError`, `PermissionError`
- Use `pathlib` for modern path handling (later)

Tomorrow (Day 15) we usually go to **CSV & JSON Handling**  
→ `csv` module, `json` module, reading/writing structured data

You are now able to build file-based programs — this is a huge milestone!  
Real-world apps (data analysis, logs, configs, user data) all rely on file handling.

Create real files.  
Forget `with` → see leaks.  
Write in wrong mode → lose data.  
Then fix it properly.

Keep the streak alive — you're doing amazing! 🚀
==================================
