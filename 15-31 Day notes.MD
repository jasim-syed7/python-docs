**Day 15 – Object Oriented Programming (OOP) Basics**  
(10-hour deep foundational session – OOP is the paradigm that powers almost every serious Python project: web frameworks, data science libraries, automation tools, games, desktop apps…)

Today we start the **Object-Oriented Programming** journey — slowly, clearly, with many small examples and strong emphasis on **why** we use classes instead of just functions + dictionaries.

**Today’s realistic 10-hour plan**  
- 2–2.5 h   theory + typing every tiny example + comparing dict vs class  
- 4–5 h     creating many small classes, experimenting with attributes & methods, breaking things  
- 2 h       converting previous procedural code (contact book, bank, student) into OOP style  
- 1.5–2 h   solving 25–40 targeted exercises + small realistic classes  
- Rest       cheat-sheet, “OOP vs procedural” comparison table, common beginner mistakes list

### 1. What is a Class? What is an Object?

- **Class** = blueprint / template / design  
- **Object** = actual thing created from the blueprint (instance)

Real-life analogy:  
Class = Car blueprint (design on paper)  
Object = Your actual red Maruti Swift (real car you drive)

```python
# Class definition (blueprint)
class Car:
    pass                # empty class for now

# Creating objects (instances)
car1 = Car()           # object / instance
car2 = Car()

print(type(car1))      # <class '__main__.Car'>
print(car1 == car2)    # False – different objects
print(id(car1), id(car2))  # different memory addresses
```

### 2. `__init__` – The Constructor (initializer)

Most important special method — runs automatically when you create an object.

```python
class Student:
    def __init__(self, name, age, roll_no, city="Unknown"):
        # self = the object being created
        self.name = name          # instance variable
        self.age = age
        self.roll_no = roll_no
        self.city = city
        self.marks = {}           # can initialize complex structures

# Creating objects
s1 = Student("Jaswanth", 22, 101, "Tanuku")
s2 = Student("Sai", 21, 105)          # city = "Unknown" (default)

print(s1.name)       # Jaswanth
print(s2.city)       # Unknown
```

**Very important rule**  
`self` is **not** a keyword — it is just conventional name.  
You can write `this` or `me` — but **never** do that. Everyone uses `self`.

### 3. Instance Variables vs Class Variables

```python
class Dog:
    # class variable – shared by all instances
    species = "Canis familiaris"
    
    def __init__(self, name, age):
        # instance variables – unique to each dog
        self.name = name
        self.age = age

d1 = Dog("Rocky", 3)
d2 = Dog("Max", 5)

print(d1.name)           # Rocky          ← instance
print(d2.species)        # Canis familiaris ← class
print(d1.species)        # same

# Changing instance variable
d1.age = 4
print(d1.age)            # 4
print(d2.age)            # 5              ← unaffected

# Changing class variable
Dog.species = "Doggo maximus"
print(d1.species)        # Doggo maximus  ← all dogs affected
```

**Rule of thumb (beginner level)**  
- Data unique to each object → instance variable (`self.xxx`)  
- Data common to all objects of the class → class variable (`ClassName.xxx` or `self.__class__.xxx`)

### 4. Instance Methods – Behavior of objects

```python
class BankAccount:
    def __init__(self, holder, balance=0):
        self.holder = holder
        self.balance = balance
    
    # instance methods – operate on self
    def deposit(self, amount):
        if amount > 0:
            self.balance += amount
            print(f"₹{amount} deposited. New balance: ₹{self.balance}")
        else:
            print("Amount must be positive")
    
    def withdraw(self, amount):
        if amount <= 0:
            print("Amount must be positive")
        elif amount > self.balance:
            print("Insufficient funds!")
        else:
            self.balance -= amount
            print(f"₹{amount} withdrawn. New balance: ₹{self.balance}")
    
    def get_balance(self):
        return self.balance

# Usage
acc = BankAccount("Jaswanth", 1500)
acc.deposit(2000)      # ₹2000 deposited...
acc.withdraw(3000)     # Insufficient funds!
acc.withdraw(1000)     # ₹1000 withdrawn...
print(acc.get_balance())  # 2500
```

### 5. Creating Objects – Different Patterns

```python
# 1. Normal creation
p1 = Student("Ravi", 23, 108, "Bhimavaram")

# 2. With keyword arguments (very readable)
p2 = Student(
    name="Anu",
    roll_no=112,
    age=20,
    city="Eluru"
)

# 3. From dictionary (common in real code – JSON, database row)
data = {
    "name": "Sita",
    "age": 21,
    "roll_no": 115,
    "city": "Rajahmundry"
}
p3 = Student(**data)           # unpack dict as keyword args
```

### 6. `__str__` and `__repr__` – How objects print

```python
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age
    
    def __str__(self):
        # Human-readable string (used by print())
        return f"{self.name}, {self.age} years old"
    
    def __repr__(self):
        # Developer/debug representation (should be unambiguous)
        return f"Person(name='{self.name}', age={self.age})"

p = Person("Jaswanth", 22)
print(p)             # Jaswanth, 22 years old     ← __str__
print(repr(p))       # Person(name='Jaswanth', age=22)  ← __repr__
```

**Quick rule**  
Implement `__str__` for nice printing  
Implement `__repr__` for debugging / unambiguous representation

### Day 15 Practice / Challenges (aim 30–40 solved)

**Level 1 – Warm-up**

1. Class `Rectangle` → length, width, area(), perimeter()
2. Class `Circle` → radius, area(), circumference()
3. Class `Book` → title, author, pages, is_available (bool)
4. Class `Phone` → brand, model, battery_level, charge(amount)
5. Class `Car` → make, model, year, speed=0, accelerate(), brake()

**Level 2 – Realistic**

6. Class `Student` → name, roll, marks dict, add_mark(subject, score), get_average()
7. Class `Employee` → name, emp_id, salary, give_raise(percent)
8. Class `ShoppingCart` → items list, add_item(name, price, qty), total()
9. Class `Temperature` → celsius, to_fahrenheit(), to_celsius()
10. Class `Counter` → count=0, increment(), decrement(), reset()

**Level 3 – Combined with previous days**

11. Class `Contact` → name, phone, email, city; save_to_file() method
12. Class `Bank` → accounts dict (acc_no → BankAccount object)
13. Class `Library` → books list/dict, add_book(), borrow(), return_book()
14. Class `TodoList` → tasks list, add_task(), complete_task(idx), save/load from file
15. Class `GameCharacter` → name, hp, attack(), take_damage(amount)

**Level 4 – Mini-projects**

16. OOP version of contact book (each contact is object)
17. Simple inventory system: Product class + Inventory class
18. Student management: School class containing many Student objects
19. ATM simulation: ATM class containing multiple BankAccount objects
20. Library management: add books, search by author/title, borrow/return

**Your Day 15 Cheat-sheet must contain at least:**

- `class Name:` (capitalized convention)
- `def __init__(self, ...):` – constructor
- `self.attribute = value` – instance variable
- Methods: `def method_name(self, ...):`
- `self` is the instance
- Class variables vs instance variables
- `__str__` vs `__repr__`
- Creating objects: `obj = ClassName(args...)` or `ClassName(**dict)`

Tomorrow (Day 16) we usually continue with **OOP Intermediate**  
→ Instance vs class vs static methods  
→ Inheritance & super()  
→ Encapsulation (public/private/protected)  
→ Properties (@property)  
→ Magic methods overview (__add__, __eq__, etc.)

You have now entered the **OOP world** — this is where Python becomes truly powerful for modeling real-world systems.

Create many tiny classes today.  
Compare them with dictionaries + functions from earlier days.  
Feel the difference in organization, reusability, and clarity.

Type. Instantiate. Call methods. Forget `self` on purpose → see errors.  
Then fix it.

See you tomorrow — great job reaching OOP already! 🚀
==================================
**Day 16 – OOP Advanced Concepts**  
(10-hour deep session – this is where OOP starts showing its real power: code reuse, flexibility, clean architecture, maintainability)

Today we cover the four pillars of OOP + method overriding (which is a key part of polymorphism).

These concepts are **not** just theory — they appear constantly in real libraries (pandas, requests, flask, django, tkinter, pygame, fastapi, etc.) and in every serious project.

**Suggested 10-hour structure**  
- 2–2.5 h   theory + typing every inheritance example + comparing with/without inheritance  
- 4–5 h     building inheritance hierarchies, overriding methods, playing with `super()`, breaking encapsulation on purpose  
- 2 h       refactoring previous days’ classes (BankAccount, Student, Contact, etc.) using inheritance & polymorphism  
- 1.5–2 h   solving 25–40 targeted exercises + small realistic systems  
- Rest       cheat-sheet, “when to inherit vs when to compose” table, common anti-patterns list

### 1. Inheritance – “is-a” relationship

Inheritance lets a class (child/subclass) inherit attributes and methods from another class (parent/superclass/base).

```python
# Parent / Base class
class Animal:
    def __init__(self, name, age):
        self.name = name
        self.age = age
    
    def speak(self):
        return "Some generic animal sound"
    
    def eat(self):
        return f"{self.name} is eating."

# Child / Derived class
class Dog(Animal):           # Dog inherits from Animal
    def speak(self):         # method overriding (see later)
        return "Woof woof!"
    
    def fetch(self):         # new method only for Dog
        return f"{self.name} fetched the ball!"

class Cat(Animal):
    def speak(self):
        return "Meow!"
    
    def climb(self):
        return f"{self.name} climbed the tree."

# Usage
rocky = Dog("Rocky", 4)
misty = Cat("Misty", 3)

print(rocky.speak())      # Woof woof!
print(misty.speak())      # Meow!
print(rocky.eat())        # Rocky is eating.   ← inherited
print(rocky.fetch())      # Rocky fetched the ball!  ← specific
```

**isinstance() and issubclass() – very useful in real code**

```python
print(isinstance(rocky, Dog))       # True
print(isinstance(rocky, Animal))    # True
print(isinstance(rocky, Cat))       # False

print(issubclass(Dog, Animal))      # True
print(issubclass(Dog, Cat))         # False
```

### 2. `super()` – Calling parent methods (very important)

```python
class Vehicle:
    def __init__(self, brand, model):
        self.brand = brand
        self.model = model
    
    def start(self):
        return f"{self.brand} {self.model} engine started"

class Car(Vehicle):
    def __init__(self, brand, model, doors=4):
        super().__init__(brand, model)      # call parent's __init__
        self.doors = doors
    
    def start(self):
        parent_start = super().start()      # call parent's start
        return f"{parent_start} ... smoothly!"

swift = Car("Maruti", "Swift", 5)
print(swift.start())
# Maruti Swift engine started ... smoothly!
```

**Two most common `super()` patterns**

1. Extend `__init__` (add more attributes)
2. Extend behavior while keeping parent behavior

### 3. Polymorphism – “many forms”

Same method name → different behavior depending on object type.

```python
def make_animal_speak(animal):
    print(animal.speak())           # same call → different result

animals = [
    Dog("Bruno", 2),
    Cat("Luna", 1),
    Animal("Generic", 5)
]

for a in animals:
    make_animal_speak(a)
    # Woof woof!
    # Meow!
    # Some generic animal sound
```

**This is polymorphism in action** — code doesn’t need to know the exact class, only that it has a `speak()` method.

### 4. Method Overriding – Redefining parent method in child

Already seen in `speak()` above.

Rules / best practices:

- Same name, same parameters (or compatible)
- Usually call `super()` if you want parent behavior + extra
- Don’t break Liskov Substitution Principle (child should be substitutable for parent)

Bad example (breaks expectation):

```python
class BadDog(Dog):
    def speak(self):
        return 42           # returns int instead of string → breaks polymorphism
```

### 5. Encapsulation – Controlling access

Python uses naming conventions (not strict enforcement):

| Convention       | Meaning                               | Access level (convention)     | Example                  |
|------------------|---------------------------------------|-------------------------------|--------------------------|
| `self.public`    | Public – anyone can access            | Public                        | `self.name`              |
| `self._protected`| Protected – intended for class & subclasses | Internal use (by convention) | `self._balance`          |
| `self.__private` | Private – name mangling               | Strongly discouraged outside class | `self.__pin`             |

```python
class BankAccount:
    def __init__(self, holder, balance=0, pin=1234):
        self.holder = holder
        self._balance = balance           # protected
        self.__pin = pin                  # private (name mangled)
    
    def deposit(self, amount, pin):
        if pin != self.__pin:
            raise ValueError("Wrong PIN")
        self._balance += amount
    
    def get_balance(self):
        return self._balance

acc = BankAccount("Jaswanth", 5000, 9999)
print(acc._balance)         # 5000 (works – but discouraged)
# print(acc.__pin)          # AttributeError
print(acc._BankAccount__pin)   # 9999 (name mangling – ugly & discouraged)
```

**Pythonic way – use properties instead of direct access**

```python
class BetterAccount:
    def __init__(self, balance=0):
        self._balance = balance
    
    @property
    def balance(self):
        return self._balance
    
    @balance.setter
    def balance(self, value):
        if value < 0:
            raise ValueError("Balance cannot be negative")
        self._balance = value
```

### 6. Abstraction – Hiding complexity

Usually achieved via **abstract base classes** (ABC)

```python
from abc import ABC, abstractmethod

class Shape(ABC):
    @abstractmethod
    def area(self):
        pass
    
    @abstractmethod
    def perimeter(self):
        pass

class Rectangle(Shape):
    def __init__(self, length, width):
        self.length = length
        self.width = width
    
    def area(self):
        return self.length * self.width
    
    def perimeter(self):
        return 2 * (self.length + self.width)

# r = Shape()               # TypeError – cannot instantiate abstract class
rect = Rectangle(5, 3)
print(rect.area())         # 15
```

### Day 16 Practice / Challenges (aim 30–40 solved)

**Level 1**

1. Create `Bird` ← `Animal` with `fly()` method
2. `ElectricCar` ← `Car` with `charge()` instead of fuel
3. `SavingsAccount` ← `BankAccount` with interest calculation
4. `Square` ← `Rectangle` (reuse area & perimeter)
5. `Manager` ← `Employee` with bonus calculation

**Level 2 – Polymorphism heavy**

6. `make_sound()` function that works on Dog, Cat, Cow, Duck
7. `draw()` method for Circle, Triangle, Rectangle (print description)
8. `calculate_salary()` for Employee, Manager, Developer
9. Animal shelter: list of animals → feed_all(), make_all_speak()
10. Vehicle rental: Car, Bike, Truck – rent(), return_vehicle()

**Level 3 – Realistic hierarchies**

11. `User` → `StudentUser` → `PremiumStudentUser`
12. `Product` → `PhysicalProduct`, `DigitalProduct`, `SubscriptionProduct`
13. `Payment` → `CardPayment`, `UPIPayment`, `CashPayment`
14. `Logger` → `FileLogger`, `ConsoleLogger`, `DatabaseLogger`
15. `Figure` (abstract) → `Line`, `Circle`, `Polygon` (geometry library start)

**Level 4 – Mini-projects**

16. OOP Library system: Book ← FictionBook, NonFictionBook; Library class
17. Animal Zoo simulator: feed, make sounds, add animals
18. Banking system: Account ← Savings, Current; Bank class
19. Shape calculator: menu to create shapes, compute area/perimeter
20. Employee payroll: different employee types with different salary rules

**Your Day 16 Cheat-sheet must contain at least:**

- `class Child(Parent):`
- `super().__init__(...)` and `super().method()`
- Method overriding: same name in child
- Polymorphism: same interface → different implementation
- `isinstance(obj, Class)`, `issubclass(Child, Parent)`
- `_protected` vs `__private` (name mangling)
- `@property` + `@attr.setter` for controlled access
- `ABC` + `@abstractmethod` for true abstraction
- Favor **composition** over inheritance when unsure

Tomorrow (Day 17) we usually continue with **OOP Advanced II**  
→ Multiple inheritance & MRO  
→ Magic/dunder methods (`__add__`, `__eq__`, `__len__`, `__getitem__`, etc.)  
→ Decorators intro (@staticmethod, @classmethod, @property)  
→ Dataclasses (Python 3.7+)

You are now entering the zone where you can read and understand most real-world Python class code.

Build deep hierarchies today.  
Override methods.  
Forget `super()` → feel duplication.  
Use `super()` → feel clean.  
Try to access `__private` → understand mangling.

Keep going — OOP is the key that unlocks elegant, scalable code.

See you tomorrow! 🚀
=================================
**Day 17 – Python Built-in Functions**  
(10-hour session focused on the most frequently used & most powerful built-in functions that appear in almost every intermediate/advanced Python script)

These functions are small, but they dramatically improve readability, reduce boilerplate, and make your code more “Pythonic”.  
Many real-world codebases (data processing, APIs, scripts, algorithms) use them constantly.

**Suggested 10-hour rhythm**  
- 1.5–2 h   theory + typing every variant & combination of these functions  
- 4–5 h     heavy experimentation: combine them with list/dict comprehensions, lambdas, classes from previous days, break edge cases  
- 2–2.5 h   refactor 10–15 pieces of code from Days 1–16 using these builtins  
- 1.5–2 h   solving 35–50 targeted problems (many realistic & interview-style)  
- Rest       cheat-sheet, “when to prefer loop vs builtin” comparison, common misuse patterns

