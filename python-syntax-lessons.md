# Python Syntax — 10 Lessons

Personal reference notes. Learned with Claude Code as part of transitioning from Frontend to Full-Stack + AI.

---

## Lesson 1: Variables and Types

No `let`, `const`, or `var` in Python. Just assign directly.

```python
name = "Deepak"
age = 12
is_senior = True
nothing = None

print(name, age, is_senior, nothing)
```

Check the type of anything using `type()`:

```python
type(name)       # <class 'str'>
type(age)        # <class 'int'>
type(is_senior)  # <class 'bool'>
type(nothing)    # <class 'NoneType'>
```

**Key differences from JS:**
- `True` / `False` — capital T and F (not `true` / `false`)
- `None` — capital N (not `null`)
- Two number types: `int` (12) and `float` (12.5)

---

## Lesson 2: Strings and f-strings

f-strings are Python's version of JS template literals.

```python
name = "Deepak"
years = 12

# f-string (use f prefix)
print(f"I have {years} years of experience")

# Math inside {}
print(f"Next year I will have {years + 1} years experience")

# Call methods inside {}
print(f"Uppercase: {name.upper()}")

# Multi-line string (triple quotes)
message = """
Hello,
My name is Deepak.
I am a developer.
"""
print(message)
```

**Common string methods:**

```python
text = "  hello world  "

print(text.strip())                    # remove spaces (like JS trim())
print(text.upper())                    # HELLO WORLD
print(text.replace("world", "python")) # hello python
print("hello".split("l"))             # ['he', '', 'o']
print("world" in text)                # True — check if substring exists
```

---

## Lesson 3: Lists, Dicts, Tuples

### List = JS Array

```python
skills = ["React", "Python", "FastAPI"]

print(skills[0])        # "React"
print(skills[-1])       # "FastAPI" — last item
print(len(skills))      # 3

skills.append("Azure")  # like JS .push()
skills.remove("React")  # removes by value
print(skills)
```

### Dict = JS Object

```python
engineer = {
    "name": "Deepak",
    "years": 12,
    "skills": ["React", "Python"]
}

print(engineer["name"])            # "Deepak"
print(engineer.get("age", 0))     # 0 — safe access with default, no crash
engineer["role"] = "Full Stack"   # add new key
print(engineer)
```

**`dict.get(key, default)`** — use this instead of `dict[key]` when the key might not exist. `dict[key]` crashes with `KeyError` if key is missing. `.get()` returns the default value instead.

### Tuple = Immutable List

```python
coordinates = (10, 20)
print(coordinates[0])   # 10
# coordinates[0] = 99   # ERROR — tuples cannot be changed
```

---

## Lesson 4: if/else and Loops

No curly braces — **indentation is the code**.

### if/else

```python
age = 12

if age > 10:
    print("senior")
elif age > 5:
    print("mid")
else:
    print("junior")
```

`elif` = JS `else if`.

### for loop

```python
skills = ["React", "Python", "FastAPI"]

for skill in skills:
    print(skill)
```

Loop over a dict:

```python
engineer = {"name": "Deepak", "years": 12}

for key, value in engineer.items():
    print(f"{key} = {value}")
```

### while loop

```python
count = 0
while count < 3:
    print(count)
    count += 1
```

---

## Lesson 5: Functions

`def` keyword. Same indentation rule.

```python
def greet(name, role="Engineer"):
    return f"Hello {name}, you are a {role}"

print(greet("Deepak"))               # uses default role
print(greet("Deepak", "Architect"))  # overrides default
```

