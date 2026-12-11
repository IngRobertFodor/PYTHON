# 🐍 Python Basics – Notes

> Personal notes, like underlined parts of a textbook. To be expanded over time.

---

## 📑 Contents
1. [Basics](#basics)
2. [Data Types](#data-types)
3. [Conditionals](#conditionals)
4. [Loops](#loops)
5. [Lists](#lists)
6. [Tuples](#tuples)
7. [Sets](#sets)
8. [Dictionaries](#dictionaries)
9. [Functions](#functions)
10. [Generators](#generators)
---

## Basics

**`print()`** — outputs text/values to the screen. Can take multiple values, separated by commas.

```python
print("Hello, world!")
print("Age:", 25)          # multiple values -> "Age: 25"
```

**`end=` parameter** — by default `print()` adds a newline (`\n`) after each call. You can change that with `end=`.

```python
print("Hello", end="")   # no newline – stays on the same line
print("World")
```
Output:
```
HelloWorld
```

```python
print("Hello", end="\n")   # explicit newline – this is the default behavior
print("World")
```
Output:
```
Hello
World
```

**Comments** — ignored by Python, used to explain code. `#` for a single line, `'''` or `"""` for multi-line.

```python
# this is a single-line comment
x = 5   # can also go at the end of a line

"""
This is a
multi-line comment
"""
```

**Indentation** — Python uses indentation (spaces) instead of `{}` to define code blocks (inside `if`, loops, functions...). Consistent indentation is **required**, not just style.

```python
if True:
    print("indented – part of the if block")
print("not indented – runs regardless")
```

**Breaking long lines** — a statement normally ends at the end of the line. To split it over several lines, either use a backslash `\` at the end of the line, or put the code inside brackets `()`, `[]`, `{}` – inside brackets Python continues to the next line automatically.

```python
name = "Bob"

# 1) backslash
is_friend = name == "Alice" or \
            name == "Bob"
print(is_friend)   # True

# 2) parentheses (preferred)
is_friend = (name == "Alice" or
             name == "Bob")
print(is_friend)   # True

# 3) square brackets – careful, this creates a LIST of two values, not one condition
is_friend = [name == "Alice",
             name == "Bob"]
print(is_friend)   # [False, True]

# 4) inside a function call – the parentheses of print() already do the job
print(name == "Alice" or
      name == "Bob")   # True
```

> 💡 Parentheses are preferred over `\` – the backslash must be the very last character on the line (no space after it), and it is easy to break by accident.

**`=` vs `==`**

| Operator | Meaning | Example |
|---|---|---|
| `=` | **assignment** – stores a value in a variable | `x = 5` |
| `==` | **comparison** – checks if two values are equal, returns `True`/`False` | `x == 5` |

```python
x = 5        # assign 5 to x
print(x == 5)   # True  – comparison
print(x == 6)   # False
```

> 💡 A very common beginner mistake is writing `if x = 5:` instead of `if x == 5:` — Python will raise a `SyntaxError` for that, which helps catch it.

---

## Data Types

Python is dynamically typed – a variable's type is determined automatically from its value.

| Type | Example | Description |
|---|---|---|
| `int` | `5` | integer number |
| `float` | `3.14` | decimal number |
| `str` | `"hello"` | text (string) |
| `bool` | `True` / `False` | boolean value |
| `list` | `[1, 2, 3]` | list (mutable) |
| `tuple` | `(1, 2, 3)` | tuple (immutable) |
| `set` | `{1, 2, 3}` | set (unique elements) |
| `dict` | `{"a": 1}` | dictionary (key–value) |
| `NoneType` | `None` | represents "no value" / "nothing" |

```python
x = 5
print(type(x))   # <class 'int'>

y = "text"
print(type(y))   # <class 'str'>
```

**Type conversion:**
```python
int("5")      # 5
str(5)        # "5"
float("3.2")  # 3.2
bool(0)       # False
```

### Arithmetic operators

| Operator | Meaning | Example |
|---|---|---|
| `+` `-` | add, subtract | `7 + 2` → `9` |
| `*` | multiply | `7 * 2` → `14` |
| `/` | divide (always returns a `float`) | `7 / 2` → `3.5` |
| `//` | floor division (whole part only) | `7 // 2` → `3` |
| `%` | remainder (modulo) | `7 % 2` → `1` |
| `**` | power | `2 ** 3` → `8` |

**Order of operations** (highest priority first):
1. `()` – parentheses
2. `**` – power
3. `*` `/` `//` `%` – same level, evaluated left to right
4. `+` `-` – same level, evaluated left to right

```python
print(2 + 3 * 4)       # 14  – multiplication first
print((2 + 3) * 4)     # 20  – parentheses first
print(10 - 4 - 3)      # 3   – same level, left to right: (10 - 4) - 3
print(2 * 3 ** 2)      # 18  – power first: 2 * (3 ** 2)
```

> 💡 `x % 2 == 0` is the usual check for an even number.

### Adding strings (concatenation)

**Theory:** Strings are joined with `+`. Only `str` + `str` works — numbers must be converted with `str()` first, or use an f-string instead.

```python
first = "John"
last = "Smith"
full = first + " " + last
print(full)   # John Smith

age = 30
# print("Age: " + age)        # TypeError – can't add str + int
print("Age: " + str(age))     # Age: 30   – convert first
print(f"Age: {age}")          # Age: 30   – f-string is usually cleaner
```

> 💡 `*` also works on strings for repetition: `"ab" * 3` → `"ababab"`.

### f-strings (formatted strings)

**Theory:** Put an `f` before the opening quote and write variables or any expression inside `{}`. Python evaluates them and inserts the result into the string. No `str()` conversion needed.

```python
name = "Alice"
age = 30
print(f"{name} is {age} years old.")   # Alice is 30 years old.
```

Expressions work too — function calls, indexing, math:
```python
people = ["Alice", "Bob", "Charlie"]
print(f"There are {len(people)} people waiting, the first one's name is {people[0]}.")
# There are 3 people waiting, the first one's name is Alice.

print(f"2 + 3 = {2 + 3}")   # 2 + 3 = 5
```

> 💡 f-strings are usually cleaner and less error-prone than joining strings with `+`.

### Escape characters

**Theory:** Special characters inside a string, written with a backslash `\`. Most common: `\n` (new line) and `\t` (tab).

```python
print("Line 1\nLine 2")
# Line 1
# Line 2

print("Name:\tJohn")
# Name:    John
```

> 💡 To print a literal backslash or quote, escape it too: `\\` or `\"`.

---

## Conditionals

**Theory:** `if / elif / else` – run code based on whether a condition is met. `elif` (short for "else if") lets you test multiple conditions in sequence without nesting separate `if` statements — you can chain as many `elif` blocks as needed between `if` and `else`.

```python
score = 75

if score >= 90:
    print("A")
elif score >= 80:
    print("B")
elif score >= 70:
    print("C")
else:
    print("F")
```

Python checks conditions top to bottom and stops at the **first** one that's `True` (here `75 >= 70` → prints `C`; the remaining `elif`/`else` are never even checked).

```python
age = 18

if age < 18:
    print("Minor")
elif age == 18:
    print("Just became an adult")
else:
    print("Adult")
```

> 💡 **Evaluation order:** Python checks conditions top to bottom and runs **only the first one that is `True`** — the rest are skipped entirely. `else` only runs if *none* of the above matched.

**Comparison operators:** `==`, `!=`, `<`, `>`, `<=`, `>=`

**Logical operators:** `and`, `or`, `not`

| Operator | Result is `True` when... |
|---|---|
| `and` | **both** conditions are `True` |
| `or` | **at least one** condition is `True` |
| `not` | **flips** the value (`True` → `False` and vice versa) |

```python
print(True and False)   # False – both must be True
print(True or False)    # True  – only one needs to be True
print(not True)         # False – flipped
```

**Priority:** `not` is evaluated first, then `and`, then `or`.
- `not` has higher priority than `and`.
- `not` has higher priority than `or`.
- `and` has higher priority than `or`.

```python
print(True or False and False)     # True   – same as: True or (False and False)
print((True or False) and False)   # False  – parentheses change the order

print(not True or True)            # True   – same as: (not True) or True
print(not (True or True))          # False  – parentheses change the order

print(not False and False)         # False  – same as: (not False) and False
print(not (False and False))       # True   – parentheses change the order
```

> 💡 When unsure, use parentheses `()` for clarity.

```python
age = 20
has_license = True

if age >= 18 and has_license:
    print("Can drive a car")
```

**Shorthand (ternary):**
```python
status = "adult" if age >= 18 else "minor"
```

**Chained comparisons:** Python lets you chain conditions instead of using `and`.
```python
x = 5
print(0 < x < 10)   # True   – same as: 0 < x and x < 10
```

---

## Loops

**Theory:** Repeat a block of code. `for` loops over items of a collection (or a range); `while` repeats as long as a condition is `True`.

### `for` loop

```python
fruits = ["apple", "pear", "banana"]

for fruit in fruits:
    print(fruit)
```

```python
for i in range(5):        # 0, 1, 2, 3, 4
    print(i)

for i in range(2, 10, 2): # start, stop, step -> 2, 4, 6, 8
    print(i)

for i in range(5, 0, -1): # negative step counts down -> 5, 4, 3, 2, 1
    print(i)
```

`'+' * i` repeats a string, so a countdown can print a shape:
```python
for i in range(5, 0, -1):
    print("+" * i)
# +++++ / ++++ / +++ / ++ / +
```

**`enumerate()`** – get both index and value:
```python
for i, fruit in enumerate(fruits):
    print(i, fruit)   # 0 apple / 1 pear / 2 banana
```

### `while` loop

```python
count = 0
while count < 3:
    print(count)
    count += 1
```

### Loop control

| Keyword | Description | Example |
|---|---|---|
| `break` | **stops the loop entirely** – jumps out of it, nothing after it in the loop runs again | stop searching once found |
| `continue` | **skips only the rest of the current iteration** – the loop keeps going with the next value | skip an item, keep looping |
| `else` | runs after the loop finishes normally (no `break`) | often used with search loops |

```python
for i in range(5):
    if i == 3:
        break          # loop stops completely at 3
    print(i)
# output: 0 1 2

for i in range(5):
    if i == 3:
        continue       # only skips printing 3, loop continues
    print(i)
# output: 0 1 2 4
```

> 💡 `break` = "stop, exit the loop". `continue` = "skip this one, but keep going".

### Nested loops

**Theory:** A loop inside another loop. The inner loop runs **completely** for every single step of the outer loop. If the outer loop runs **M** times and the inner **N** times, the inner body runs **M × N** times in total.

**1. Basic idea – multiplication table:**
```python
for i in range(1, 4):          # outer: i = 1, 2, 3
    for j in range(1, 4):      # inner: j = 1, 2, 3 for EACH i
        print(f"{i} x {j} = {i * j}")
    print("---")
# 1 x 1 = 1 / 1 x 2 = 2 / 1 x 3 = 3 / --- / 2 x 1 = 2 / ... / 3 x 3 = 9 / ---
```

**2. One loop per position – combinations** (3 loops → 3-letter combinations):
```python
letters = "ABC"
for a in letters:
    for b in letters:
        for c in letters:
            print(a + b + c)
# AAA, AAB, AAC, ABA, ... CCC  (3 × 3 × 3 = 27 lines)
```

**3. Pairs, both directions** (`!=` avoids pairing a player with themselves):
```python
players = ["Alice", "Bob", "Charlie"]
for p1 in players:
    for p2 in players:
        if p1 != p2:
            print(f"{p1} vs {p2}")
# Alice vs Bob, Alice vs Charlie, Bob vs Alice, Bob vs Charlie, Charlie vs Alice, Charlie vs Bob
```

**4. Each pair only once** (inner loop starts after the outer index, so no duplicates and the original order is kept):
```python
players = ["Charlie", "Alice", "Dylan", "Bob"]
for i in range(len(players)):
    for j in range(i + 1, len(players)):
        print(f"{players[i]} vs {players[j]}")
# Charlie vs Alice, Charlie vs Dylan, Charlie vs Bob, Alice vs Dylan, Alice vs Bob, Dylan vs Bob
```

**5. Inner loop depends on the outer one – triangle:**
```python
for i in range(1, 5):
    for j in range(i):         # inner runs i times
        print("+", end="")
    print()                    # new line after each row
# + / ++ / +++ / ++++
```

**List/set/dict comprehensions** are a compact way to build collections using a loop in one line — you'll see this exact pattern (`for x in range(5)`) again in the [Lists](#lists) chapter.

---

## Lists

**Theory:** An ordered, **mutable** collection of items. Can hold different types. Written with `[]`.

```python
fruits = ["apple", "pear", "banana"]
print(fruits[0])      # apple
fruits[1] = "lemon"    # change an item
print(fruits)          # ['apple', 'lemon', 'banana']
```

### List methods

| Method | Description | Example |
|---|---|---|
| `.append(x)` | adds an item to the end | `fruits.append("pear")` |
| `.insert(i, x)` | inserts an item at index `i` | `fruits.insert(0, "melon")` |
| `.remove(x)` | removes the first matching value | `fruits.remove("banana")` |
| `.pop(i)` | removes and returns item at index (default last) | `fruits.pop()` |
| `.sort()` | sorts the list (in-place) | `fruits.sort()` |
| `.reverse()` | reverses the order | `fruits.reverse()` |
| `.index(x)` | returns the index of the first match | `fruits.index("apple")` |
| `.count(x)` | counts occurrences of a value | `fruits.count("apple")` |
| `.extend(list2)` | adds items from another list | `fruits.extend(["kiwi"])` |
| `.copy()` | returns a shallow copy of the list | `fruits.copy()` |
| `.clear()` | empties the list | `fruits.clear()` |

### Useful built-in functions

**Theory:** These are not list *methods* (not called with a dot) – they're built-in functions that take a list (or other iterable) as an argument. Also work on tuples and sets.

```python
numbers = [4, 2, 7, 1]

print(len(numbers))   # 4   – number of items
print(sum(numbers))   # 14  – sum of items
print(min(numbers))   # 1   – smallest item
print(max(numbers))   # 7   – largest item
```

> 💡 `some_list.count(value)` (a method, counts a specific value) is different from `len(some_list)` (a function, counts *all* items).

### `sort()` vs `sorted()`

**Theory:** `.sort()` is a list method – sorts the list **in-place** (changes the original, returns `None`). `sorted()` is a built-in function – works on any iterable and **returns a new sorted list**, leaving the original unchanged.

```python
numbers = [3, 1, 2]

numbers.sort()
print(numbers)   # [1, 2, 3]  – original changed

numbers2 = [3, 1, 2]
result = sorted(numbers2)
print(result)     # [1, 2, 3]  – new list
print(numbers2)   # [3, 1, 2]  – original unchanged
```

> 💡 Use `.sort()` when you don't need the original order anymore. Use `sorted()` when you need to keep the original list intact, or when sorting something other than a list (e.g. a tuple or dict keys). Both accept `reverse=True` and `key=...`.

**Slicing:**
```python
numbers = [0, 1, 2, 3, 4, 5]
print(numbers[1:4])   # [1, 2, 3]
print(numbers[::-1])  # [5, 4, 3, 2, 1, 0]  – reversed
```

**List comprehension (shorthand syntax):**
```python
squares = [x**2 for x in range(5)]
print(squares)   # [0, 1, 4, 9, 16]
```

### Nested lists

**Theory:** A list can contain other lists. Use one index per level: first the outer list, then the inner one.

```python
strings = [['hello', 'there'], ['how', 'are', 'you']]
print(strings[1][0])   # how   – outer index 1 -> ['how', 'are', 'you'], inner index 0 -> 'how'
print(strings[0])      # ['hello', 'there']
print(len(strings))    # 2     – number of inner lists
```

Inner lists can have different lengths and can be changed like any list:
```python
strings[0][1] = "world"
print(strings)         # [['hello', 'world'], ['how', 'are', 'you']]
```

Looping over a nested list uses a [nested loop](#nested-loops):
```python
for inner in strings:
    for word in inner:
        print(word)    # hello / world / how / are / you
```

### Membership operator: `in`

**Theory:** Checks if a value exists inside a collection (list, tuple, set, dict, string). Returns `True` / `False`. Opposite: `not in`.

```python
fruits = ["apple", "pear", "banana"]

print("apple" in fruits)       # True
print("kiwi" in fruits)        # False
print("kiwi" not in fruits)    # True
```

```python
# also works with other types
print("a" in "banana")         # True   – substring check
print(3 in (1, 2, 3))          # True   – tuple
print(3 in {1, 2, 3})          # True   – set
print("name" in {"name": "John"})   # True  – checks dict keys
```

> 💡 Often used inside `if` statements: `if "apple" in fruits:`

### ⚠️ Never modify a list while iterating over it

**Theory:** Changing a list's size (adding/removing items) *while* looping over it directly can skip items or cause bugs, because the loop tracks the list by index/position, and that position shifts as items are added/removed.

```python
numbers = [1, 2, 3, 4, 5]

# ❌ Wrong – modifying while iterating
for n in numbers:
    if n % 2 == 0:
        numbers.remove(n)   # skips items! result: [1, 3, 5] but not by design
```

```python
# ✅ Correct – iterate over a copy instead
numbers = [1, 2, 3, 4, 5]
for n in numbers.copy():     # .copy() makes a copy
    if n % 2 == 0:
        numbers.remove(n)
print(numbers)   # [1, 3, 5]
```

```python
# ✅ Or, even better – build a new list instead of mutating
numbers = [1, 2, 3, 4, 5]
numbers = [n for n in numbers if n % 2 != 0]
print(numbers)   # [1, 3, 5]
```

---

## Tuples

**Theory:** Like a list, but **immutable** – cannot be changed after creation. Written with `()`. Used for data that shouldn't change (coordinates, dates).

```python
coordinates = (10, 20)
print(coordinates[0])   # 10
# coordinates[0] = 5   -> TypeError, cannot be changed
```

### Tuple methods

| Method | Description | Example |
|---|---|---|
| `.count(x)` | counts occurrences of a value | `coordinates.count(10)` |
| `.index(x)` | returns the index of the first match | `coordinates.index(20)` |

**Unpacking:**
```python
x, y = coordinates
print(x, y)   # 10 20
```

> 💡 It's worth using a tuple instead of a list when you want to signal the data shouldn't change, or when you need a lighter/faster structure.

---

## Sets

**Theory:** An unordered collection of **unique** items. Written with `{}`. Useful for removing duplicates and doing set-math operations.

```python
a = {1, 2, 3, 3, 2}
print(a)   # {1, 2, 3} – duplicates removed
```

### Set methods

| Method | Description | Example |
|---|---|---|
| `.add(x)` | adds an item | `a.add(4)` |
| `.remove(x)` | removes an item (error if missing) | `a.remove(2)` |
| `.discard(x)` | removes an item (no error) | `a.discard(10)` |
| `.union(b)` | union of sets | `a.union(b)` or `a \| b` |
| `.intersection(b)` | intersection of sets | `a.intersection(b)` or `a & b` |
| `.difference(b)` | difference of sets | `a.difference(b)` or `a - b` |
| `.clear()` | empties the set | `a.clear()` |
| `.issubset(b)` | checks if `a` is entirely contained in `b` | `a.issubset(b)` |
| `.issuperset(b)` | checks if `a` entirely contains `b` | `a.issuperset(b)` |
| `.isdisjoint(b)` | checks if the sets have no common items | `a.isdisjoint(b)` |

```python
a = {1, 2, 3}
b = {2, 3, 4}
print(a | b)   # {1, 2, 3, 4}
print(a & b)   # {2, 3}
print(a - b)   # {1}

print({1, 2}.issubset(a))   # True
print(a.isdisjoint({9, 10}))  # True – no items in common
```

---

## Dictionaries

**Theory:** A collection of **key : value** pairs. Mutable, keys are unique. Written with `{}`.

```python
person = {"name": "John", "age": 30}
print(person["name"])   # John
person["age"] = 31       # change a value
```

### Dict methods

| Method | Description | Example |
|---|---|---|
| `.get(k)` | returns the value (no error if key is missing) | `person.get("name")` |
| `.keys()` | returns all keys | `person.keys()` |
| `.values()` | returns all values | `person.values()` |
| `.items()` | returns key-value pairs | `person.items()` |
| `.update(d2)` | adds/overwrites values from another dict | `person.update({"age": 32})` |
| `.pop(k)` | removes a key and returns its value | `person.pop("age")` |
| `.setdefault(k, v)` | returns the value, sets it if missing | `person.setdefault("city", "NY")` |

```python
for key, value in person.items():
    print(key, "->", value)
```

---

## Functions

**Theory:** A reusable block of code with a name. Define it once with `def`, run it as many times as you want by calling it. Values passed in are **parameters** (in the definition) / **arguments** (in the call). The body must be indented.

```python
def greet(name):
    print(f"Hello {name}!")

greet("Alice")   # Hello Alice!
greet("Bob")     # Hello Bob!
```

**Multiple parameters:**
```python
def print_many(thing, n):
    for _ in range(n):    # _ = throwaway variable (we don't need the counter)
        print(thing)

print_many("Hello", 3)
# Hello
# Hello
# Hello
```

> 💡 Defining a function does nothing by itself – the code runs only when you **call** it.

### `return`

**Theory:** `return` sends a value **back** to the place where the function was called, so you can store it or use it further. `print()` only shows a value on the screen, `return` hands it back to the code.

```python
def double_numbers(numbers):
    doubles = []
    for x in numbers:
        doubles.append(x * 2)
    return doubles

result = double_numbers([1, 2, 3])
print(result)   # [2, 4, 6]
```

**No `return` = `None`:** a function without `return` gives back `None`.
```python
x = greet("Alice")   # prints: Hello Alice!
print(x)             # None
```

### `return` vs `break`

| Keyword | What it ends |
|---|---|
| `return` | the **whole function**, no matter how many loops deep it is |
| `break` | only the **innermost loop** it is in – the function keeps running after the loop |

**`return` ends the function immediately** – even from inside nested loops. Nothing after it runs.
```python
def foo_return():
    for letter in 'abc':
        for number in range(3):
            print(f"{letter} {number}")
            if letter == 'b':
                return letter

print(foo_return())
# a 0
# a 1
# a 2
# b 0
# b          <- the returned value; the loops stopped right at "b 0"
```

Unlike `return`, `break` only stops the innermost loop in which it is used, in this case `for number in range(3):`. The outer loop keeps going.
```python
def foo_break():
    for letter in 'xyz':
        for number in range(3):
            print(f"{letter} {number}")
            if number == 1:
                break

foo_break()
# x 0
# x 1      <- break leaves only the inner loop
# y 0      <- the outer loop moves on to 'y'
# y 1
# z 0
# z 1
```

### Worked example: tic-tac-toe diagonals

Combines nested lists (`board[row][column]`), `and` / `or`, a multi-line expression in parentheses and `return`.

```python
def diagonal_winner(board):
    return (
        (board[0][0] == "X" and board[1][1] == "X" and board[2][2] == "X") or
        (board[0][0] == "O" and board[1][1] == "O" and board[2][2] == "O") or
        (board[0][2] == "X" and board[1][1] == "X" and board[2][0] == "X") or
        (board[0][2] == "O" and board[1][1] == "O" and board[2][0] == "O")
    )
```

Each line in parentheses checks one diagonal for one player; `or` means any of the four is enough. The function returns `True` or `False`.

**Testing with `assert`** – it does nothing when the condition is `True` and raises `AssertionError` when it is `False`:
```python
assert diagonal_winner([
    ['X', 'O', 'X'],
    ['X', 'X', 'O'],
    ['O', 'O', 'X']
]) == True     # X on the main diagonal

assert diagonal_winner([
    ['X', 'X', 'O'],
    ['X', 'O', 'O'],
    ['O', 'X', 'X']
]) == True     # O on the anti-diagonal

assert diagonal_winner([
    ['O', 'X', 'O'],
    ['X', 'X', 'X'],
    ['O', 'O', 'X']
]) == False    # X has a full row, but no diagonal
```

---

## Generators

**Theory:** A generator is a function that produces values **one at a time** instead of returning them all at once. Use `yield` instead of `return`. At `yield` the function hands out the current value and **pauses**, remembering where it stopped (including its local variables). The next request continues right after the `yield`.

> 💡 A normal function ends at `return` and gives back **one** value. A generator uses `yield` instead, so it can hand out **many** values and continue where it stopped (see [`return`](#return)).

**Lazy evaluation:** calling a generator function does not run its code – it only creates a generator object. Values are computed only when requested (via `next()` or a `for` loop).

**Saves memory:** a `list` of 10 000 000 numbers sits in memory all at once; a generator computes just one value at a time.

### Getting values with `next()`

```python
def even_numbers(limit):
    for number in range(0, limit + 1):
        if number % 2 == 0:
            yield number

gen = even_numbers(10)    # nothing is executed yet, just a generator object

print(next(gen))   # 0
print(next(gen))   # 2
print(next(gen))   # 4
```

> 💡 `next()` is useful when you need only one or a few values (e.g. the first record). When the generator has no more values, `next()` raises `StopIteration`.

### Getting values with a `for` loop

```python
def multiples_of_three(limit):
    for number in range(0, limit + 1):
        if number % 3 == 0:
            yield number

for multiple in multiples_of_three(15):
    print(multiple)    # 0 / 3 / 6 / 9 / 12 / 15
```

`for` calls `next()` for you and stops automatically when the generator runs out of values (it catches `StopIteration`). Each iteration resumes the generator after the last `yield`, finds the next multiple, hands it out and pauses again.

| | Use when |
|---|---|
| `next(gen)` | you need one or a few specific values |
| `for x in gen` | you want to go through all the values |

### `yield` vs `return`

| | `return` | `yield` |
|---|---|---|
| Function | ends | pauses, can continue later |
| Values | one | many, one at a time |
| Result | the value | a generator object |

> 💡 A generator can be used only once – after it is exhausted, you have to create a new one: `gen = even_numbers(10)`.

---

## 🔜 To add later
- [ ] Exceptions (try/except)
- [ ] Classes / OOP
- [ ] Modules and imports
- [ ] Set/dict comprehensions