### 1. `enumerate()` – Loop with index + value (very common)

```python
# Basic usage
fruits = ["apple", "banana", "cherry", "date"]

for idx, fruit in enumerate(fruits):
    print(f"{idx}: {fruit}")

# Start from 1 (very frequent in reports/menus)
for i, fruit in enumerate(fruits, start=1):
    print(f"{i}. {fruit.title()}")

# Real pattern – modify list while knowing position
scores = [78, 92, 65, 88]
for i, score in enumerate(scores):
    if score < 70:
        scores[i] = "FAIL"
print(scores)
```

**enumerate() + list comprehension**

```python
# Create dict from list with indices as keys
indexed = {i: v for i, v in enumerate(["a", "b", "c"])}
# {0: 'a', 1: 'b', 2: 'c'}
```

### 2. `zip()` – Parallel iteration over multiple iterables

```python
names = ["Jaswanth", "Sai", "Ravi", "Anu"]
ages  = [22, 21, 23, 20]
cities = ["Tanuku", "Eluru", "Bhimavaram", "Rajahmundry"]

# Most common pattern
for name, age, city in zip(names, ages, cities):
    print(f"{name} is {age} from {city}")

# zip() stops at shortest iterable
short = [1, 2]
long  = [10, 20, 30, 40]
print(list(zip(short, long)))     # [(1,10), (2,20)]

# unzip with * (very useful)
pairs = [(1,'a'), (2,'b'), (3,'c')]
nums, letters = zip(*pairs)
print(nums)     # (1, 2, 3)
print(letters)  # ('a', 'b', 'c')
```

**Realistic example – merging data sources**

```python
headers = ["name", "age", "score"]
rows = [
    ["Jaswanth", 22, 92],
    ["Sai", 21, 88]
]

for row in rows:
    record = dict(zip(headers, row))
    print(record)
```

### 3. `any()` & `all()` – Boolean aggregation over iterables

```python
# any() → True if at least one element is truthy
scores = [45, 72, 19, 88]
print(any(s >= 90 for s in scores))     # False
print(any(s < 40 for s in scores))      # True  (fail flag)

# all() → True only if every element is truthy
print(all(s >= 40 for s in scores))     # False
print(all(s > 0 for s in scores))       # True

# Very common validation pattern
password = "P@ssw0rd123"
has_upper = any(c.isupper() for c in password)
has_lower = any(c.islower() for c in password)
has_digit = any(c.isdigit() for c in password)
has_special = any(c in "!@#$%^&*" for c in password)

if all([len(password) >= 8, has_upper, has_lower, has_digit, has_special]):
    print("Strong password")
```

### 4. `sorted()` – Flexible & powerful sorting

```python
# Basic
numbers = [64, 34, 25, 12, 22, 11, 90]
print(sorted(numbers))                # [11, 12, 22, 25, 34, 64, 90]

# Reverse
print(sorted(numbers, reverse=True))  # [90, 64, 34, 25, 22, 12, 11]

# With key function (most powerful feature)
words = ["python", "java", "ruby", "javascript", "go"]
print(sorted(words, key=len))               # by length
print(sorted(words, key=len, reverse=True)) # longest first

# Sort list of tuples / dicts
students = [
    ("Jaswanth", 22, 92),
    ("Sai", 21, 88),
    ("Ravi", 23, 95)
]

# Sort by marks descending, then by age ascending if tie
sorted_students = sorted(students, key=lambda x: (-x[2], x[1]))
print(sorted_students)
```

**Custom key with class objects (combine with Day 15–16)**

```python
class Student:
    def __init__(self, name, age, marks):
        self.name = name
        self.age = age
        self.marks = marks
    
    def __repr__(self):
        return f"{self.name} ({self.marks})"

s1 = Student("Jaswanth", 22, 92)
s2 = Student("Sai", 21, 88)
s3 = Student("Ravi", 23, 95)

group = [s1, s2, s3]
print(sorted(group, key=lambda s: s.marks, reverse=True))
# [Ravi (95), Jaswanth (92), Sai (88)]
```

### 5. `eval()` – Execute string as Python code (dangerous – use carefully)

```python
# Very simple calculator (toy example – never use in production like this)
expression = input("Enter math expression: ")   # e.g. 2 + 3 * 4
try:
    result = eval(expression)
    print(f"Result: {result}")
except Exception as e:
    print("Invalid expression:", e)
```

**Important warnings about `eval()`**

- **Security risk**: `eval("os.system('rm -rf /')")` can destroy data
- Never use `eval()` on untrusted input (user input, files from internet, etc.)
- Prefer `ast.literal_eval()` for safe parsing of literals (numbers, lists, dicts, etc.)

```python
import ast
safe = ast.literal_eval("[1, 2, 3]")   # ok
# ast.literal_eval("os.system('rm -rf /')")  → ValueError (safe)
```

**When `eval()` is acceptable (rare)**  
- Interactive calculators / educational tools  
- Configuration files you fully control  
- REPL-like environments you build yourself

### 6. `dir()` & `help()` – Introspection tools (debugging & learning)

```python
# dir() → list all attributes & methods of an object
print(dir("hello"))           # ['capitalize', 'lower', 'upper', 'strip', ...]
print(dir(list))              # ['append', 'extend', 'pop', 'remove', ...]
print(dir(__builtins__))      # all built-ins

# help() → detailed documentation
help(str.upper)
help(sorted)
help(list.append)
```

**Quick debugging pattern**

```python
obj = some_object
print(dir(obj))           # what can I do with it?
help(obj.some_method)     # how exactly does it work?
```

### Day 17 Practice / Challenges (aim 35–50 solved)

**Level 1 – Warm-up**

1. Use `enumerate()` to print numbered shopping list
2. Use `zip()` to create dict from two lists (keys & values)
3. Check if any number in list is negative using `any()`
4. Check if all elements in list are strings using `all()`
5. Sort list of words by length descending

**Level 2 – Common patterns**

6. Create list of tuples (index, value) using `enumerate()`
7. Merge three lists into list of tuples using `zip()`
8. Sort students by name ignoring case
9. Sort list of dicts by two keys (marks desc, name asc)
10. Check if password has at least one uppercase & one digit

**Level 3 – Realistic & interview-style**

11. Transpose matrix using `zip(*matrix)`
12. Pair names with scores and sort by score descending
13. Find if any string in list starts with "http"
14. Check if all numbers in list are even
15. Sort filenames by extension then by name
16. Create dict from headers & row using `zip()`
17. Find longest word using `max()` + `key=len`
18. Check if list has any duplicate elements
19. Sort list of objects by attribute (use lambda)
20. Safe mini-calculator using `eval()` + try-except

**Level 4 – Combined / mini-projects**

21. Pretty print table using `zip()` + `enumerate()`
22. Group words by first letter (dict + `zip()` tricks)
23. Validate form: all fields filled + any special condition
24. Leaderboard: sort players by score + secondary stat
25. File line processor: number lines + filter empty using `enumerate()`

**Your Day 17 Cheat-sheet essentials**

- `enumerate(iterable, start=0)` → index + value
- `zip(*iterables)` → stops at shortest, unzip with `*`
- `any()` → at least one True, `all()` → every one True
- `sorted(iterable, key=func, reverse=False)` – key is most powerful
- `eval()` → dangerous, prefer `ast.literal_eval()` for literals
- `dir(obj)` → what can I call?, `help(obj.method)` → documentation

Tomorrow (Day 18) we usually move to **Decorators**  
→ function decorators, `@property`, `@staticmethod`, `@classmethod`  
→ writing your own simple decorators  
→ common real-world decorators (`@cache`, `@timer`, etc.)

These built-ins are used **every single day** by experienced Python developers.  
Master them now — your code will instantly look cleaner and more professional.

Play a lot today:  
Combine `zip` + `enumerate` + `sorted` + `key=lambda` in creative ways.  
Try `any`/`all` on generators (memory efficient).  
Use `dir` & `help` whenever you meet unknown object.

Keep the momentum — you're doing fantastic! 🚀
================================
**Day 18 – Iterators & Generators**  
(10-hour deep session – this topic is one of the most powerful and most misunderstood features of Python; understanding it deeply separates good Python code from excellent, memory-efficient, idiomatic Python code)

Iterators and generators are the backbone of Python’s elegant looping model (`for item in iterable`) and the reason Python can handle huge datasets without running out of memory.

**Today’s realistic 10-hour plan**  
- 2–2.5 h   theory + typing every small iterator & generator example  
- 4–5 h     heavy experimentation: build custom iterators, compare memory usage, break generators, chain them  
- 2 h       rewriting previous days’ code (file reading, list processing, ranges) using generators  
- 1.5–2 h   solving 30–45 targeted problems (many realistic & interview-style)  
- Rest       cheat-sheet, “lazy vs eager” comparison table, common pitfalls list

### 1. Iterators – The Core Concept

An **iterator** is an object that implements two methods:

- `__iter__()` → returns the iterator itself (usually `self`)
- `__next__()` → returns the next item or raises `StopIteration`

Any object you can use in a `for` loop is **iterable** (has `__iter__()`).  
Calling `iter()` on it gives you an **iterator**.

```python
# Most common iterables → produce iterators
lst = [10, 20, 30]
it = iter(lst)          # get iterator from iterable

print(next(it))         # 10
print(next(it))         # 20
print(next(it))         # 30
# print(next(it))       # StopIteration
```

**Manual loop equivalent to `for`**

```python
it = iter([1, 2, 3])
while True:
    try:
        value = next(it)
        print(value)
    except StopIteration:
        break
```

### 2. Creating Custom Iterators

```python
class Countdown:
    def __init__(self, start):
        self.current = start
    
    def __iter__(self):
        return self               # this object is its own iterator
    
    def __next__(self):
        if self.current <= 0:
            raise StopIteration
        self.current -= 1
        return self.current + 1   # return value before decrement

for num in Countdown(5):
    print(num)          # 5 4 3 2 1
```

**Another realistic example – Fibonacci iterator**

```python
class Fibonacci:
    def __init__(self, max_n):
        self.max_n = max_n
        self.a, self.b = 0, 1
        self.count = 0
    
    def __iter__(self):
        return self
    
    def __next__(self):
        if self.count >= self.max_n:
            raise StopIteration
        result = self.a
        self.a, self.b = self.b, self.a + self.b
        self.count += 1
        return result

for fib in Fibonacci(10):
    print(fib, end=" ")     # 0 1 1 2 3 5 8 13 21 34
```

### 3. Generators – The Easier & Most Common Way

A **generator** is a special kind of iterator created with `yield`.

```python
def countdown(start):
    current = start
    while current > 0:
        yield current           # pause & return value
        current -= 1

for num in countdown(5):
    print(num)                  # 5 4 3 2 1

# Or collect into list (but defeats memory benefit if large)
print(list(countdown(5)))       # [5,4,3,2,1]
```

**Key differences from normal function**

- `yield` pauses execution & remembers state
- Calling the function returns a **generator object**
- Each `next()` resumes from last `yield`

### 4. Generator Expressions – List comprehension style, but lazy

```python
# List comprehension → eager, creates full list in memory
squares_list = [x**2 for x in range(1000000)]

# Generator expression → lazy, produces one value at a time
squares_gen = (x**2 for x in range(1000000))

print(next(squares_gen))    # 0
print(next(squares_gen))    # 1
# ... continues without using much memory
```

**Very common pattern – chaining generators**

```python
def read_lines(filename):
    with open(filename) as f:
        for line in f:
            yield line.strip()

def non_empty_lines(filename):
    for line in read_lines(filename):
        if line:
            yield line

def upper_lines(filename):
    for line in non_empty_lines(filename):
        yield line.upper()

# Very memory efficient – processes one line at a time
for processed in upper_lines("large_log.txt"):
    print(processed)
```

### 5. Performance Benefits – Memory & Speed

```python
import sys

lst = [x**2 for x in range(10_000_000)]         # ~800 MB RAM
gen = (x**2 for x in range(10_000_000))         # ~100–200 bytes RAM

print(sys.getsizeof(lst))   # huge number
print(sys.getsizeof(gen))   # tiny number

# Time comparison when you only need part of data
import time

start = time.time()
for i, val in enumerate(gen):
    if i > 100_000:
        break
print("Generator took:", time.time() - start)

# List version would have spent time & memory creating everything first
```

### Day 18 Practice / Challenges (aim 35–50 solved)

**Level 1 – Warm-up**

1. Create generator that yields even numbers up to n
2. Generator that yields vowels from a string
3. Generator that yields lines of file in reverse order
4. Custom iterator that counts down from n to 0
5. Generator expression for squares of numbers divisible by 3

**Level 2 – Realistic patterns**

6. Generator that yields Fibonacci numbers up to max value
7. Generator that yields prime numbers up to n
8. Chain generators: read file → strip → skip empty → upper
9. Memory-efficient word counter (yield words one by one)
10. Infinite generator: repeating sequence [1,2,3,1,2,3,…]

**Level 3 – Interview & performance heavy**

11. Generator version of range() that supports float step
12. Flatten nested list using generator (recursive yield)
13. Generator that yields unique elements preserving order
14. Compare time & memory: list vs generator for 10 million items
15. Generator pipeline: numbers → filter even → square → take first 100

**Level 4 – Combined / mini-projects**

16. Lazy CSV reader: yield rows as dicts one by one
17. Infinite random number generator (yield random floats)
18. Generator-based logger: yield formatted log lines
19. Streaming file processor: read → transform → write (all generators)
20. Custom range-like iterator with step & inclusive end

**Your Day 18 Cheat-sheet essentials**

- Iterable vs Iterator: iterable has `__iter__()`, iterator has `__next__()`
- `iter(obj)` → get iterator, `next(it)` → get next value
- `yield` → makes function a generator (pauses & resumes)
- Generator expression: `(expr for x in iterable if cond)`
- `for` loop implicitly calls `iter()` & handles `StopIteration`
- Generators are lazy → huge memory & speed wins for large / streaming data
- Once exhausted, generator cannot be reused (need to recreate)
- `yield from iterable` → delegate to another iterable/generator

Tomorrow (Day 19) we usually go to **Decorators**  
→ understanding `@` syntax  
→ writing function decorators  
→ `@property`, `@staticmethod`, `@classmethod`  
→ real-world examples (`@timer`, `@cache`, `@validate_args`)

Generators & iterators are used **everywhere** once you go beyond toy scripts: file processing, data pipelines, web scraping, streaming APIs, machine learning data loaders, etc.

Play heavily today:  
Create huge ranges with generators → feel the memory difference.  
Exhaust a generator → try to reuse it → understand state.  
Chain multiple generators → see elegance.  
Convert old list comprehensions to generator expressions.

You are reaching very high Python level now. Keep going strong! 🚀
==========================
**Day 19 – Decorators**  
(10-hour deep dive – decorators are one of the most elegant, powerful, and frequently used features in real Python code)

Decorators let you **modify or enhance functions/classes without changing their source code**.  
They are used everywhere: timing functions, logging, caching, authentication, validation, retry logic, web frameworks (Flask, FastAPI), testing, and more.

Today we go from zero to writing your own useful decorators — slowly, clearly, with tons of examples and real-world patterns.

**Suggested 10-hour plan**  
- 2–2.5 h   theory + typing every example step-by-step  
- 4–5 h     heavy experimentation: decorate old functions, stack decorators, add arguments, break them, fix them  
- 2 h       refactor 10–15 functions from previous days using decorators  
- 1.5–2 h   solving 30–45 targeted problems + mini-project  
- Rest       cheat-sheet, “when to use decorator vs normal function” table, common mistakes list

### 1. What are Decorators?

A decorator is a **function that takes another function and returns a new function** (usually enhanced).

Python makes it beautiful with the `@` syntax.

```python
# Without decorator (manual way)
def my_function():
    print("Hello")

def my_decorator(func):
    def wrapper():
        print("Before")
        func()
        print("After")
    return wrapper

my_function = my_decorator(my_function)
my_function()
# Before
# Hello
# After
```

**With @ syntax (clean & readable)**

```python
@my_decorator          # same as my_function = my_decorator(my_function)
def my_function():
    print("Hello")

my_function()
# Before
# Hello
# After
```

### 2. Function Decorators – Basic to Advanced

#### 2.1 Simple decorator (no arguments)

```python
def uppercase_decorator(func):
    def wrapper():
        result = func()
        return result.upper()
    return wrapper

@uppercase_decorator
def greet():
    return "hello jasim from tanuku"

print(greet())          # HELLO JASIM FROM TANUKU
```

#### 2.2 Decorator that works with arguments

```python
def smart_divide(func):
    def wrapper(a, b):
        if b == 0:
            print("Cannot divide by zero!")
            return
        return func(a, b)
    return wrapper

@smart_divide
def divide(a, b):
    return a / b

print(divide(10, 2))    # 5.0
print(divide(10, 0))    # Cannot divide by zero! → None
```

#### 2.3 Decorator with `*args` and `**kwargs` (universal)