**Keyword arguments** — name arguments when calling (order doesn't matter):

```python
print(greet(role="Lead", name="Deepak"))
```

**`*args` — variable number of positional arguments:**

```python
def add_all(*numbers):
    return sum(numbers)

print(add_all(1, 2, 3))        # 6
print(add_all(10, 20, 30, 40)) # 100
```

`*args` collects extra arguments as a list.

**`**kwargs` — variable keyword arguments:**

```python
def create_campaign(**details):
    for key, value in details.items():
        print(f"{key}: {value}")

create_campaign(name="Nike", budget=5000, channel="Instagram")
```

`**kwargs` collects extra keyword arguments as a dict. Common in FastAPI middleware and decorators.

---

## Lesson 6: Classes

`__init__` = constructor. `self` = `this` in JS.

```python
class Engineer:
    def __init__(self, name, years):
        self.name = name
        self.years = years

    def introduce(self):
        return f"I am {self.name} with {self.years} years experience"


deepak = Engineer("Deepak", 12)
print(deepak.introduce())
print(deepak.name)
```

**Two rules:**
1. Every method takes `self` as first argument — always
2. `__init__` is the constructor

**Inheritance:**

```python
class SeniorEngineer(Engineer):
    def __init__(self, name, years, team_size):
        super().__init__(name, years)
        self.team_size = team_size

    def introduce(self):
        return f"{super().introduce()}, leading {self.team_size} people"


senior = SeniorEngineer("Deepak", 12, 10)
print(senior.introduce())
```

---

## Lesson 7: List Comprehensions

No direct JS equivalent. One of Python's most powerful features — used constantly in data work.

**Old way:**

```python
numbers = [1, 2, 3, 4, 5]

doubled = []
for n in numbers:
    doubled.append(n * 2)
```

**List comprehension — same result, one line:**

```python
doubled = [n * 2 for n in numbers]
print(doubled)  # [2, 4, 6, 8, 10]
```

Read as: "give me `n * 2` for every `n` in `numbers`"

**With a condition — filter + transform together:**

```python
numbers = [1, 2, 3, 4, 5, 6, 7, 8]

result = [n * 2 for n in numbers if n % 2 == 0]
print(result)  # [4, 8, 12, 16]
```

**Real FastAPI example — filter active campaigns:**

```python
campaigns = [
    {"name": "Nike", "budget": 5000, "active": True},
    {"name": "Adidas", "budget": 3000, "active": False},
    {"name": "Puma", "budget": 8000, "active": True},
]

active_names = [c["name"] for c in campaigns if c["active"]]
print(active_names)  # ['Nike', 'Puma']
```

---

## Lesson 8: Type Hints

Python's version of TypeScript. FastAPI uses these to automatically validate API request data — not optional in FastAPI.

```python
def add(a: int, b: int) -> int:
    return a + b
```

**Common types:**

```python
def process(
    name: str,
    age: int,
    score: float,
    is_active: bool,
    skills: list[str],
    config: dict[str, int]
) -> str:
    return f"{name} is {age}"
```

**Optional values — when a value can be None:**

```python
from typing import Optional

def greet(name: Optional[str] = None) -> str:
    if name is None:
        return "Hello stranger"
    return f"Hello {name}"

print(greet())           # Hello stranger
print(greet("Deepak"))   # Hello Deepak
```

**FastAPI uses type hints to validate requests automatically:**

```python
def get_campaign(campaign_id: int, active: bool = True) -> dict:
    return {"id": campaign_id, "active": active}
```

---

## Lesson 9: async/await

Almost identical to JavaScript. Same keywords, same concept.

```python
import asyncio

async def fetch_data():
    await asyncio.sleep(1)  # simulating async work
    return "data received"

async def main():
    result = await fetch_data()
    print(result)

asyncio.run(main())
```

**Key differences from JS:**
- Need `asyncio.run()` to start an async program — JS does this automatically
- In FastAPI you never call `asyncio.run()` yourself — FastAPI handles it

**When to use async in FastAPI:**
- Calling a database → use `async def`
- Calling another API → use `async def`
- Pure calculation, no waiting → regular `def` is fine

```python
async def get_campaigns():
    campaigns = await db.fetch_all("SELECT * FROM campaigns")
    return campaigns
```

---

## Lesson 10: Decorators

The most important lesson for FastAPI. Every FastAPI route uses a decorator.

A decorator is a function that wraps another function to add behaviour — without changing the original.

**How it works:**

```python
def shout(func):
    def wrapper():
        result = func()
        return result.upper()
    return wrapper

def greet():
    return "hello deepak"

louder_greet = shout(greet)
print(louder_greet())  # HELLO DEEPAK
```

**The `@` syntax — cleaner way to write the same thing:**

```python
def shout(func):
    def wrapper():
        result = func()
        return result.upper()
    return wrapper

@shout
def greet():
    return "hello deepak"

print(greet())  # HELLO DEEPAK
```

`@shout` above `greet` means "wrap greet with shout". That's all `@` does.

**This is exactly how FastAPI routes work:**

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/campaigns")
def get_campaigns():
    return {"campaigns": ["Nike", "Adidas"]}
```

`@app.get("/campaigns")` is a decorator. It tells FastAPI: "when someone makes a GET request to /campaigns, run this function."

---

## Quick Reference

| Concept | Python | JavaScript |
|---|---|---|
| Variable | `name = "Deepak"` | `let name = "Deepak"` |
| Null | `None` | `null` |
| Boolean | `True / False` | `true / false` |
| String template | `f"Hello {name}"` | `` `Hello ${name}` `` |
| Array | `list` | `Array` |
| Object | `dict` | `Object` |
| Function | `def greet():` | `function greet() {}` |
| Constructor | `__init__` | `constructor` |
| This | `self` | `this` |
| Else if | `elif` | `else if` |
| Floor divide | `//` | `Math.floor(a/b)` |
| Power | `**` | `**` or `Math.pow()` |
| Optional chaining safe access | `dict.get(key, default)` | `obj?.key ?? default` |