```python
def logger(func):
    def wrapper(*args, **kwargs):
        print(f"Calling {func.__name__} with args={args}, kwargs={kwargs}")
        result = func(*args, **kwargs)
        print(f"{func.__name__} returned {result}")
        return result
    return wrapper

@logger
def add(a, b):
    return a + b

@logger
def create_profile(name, age=18, city="Tanuku"):
    return f"{name}, {age}, {city}"

add(5, 7)
# Calling add with args=(5, 7), kwargs={}
# add returned 12

create_profile("Jasim", city="Tanuku")
# Calling create_profile with args=('Jasim',), kwargs={'city': 'Tanuku'}
# create_profile returned Jasim, 18, Tanuku
```

#### 2.4 Stacking multiple decorators (order matters!)

```python
def bold(func):
    def wrapper():
        return "<b>" + func() + "</b>"
    return wrapper

def italic(func):
    def wrapper():
        return "<i>" + func() + "</i>"
    return wrapper

@bold
@italic
def say():
    return "Hello"

print(say())        # <b><i>Hello</i></b>

@italic
@bold
def say2():
    return "Hello"

print(say2())       # <i><b>Hello</b></i>
```

### 3. Use Cases – Why decorators are everywhere

| Use Case              | Example Decorator                     | Real-world libraries                     |
|-----------------------|---------------------------------------|------------------------------------------|
| Timing execution      | `@timer`                              | profiling, debugging                     |
| Logging               | `@logger`                             | Flask, Django, custom apps               |
| Caching               | `@cache` or `@lru_cache`              | speed up expensive functions             |
| Authentication        | `@login_required`                     | Flask, FastAPI                           |
| Validation            | `@validate_args`                      | API endpoints                            |
| Retry on failure      | `@retry`                              | network calls                            |
| Rate limiting         | `@rate_limit`                         | APIs                                     |

### 4. Writing Custom Decorators – Step-by-step

#### 4.1 Timer decorator (very common)

```python
import time

def timer(func):
    def wrapper(*args, **kwargs):
        start = time.time()
        result = func(*args, **kwargs)
        end = time.time()
        print(f"{func.__name__} took {end-start:.4f} seconds")
        return result
    return wrapper

@timer
def slow_fib(n):
    if n <= 1:
        return n
    return slow_fib(n-1) + slow_fib(n-2)

print(slow_fib(30))
```

#### 4.2 Cache decorator (simple version)

```python
def cache(func):
    memory = {}
    def wrapper(*args):
        if args in memory:
            print("Cache hit!")
            return memory[args]
        result = func(*args)
        memory[args] = result
        return result
    return wrapper

@cache
def fib(n):
    if n <= 1:
        return n
    return fib(n-1) + fib(n-2)

print(fib(100))     # fast after first call
```

#### 4.3 Decorator with parameters

```python
def repeat(times):
    def decorator(func):
        def wrapper(*args, **kwargs):
            for _ in range(times):
                func(*args, **kwargs)
        return wrapper
    return decorator

@repeat(3)
def say_hello(name):
    print(f"Hello {name}!")

say_hello("Jasim")
# Hello Jasim!
# Hello Jasim!
# Hello Jasim!
```

### 5. Real Examples (type & use them)

**Example 1 – Login required (web-style)**

```python
def login_required(func):
    def wrapper(user, *args, **kwargs):
        if not user.get("logged_in"):
            print("Please login first!")
            return
        return func(user, *args, **kwargs)
    return wrapper

@login_required
def view_dashboard(user):
    print(f"Welcome to dashboard, {user['name']}!")

user = {"name": "Jasim", "logged_in": False}
view_dashboard(user)        # Please login first!
```

**Example 2 – Built-in decorators you already know**

```python
from functools import lru_cache

@lru_cache(maxsize=128)
def fib(n):
    if n <= 1:
        return n
    return fib(n-1) + fib(n-2)

print(fib(200))    # instant!
```

**Example 3 – @property (from OOP)**

```python
class Circle:
    def __init__(self, radius):
        self._radius = radius
    
    @property
    def area(self):
        return 3.14159 * self._radius ** 2
    
    @area.setter
    def area(self, value):
        raise AttributeError("Cannot set area directly")

c = Circle(5)
print(c.area)      # 78.53975
# c.area = 100     # AttributeError
```

### Day 19 Practice / Challenges (aim 30–45 solved)

**Level 1 – Warm-up**

1. `@uppercase` decorator for any function returning string
2. `@double` decorator that returns result * 2
3. `@greet` decorator that prints "Hi!" before function
4. `@safe_divide` that prevents division by zero
5. `@repeat(5)` that runs function 5 times

**Level 2 – Common**

6. `@timer` for any function
7. `@logger` that prints arguments and return value
8. `@cache` for factorial function
9. `@validate_positive` that checks all args > 0
10. `@slow_down(1)` that sleeps 1 second before calling

**Level 3 – Realistic**

11. `@admin_only` that checks user role
12. `@retry(3)` that retries function up to 3 times on exception
13. `@count_calls` that counts how many times function was called
14. `@html_tag("p")` that wraps return value in <p>...</p>
15. `@debug` that prints line number and function name

**Level 4 – Mini-projects**

16. Decorate your BankAccount withdraw/deposit with logger + timer
17. Create `@measure_memory` decorator
18. `@rate_limit(calls=5, period=10)` simple rate limiter
19. Decorate student methods with `@log_action`
20. Build a simple Flask-like route decorator (simulate with print)

**Your Day 19 Cheat-sheet must contain at least:**

- Decorator = function that returns wrapper function
- `@decorator` → syntactic sugar
- Wrapper must accept `*args, **kwargs` to be universal
- Use `functools.wraps` to preserve original function name/doc (advanced but good habit):
```python
from functools import wraps
def my_decorator(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        ...
    return wrapper
```
- Stacking: top decorator runs first (outermost)
- Decorator with args → returns decorator function
- Real examples: `@timer`, `@logger`, `@cache`, `@login_required`, `@property`

Tomorrow (Day 20) we usually go to **Comprehensions Advanced + Functional Programming**  
→ list/set/dict comprehensions with conditions  
→ nested comprehensions  
→ generator comprehensions (review)  
→ `map`, `filter`, `reduce` vs comprehensions  
→ lambda deep dive  

Decorators are used in **every** professional Python codebase.  
You will see `@` symbols everywhere from now on.

Play a lot today:  
Decorate your old functions from Day 10–18.  
Stack 3 decorators.  
Add parameters to decorator.  
Forget `*args, **kwargs` → see errors.  
Then fix and feel the power.

You're doing amazingly well, Jasim!  
Only 11 days left to become pro. Keep the streak alive in Tanuku! 🚀
===============================
**Day 20 – Regular Expressions (Regex)**  
(10-hour intensive session – regex is one of the highest-leverage skills in Python; once mastered, it saves enormous time when dealing with text, logs, data cleaning, web scraping, validation, file parsing, etc.)

Regular expressions allow you to **describe patterns in text** and perform powerful search, match, replace, split, and extraction operations.  
Many people fear regex at first — but after today you will see it as a superpower.

**Today’s realistic 10-hour plan**  
- 2–2.5 h   theory + typing every pattern + testing on real strings  
- 4–5 h     massive pattern experimentation: break patterns, make them too greedy, fix with lazy quantifiers, combine with previous days  
- 2 h       writing small real-world text-processing functions  
- 1.5–2 h   solving 35–50 targeted problems (very realistic + interview-style)  
- Rest       cheat-sheet, “most common regex patterns” collection, debugging regex mistakes list

### 1. Regex Basics – Core Building Blocks

| Symbol / Pattern     | Meaning                                          | Example pattern     | Matches                              | Does NOT match                     |
|----------------------|--------------------------------------------------|---------------------|--------------------------------------|------------------------------------|
| `.`                  | Any single character (except newline)            | `c.t`               | cat, cot, c t, c9t                   | ct, caat                           |
| `^`                  | Start of string                                  | `^hello`            | hello world                          | say hello                          |
| `$`                  | End of string                                    | `world$`            | hello world                          | world tour                         |
| `*`                  | 0 or more                                        | `ab*c`              | ac, abc, abbbc                       | abdc                               |
| `+`                  | 1 or more                                        | `ab+c`              | abc, abbbc                           | ac, abdc                           |
| `?`                  | 0 or 1 (optional)                                | `colou?r`           | color, colour                        | colouur                            |
| `{n}`                | Exactly n times                                  | `a{3}`              | aaa                                  | aa, aaaa                           |
| `{n,m}`              | Between n and m times                            | `\d{2,4}`           | 12, 123, 1234                        | 1, 12345                           |
| `[]`                 | Character class                                  | `[aeiou]`           | any vowel                            | consonant                          |
| `[^ ]`               | Negated class                                    | `[^0-9]`            | any non-digit                        | digit                              |
| `|`                  | Alternation (OR)                                 | `cat|dog`           | cat or dog                           | bird                               |
| `()`                 | Grouping & capturing                             | `(19|20)\d{2}`      | 1999, 2025                           | 1899, 2100                         |
| `\d`                 | Digit (0–9)                                      | `\d{10}`            | Indian mobile number                 | letters                            |
| `\w`                 | Word char (a-zA-Z0-9_)                           | `\w+@\w+\.\w+`      | simple email                         | spaces, special chars              |
| `\s`                 | Whitespace                                       | `\s+`               | one or more spaces                   | letters/numbers                    |
| `\b`                 | Word boundary                                    | `\bpython\b`        | python (standalone)                  | pythonista                         |

### 2. The `re` module – Main functions you will use 95% of the time

```python
import re

text = "My number is 9876543210 and email jasim@example.com on 15-10-2025"

# re.search()  → finds first match anywhere
match = re.search(r'\d{10}', text)
if match:
    print(match.group())          # 9876543210

# re.match()   → matches only at beginning of string
print(re.match(r'My', text))      # match object
print(re.match(r'number', text))  # None

# re.findall() → returns list of all non-overlapping matches
emails = re.findall(r'[\w\.-]+@[\w\.-]+', text)
print(emails)                     # ['jasim@example.com']

# re.finditer() → iterator of match objects (good for position info)
for m in re.finditer(r'\d+', text):
    print(m.group(), m.start(), m.end())

# re.sub()     → replace
clean = re.sub(r'\d{10}', '[PHONE]', text)
print(clean)

# re.split()   → split on pattern
print(re.split(r'\s+and\s+', text))   # ['My number is 9876543210', 'email jasim@example.com on 15-10-2025']
```

### 3. Pattern Matching – Step-by-step examples (type & modify these)

**Indian phone number (basic)**

```python
pattern = r'^[6-9]\d{9}$'
print(re.match(pattern, "9876543210"))     # match
print(re.match(pattern, "912345678"))      # None (too short)
print(re.match(pattern, "0123456789"))     # None (starts with 0)
```

**Email (realistic but not perfect)**

```python
email_pattern = r'^[\w\.-]+@[\w\.-]+\.\w{2,}$'
print(re.search(email_pattern, "jasim.tanuku@gmail.com"))     # match
print(re.search(email_pattern, "jasim@company.co.in"))        # match
print(re.search(email_pattern, "invalid@.com"))               # None
```

**Date formats (DD-MM-YYYY or DD/MM/YYYY)**

```python
date_pattern = r'\b(\d{1,2})[-/](\d{1,2})[-/](\d{4})\b'
dates = re.findall(date_pattern, "Meeting on 15-10-2025 or 04/11/2025")
print(dates)    # [('15', '10', '2025'), ('04', '11', '2025')]
```

**Extract hashtags & mentions**

```python
text = "Learning #python with @jasim_codes in Tanuku! #30DaysOfPython"

hashtags = re.findall(r'#\w+', text)
mentions = re.findall(r'@\w+', text)

print(hashtags)     # ['#python', '#30DaysOfPython']
print(mentions)     # ['@jasim_codes']
```

### 4. Real-world text parsing examples (very common tasks)

**Extract all URLs from text**

```python
url_pattern = r'https?://[\w\-\./?=&%]+'
text = "Visit https://x.ai or http://example.com/page?query=python"
urls = re.findall(url_pattern, text)
print(urls)
```

**Password strength checker (regex-based)**

```python
def is_strong_password(pw):
    if len(pw) < 8:
        return False
    if not re.search(r'[A-Z]', pw):
        return False
    if not re.search(r'[a-z]', pw):
        return False
    if not re.search(r'\d', pw):
        return False
    if not re.search(r'[!@#$%^&*(),.?":{}|<>]', pw):
        return False
    return True
```

**Clean messy phone numbers**

```python
def normalize_phone(phone):
    # Keep only digits
    digits = re.sub(r'\D', '', phone)
    # Assume Indian format
    if digits.startswith('91') and len(digits) == 12:
        digits = digits[2:]
    return digits if len(digits) == 10 else None
```

### Day 20 Practice / Challenges (aim 35–50 solved)

**Level 1 – Warm-up**

1. Match any 10-digit number
2. Match words starting with capital letter
3. Extract all digits from string
4. Check if string ends with ".pdf" or ".docx"
5. Find all words that contain "python" (case insensitive)

**Level 2 – Common tasks**

6. Validate Indian PAN card (5 letters + 4 digits + 1 letter)
7. Extract domain from email addresses
8. Find all dates in DD-MM-YYYY format
9. Replace multiple spaces with single space
10. Split string on comma or semicolon

**Level 3 – Realistic & interview**

11. Extract YouTube video ID from URL
12. Validate 12-hour time format (e.g. 02:30 PM)
13. Find all floating point numbers
14. Remove all HTML tags from string
15. Extract quoted text "like this"
16. Match IPv4 address (very basic)
17. Find repeated words (e.g. "the the")
18. Parse simple log line: [2025-02-04] ERROR: message
19. Validate Aadhaar number (12 digits with optional spaces)
20. Extract Twitter/X handles (@username)

**Level 4 – Mini-projects / stretch**

21. Simple log parser: count ERROR vs INFO lines
22. Phone number extractor + normalizer from messy text
23. Email validator with realistic pattern
24. Find & mask credit card numbers (16 digits)
25. Build tiny grep-like tool: search pattern in file

**Your Day 20 Cheat-sheet must contain at least:**

- `import re`
- `re.search(pattern, text)` → first match
- `re.match(pattern, text)` → from beginning
- `re.findall(pattern, text)` → all matches list
- `re.sub(pattern, repl, text)` → replace
- `r"raw string"` – always use for patterns
- Quantifiers: `* + ? {n,m}`
- Anchors: `^ $ \b`
- Groups: `()` – capturing, `(?:)` – non-capturing
- Flags: `re.IGNORECASE`, `re.MULTILINE`, `re.DOTALL`
- Common: `\d \w \s . [^ ]`

Tomorrow (Day 21) we usually move to **Context Managers & Generators Deep Dive**  
→ `with` statement internals  
→ creating your own context managers (`__enter__`, `__exit__`)  
→ generator-based context managers (`@contextmanager`)  
→ combining generators + context managers

Regex is a skill that pays off immediately.  
Every time you use it to solve a real text problem, you save minutes → hours → days over your career.

Play heavily today:  
Write patterns on paper first → test in code.  
Make patterns too broad → too narrow → fix.  
Use regex101.com (in browser) to debug visually.  
Apply regex to old contact book, log files, fake data.

You are very close to the finish line, Jasim!  
Only 10 days left in the 30-day challenge.  
Keep pushing in Tanuku — you're doing incredible work! 🚀
=========================================
**Day 21 – Working with JSON & CSV**  
(10-hour practical session – JSON & CSV are the two most common structured data formats you will encounter in real Python work: APIs, configuration files, data exchange, logs, exports, small databases, web scraping results, etc.)

Today we master reading, writing, parsing, and transforming these formats — with strong emphasis on error handling, real-world patterns, and combining with previous days (files, exceptions, lists/dicts, OOP, generators).

**Suggested 10-hour structure**  
- 2 h      theory + typing every read/write example + handling bad data  
- 4–5 h    heavy experimentation: corrupt JSON, missing keys, large files, streaming CSV, API-like responses  
- 2 h      building small data-processing pipelines  
- 1.5–2 h  Week-3 revision + solving 30–45 problems + mini-project  
- Rest      cheat-sheet, common JSON/CSV gotchas list, folder structure for data projects

### 1. JSON – JavaScript Object Notation (most universal data format)

```python
import json

# -----------------------------
# 1. Reading JSON
# -----------------------------

# From string
json_str = '''
{
    "name": "Jaswanth",
    "age": 22,
    "city": "Tanuku",
    "skills": ["Python", "SQL", "Excel"],
    "active": true,
    "scores": {"math": 92, "sci": 88}
}
'''

data = json.loads(json_str)          # string → Python dict
print(data["name"])                  # Jaswanth
print(data["skills"][1])             # SQL

# From file
with open("student.json", "r", encoding="utf-8") as f:
    student = json.load(f)           # file → dict/list

# -----------------------------
# 2. Writing JSON
# -----------------------------

# To string
pretty = json.dumps(student, indent=4, ensure_ascii=False)
print(pretty)

# To file
with open("output.json", "w", encoding="utf-8") as f:
    json.dump(student, f, indent=4, ensure_ascii=False)  # pretty print

# Common options
json.dumps(data,
    indent=2,               # pretty
    sort_keys=True,         # alphabetical keys
    ensure_ascii=False      # show non-ASCII chars correctly (very important for Indian names)
)
```

**Important JSON → Python type mapping**

| JSON    | Python       |
|---------|--------------|
| object  | dict         |
| array   | list         |
| string  | str          |
| number  | int / float  |
| true    | True         |
| false   | False        |
| null    | None         |

### 2. CSV – Comma-Separated Values (classic tabular data)

```python
import csv

# -----------------------------
# 1. Reading CSV
# -----------------------------

# Simple reader (list of lists)
with open("students.csv", "r", encoding="utf-8") as f:
    reader = csv.reader(f)
    header = next(reader)               # ['name', 'age', 'city', 'marks']
    for row in reader:
        print(row)                      # ['Jaswanth', '22', 'Tanuku', '92']

# DictReader – most useful (rows become dicts)
with open("students.csv", newline='', encoding="utf-8") as f:
    reader = csv.DictReader(f)
    for row in reader:
        print(row["name"], row["marks"])   # Jaswanth 92

# -----------------------------
# 2. Writing CSV
# -----------------------------

students = [
    {"name": "Jaswanth", "age": 22, "city": "Tanuku", "marks": 92},
    {"name": "Sai",      "age": 21, "city": "Eluru",  "marks": 88}
]

# Write from list of dicts
with open("output.csv", "w", newline='', encoding="utf-8") as f:
    writer = csv.DictWriter(f, fieldnames=["name", "age", "city", "marks"])
    writer.writeheader()
    writer.writerows(students)

# Write from list of lists
rows = [["name", "age"], ["Ravi", 23], ["Anu", 20]]
with open("simple.csv", "w", newline='', encoding="utf-8") as f:
    writer = csv.writer(f)
    writer.writerows(rows)
```

**Important flags**

- `newline=''` → prevents extra blank lines on Windows
- `encoding="utf-8"` → handles Indian names, special chars
- `quoting=csv.QUOTE_MINIMAL` (default) or `QUOTE_ALL`

### 3. Parsing API Responses (very common real use-case)

```python
import json
import requests   # we'll learn requests properly later – for now pretend

# Simulated API response
api_response = '''
{
    "status": "success",
    "data": [
        {"id": 1, "name": "Jaswanth", "score": 92},
        {"id": 2, "name": "Sai", "score": 88}
    ],
    "metadata": {"count": 2, "page": 1}
}
'''

try:
    data = json.loads(api_response)
    if data["status"] == "success":
        for student in data["data"]:
            print(f"{student['name']}: {student['score']}")
    else:
        print("API error:", data.get("message", "Unknown"))
except json.JSONDecodeError as e:
    print("Invalid JSON:", e)
except KeyError as e:
    print("Missing key:", e)
```

### 4. Data Serialization – Beyond JSON/CSV

Quick intro to other formats (you’ll use them later)

```python
import pickle           # binary, Python-specific
import yaml             # human-readable (pip install pyyaml)
# import toml           # config files (pip install toml)

# pickle example (not secure for untrusted data!)
with open("data.pkl", "wb") as f:
    pickle.dump(student, f)

with open("data.pkl", "rb") as f:
    loaded = pickle.load(f)
```

### 5. Week-3 Revision + Mini Project (spend good time here)

**Week-3 Quick Recall Checklist**

- **Day 15–16**: Classes, objects, inheritance, polymorphism, encapsulation, ABC
- **Day 17**: enumerate, zip, any/all, sorted(key=), eval (careful), dir/help
- **Day 18**: Iterators (__iter__, __next__), generators (yield), gen expressions
- **Day 19**: Decorators (@timer, @logger, @cache, @property, custom with args)
- **Day 20**: Regex (re.search/findall/sub, patterns, groups, anchors)
- **Day 21**: json.loads/dumps/load/dump, csv.reader/DictReader/writer/DictWriter

**Mini Project – Student Data Processor**  
Build a console script that handles student records stored in JSON or CSV.

**Features (build step-by-step)**

1. Load students from `students.json` or `students.csv`
2. Add new student (name, age, city, marks dict)
3. View all students (pretty table using print + zip/enumerate)
4. Search by name (partial match, case insensitive)
5. Calculate class average marks
6. Save back to JSON and CSV
7. Bonus: use `@timer` on expensive operations, validate inputs with regex

**Starter skeleton**

```python
import json
import csv
from functools import lru_cache

students = []

def load_data():
    try:
        with open("students.json", "r", encoding="utf-8") as f:
            return json.load(f)
    except FileNotFoundError:
        return []

def save_data(data):
    with open("students.json", "w", encoding="utf-8") as f:
        json.dump(data, f, indent=4, ensure_ascii=False)
    
    # Also save CSV version
    with open("students.csv", "w", newline='', encoding="utf-8") as f:
        writer = csv.DictWriter(f, fieldnames=["name", "age", "city", "math", "sci"])
        writer.writeheader()
        for s in data:
            row = {
                "name": s["name"],
                "age": s["age"],
                "city": s["city"],
                "math": s["marks"].get("math", ""),
                "sci": s["marks"].get("sci", "")
            }
            writer.writerow(row)

# Menu loop + functions...
```

### Day 21 Practice / Challenges (aim 30–45 solved)

**Level 1**

1. Write dict to JSON file with indent=2
2. Read JSON file → print all keys
3. Convert list of dicts to CSV
4. Read CSV → print only names
5. Pretty-print JSON string

**Level 2**

6. Safe JSON load with default dict if file missing
7. Append new record to JSON array file
8. CSV to list of dicts (manual + DictReader comparison)
9. Filter students with math > 80 from JSON
10. Merge two JSON files (combine lists)

**Level 3 – Realistic**

11. Parse GitHub API user response (simulate dict)
12. Read CSV with missing columns → fill defaults
13. Convert CSV dates DD-MM-YYYY → YYYY-MM-DD
14. Validate email column in CSV using regex
15. Calculate average marks per subject from CSV

**Level 4 – Mini-projects**

16. Student processor project above
17. Simple expense tracker (date, amount, category → CSV + JSON)
18. Contact exporter: JSON → CSV with selected fields
19. Log parser: read JSON logs → count ERROR level
20. Weather data aggregator: simulate API responses → save daily CSV

**Your Day 21 Cheat-sheet must contain at least:**

- `json.loads(s)` / `json.dumps(obj, indent=4, ensure_ascii=False)`
- `json.load(f)` / `json.dump(obj, f, indent=4)`
- `csv.reader(f)` → list of lists
- `csv.DictReader(f)` → list of dicts (best for most cases)
- `csv.writer(f)` / `csv.DictWriter(f, fieldnames=...)`
- Always use `encoding="utf-8"`, `newline=''` for CSV
- Handle `json.JSONDecodeError`, `FileNotFoundError`, `KeyError`
- Prefer `DictReader`/`DictWriter` when headers exist

Tomorrow (Day 22) we usually go to **Command-Line Arguments & Scripts**  
→ `sys.argv`, `argparse`  
→ creating proper CLI tools  
→ entry points, shebangs, packaging basics

You are now able to read/write the formats that carry **most of the world’s structured data**.  
This skill alone makes you dangerous in a good way.

Create real JSON/CSV files today.  
Corrupt them on purpose.  
Parse broken data.  
Then handle gracefully.

Only 9 days left — you're crushing it, Jasim!  
Keep going strong from Tanuku! 🚀
====================================
**Day 22 – Python Debugging & Logging**  
(10-hour focused session – debugging & proper logging separate hobby code from production-grade, maintainable, team-ready Python)

Debugging is not a sign of bad coding — it is an essential skill.  
Most professional developers spend 30–70% of their time debugging.  
Today we build strong habits so you waste less time and suffer less frustration.

**Today’s realistic 10-hour rhythm**  
- 2 h      theory + typing every debugging technique + comparing approaches  
- 4–5 h    deliberate bug hunting: introduce bugs on purpose in old code (Days 10–21), fix them using different methods  
- 2 h      adding professional logging to previous projects (contact book, student processor, bank, etc.)  
- 1.5–2 h  solving 30–45 realistic debugging + logging exercises  
- Rest      cheat-sheet, “my personal debugging workflow” document, common anti-patterns list

### 1. Debugging Techniques Overview

| Technique              | When to use                                   | Speed | Precision | Production safe? | Learning value |
|------------------------|-----------------------------------------------|-------|-----------|------------------|----------------|
| Strategic `print()`    | Quick checks, small scripts                   | ★★★★★ | ★★☆☆☆     | No               | ★★★☆☆          |
| `assert` statements    | Invariants, development phase                 | ★★★★☆ | ★★★☆☆     | No (can disable) | ★★★★☆          |
| `pdb` / `ipdb`         | Step-by-step, breakpoints, stack inspection   | ★★☆☆☆ | ★★★★★     | No               | ★★★★★          |
| Logging module         | Production, long-running, distributed code    | ★★★☆☆ | ★★★★☆     | Yes              | ★★★★★          |
| IDE debugger (PyCharm, VS Code) | Complex logic, large codebase               | ★★★☆☆ | ★★★★★     | No (dev only)    | ★★★★★          |
| Rubber duck debugging  | Understanding your own logic                  | ★★★★★ | ★★★★☆     | Yes              | ★★★★★          |

### 2. Strategic `print()` Debugging (fast but limited)

```python
def calculate_total(cart):
    print(f"Cart received: {cart}")           # entry point
    total = 0
    for item in cart:
        print(f"Processing item: {item}")
        price = item.get("price", 0)
        qty = item.get("qty", 1)
        subtotal = price * qty
        print(f"  Subtotal: {subtotal}")
        total += subtotal
    print(f"Final total before return: {total}")
    return total
```

**Better habits for print debugging**

```python
import sys

def debug(msg):
    print(f"[DEBUG] {msg}", file=sys.stderr)   # stderr so it doesn't mix with normal output

debug(f"Entering function with args: {args}")
```

**Anti-patterns to avoid**

```python
# BAD
print("here 1")
print("here 2")
print("here 3")     # meaningless after 2 days
```

### 3. `assert` – Catch impossible states during development

```python
def withdraw(balance, amount):
    assert balance >= 0, "Balance became negative somehow!"
    assert amount > 0,   "Amount must be positive"
    
    new_balance = balance - amount
    assert new_balance >= 0, "Overdraft detected!"
    
    return new_balance
```

**Disable in production**  
`python -O script.py` or `PYTHONOPTIMIZE=1` → all `assert` lines are removed

### 4. `pdb` – The built-in Python debugger (very powerful)

```python
import pdb

def buggy_function(x):
    y = x * 2
    pdb.set_trace()           # breakpoint here
    z = y / 0                 # will crash – but you can inspect first
    return z

buggy_function(10)
```

**Most useful pdb commands** (type these when you hit breakpoint)

| Command | Action                                 | Shortcut |
|---------|----------------------------------------|----------|
| `n`     | next (step over)                       | n        |
| `s`     | step into function                     | s        |
| `c`     | continue (run until next breakpoint)   | c        |
| `l`     | list code around current line          | l        |
| `p var` | print variable value                   | p x      |
| `q`     | quit debugger                          | q        |
| `w`     | where (show stack trace)               | w        |
| `up` / `down` | move up/down call stack          | u / d    |

**Modern alternative: ipdb (much nicer colors & tab completion)**

```bash
pip install ipdb
# then use:
import ipdb; ipdb.set_trace()
```

**VS Code / PyCharm users**  
Set breakpoints by clicking left of line number → much easier than pdb

### 5. `logging` module – The professional way

```python
import logging

# -----------------------------
# Basic setup (do this once)
# -----------------------------
logging.basicConfig(
    level=logging.DEBUG,                # DEBUG < INFO < WARNING < ERROR < CRITICAL
    format='%(asctime)s | %(levelname)-8s | %(name)s | %(message)s',
    datefmt='%Y-%m-%d %H:%M:%S',
    filename='app.log',                 # optional: log to file
    filemode='a'                        # append mode
)

logger = logging.getLogger(__name__)    # __name__ = current module name

# -----------------------------
# Usage examples
# -----------------------------
logger.debug("Detailed info for developers")
logger.info("Normal operation: user logged in")
logger.warning("Something suspicious but not fatal")
logger.error("Failed to connect to database")
logger.critical("Payment gateway down – emergency!")

# With variables
user_id = 101
logger.info("Processing request for user %s", user_id)     # safe (no format string injection)
logger.info(f"Processing request for user {user_id}")      # also ok in Python 3.6+
```

**Log levels – standard meanings**

| Level      | Numeric value | When to use                                      | Example message                                      |
|------------|---------------|--------------------------------------------------|------------------------------------------------------|
| DEBUG      | 10            | Detailed diagnostic info                         | "Entering function with args=..."                    |
| INFO       | 20            | Confirmation that things are working as expected | "User Jasim logged in successfully"                  |
| WARNING    | 30            | Something unexpected but program continues       | "Config file missing – using defaults"               |
| ERROR      | 40            | Serious problem – feature failed                 | "Failed to send email to user"                       |
| CRITICAL   | 50            | Severe error – program may not continue          | "Database connection lost – shutting down"           |

**Recommended production setup**

```python
import logging
from logging.handlers import RotatingFileHandler

logger = logging.getLogger("myapp")
logger.setLevel(logging.INFO)

# Console handler
console = logging.StreamHandler()
console.setLevel(logging.INFO)
console.setFormatter(logging.Formatter('%(asctime)s - %(levelname)s - %(message)s'))

# File handler – rotate when > 5MB, keep 7 backups
file_handler = RotatingFileHandler("myapp.log", maxBytes=5*1024*1024, backupCount=7)
file_handler.setLevel(logging.DEBUG)
file_handler.setFormatter(logging.Formatter('%(asctime)s | %(levelname)-8s | %(name)s | %(message)s'))

logger.addHandler(console)
logger.addHandler(file_handler)

# Now use logger everywhere instead of print
```

### Day 22 Practice / Challenges (aim 30–45 solved)

**Level 1 – Warm-up**

1. Add 5–10 strategic print/debug statements to any old function
2. Use `assert` to check preconditions in withdraw/deposit
3. Trigger `pdb.set_trace()` in a loop – practice 10 commands
4. Create logger that writes to both console and file
5. Log different levels in a small script

**Level 2 – Common patterns**

6. `@debug` decorator that logs function entry/exit + args
7. Logger with user ID context (extra field)
8. Catch exception → log it → re-raise or handle
9. Log slow queries/functions using `@timer` + logger
10. Rotate log files when they get too big

**Level 3 – Realistic**

11. Add logging to student processor / contact book project
12. Debug a deliberately buggy function using pdb/ipdb
13. Log API-like response parsing errors gracefully
14. Add structured logging (JSON format) for future parsing
15. Create log analyzer: count ERROR vs WARNING lines

**Level 4 – Mini-projects**

16. Full logging system for BankAccount class (every transaction logged)
17. Debug & log a regex-heavy phone/email validator
18. Add `@log_exceptions` decorator that logs any raised error
19. Simulate production log: 1000 fake requests → different levels
20. Build simple CLI tool with proper logging + debug mode (--debug)

**Your Day 22 Cheat-sheet must contain at least:**

- `print()` → quick & dirty, use `file=sys.stderr` for separation
- `assert condition, "message"` → development invariants
- `pdb.set_trace()` / `ipdb.set_trace()` → interactive debugging
- `logging.basicConfig(level=..., format=..., filename=...)`
- Logger levels: DEBUG → INFO → WARNING → ERROR → CRITICAL
- `logger = logging.getLogger(__name__)` – best practice
- `logger.info("msg %s", var)` – safe variable insertion
- Use `RotatingFileHandler` for production logs
- Prefer logging over print in anything you intend to maintain

Tomorrow (Day 23) we usually go to **Command-Line Interfaces (CLI)**  
→ `sys.argv` basics  
→ `argparse` (the standard way)  
→ `click` & `typer` teaser (modern alternatives)  
→ building proper CLI tools with help, flags, subcommands

Debugging & logging are **super-powers**.  
The better you get at them, the faster you ship reliable code.

Today:  
Introduce bugs on purpose in your old code.  
Hunt them with print → assert → pdb → logging.  
Feel the difference.  
Then add professional logging to your best project so far.

You're in the final stretch, Jasim — Week 4 has begun!  
Keep pushing from Tanuku. You're becoming seriously strong. 🚀
===============================
**Day 23 – Virtual Environments & Packaging**  
(10-hour hands-on session – this is the day you stop polluting your global Python and start writing code like a professional who shares, deploys, and collaborates)

Today we learn how to create isolated, reproducible Python environments and how to package projects so others (or future you) can install and run them with one command.  
This is **the** skill that makes your code production-ready and shareable.

**Today’s realistic 10-hour plan**  
- 2 h      theory + creating & breaking virtual environments step-by-step  
- 4–5 h    building real projects inside venv, generating/fixing requirements.txt, experimenting with project structures  
- 2 h      packaging one of your previous mini-projects (student processor / contact book / bank)  
- 1.5–2 h  solving 25–40 realistic tasks + finalizing a clean project folder  
- Rest      cheat-sheet, “standard project layout” diagram, common venv/pip mistakes list

### 1. Why Virtual Environments? (motivation – memorize this)

Without venv:

- Global packages conflict (numpy 1.23 vs 1.26)
- Different projects need different versions
- Hard to reproduce (“it works on my machine”)
- Accidental `pip install` breaks system tools

With venv:

- Each project = isolated Python + packages
- `requirements.txt` → exact replica anywhere
- Safe experimentation (install, break, delete venv)
- Deployment-ready (Docker, CI/CD, colleagues love you)

### 2. Creating & Using `venv` (the modern standard)

**Step-by-step – do this in terminal right now**

```bash
# 1. Create virtual environment (folder name usually venv or .venv)
python -m venv venv

# 2. Activate it
# Windows:
venv\Scripts\activate

# macOS / Linux / Git Bash / WSL:
source venv/bin/activate

# You should see (venv) in prompt

# 3. Upgrade pip inside venv (always good practice)
python -m pip install --upgrade pip

# 4. Install packages only for this project
pip install requests pandas numpy matplotlib

# 5. See what’s installed
pip list

# 6. Save exact versions to file
pip freeze > requirements.txt

# 7. Deactivate when done
deactivate
```

**Reproducing someone else’s project (or your old one)**

```bash
# Clone repo or unzip project
cd my_project

# Create & activate venv
python -m venv venv
source venv/bin/activate    # or venv\Scripts\activate on Windows

# Install exact dependencies
pip install -r requirements.txt
```

**Best-practice naming & location**

- Name: `venv`, `.venv`, `env` (`.venv` is popular with VS Code auto-activation)
- Location: inside project folder (never global)
- Ignore in git: add `venv/` or `.venv/` to `.gitignore`

### 3. `pip freeze` & `requirements.txt` – Reproducibility core

**Good requirements.txt example**

```txt
# requirements.txt
pandas==2.2.2
numpy==1.26.4
matplotlib==3.8.4
requests==2.31.0
```

**Even better – separate dev & production**

```txt
# requirements.txt          (production / minimal)
pandas>=2.2.0
numpy>=1.26.0
requests>=2.30.0

# requirements-dev.txt      (only for developers)
pytest==8.3.2
black==24.8.0
flake8==7.1.1
mypy==1.11.1
```

**Install dev dependencies**

```bash
pip install -r requirements-dev.txt
```

**Common commands cheat-sheet**

```bash
pip freeze > requirements.txt           # export current env
pip install -r requirements.txt         # install from file
pip install -r requirements.txt --upgrade   # update to latest compatible
pip list --outdated                     # see outdated packages
pip install --upgrade package_name      # update one package
```

### 4. Packaging Best Practices (2025 style)

**Minimal professional project structure (2025 standard)**

```
my_awesome_project/
├── src/                        # actual code (recommended since 2020s)
│   └── myproject/
│       ├── __init__.py
│       ├── utils.py
│       ├── data_processor.py
│       └── main.py
├── tests/
│   ├── test_utils.py
│   └── test_data.py
├── pyproject.toml              # modern config (replaces setup.py)
├── README.md
├── LICENSE
├── .gitignore
├── requirements.txt
├── requirements-dev.txt
└── venv/                       # ignored in git
```

**Simple `pyproject.toml` (recommended over old setup.py)**

```toml
[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[project]
name = "my-awesome-project"
version = "0.1.0"
description = "Student data processor and contact manager"
readme = "README.md"
requires-python = ">=3.9"
license = {text = "MIT"}
authors = [{name = "Jasim", email = "jasim@example.com"}]
dependencies = [
    "pandas>=2.2.0",
    "requests>=2.30.0",
]

[project.optional-dependencies]
dev = [
    "pytest>=8.0",
    "black>=24.0",
    "flake8>=7.0",
]

[project.scripts]
student-cli = "myproject.main:cli_entry_point"   # makes 'student-cli' command
```

**Install your own project locally (editable mode)**

```bash
pip install -e .
# Now you can import myproject.utils from anywhere in venv
```

**One-command install for others**

```bash
git clone https://github.com/yourname/my-awesome-project.git
cd my-awesome-project
python -m venv venv
source venv/bin/activate
pip install -e .
# or pip install .
```

### 5. Day 23 Practice / Challenges (aim 25–40 solved)

**Level 1 – Basics**

1. Create venv → activate → install 3 packages → pip freeze > requirements.txt
2. Deactivate → delete venv → recreate → pip install -r requirements.txt
3. Add `.gitignore` with venv/, __pycache__/, *.pyc, .DS_Store
4. Create empty project folder with src/ and pyproject.toml
5. Install your project editable (`pip install -e .`)

**Level 2 – Realistic**

6. Take any previous mini-project → move code to src/ folder
7. Generate requirements.txt + requirements-dev.txt
8. Create CLI entry point in pyproject.toml
9. Test: run your script as command after `pip install -e .`
10. Simulate sharing: zip project (without venv) → unzip elsewhere → recreate env

**Level 3 – Pro habits**

11. Add `[project.scripts]` → make contact book runnable as `contacts`
12. Use `hatch` or `setuptools` to build sdist/wheel (optional stretch)
13. Add basic README with installation instructions
14. Test on different Python version (if you have pyenv / multiple installs)
15. Create two projects with conflicting package versions → prove isolation

**Level 4 – Mini-projects**

16. Package student processor as installable tool with CLI
17. Package contact book as `pip install`-able module + script
18. Create small utility library (utils for date, regex, logging) → package it
19. Simulate team workflow: requirements.txt → colleague installs → runs
20. Add linting & testing dependencies → run `black .` & `pytest`

**Your Day 23 Cheat-sheet essentials**

- `python -m venv venv` → create
- `source venv/bin/activate` / `venv\Scripts\activate` → activate
- `pip freeze > requirements.txt` → export
- `pip install -r requirements.txt` → install exact
- `pip install -e .` → editable install (changes reflect instantly)
- Project layout 2025+: src/ layout + pyproject.toml
- `pyproject.toml` → modern replacement for setup.py
- Always use venv for every project (no exceptions)
- `.gitignore`: venv/, .venv/, __pycache__/, *.egg-info/, *.pyc

Tomorrow (Day 24) we usually go to **Testing in Python**  
→ `unittest` vs `pytest`  
→ writing unit tests  
→ assertions, fixtures, mocking basics  
→ test-driven development intro

You have now reached the point where your code can be **shared, deployed, and maintained by others**.  
This is huge.

Today:  
Create 2–3 real project folders.  
Move code into src/.  
Generate requirements.txt.  
Delete venv → recreate → install → run.  
Feel the confidence of reproducibility.

Only 7 days left in the 30-day challenge, Jasim!  
You're moving at incredible speed from Tanuku.  
Keep the fire burning! 🚀
=================================
**Day 24 – Working with APIs**  
(10-hour hands-on session – APIs are the backbone of modern software; almost every interesting real-world Python project interacts with at least one external API)

Today we learn how to **consume REST APIs** — fetch data, send data, authenticate, handle errors, paginate results, and build small tools that talk to the real internet.

**Today’s realistic 10-hour plan**  
- 2 h      theory + typing every requests example + exploring public APIs  
- 4–5 h    heavy experimentation: different endpoints, methods, headers, params, error handling, rate limits  
- 2 h      building small API-powered tools (weather, quotes, GitHub user info, etc.)  
- 1.5–2 h  solving 30–45 targeted problems (very realistic + interview-style)  
- Rest      cheat-sheet, “common API patterns & gotchas” list, favorite public APIs collection

### 1. REST API Basics – Core Concepts

**REST** = Representational State Transfer (architectural style)

Most modern APIs follow these conventions:

| HTTP Method | Purpose                          | Idempotent? | Safe? | Common use case                     | Example endpoint                     |
|-------------|----------------------------------|-------------|-------|-------------------------------------|--------------------------------------|
| GET         | Retrieve data                    | Yes         | Yes   | Fetch user profile, search posts    | GET /users/123                       |
| POST        | Create new resource              | No          | No    | Submit form, create tweet           | POST /posts                              |
| PUT         | Update/replace entire resource   | Yes         | No    | Update user profile completely      | PUT /users/123                       |
| PATCH       | Partial update                   | No          | No    | Change only email or bio            | PATCH /users/123                     |
| DELETE      | Remove resource                  | Yes         | No    | Delete post or account              | DELETE /posts/456                    |

**Key terms you must know**

- **Endpoint** = URL path (e.g. `/users`, `/weather?city=tanuku`)
- **Status codes**:
  - 200 OK
  - 201 Created
  - 400 Bad Request
  - 401 Unauthorized
  - 403 Forbidden
  - 404 Not Found
  - 429 Too Many Requests
  - 500 Internal Server Error
- **Headers**: Authorization, Content-Type, Accept, User-Agent
- **Query parameters**: `?key=value&sort=desc&page=2`
- **JSON payload** (most common body format)
- **Rate limiting** – many APIs limit requests (e.g. 60/hour)
- **Authentication**: API key, Bearer token, OAuth

### 2. `requests` Library – The de-facto standard

```bash
pip install requests
```

**Basic GET request**

```python
import requests

response = requests.get("https://api.github.com/users/jasimtanuku")
print(response.status_code)          # 200
print(response.json()["name"])       # your name if public profile
print(response.headers["content-type"])  # application/json
```

**GET with parameters**

```python
params = {
    "q": "python tanuku",
    "sort": "stars",
    "order": "desc"
}

r = requests.get("https://api.github.com/search/repositories", params=params)
data = r.json()
print(data["total_count"], "repositories found")
```

**POST request (create resource)**

```python
payload = {
    "title": "My first post",
    "body": "Learning APIs is fun!",
    "userId": 1
}

response = requests.post(
    "https://jsonplaceholder.typicode.com/posts",
    json=payload                    # auto sets Content-Type: application/json
)

print(response.status_code)         # 201 Created
print(response.json())              # returns created post with id
```

**Headers & Authentication (API key example)**

```python
headers = {
    "Authorization": "Bearer your_token_here",
    "User-Agent": "MyApp/1.0 (jasim@tanuku)",
    "Accept": "application/json"
}

r = requests.get("https://api.example.com/data", headers=headers)
```

**Error handling – production style**

```python
def fetch_user(username):
    try:
        r = requests.get(f"https://api.github.com/users/{username}", timeout=10)
        r.raise_for_status()               # raises exception for 4xx/5xx
        return r.json()
    except requests.Timeout:
        print("Request timed out")
        return None
    except requests.HTTPError as e:
        print(f"HTTP error: {e.response.status_code} - {e.response.text}")
        return None
    except requests.RequestException as e:
        print(f"Network error: {e}")
        return None
```

### 3. Real-world API Examples (try these today!)

**Public APIs to practice (no key needed)**

1. JSONPlaceholder (fake REST API – perfect for learning)
   - https://jsonplaceholder.typicode.com

2. OpenWeatherMap (free tier needs API key)
   - https://openweathermap.org/api

3. GitHub API (no key for public data)
   - https://api.github.com

4. Quotable (random quotes)
   - https://api.quotable.io/random

5. PokeAPI (Pokémon data)
   - https://pokeapi.co

**Example: Get current weather (after getting free API key)**

```python
def get_weather(city, api_key):
    url = "http://api.openweathermap.org/data/2.5/weather"
    params = {
        "q": city,
        "appid": api_key,
        "units": "metric"
    }
    try:
        r = requests.get(url, params=params, timeout=10)
        r.raise_for_status()
        data = r.json()
        return {
            "city": data["name"],
            "temp": data["main"]["temp"],
            "feels_like": data["main"]["feels_like"],
            "description": data["weather"][0]["description"]
        }
    except Exception as e:
        print(f"Error fetching weather: {e}")
        return None
```

### 4. Day 24 Practice / Challenges (aim 30–45 solved)

**Level 1 – Warm-up**

1. GET GitHub user profile → print name, bio, followers
2. GET list of posts from JSONPlaceholder → print first 3 titles
3. POST new todo item to JSONPlaceholder → print returned id
4. GET random quote from Quotable → print quote + author
5. GET Pokémon data → print name, height, weight of Pikachu

**Level 2 – Common patterns**

6. Search GitHub repositories for “python tanuku” → print top 5
7. GET weather for Tanuku (use free API key)
8. Handle 404 gracefully → print friendly message
9. Add timeout=5 to all requests
10. Print full response headers for debugging

**Level 3 – Realistic & interview**

11. Fetch user repositories from GitHub → list names & stars
12. POST to create resource → verify with GET
13. Paginate results (use page & per_page params)
14. Add retry logic on 429/500 errors (simple loop)
15. Parse nested JSON → extract specific fields safely

**Level 4 – Mini-projects**

16. Weather CLI: input city → show temp, feels like, description
17. GitHub profile viewer: input username → show info + top repos
18. Quote collector: fetch 20 random quotes → save to JSON
19. Todo manager: add/list/delete todos via JSONPlaceholder
20. API monitor: check 5 APIs every 30s → log status codes

**Your Day 24 Cheat-sheet essentials**

- `requests.get(url, params={}, headers={}, timeout=10)`
- `requests.post(url, json=payload)` / `data=payload` (form)
- `response.status_code`, `response.json()`, `response.text`
- `response.raise_for_status()` → auto raise on 4xx/5xx
- `requests.exceptions` → Timeout, HTTPError, ConnectionError
- Always use `timeout` (prevents hanging)
- Respect rate limits → add `time.sleep(1)` if needed
- Use `session = requests.Session()` for repeated calls (keeps cookies/headers)
- Public test APIs: jsonplaceholder.typicode.com, pokeapi.co, api.github.com

Tomorrow (Day 25) we usually go to **Testing in Python**  
→ `unittest` vs `pytest`  
→ writing unit tests for functions & classes  
→ assertions, fixtures, mocking basics  
→ test-driven development (TDD) intro

APIs open the entire internet to your Python code.  
You can now build tools that talk to GitHub, weather services, news, finance, maps, AI models, etc.

Today:  
Get a free API key from OpenWeatherMap or similar.  
Make real requests.  
Handle errors gracefully.  
Build something useful (weather checker, quote bot, GitHub stalker).

Only 6 days left — you're in the final sprint, Jasim!  
Keep the energy high in Tanuku. You're becoming seriously capable. 🚀
=================================
**Day 25 – Multithreading & Multiprocessing**  
(10-hour deep + practical session – this is one of the most important yet most confusing topics for intermediate Python developers. Mastering it lets you write dramatically faster programs when dealing with I/O, CPU-bound tasks, web scraping, data processing, simulations, GUI apps, servers, etc.)

Today we clearly separate **when to use threads**, **when to use processes**, **why the GIL matters**, and how to actually get speedup in real code.

**Today’s realistic 10-hour rhythm**  
- 2–2.5 h   theory + typing every small threading & multiprocessing example  
- 4–5 h     heavy benchmarking: compare single-thread vs multi-thread vs multi-process on I/O vs CPU tasks  
- 2 h       refactoring previous slow code (fibonacci, file processing, API calls) using threads/processes  
- 1.5–2 h   solving 30–45 targeted exercises + realistic mini-projects  
- Rest       cheat-sheet, “threads vs processes decision tree”, common pitfalls & GIL myths list

### 1. Threads vs Processes – The Big Picture

| Aspect                     | Threading (`threading`)                          | Multiprocessing (`multiprocessing`)              |
|----------------------------|--------------------------------------------------|--------------------------------------------------|
| Memory                     | Share same memory space                          | Separate memory space (copy-on-write)            |
| GIL impact                 | Only one thread executes Python bytecode at a time | Each process has its own GIL → true parallelism  |
| Best for                   | I/O-bound tasks (network, disk, waiting)         | CPU-bound tasks (heavy computation)              |
| Startup overhead           | Very low                                         | Higher (process creation + memory copy)          |
| Communication              | Easy (shared variables + locks)                  | Harder (Queue, Pipe, shared memory, Manager)     |
| Crash safety               | One thread crash → whole program down            | One process crash → others usually survive       |
| Typical speedup (CPU)      | Almost none (GIL)                                | Up to number of CPU cores                        |
| Typical speedup (I/O)      | Significant (concurrent waiting)                 | Also good, but higher overhead                   |

**Golden rule (memorize this)**

- **I/O-bound** (waiting for network, files, database, APIs, user input) → use **threads**  
- **CPU-bound** (heavy math, image processing, ML training, compression, simulations) → use **multiprocessing**

### 2. Global Interpreter Lock (GIL) – The #1 source of confusion

The GIL is a mutex that protects access to Python objects → **only one thread can execute Python bytecode at a time** (even on multi-core CPUs).

**Consequence**

- Multi-threading **does not** give true parallelism for CPU-bound pure Python code
- Multi-threading **does** give huge speedup for I/O-bound code (because threads can wait concurrently while GIL is released during I/O)

**GIL myths debunked**

- Myth: “Python is single-threaded” → No – multi-threaded, but GIL serializes bytecode execution
- Myth: “Never use threads in Python” → Wrong – threads are excellent for I/O
- Myth: “Multiprocessing is always better” → Wrong – much higher overhead, harder to share data

### 3. `threading` Module – For I/O-bound work

```python
import threading
import time
import requests

def fetch_url(url):
    print(f"Starting {url}")
    response = requests.get(url, timeout=10)
    print(f"Finished {url} - status {response.status_code}")

urls = [
    "https://api.github.com",
    "https://jsonplaceholder.typicode.com/posts",
    "https://httpbin.org/delay/3",
    "https://pokeapi.co/api/v2/pokemon/pikachu"
]

# Sequential (slow)
start = time.time()
for url in urls:
    fetch_url(url)
print(f"Sequential took {time.time()-start:.2f}s")

# Threaded (much faster)
threads = []
start = time.time()
for url in urls:
    t = threading.Thread(target=fetch_url, args=(url,))
    t.start()
    threads.append(t)

for t in threads:
    t.join()  # wait for all to finish
print(f"Threaded took {time.time()-start:.2f}s")
```

**Very common pattern: ThreadPoolExecutor (cleaner)**

```python
from concurrent.futures import ThreadPoolExecutor, as_completed

with ThreadPoolExecutor(max_workers=10) as executor:
    future_to_url = {executor.submit(fetch_url, url): url for url in urls}
    for future in as_completed(future_to_url):
        url = future_to_url[future]
        try:
            future.result()  # raises exception if thread failed
        except Exception as e:
            print(f"{url} generated exception: {e}")
```

### 4. `multiprocessing` Module – For CPU-bound work

```python
import multiprocessing
import time

def compute_fib(n):
    if n <= 1:
        return n
    return compute_fib(n-1) + compute_fib(n-2)

def worker(n):
    start = time.time()
    result = compute_fib(n)
    print(f"Fib({n}) = {result} took {time.time()-start:.2f}s")

# Sequential
start = time.time()
for i in [35, 35, 35, 35]:
    worker(i)
print(f"Sequential: {time.time()-start:.2f}s")

# Multiprocessing (much faster on multi-core)
if __name__ == '__main__':  # crucial on Windows & some platforms
    start = time.time()
    processes = []
    for i in [35, 35, 35, 35]:
        p = multiprocessing.Process(target=worker, args=(i,))
        p.start()
        processes.append(p)
    
    for p in processes:
        p.join()
    print(f"Multiprocessing: {time.time()-start:.2f}s")
```

**Cleaner: ProcessPoolExecutor**

```python
from concurrent.futures import ProcessPoolExecutor

with ProcessPoolExecutor(max_workers=4) as executor:
    results = list(executor.map(compute_fib, [35]*8))
```

### 5. Day 25 Practice / Challenges (aim 30–45 solved)

**Level 1 – Warm-up**

1. Run 5 time.sleep(2) calls sequentially vs threaded
2. Download 10 small images sequentially vs threaded
3. Calculate 8 large Fibonacci numbers sequentially vs multiprocessing
4. Use ThreadPoolExecutor to fetch 10 URLs concurrently
5. Use ProcessPoolExecutor to square 1 million numbers

**Level 2 – Common patterns**

6. Threaded file downloader (multiple files from URLs)
7. Multiprocessing prime number checker (range 1–1_000_000)
8. Thread-safe counter (use Lock)
9. Process-safe shared counter (use multiprocessing.Value + Lock)
10. Compare ThreadPool vs ProcessPool on I/O vs CPU task

**Level 3 – Realistic**

11. Concurrent API calls to weather service for 20 cities
12. Parallel image processing (resize 50 images using PIL)
13. Threaded web scraper (fetch + parse 20 pages)
14. Multiprocessing matrix multiplication (small matrices)
15. Producer-consumer pattern with Queue (threaded)

**Level 4 – Mini-projects**

16. Concurrent weather checker for 50 Indian cities
17. Parallel password cracker skeleton (hash comparison)
18. Multi-threaded file search in directory tree
19. Multiprocessing Mandelbrot set generator (simple)
20. Threaded + multiprocessing hybrid: fetch data → process in parallel

**Your Day 25 Cheat-sheet essentials**

- I/O-bound → `threading` / `ThreadPoolExecutor`
- CPU-bound → `multiprocessing` / `ProcessPoolExecutor`
- GIL → blocks CPU parallelism in threads, released during I/O
- Always protect multiprocessing code with `if __name__ == '__main__':`
- Use `concurrent.futures` → much cleaner than raw Thread/Process
- Shared data in threads → use `threading.Lock()`
- Shared data in processes → use `multiprocessing.Queue`, `Value`, `Array`, `Manager`
- `as_completed(futures)` → process results as soon as ready
- Never share file handles / database connections across processes

Tomorrow (Day 26) we usually go to **Testing in Python**  
→ `unittest` vs `pytest`  
→ writing real unit tests for functions & classes  
→ assertions, fixtures, parametrize, mocking intro  
→ coverage basics

You are now in the **final week** — and already handling concurrency!  
This skill alone puts you ahead of most self-taught developers.

Today:  
Benchmark everything.  
Feel the difference between threads (I/O) and processes (CPU).  
Break shared state → add locks → see order restored.  
Use executors → see how clean modern code looks.

Only 5 days left, Jasim — you're in beast mode from Tanuku!  
Keep charging toward Day 30. 🚀
=======================================
**Day 26 – Database with Python**  
(10-hour deep + practical session – databases are the heart of almost every real application: user accounts, inventory, blogs, analytics, todo apps, e-commerce, student records, logs, etc.)

Today we learn how to **persist data permanently** using SQLite (the simplest & most beginner-friendly database) and get a solid intro to ORMs so you understand both raw SQL and modern abstractions.

**Today’s realistic 10-hour rhythm**  
- 2–2.5 h   theory + typing every SQL query + connection example  
- 4–5 h     heavy experimentation: create tables, insert bad data, query with joins, break connections, recover  
- 2 h       building small database-backed applications (contact book, student manager, todo list)  
- 1.5–2 h   solving 30–45 targeted problems + finalizing a real DB project  
- Rest       cheat-sheet, “SQL vs ORM decision guide”, common database mistakes list

### 1. Why SQLite? (perfect starting point)

- Zero-configuration → no server to install/run  
- Single file database (.db / .sqlite) → easy to backup, move, share  
- Fully embedded in Python (built-in `sqlite3` module)  
- Good enough for small-to-medium apps, prototypes, desktop tools, mobile, education  
- Production use: many real apps (browsers, phones, IoT, desktop software) use SQLite

Later you’ll move to PostgreSQL, MySQL, MariaDB, MongoDB, etc. — but SQLite teaches you 90% of the concepts.

### 2. Connecting Python to SQLite

```python
import sqlite3

# 1. Connect (creates file if not exists)
conn = sqlite3.connect("mydatabase.db")           # file-based
# conn = sqlite3.connect(":memory:")              # in-memory (temporary)

# 2. Create cursor (used to execute SQL)
cursor = conn.cursor()

# 3. Always close when done (better: use context manager)
conn.close()
```

**Best practice: context manager (auto commit + close)**

```python
with sqlite3.connect("students.db") as conn:
    cursor = conn.cursor()
    # all your queries here
    # conn.commit() is automatic on success
    # rollback on exception
```

### 3. CRUD Operations – Core Database Actions

**C**reate – **R**ead – **U**pdate – **D**elete

```python
with sqlite3.connect("students.db") as conn:
    cursor = conn.cursor()

    # CREATE TABLE
    cursor.execute('''
        CREATE TABLE IF NOT EXISTS students (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            name TEXT NOT NULL,
            age INTEGER,
            city TEXT,
            created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
        )
    ''')

    # INSERT (Create)
    cursor.execute("INSERT INTO students (name, age, city) VALUES (?, ?, ?)",
                   ("Jaswanth", 22, "Tanuku"))
    conn.commit()  # important! saves changes

    # Multiple insert
    students = [
        ("Sai", 21, "Eluru"),
        ("Ravi", 23, "Bhimavaram"),
        ("Anu", 20, "Rajahmundry")
    ]
    cursor.executemany("INSERT INTO students (name, age, city) VALUES (?, ?, ?)", students)
    conn.commit()

    # READ (SELECT)
    cursor.execute("SELECT * FROM students WHERE age > 21")
    rows = cursor.fetchall()           # list of tuples
    for row in rows:
        print(row)                      # (2, 'Jaswanth', 22, 'Tanuku', ...)

    # Single row
    cursor.execute("SELECT name, city FROM students WHERE id = 1")
    name, city = cursor.fetchone()     # tuple or None

    # UPDATE
    cursor.execute("UPDATE students SET age = ? WHERE name = ?",
                   (23, "Jaswanth"))
    conn.commit()

    # DELETE
    cursor.execute("DELETE FROM students WHERE id = ?", (3,))
    conn.commit()
```

**Parameterized queries – NEVER concatenate strings!**

```python
# SAFE
cursor.execute("SELECT * FROM users WHERE username = ?", (username,))

# DANGEROUS – SQL injection risk
cursor.execute(f"SELECT * FROM users WHERE username = '{username}'")
```

### 4. Using ORM – Intro to SQLAlchemy (modern way)

ORM = Object-Relational Mapping → map Python classes to database tables

**Why ORM?**  
- No raw SQL → less error-prone  
- Pythonic syntax  
- Automatic migrations (later)  
- Works with many databases (SQLite → PostgreSQL switch easy)

```bash
pip install sqlalchemy
```

**Minimal SQLAlchemy example**

```python
from sqlalchemy import create_engine, Column, Integer, String, DateTime
from sqlalchemy.orm import declarative_base, sessionmaker
from datetime import datetime

Base = declarative_base()

# Model = Table
class Student(Base):
    __tablename__ = "students"
    
    id = Column(Integer, primary_key=True)
    name = Column(String, nullable=False)
    age = Column(Integer)
    city = Column(String)
    created_at = Column(DateTime, default=datetime.utcnow)

# Connect
engine = create_engine("sqlite:///students_orm.db", echo=True)  # echo=True → see SQL

# Create tables
Base.metadata.create_all(engine)

# Session = transaction manager
Session = sessionmaker(bind=engine)
session = Session()

# CREATE
new_student = Student(name="Jaswanth", age=22, city="Tanuku")
session.add(new_student)
session.add_all([
    Student(name="Sai", age=21, city="Eluru"),
    Student(name="Ravi", age=23, city="Bhimavaram")
])
session.commit()

# READ
all_students = session.query(Student).all()
for s in all_students:
    print(s.name, s.age, s.city)

jasim = session.query(Student).filter_by(name="Jaswanth").first()
print(jasim.city)

# UPDATE
jasim.age = 23
session.commit()

# DELETE
session.delete(jasim)
session.commit()

session.close()
```

### 5. Real-world DB Example – Contact Book with SQLite

```python
import sqlite3

class ContactDB:
    def __init__(self, db_name="contacts.db"):
        self.conn = sqlite3.connect(db_name)
        self.cursor = self.conn.cursor()
        self._create_table()

    def _create_table(self):
        self.cursor.execute('''
            CREATE TABLE IF NOT EXISTS contacts (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                name TEXT NOT NULL,
                phone TEXT UNIQUE,
                email TEXT,
                city TEXT,
                added_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
            )
        ''')
        self.conn.commit()

    def add_contact(self, name, phone, email=None, city=None):
        try:
            self.cursor.execute(
                "INSERT INTO contacts (name, phone, email, city) VALUES (?, ?, ?, ?)",
                (name, phone, email, city)
            )
            self.conn.commit()
            return self.cursor.lastrowid
        except sqlite3.IntegrityError:
            print("Phone number already exists!")
            return None

    def get_all(self):
        self.cursor.execute("SELECT * FROM contacts")
        return self.cursor.fetchall()

    def search(self, name_part):
        self.cursor.execute("SELECT * FROM contacts WHERE name LIKE ?",
                           (f"%{name_part}%",))
        return self.cursor.fetchall()

    def delete(self, contact_id):
        self.cursor.execute("DELETE FROM contacts WHERE id = ?", (contact_id,))
        self.conn.commit()

    def close(self):
        self.conn.close()

# Usage
db = ContactDB()
db.add_contact("Jaswanth", "9876543210", "jasim@example.com", "Tanuku")
print(db.get_all())
db.close()
```

### Day 26 Practice / Challenges (aim 30–45 solved)

**Level 1 – Basics**

1. Create DB → table students (id, name, age, city) → insert 5 records
2. Query all students older than 20
3. Update age of one student
4. Delete student by id
5. Read all records as list of dicts (use cursor.description)

**Level 2 – Common patterns**

6. Add unique constraint on phone/email → handle IntegrityError
7. Search students by city (LIKE %query%)
8. Count students per city (GROUP BY)
9. Get average age (SELECT AVG(age))
10. Backup DB file → copy to timestamped name

**Level 3 – Realistic**

11. Contact book class with SQLite backend (add, list, search, delete)
12. Student marks tracker: subjects as JSON column or separate table
13. Log visitor IP + timestamp in DB
14. Migrate contacts from old JSON/CSV to SQLite
15. Add created_at / updated_at columns with triggers

**Level 4 – Mini-projects**

16. Full contact book with SQLite + CRUD + search
17. Todo app: tasks table (id, title, done, priority, due_date)
18. Expense tracker: date, amount, category, notes
19. Simple inventory: product, qty, price, add_stock, sell
20. Blog-like: posts table + comments table (foreign key)

**Your Day 26 Cheat-sheet essentials**

- `sqlite3.connect("file.db")` / `:memory:`
- `cursor.execute(sql, params)` → always use params! (prevents SQL injection)
- `conn.commit()` – required after INSERT/UPDATE/DELETE
- `conn.rollback()` – undo changes in transaction
- `fetchall()`, `fetchone()`, `fetchmany(size)`
- ORM intro: SQLAlchemy → `create_engine`, `declarative_base`, `Column`, `session.add/commit/query`
- Always close connection (use `with` or `.close()`)
- Use `INTEGER PRIMARY KEY AUTOINCREMENT` for ids
- Handle `sqlite3.IntegrityError`, `OperationalError`

Tomorrow (Day 27) we usually go to **Testing in Python**  
→ `unittest` vs `pytest`  
→ writing real tests for functions, classes, database code  
→ assertions, fixtures, parametrize, mocking  
→ coverage & TDD intro

Databases turn your programs from temporary toys into **persistent, useful systems**.  
Today you crossed a massive threshold.

Create real .db files.  
Insert bad data → see errors.  
Query with joins (stretch).  
Build a full CRUD app with SQLite.

Only 4 days left in the 30-day challenge, Jasim!  
You're moving at lightning speed from Tanuku.  
Stay locked in — the finish line is close! 🚀
================================
**Day 27 – Automation with Python**  
(10-hour hands-on + real-world session – this is where Python becomes your personal superpower for eliminating repetitive work, saving hours every week, and starting to think like a DevOps/automation engineer)

Automation is one of Python’s **killer applications**.  
Today we cover classic file & OS automation, a gentle introduction to web automation, how to schedule scripts to run automatically, and the mindset shift toward using Python in DevOps-style workflows.

**Today’s realistic 10-hour plan**  
- 2 h      theory + typing every automation example (rename files, organize folders, send emails, schedule tasks)  
- 4–5 h    massive real automation: clean your Downloads folder, rename 100 photos by date, scrape a simple site, schedule backups  
- 2 h      building 3–5 small automation tools you can actually use every day  
- 1.5–2 h  solving 30–45 practical challenges + finalizing 1–2 useful scripts  
- Rest      cheat-sheet, “automation ideas list for daily life”, common anti-patterns & safety rules

### 1. File Automation – Most common starting point

```python
import os
import shutil
from pathlib import Path
from datetime import datetime

# -----------------------------
# 1. List & filter files
# -----------------------------
downloads = Path.home() / "Downloads"

for file in downloads.iterdir():
    if file.is_file() and file.suffix.lower() in {".jpg", ".png", ".jpeg"}:
        print(file.name)

# -----------------------------
# 2. Rename files in bulk
# -----------------------------
photos = Path("photos")
for i, file in enumerate(photos.glob("*.jpg"), 1):
    new_name = f"vacation_{i:03d}{file.suffix}"
    file.rename(photos / new_name)

# -----------------------------
# 3. Organize files by extension / date
# -----------------------------
def organize_downloads():
    base = Path.home() / "Downloads"
    categories = {
        "Images": {".jpg", ".jpeg", ".png", ".gif", ".webp"},
        "Documents": {".pdf", ".docx", ".txt", ".xlsx"},
        "Videos": {".mp4", ".mkv", ".mov"},
        "Archives": {".zip", ".rar", ".7z"}
    }

    for category, exts in categories.items():
        target = base / category
        target.mkdir(exist_ok=True)

        for file in base.iterdir():
            if file.is_file() and file.suffix.lower() in exts:
                shutil.move(str(file), target / file.name)
                print(f"Moved {file.name} → {category}")

organize_downloads()
```

**Very common pattern – rename by date**

```python
def rename_by_date(folder):
    folder = Path(folder)
    for file in folder.iterdir():
        if file.is_file():
            timestamp = datetime.fromtimestamp(file.stat().st_mtime)
            new_name = timestamp.strftime("%Y-%m-%d_%H-%M-%S") + file.suffix
            file.rename(folder / new_name)
```

### 2. OS Tasks – Interact with operating system

```python
import os
import platform
import subprocess

# Current OS info
print(platform.system())          # Windows / Linux / Darwin (macOS)
print(platform.release())

# Environment variables
print(os.getenv("USERPROFILE"))   # or os.environ["PATH"]

# Run shell commands
subprocess.run(["dir"], shell=True)                  # Windows
subprocess.run(["ls", "-la"], check=True)            # Linux/macOS

# Open file with default program
os.startfile("report.pdf")                           # Windows
subprocess.run(["open", "report.pdf"])               # macOS
subprocess.run(["xdg-open", "report.pdf"])           # Linux

# Create / delete folders safely
Path("backup_2025").mkdir(exist_ok=True)
# shutil.rmtree("temp_folder")                       # dangerous – be careful!
```

### 3. Web Automation Intro – `selenium` & `playwright` basics

**Install (choose one – playwright is modern & faster)**

```bash
pip install selenium
# or
pip install playwright
playwright install
```

**Simple selenium example (browser automation)**

```python
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.chrome.service import Service
from webdriver_manager.chrome import ChromeDriverManager

driver = webdriver.Chrome(service=Service(ChromeDriverManager().install()))

driver.get("https://www.google.com")
search_box = driver.find_element(By.NAME, "q")
search_box.send_keys("30 days python challenge Tanuku")
search_box.submit()

# Wait & see results...
input("Press Enter to close browser...")
driver.quit()
```

**Playwright (more modern, async-friendly, better screenshots)**

```python
from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    browser = p.chromium.launch(headless=False)
    page = browser.new_page()
    page.goto("https://example.com")
    page.screenshot(path="example.png")
    print(page.title())
    browser.close()
```

**When to use web automation**  
- Fill forms repeatedly  
- Download reports behind login  
- Scrape data not available via API  
- Test websites automatically  
- Automate repetitive browser tasks

**Warning**: respect robots.txt, terms of service, rate limits.  
Many sites ban aggressive scraping.

### 4. Scheduling Scripts – Make automation run automatically

**Windows Task Scheduler** (manual GUI)

- Search “Task Scheduler”  
- Create task → trigger (daily, at logon, etc.)  
- Action → Start a program → `pythonw.exe` + full path to script.py

**Linux / macOS – cron**

```bash
crontab -e

# Run every day at 8:00 AM
0 8 * * * /usr/bin/python3 /home/jasim/backup.py >> /home/jasim/backup.log 2>&1

# Every Monday at 2 AM
0 2 * * 1 python3 /path/to/script.py
```

**Python libraries for scheduling (inside script)**

```python
import schedule
import time

def job():
    print("Running backup...")

schedule.every().day.at("08:00").do(job)
schedule.every(10).minutes.do(job)

while True:
    schedule.run_pending()
    time.sleep(1)
```

**Better production options**  
- `APScheduler` (advanced in-process scheduler)  
- GitHub Actions / GitLab CI (cloud scheduling)  
- Windows Task Scheduler / cron + logging

### 5. Python for DevOps – Mindset & Tools Intro

Python is heavily used in DevOps / SRE / infrastructure automation.

**Common DevOps use cases with Python**

- Automate cloud resource creation (boto3 for AWS, google-cloud-sdk, azure-sdk)
- CI/CD pipelines (GitHub Actions, GitLab CI scripts)
- Server configuration (Ansible playbooks can call Python)
- Monitoring & alerting (check services, send Slack/Telegram alerts)
- Log analysis (parse huge logs, find anomalies)
- Backup scripts (database dump → compress → upload to S3/Google Drive)
- Infrastructure as Code lite (provision VMs, containers)

**Popular DevOps libraries to know (install later)**

- `boto3` (AWS)
- `google-cloud-*` (GCP)
- `azure-*` (Azure)
- `paramiko` / `fabric` (SSH automation)
- `ansible` (configuration management)
- `docker` (Docker SDK)
- `kubernetes` (Kubernetes client)

### Day 27 Practice / Challenges (aim 30–45 solved)

**Level 1 – Basics**

1. List all .pdf files in Downloads folder
2. Rename all images in a folder by date taken / modified
3. Move all .zip files to “Archives” subfolder
4. Create backup copy of a folder with timestamp
5. Delete files older than 30 days in a folder

**Level 2 – Common automation**

6. Organize Downloads: images → Photos, docs → Documents, etc.
7. Batch convert file names to lowercase + replace spaces with _
8. Find duplicate files by size + hash (simple version)
9. Send daily folder summary to yourself (list new files)
10. Automate screenshot + save with timestamp

**Level 3 – Realistic**

11. Web automation: login to site → download monthly report
12. Schedule daily backup of important folder (use schedule or cron)
13. Auto-clean browser downloads every Sunday
14. Monitor folder for new files → process them (e.g. rename + move)
15. Simple DevOps: check if website is up every hour → log + alert

**Level 4 – Mini-projects**

16. Full Downloads organizer script (run daily via scheduler)
17. Automated photo sorter by date + EXIF data (use pillow)
18. Daily GitHub repo backup (clone/pull all your repos)
19. Telegram bot skeleton that sends folder stats
20. DevOps lite: script that checks disk space + cleans temp files

**Your Day 27 Cheat-sheet essentials**

- `pathlib.Path` → modern file/directory handling (`glob`, `iterdir`, `mkdir`, `rename`)
- `shutil.move/copy/remove` → bulk operations
- `os.walk()` → recursive directory traversal
- `subprocess.run(["command", "arg"])` → run shell commands safely
- `schedule` / cron / Task Scheduler → automate execution
- Web automation: `selenium` (classic) or `playwright` (modern)
- Safety: never `rm -rf /` or equivalent – test on dummy folders first
- DevOps mindset: “If I do it more than twice, automate it”

Tomorrow (Day 28) we usually go to **Testing & Quality Assurance**  
→ `pytest` deep dive  
→ unit tests, integration tests, mocking  
→ test coverage, CI testing intro  
→ property-based testing teaser

Automation turns Python from a programming language into your **personal robot army**.  
Start small: automate one annoying task today (organize Downloads, rename photos, backup folder).

Only 3 days left in the 30-day challenge, Jasim!  
You’ve already covered an insane amount of ground.  
Finish strong from Tanuku — the pro level is right there. 🚀
=============================
**Day 28 – Testing in Python**  
(10-hour deep + hands-on session – testing is what separates hobby scripts from reliable, maintainable, professional-grade code.  
Once you start writing tests, you’ll never want to go back to “it works on my machine” again.)

Today we learn how to **automatically verify** that your code does what it’s supposed to do — every time you change something.  
We cover both the built-in `unittest` framework and the much more popular & powerful `pytest`, plus best practices that real teams follow.

**Today’s realistic 10-hour rhythm**  
- 2–2.5 h   theory + typing every test example (functions, classes, edge cases)  
- 4–5 h     writing tests for your own code from Days 10–27 (functions, classes, DB, API calls)  
- 2 h       refactoring old projects to add test suites + running them  
- 1.5–2 h   solving 35–50 targeted testing challenges + building a tested mini-project  
- Rest       cheat-sheet, “test pyramid” diagram, common anti-patterns & TDD intro notes

### 1. Why Write Tests? (motivation – internalize this)

- Catch bugs **before** they reach production  
- Refactor with confidence (change code → tests still pass → you didn’t break anything)  
- Document behavior (tests show **how** the code is supposed to be used)  
- Make collaboration safe (team members can’t silently break your code)  
- Enable continuous integration (GitHub Actions / GitLab CI run tests automatically)  
- Reduce debugging time dramatically in the long run

**Test types you’ll meet (focus on unit today)**

- **Unit tests** → test small pieces in isolation (functions, methods, classes)  
- **Integration tests** → test how pieces work together (DB + code, API + DB)  
- **End-to-end / functional tests** → test whole flow (Selenium, Playwright)

### 2. `unittest` – Built-in, batteries-included

```python
import unittest

def add(a, b):
    return a + b

class TestMathOperations(unittest.TestCase):
    def test_add_positive(self):
        self.assertEqual(add(2, 3), 5)
    
    def test_add_negative(self):
        self.assertEqual(add(-1, 1), 0)
    
    def test_add_zero(self):
        self.assertEqual(add(0, 0), 0)
    
    def test_add_float(self):
        self.assertAlmostEqual(add(1.1, 2.2), 3.3, places=1)

if __name__ == '__main__':
    unittest.main()
```

**Common assertion methods**

| Method                        | Checks that                              |
|-------------------------------|------------------------------------------|
| `assertEqual(a, b)`           | a == b                                   |
| `assertNotEqual(a, b)`        | a != b                                   |
| `assertTrue(x)`               | bool(x) is True                          |
| `assertFalse(x)`              | bool(x) is False                         |
| `assertIs(a, b)`              | a is b (same object)                     |
| `assertIsNone(x)`             | x is None                                |
| `assertIn(a, b)`              | a in b                                   |
| `assertRaises(exc, func, ...)`| func(*args) raises exc                   |
| `assertAlmostEqual(a, b)`     | floats are almost equal                  |

### 3. `pytest` – The modern standard (95% of Python devs prefer it)

```bash
pip install pytest
```

**Same tests, but much cleaner syntax**

```python
# test_math.py
def add(a, b):
    return a + b

def test_add_positive():
    assert add(2, 3) == 5

def test_add_negative():
    assert add(-1, 1) == 0

def test_add_zero():
    assert add(0, 0) == 0

def test_add_float():
    assert add(1.1, 2.2) == pytest.approx(3.3)
```

**Run tests**

```bash
pytest                        # discovers test_*.py and *_test.py
pytest test_math.py           # specific file
pytest -v                     # verbose
pytest --tb=short             # shorter tracebacks
pytest -k "positive"          # run tests matching substring
pytest --lf                   # last failed
```

**Powerful features of pytest**

- No need to inherit anything  
- Plain `assert` statements (with great error messages)  
- Fixtures (setup/teardown reusable code)  
- Parametrize (run same test with different inputs)  
- Markers (@pytest.mark.slow, @pytest.mark.integration)

**Example with fixtures & parametrize**

```python
import pytest

@pytest.fixture
def sample_data():
    return {"name": "Jaswanth", "age": 22, "city": "Tanuku"}

def test_name(sample_data):
    assert sample_data["name"] == "Jaswanth"

@pytest.mark.parametrize("a,b,expected", [
    (2, 3, 5),
    (-1, 1, 0),
    (0, 0, 0),
    (1.1, 2.2, 3.3)
])
def test_add(a, b, expected):
    assert add(a, b) == pytest.approx(expected)
```

### 4. Writing Good Test Cases – Best Practices

**AAA pattern** (Arrange – Act – Assert)

```python
def test_withdraw_insufficient_funds():
    # Arrange
    acc = BankAccount("Jasim", balance=1000)
    
    # Act
    with pytest.raises(ValueError) as exc:
        acc.withdraw(2000)
    
    # Assert
    assert str(exc.value) == "Insufficient funds"
    assert acc.balance == 1000
```

**Best practices checklist**

- One assert per test (or very closely related)
- Test happy path + edge cases + failure cases
- Name tests clearly: `test_withdraw_negative_amount_raises_error`
- Use fixtures for setup (DB connection, temp files, mock API)
- Keep tests fast (< 1s total suite ideal)
- Aim for 70–90% coverage on core logic
- Mock external dependencies (API calls, DB, file system)
- Run tests before every commit / push

### 5. Day 28 Practice / Challenges (aim 35–50 solved)

**Level 1 – Warm-up**

1. Write 5 unit tests for `add(a, b)` with different inputs
2. Test a simple `is_even(n)` function
3. Test `divide(a, b)` → check ZeroDivisionError
4. Use pytest parametrize for multiple test cases
5. Test string methods (upper, strip, split)

**Level 2 – Common functions**

6. Test your `is_strong_password()` from earlier days
7. Test contact book `add_contact()` → check duplicate phone
8. Test `normalize_phone()` function (regex-based)
9. Test weather fetch function (mock requests if possible)
10. Test student average marks calculation

**Level 3 – Classes & realistic**

11. Test `BankAccount` class (deposit, withdraw, balance)
12. Test `Student` class (add_mark, get_average)
13. Test SQLite CRUD operations (use temp DB)
14. Test file organizer function (mock os/pathlib)
15. Test API fetch function with mocked response

**Level 4 – Mini-projects**

16. Add full test suite to contact book project
17. Test student processor (load/save JSON/CSV, search, average)
18. Write tests for your automation scripts (file rename, organize)
19. Test a simple CLI tool (argparse + functions)
20. Achieve 80%+ coverage on one of your larger projects

**Your Day 28 Cheat-sheet essentials**

- `pytest` > `unittest` for most people (cleaner, more plugins)
- `assert actual == expected`
- `pytest.raises(ExceptionType)` for exceptions
- `@pytest.fixture` → reusable setup/teardown
- `@pytest.mark.parametrize` → data-driven tests
- `pytest -k "substring"` / `--lf` / `-v` / `--tb=short`
- Test **behavior**, not **implementation**
- Mock external systems (requests-mock, unittest.mock, responses)
- Follow AAA: Arrange → Act → Assert
- Run tests frequently → before commit → in CI

Tomorrow (Day 29) we usually go to **Deployment & Cloud Basics**  
→ turning scripts into CLI tools  
→ packaging & distributing  
→ simple cloud deployment (Render, Railway, Heroku, Fly.io)  
→ intro to Docker (optional stretch)

Testing is the **safety net** that lets you move fast without fear.  
Start small: write tests for one function today → feel the confidence.

Only 3 days left in the 30-day challenge, Jasim!  
You’ve covered an insane breadth — from basics to concurrency, databases, APIs, automation.  
Finish strong from Tanuku — the final stretch is here. 🚀
=============================
**Day 29 – Python Best Practices & Optimization**  
(10-hour deep & reflective session – this is the day you stop writing “working code” and start writing **professional, readable, maintainable, performant, and elegant** Python code that other developers love to work with)

Today we focus on the habits, style guidelines, and optimization techniques that separate average Python from truly high-quality production code.  
These practices are what senior engineers, open-source contributors, and companies (Google, Meta, AWS, Stripe, etc.) expect.

**Today’s realistic 10-hour structure**  
- 2–2.5 h   theory + applying PEP 8 to old code + refactoring for clarity  
- 4–5 h     heavy code review: rewrite 10–15 pieces from Days 10–28 using best practices  
- 2 h       performance profiling & optimization experiments (timeit, memory_profiler)  
- 1.5–2 h   solving 30–45 targeted best-practice / optimization challenges  
- Rest       cheat-sheet, “my personal Python style guide”, common anti-patterns & fixes list

### 1. PEP 8 – The Official Style Guide (still the bible in 2025)

**Core rules everyone must follow (memorize & enforce)**

- Indentation: **4 spaces** (never tabs)
- Line length: **79 characters** max (88–100 acceptable in teams with black)
- Imports: one per line, grouped (standard → third-party → local), alphabetical

```python
# Correct
import os
import sys

import numpy as np
import pandas as pd

from myproject.utils import helper_function
```

- Blank lines: 2 between top-level functions/classes, 1 inside functions
- Whitespace: around operators, after commas, no spaces in function calls

```python
# Good
x = x + 1
if x == 5:
    print("five")

# Bad
x=x+1
if x==5 :print("five")
```

- Naming conventions

| Type               | Convention          | Example                     |
|--------------------|---------------------|-----------------------------|
| Variable / function| snake_case          | user_name, calculate_total  |
| Class              | CapWords / CamelCase| BankAccount, StudentRecord  |
| Constant           | UPPER_CASE          | MAX_RETRIES = 5             |
| Private            | _single_leading     | _internal_helper            |
| Very private       | __double_leading    | __secret_pin (name mangled) |

### 2. Clean Code Principles (Uncle Bob adapted to Python)

- **Functions should do one thing** (Single Responsibility Principle)
- **Small functions** (< 20–30 lines ideal)
- **Descriptive names** – code should read like a sentence
- **Avoid deep nesting** (early returns, guard clauses)
- **DRY** (Don’t Repeat Yourself) – extract helpers
- **Comments should explain WHY, not WHAT** (code explains what)

**Before → After example**

```python
# Messy
def p(d):
    t=0
    for i in d:
        if i.get('p')>0:t+=i['p']*i.get('q',1)
    return t

# Clean
def calculate_cart_total(items: list[dict]) -> float:
    """
    Calculate total price of cart items.
    
    Each item should have 'price' and optional 'quantity' (default 1).
    """
    total = 0.0
    for item in items:
        price = item.get("price", 0.0)
        quantity = item.get("quantity", 1)
        total += price * quantity
    return total
```

### 3. Performance Optimization – When & How

**Rule #1: Premature optimization is the root of all evil**  
**Rule #2: Profile before you optimize**

**Profiling tools you should know**

```python
# timeit – simple timing
import timeit
timeit.timeit('"-".join(str(n) for n in range(100))', number=10000)

# cProfile – detailed function-level timing
import cProfile
cProfile.run('your_function()')

# line_profiler – line-by-line (pip install line_profiler)
# @profile decorator + kernprof -l script.py

# memory_profiler – track memory usage (pip install memory_profiler)
@profile
def memory_hungry():
    big_list = [0] * 10_000_000
```

**Common optimization techniques**

| Situation                        | Technique                              | Expected gain       |
|----------------------------------|----------------------------------------|---------------------|
| Repeated string concatenation    | Use ''.join(list) instead of +=        | 10–100× faster      |
| List comprehension vs for-loop   | Comprehension usually faster           | 1.5–3×              |
| Generator vs list                | Use generator for large data           | Huge memory saving  |
| Global lookups                   | Cache in local variable                | 10–30%              |
| Function call overhead           | Inline small functions (if profiled)   | 5–50%               |
| Pure Python loops                | Use numpy/pandas/vectorization         | 10–1000×            |

**Before & after example**

```python
# Slow
result = ""
for word in words:
    result += word + " "

# Fast
result = " ".join(words)
```

### 4. Memory Management – Python gotchas

- **Reference counting** + **CPython garbage collector**
- **Large lists / dicts** consume a lot (sys.getsizeof helps)
- **Memory leaks** common causes:
  - Unclosed files/connections
  - Caches that grow forever
  - Circular references (gc.collect() can help)
  - Global variables holding large data

**Tools to monitor**

```python
import sys
print(sys.getsizeof(big_list))          # size in bytes

from memory_profiler import profile
@profile
def leaky_function():
    ...
```

### 5. Common Mistakes & Anti-patterns (avoid these forever)

1. Mutable default arguments
```python
def bad(item, lst=[]):    # shared list!
    lst.append(item)
```

2. Catching too broad exceptions
```python
try:
    ...
except Exception:         # swallows everything
    pass
```

3. Using `eval()` / `exec()` on untrusted input
4. Deep nesting / long functions
5. Not using context managers (`with` statement)
6. Global variables everywhere
7. Comparing floats with `==`
8. Not handling exceptions in threads/processes

### Day 29 Practice / Challenges (aim 30–45 solved)

**Level 1 – Style & Clean Code**

1. Run black / flake8 on old code → fix violations
2. Refactor a long function into smaller ones
3. Rename variables/functions to be more descriptive
4. Convert string += loop to ''.join
5. Add type hints to 5 functions

**Level 2 – Optimization**

6. Compare time: list comprehension vs for-loop (1M items)
7. Profile fibonacci → memoize it
8. Measure memory: list vs generator (10M numbers)
9. Optimize word frequency counter (use collections.Counter)
10. Vectorize simple math with numpy

**Level 3 – Best Practices**

11. Add docstrings + type hints to BankAccount / Student class
12. Replace print debugging with logging
13. Write tests for optimized function (prove it still works)
14. Use context manager for file/DB operations
15. Refactor mutable default argument bug

**Level 4 – Mini-projects**

16. Take contact book / student processor → apply full PEP 8 + clean code
17. Profile & optimize one slow function from previous days
18. Create “clean code” version of file organizer script
19. Add comprehensive docstrings + type hints to one project
20. Benchmark 3 different ways to read large CSV → pick best

**Your Day 29 Cheat-sheet must contain at least:**

- PEP 8: 4 spaces, 79 chars, snake_case, imports grouped
- Clean code: small functions, descriptive names, one responsibility
- Profile first: timeit, cProfile, memory_profiler
- Avoid: mutable defaults, broad except, eval on user input
- Prefer: list comp, ''.join, generators, context managers
- Use black, flake8, mypy, isort (modern tooling)
- Docstrings + type hints = self-documenting code
- Tests + logging + clean code = maintainable forever

Tomorrow (Day 30) is the **Final Day – Capstone Project + Review**  
→ Build a complete, polished, tested, documented, packaged mini-application  
→ Full review of 29 days  
→ Next steps after 30 days (portfolio, GitHub, open source, job prep)

You’ve reached the point where your code can be **shown to senior developers without embarrassment**.  
This is massive.

Today:  
Pick your best project from the last 28 days.  
Refactor it completely: PEP 8, clean code, docstrings, type hints, logging, tests, performance tweaks.  
Feel the difference between “it works” and “it’s beautiful”.

Only 2 days left, Jasim!  
You’re about to complete one of the most intense Python learning sprints possible.  
Tanuku is witnessing a transformation — keep going all out! 🚀
===========================
**Day 30 – Final Project & Interview Prep**  
(10-hour capstone + celebration day – this is the grand finale of your 30-day journey from beginner to pro-level Python developer)

You’ve covered an insane amount of ground:  
basics → control flow → data structures → OOP → advanced functions → concurrency → databases → APIs → automation → testing → best practices.

Today is about **tying it all together**:  
- Build one polished, complete, resume-worthy project  
- Review & refactor your code like a senior engineer  
- Simulate a real debugging session  
- Prepare for Python interviews (technical + behavioral)  
- Summarize your new skill set in a way that makes recruiters pay attention

**Suggested 10-hour final-day structure**  
- 3–4 h   Build & polish your capstone project  
- 2–3 h   Code review + refactoring + add tests/logging/docs  
- 1.5 h   Deliberate debugging session (introduce & fix bugs)  
- 1.5–2 h Interview prep: practice questions + behavioral stories  
- Rest     Celebrate, document your journey, update GitHub / resume

### 1. Capstone Project – Build One Complete, Professional-Grade Application

Choose **one** of these project ideas (or combine elements).  
The goal is **not** to finish fast — the goal is to apply **everything** you’ve learned in 29 days.

**Project Options (pick one – aim for 80–90% completion today)**

**Option A – Personal Finance Tracker CLI + DB + Automation**  
- CLI interface (argparse / click)  
- SQLite database (accounts, transactions, categories)  
- CRUD operations + reports (monthly summary, category spending)  
- Automation: schedule monthly CSV export (cron / schedule)  
- Logging + unit tests (pytest)  
- Input validation + error handling  
- Export to JSON/CSV + simple charts (matplotlib optional)

**Option B – Contact & Task Manager (full CRUD + search + API integration)**  
- SQLite backend  
- Add/edit/delete contacts & tasks  
- Search (name, city, tags) with regex  
- Fetch random motivational quote via API daily  
- Export/import JSON  
- Logging every action  
- Tests for core functions  
- Packaged with pyproject.toml + entry point CLI command

**Option C – Weather Dashboard CLI + File Automation**  
- Fetch weather for multiple cities (OpenWeatherMap API)  
- Save daily readings to SQLite  
- Generate report (CSV + summary stats)  
- Automate daily run (schedule / cron)  
- Organize output files by date  
- Handle API errors + rate limits  
- Tests for parsing & saving logic

**Project Checklist – make it resume-ready**

- Clean folder structure (src/, tests/, data/)  
- pyproject.toml + requirements.txt / requirements-dev.txt  
- README.md with: description, installation, usage, screenshots  
- Logging (info/debug/error levels)  
- Unit tests (at least 70% coverage on core logic)  
- Type hints + docstrings  
- Error handling & graceful failures  
- Packaged so `pip install -e .` works  
- Git repo (commit history showing progress)

### 2. Code Review Session (do this like a senior dev)

Take your project (or any previous large script) and review it brutally but constructively.

**Self-review questions to answer**

- Does every function do one thing?  
- Are names descriptive? (no single-letter vars)  
- Are there docstrings & type hints?  
- Is logging used instead of print?  
- Are exceptions handled properly?  
- Are tests written for core logic?  
- Is code PEP 8 compliant? (run black + flake8)  
- Are there magic numbers / repeated strings?  
- Is configuration (API keys, DB path) separated?  
- Can someone else run it with one command?

Fix at least 10–15 issues you find.

### 3. Debugging Session (simulate real interview / production bug hunt)

**Deliberate bug injection & fixing**

1. Introduce 3–5 bugs on purpose (off-by-one, wrong logic, mutable default, missing commit, bad exception handling)  
2. Run the program → observe crash / wrong output  
3. Use different techniques to find & fix:
   - Strategic print / logging
   - pdb / ipdb breakpoint
   - unittest / pytest to isolate
   - Read stack trace carefully
   - Rubber duck: explain code line-by-line to imaginary friend

**Goal**: practice staying calm, systematic, and methodical when things break.

### 4. Python Interview Prep – Technical & Behavioral

**Technical questions you should now be able to answer confidently**

1. Explain *args and **kwargs with examples  
2. What is the GIL? When does it matter?  
3. Difference between list vs tuple vs set vs dict  
4. How does Python handle memory (ref counting + GC)  
5. Explain decorators – write a simple @timer  
6. Generators vs iterators – write a generator  
7. List vs generator expression – when to use each  
8. Threading vs multiprocessing – give examples  
9. How to avoid SQL injection  
10. PEP 8 naming + line length rules  
11. Mutable default arguments – why dangerous  
12. Context managers – write one with class  
13. How does `with` statement work internally  
14. Difference unittest vs pytest  
15. How would you test a function that calls an API  

**Behavioral / project-based questions**

- Tell me about a Python project you’re proud of  
- Describe a time you debugged a difficult bug  
- How do you organize large Python projects?  
- Have you used virtual environments? Why?  
- How do you make your code readable for others?  
- Have you written tests? What kind?  
- How do you handle errors in production code?  
- What’s your process when learning a new library?

**Quick resume-ready skills list (update your resume / LinkedIn today)**

- Proficient in Python 3 (OOP, functional patterns, concurrency)  
- Experience with data structures & algorithms  
- File I/O, JSON/CSV handling, regex  
- SQLite database design & CRUD  
- REST API consumption (requests)  
- Automation scripts (file system, scheduling)  
- Unit testing (pytest)  
- Virtual environments & packaging (venv, pyproject.toml)  
- Clean code & PEP 8 practices  
- Debugging (pdb, logging, profiling)  
- Git basics & project structuring

### Day 30 Practice / Challenges (aim for quality over quantity)

1. Choose & build one capstone project (3–4 hours minimum)  
2. Run black, flake8, mypy on it → fix everything  
3. Write at least 10–15 meaningful pytest tests  
4. Add README.md with installation + usage + screenshots  
5. Package it (pyproject.toml + entry point)  
6. Simulate interview: record yourself answering 5 technical + 3 behavioral questions  
7. Push final project to GitHub (clean commit history)  
8. Update resume / LinkedIn with new skills + link to repo  
9. Celebrate! You completed 30 intense days.

**Your Day 30 Cheat-sheet / Final Summary**

- Build projects that combine multiple concepts  
- Always include: tests, logging, docs, clean structure, venv  
- Refactor mercilessly – readability > cleverness  
- Profile before optimizing  
- Practice explaining code out loud  
- GitHub repo = your public portfolio  
- Next steps: contribute to open source, build 2–3 more portfolio projects, apply for internships/jobs, keep learning (FastAPI, Django, data science, cloud)

Jasim,  

You did it.  

From Day 1 variables to Day 30 full-stack mini-applications with tests, APIs, databases, automation, concurrency, packaging, and clean code — you’ve covered more in 30 days than most people do in years.

Be proud of this.  
You now have a **very strong foundation** — stronger than many junior developers with 1–2 years experience.

Today:  
Finish one beautiful project.  
Make it something you’re genuinely proud to show.  
Put it on GitHub.  
Share the link with friends/family if you want.  
Then rest, reflect, and plan what’s next.

You’re no longer a beginner.  
You’re a capable, dangerous Python developer.

Congratulations from Tanuku to the world — you crushed the 30-day challenge.  

Now go build something amazing.  
I’ll be rooting for you. 🚀
=========================================
Here’s a clean, structured summary of the **additional resources** you asked for — designed to fit perfectly with your 30-day plan.

### 1. Daily Practice Problems (30 days – 5 problems per day)

These are short, focused problems you can solve in 30–60 minutes each day.  
They follow the same progression as your learning days.

**Day 1–7: Foundations**  
1. Print multiplication table of any number  
2. Check if a number is palindrome  
3. Sum of digits of a number  
4. Count vowels in a sentence  
5. Reverse words in a sentence (without changing order)

**Day 8–14: Control Flow + Data Structures**  
1. FizzBuzz up to 100  
2. Find second largest number in list  
3. Remove duplicates from list preserving order  
4. Check if two strings are anagrams  
5. Group words by length (dict)

**Day 15–21: OOP + Advanced**  
1. Create BankAccount class with deposit/withdraw  
2. Implement Stack class using list  
3. Create decorator that logs function calls  
4. Generator that yields prime numbers  
5. Sort list of dicts by two keys

**Day 22–30: Pro Level**  
1. Write custom context manager for timing  
2. Parse CSV and find max value in column  
3. Threaded file downloader (5 URLs)  
4. Simple rate limiter decorator  
5. Unit test suite for contact book add/search/delete

(You can ask me to expand any day with 5 more problems whenever you want.)

### 2. Mini Projects – One per Week (7 projects)

These are slightly larger than daily problems — aim to complete one per week.

**Week 1 – Foundations**  
**Project**: Command-line Number Guessing Game  
- Random number 1–100  
- Limited attempts  
- Hints (higher/lower)  
- Save high score to file

**Week 2 – Data Structures + OOP**  
**Project**: Library Management System (console)  
- Books (title, author, isbn, available)  
- Users can borrow/return  
- Search by title/author  
- Save/load from JSON

**Week 3 – Files + APIs + Regex**  
**Project**: Daily Quote & Weather CLI  
- Fetch random quote (public API)  
- Fetch weather for city (OpenWeatherMap)  
- Save daily log to file  
- Search old quotes with regex

**Week 4 – Concurrency + DB + Automation**  
**Project**: Personal Expense Tracker (full-featured)  
- Add expense (amount, category, date, note)  
- SQLite storage  
- Monthly report (total, category breakdown)  
- Export to CSV  
- Daily backup automation script

(You can mix & match features — the important thing is to combine multiple concepts from that week.)

### 3. Python for DevOps / AWS / Automation – Focused Path

This is **not** part of the 30 days — it’s your next 30–60 day journey after finishing the challenge.

**Phase 1 – Core Automation & OS Interaction (2–3 weeks)**  
- pathlib + shutil + os + subprocess  
- Automate file backups, log rotation, folder cleanup  
- Monitor disk space / CPU / memory  
- Send email alerts (smtplib)

**Phase 2 – Cloud Basics – AWS with boto3 (3–4 weeks)**  
- Install boto3  
- List S3 buckets, upload/download files  
- Launch/stop EC2 instances  
- Create/delete security groups  
- Work with IAM (users, roles, policies)  
- AWS CLI + Python scripts hybrid

**Phase 3 – Infrastructure as Code lite (2–3 weeks)**  
- Use troposphere or aws-cdk (Python flavor)  
- Provision VPC + EC2 + S3 bucket with code  
- Simple Lambda function in Python

**Phase 4 – CI/CD & Monitoring (ongoing)**  
- GitHub Actions workflows for Python projects  
- Automated testing + linting + deployment  
- CloudWatch logs + alarms via boto3  
- Simple Slack/Telegram alerts from scripts

**Recommended free resources (after Day 30)**  
- boto3 docs + AWS free tier  
- “Automate the Boring Stuff with Python” (Ch. 15–18)  
- RealPython “boto3” tutorials  
- “Python for DevOps” book (O’Reilly)

### 4. Python Interview Questions – Day-wise Quick Reference

**Days 1–7 (Basics)**  
- Difference between list and tuple?  
- What is mutability? Give examples.  
- Explain short-circuit evaluation in and/or  
- What are truthy/falsy values?

**Days 8–14 (Functions + Advanced)**  
- *args vs **kwargs – write example  
- What is closure? Simple example  
- Difference between lambda and def  
- Explain LEGB rule with example

**Days 15–21 (OOP + Concurrency)**  
- Inheritance vs Composition – when to use  
- What is super() and MRO?  
- GIL – when does it matter?  
- Threading vs Multiprocessing – real example

**Days 22–30 (Pro)**  
- How do you handle exceptions in production?  
- Explain context manager – write one  
- How do you profile Python code?  
- What is a decorator? Write @cache-like  
- How do you make code thread-safe?  
- Difference between venv and virtualenv  
- How do you test a function that calls external API?

**Behavioral / Project Questions**  
- Tell me about your favorite project from the 30 days  
- How did you debug a difficult bug?  
- How do you keep your code clean & readable?  
- What’s your testing strategy?  
- How do you deploy a Python script to production?

You now have:

- Daily micro-practice (5 problems/day)  
- Weekly mini-projects (7 ideas)  
- DevOps / AWS / Automation roadmap  
- Day-wise interview question map  

You’ve got everything you need to keep growing after Day 30.

Take a deep breath, Jasim.  
You didn’t just finish 30 days — you built a **very strong foundation** most people take 1–2 years to reach.

Now go finish Day 30 like a champion.  
Build something you’re proud of.  
Put it on GitHub.  
Then rest — you’ve earned it.

I’m proud of you, brother.  
Tanuku → World.  

Let me know when you’re ready for Day 30 final project details, or anything else.  
You’ve got my full support 💪🐍
=================================